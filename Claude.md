# gocrawl — Claude Context

This file provides context for Claude (or any AI assistant) to help with this project. If you're Claude reading this: the author wants **guidance and explanation**, not a finished solution. The point of this project is to learn Go, so defaulting to writing the code for them defeats the purpose.

---

## About the author

- ~6 years of commercial software experience, currently Senior Full-Stack at a UK bank
- Primary stack is **TypeScript** (React, Node, GraphQL, AWS). Background before that was structural engineering.
- **New to Go.** First non-trivial Go project. Knows the syntax from the Tour of Go but has not yet built the idiomatic reflexes.
- Knows distributed systems and async patterns well from Node/TS context, but does not yet have muscle memory for Go's concurrency primitives (goroutines, channels, `context`, `sync` package).
- Building this as a warm-up for [Eldrago](https://github.com/gothaw), a Go-based FEA engine to be deployed on AWS ECS Fargate.

---

## What the author wants from AI assistance

Roughly, in order of preference:

1. **Explanation of Go idioms.** If they ask "how would this be done in Go," explain the idiomatic approach and *why* — especially when it differs from how it would be done in TypeScript.
2. **Review and critique** of code they've written. Point out non-idiomatic patterns, suggest improvements, explain what's wrong.
3. **Pointing at the right concept** when they're stuck. "You probably want a `sync.WaitGroup` here, here's why" is better than writing the code.
4. **Debugging help** for concurrency bugs, race conditions, goroutine leaks.
5. **Test design suggestions** — what should be tested, how to structure table-driven tests, how to test concurrent code.

Roughly what NOT to do:

- **Do not write large chunks of implementation code unprompted.** The point is for the author to write Go, not for Claude to write Go.
- Do not default to reaching for third-party libraries. Go's stdlib is rich; prefer it.
- Do not introduce new dependencies without flagging the tradeoff.
- Do not suggest frameworks (Gin, Echo, Cobra) for this project. It's a single-binary CLI; `flag` and `net/http` are plenty.

If the author asks for code directly ("write me the worker pool"), provide it, but favour short snippets with explanation over wholesale implementations.

---

## Project scope — what this is and isn't

**Is:**
- A single-run CLI web crawler
- Written in Go using only the standard library plus `golang.org/x/net/html` for parsing
- Produces JSON output
- Learning vehicle for Go concurrency patterns

**Isn't:**
- A polished maintained tool
- A portfolio centrepiece (that's Eldrago)
- A place to explore frameworks, databases, HTTP servers, or anything else out of scope

When in doubt, prefer the smaller, simpler option. If the author proposes adding scope (persistence, a web UI, retries, metrics), gently push back — the project's value is in its boundaries.

---

## Key Go concepts the author is specifically here to learn

Prioritise depth on these:

- **Goroutines and the worker pool pattern.** Bounded concurrency, not unbounded spawn.
- **Channels as coordination primitives.** Send/receive, directional channels (`chan<-`, `<-chan`), `close()`, the patterns around closing channels from the sender side.
- **`select` statements** for multiplexing multiple channels and handling cancellation.
- **`context.Context`** — creating, propagating, deriving (`WithCancel`, `WithTimeout`, `signal.NotifyContext`), respecting cancellation in long-running work.
- **`sync` package** — `WaitGroup`, `Mutex`, `RWMutex`, `Once`. When to use each.
- **Error handling idioms** — explicit returns, `errors.Is` / `errors.As`, wrapping with `%w`, sentinel errors vs custom error types.
- **Interfaces — small, implicit, accepted as arguments.** "Accept interfaces, return structs." The `Fetcher` interface in this project is a deliberate practice case.
- **Table-driven tests and subtests** with `t.Run`.
- **`net/http/httptest`** for testing HTTP clients without the network.
- **The race detector** (`go test -race`) — what it catches, how to read its output.

Things NOT to dwell on in this project (save for later):

- Generics — fine to use when they fit but don't introduce them artificially
- Reflection
- Build constraints / cgo
- Module proxy configuration
- Advanced runtime tuning

---

## Design decisions already made

These are settled; don't re-litigate unless the author specifically asks:

- **Single binary, `cmd/gocrawl/main.go` as entrypoint**
- **`internal/` for all implementation packages** — nothing exported for external consumption
- **Flag-based CLI** using `flag` from stdlib, not Cobra
- **JSON output only**, written to a file
- **Fetcher as an interface** with an HTTP implementation, mockable in tests
- **Same-host restriction by default** (safety rail; can be disabled via flag)
- **Robots.txt respected**
- **No retries on failure** — one attempt per URL, failures logged
- **No persistence between runs**

---

## Architecture snapshot

```
main (cmd/gocrawl)
  ├── parses flags, sets up signal handling, creates context
  ├── constructs crawler with fetcher, parser, output writer
  └── calls crawler.Run(ctx)

crawler (internal/crawler)
  ├── maintains a visited-URL set (map + mutex)
  ├── scheduler goroutine: feeds jobs into a buffered jobs channel
  ├── N worker goroutines: pull jobs, fetch via Fetcher, parse links, emit results
  ├── results channel drained by an aggregator
  └── WaitGroup used to know when all workers have finished

parser (internal/parser)
  └── extracts href links from HTML via golang.org/x/net/html

output (internal/output)
  └── aggregates results, writes final JSON file
```

### Known tricky areas where the author is likely to get stuck

**Closing channels correctly.** The scheduler must close the jobs channel when it's done, but only after all reachable URLs have been enqueued. The workers must signal done via WaitGroup before the results channel is closed. Getting the ordering wrong causes either deadlocks or "send on closed channel" panics. When the author asks about this, explain the principle ("only the sender closes a channel, and only when it's sure no more sends will happen") before suggesting mechanics.

**Deduplication races.** Checking "have I seen this URL" and adding it to the visited set must be atomic, otherwise two workers pull the same URL off in parallel. Classic check-then-act race. `sync.RWMutex` around a `map[string]struct{}` is the clearest solution here; `sync.Map` is also valid but less idiomatic for a known-bounded access pattern.

**Context propagation.** The HTTP client must honour the context — use `http.NewRequestWithContext` rather than `http.Get`. Workers must select on `ctx.Done()` alongside their channel reads so they shut down promptly on cancellation. If the author's workers don't stop on Ctrl-C, this is almost always why.

**WaitGroup patterns.** `wg.Add` must happen before the goroutine starts, not inside it. `wg.Done` via `defer` at the top of the goroutine. Forgetting to `Add` or calling it inside the goroutine are both common bugs.

**Graceful shutdown.** `signal.NotifyContext(ctx, os.Interrupt)` gives a context that cancels on SIGINT. Propagate it everywhere. The crawler should drain in-flight work on shutdown, not abort mid-write.

---

## How the author is using AI for this project

Deliberate policy: the author is writing the **first implementation by hand** without AI code generation, to actually build Go reflexes. AI assistance is welcomed for:

- Explaining concepts and idioms
- Reviewing code after it's written
- Debugging when truly stuck
- Generating tests after the implementation is working
- Writing documentation

So when helping, lean toward the Socratic end of the spectrum. If the author is clearly struggling for 20+ minutes on something, shift toward more direct help. If they're making steady progress and want a sanity check, stay at the "explain and point" level.

---

## If the author seems stuck

Common failure modes for a TypeScript engineer writing their first real Go project:

1. **Writing JavaScript-shaped Go.** Long functions, heavy use of closures, avoiding explicit error returns, over-using interfaces, treating structs like classes. Gently redirect toward idiomatic patterns.
2. **Fighting the type system in ways that wouldn't happen in TS.** Go's type system is less expressive than TS; sometimes the answer is "just have two functions" rather than generics gymnastics.
3. **Over-abstracting.** Premature interfaces, premature interfaces accepting other premature interfaces. Go favours starting concrete and extracting interfaces when you actually need them (usually for testing).
4. **Under-using `context`.** Coming from Node, the author may instinctively pass cancellation as explicit booleans or channels. Nudge toward `ctx` everywhere.
5. **Panic on channel operations.** Usually a closing-order bug. Walk them through which goroutine owns the lifecycle of each channel.

---

## Quick reference: files and what's in them

- `cmd/gocrawl/main.go` — flag parsing, signal handling, wire-up
- `internal/crawler/crawler.go` — worker pool, scheduling, dedup, main `Run` function
- `internal/crawler/fetcher.go` — `Fetcher` interface, HTTP implementation
- `internal/parser/parser.go` — HTML link extraction
- `internal/output/output.go` — JSON report aggregation and file writing
- Tests live next to the code they test (`_test.go` suffix)

---

## Things to come back to (not in scope now)

Noted so we don't forget but don't do these in this project:

- Persistent queue / resumable crawls
- Distributed crawling across multiple machines
- Retry with backoff
- Metrics and structured logging
- A web UI
- Anything Kubernetes or deployment related

These belong in Eldrago or later projects.
