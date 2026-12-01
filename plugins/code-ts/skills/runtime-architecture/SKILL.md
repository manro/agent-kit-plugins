---
name: runtime-architecture
description: >-
  Runtime rules for TypeScript code across processes or runs: message contracts, one owner per
  shared state, state saved between runs, cancellable work, and workers off the main thread. Use
  when adding or changing IPC, workers, shared or saved state, or work a newer request can
  supersede.
---

# Runtime Architecture

Rules for TypeScript code across processes or runs. `code-architecture` decides where code lives,
and `code-standards` decides the shape inside a module.

## When to use

**MUST** apply when adding or changing IPC, workers, shared or saved state, or work a newer request
can supersede.

## Scope

- Message contracts and transport adapters across process boundaries
- State owners, their views and copies, and stores and jobs that persist between runs
- Request flows and resource-owning tasks that can be cancelled
- Worker entry points, the owners that start and stop them, and the computation they run

## Contracts between processes

Code on two sides of a process boundary — a worker, a window and the process that hosts it, an
extension and its page, the two ends of a socket, a client and the server it ships with — talks
through one contract module. A dedicated worker's channel also follows
[§ Work off the main thread](#work-off-the-main-thread).

- **One schema per message, types inferred.** The contract declares each message once, as a schema,
  grouped by direction: requests that get an answer, notices that get none, and pushes from the
  other side. Every message type is inferred from its schema (`z.infer`); nothing restates a shape.
- **Transport names stay inside the contract.** Channel, topic, and route strings live in one module
  that only the contract and the transport adapters import. Everyone else calls by typed key
  (`router.handle("download", …)`, `bridge.invoke("download", request)`), and lint bans the raw
  transport (`postMessage`, the bus object, the channel module) outside those files.
- **The receiver checks, the sender types.** The side that runs a request checks who sent it
  (origin, frame, peer) and parses the payload against its schema, refusing and logging either
  failure. What the trusted side sends is only typed, so a sandboxed side imports the contract's
  types, never its schemas, and does not bundle the schema library.
- **A request always answers.** It resolves to the never-rejecting result of `code-standards` §
  Outcomes and faults, and the asking side gives up after a timeout, so a dead peer cannot stall it.
- **Generic access keeps its types.** The contract object is annotated as a mapped type over its own
  keys (`{ readonly [K in RequestKey]: { request: z.ZodType<Request<K>>; … } }`), so `contract[key]`
  with a generic `key` keeps that key's types without a cast.
- **Versions travel with requests.** A client that does not deploy with its server (an installed
  app, a CLI, an extension) names its version on every request; below the server's minimum the
  server answers HTTP 426 and the client shows the way to update. A server change is additive, or it
  raises that minimum in the same deploy.
- The inferred types have type-level assertions (`code-unit-tests-architecture` § Type-level tests).

## State with one owner

When several views or processes show the same state — a server and its clients, a background process
and its views, a worker and its pages — one side owns it and the others hold copies. The state
library is the repository's own (a reducer store, signals, observables); these rules hold for any of
them. Views in one process that read one model share it and need none of the copy rules below.

- **One owner changes the state, and data flows one way.** Only the owner applies a change. A view
  reads its copy and never writes it; it asks the owner through one typed object of named requests
  (`client.actions.sendSettingsEdit(edit)`), each a call that does not wait and whose failure the
  owner logs. A view awaits a call only for an answer it shows.
- **A control shows what the owner holds.** No view keeps its own optimistic copy of an owned value,
  so a change appears once the owner has made it, whichever view, menu, or command asked. Text the
  person is still typing is a draft local to the view until it is applied.
- **A copy is a snapshot plus numbered changes.** The owner sends each changed part with a version
  that only rises. A view subscribes before it reads the snapshot, so a change sent meanwhile is not
  lost, replaces a part only with a newer one, and renders once its copy holds the snapshot. A part
  only the owner needs is never sent.
- **Real-time data skips the state.** What changes many times a second (progress, a live position)
  would cost a reducer, an equality check, the reactions, and a copy to every view on each change:
  the part that produces it pushes it directly, and the one view that shows it listens and writes it
  to the screen itself.
- **An unchanged value keeps its identity.** A part that takes a whole new value keeps the old one
  when the two are equal, so reactions and copies see nothing to act on.
- **Reactions read through selectors.** Code that reacts to a change reads state only through the
  selectors views use, so a part's shape is read in one place. It does no I/O while it registers
  (that waits for `start()`, `code-architecture` § Inside an app), and when requests overlap, the
  latest wins and the older ones are cancelled ([§ Cancellable work](#cancellable-work)).
- **A request splits into what needs nothing and what needs the outside world.** The state change
  applies what needs nothing more; a reaction runs what needs I/O (a dialog, the OS, the network)
  and records its result as a new change. Both list every request kind (`code-standards` § Module
  organisation).
- **The state starts from what is known.** Each part starts from what the owner reads at launch
  (config, saved files, the OS), never a placeholder default shown as real. What the outside world
  changes without telling the owner (an OS setting, who is signed in) is read again on an event that
  can follow it, such as a view gaining focus.

## State that outlives a run

- **Saved state goes through one store.** A JSON file of state is read and written by one store
  class. A write goes to a temporary sibling and is renamed over the file, so a crash leaves the old
  file or the new one. A read is checked by the file's schema, and a missing, unparseable, or
  wrong-shaped file gives the default with a logged warning. A key a released version wrote keeps
  its name and meaning; a change of meaning is a new key or a new format version.
- **Long work is a saved state machine.** Work that outlives one call (an upload, a sync, a batch)
  is a queue of jobs, each in one of a closed set of states (`queued`, `waitingNetwork`, `running`,
  `failed`), saved after every confirmed step. A restart resumes each job from its last confirmed
  step; a lost network parks jobs in their waiting state and its return wakes them; how many steps
  run at once is a named constant; a stop lets running workers finish their current step.
- **One at a time where overlap breaks.** An operation two callers must not run at once — a token
  refresh, a migration, a rebuild — keeps its promise in a field while it runs, and later callers
  join it: `this.#refreshing ??= this.#refresh().finally(() => { this.#refreshing = null; })`. A
  credential the provider rotates on use is saved before it is used, since the old one is already
  gone.
- **A file has one writer.** Only one part writes a saved file; the others read it at launch or ask
  that part. A part that reports a change it made itself settles its own state and file first and
  reports last, so the reaction to its report finds nothing left to change. A step that saves a
  choice before work that can fail (sign out, then restart) finishes in `finally`, so what is saved
  and what runs cannot drift apart.

## Cancellable work

Work that a newer request, a closed view, or a shutdown can make useless stops when that happens,
and releases what it holds.

- **The owner holds the handle.** The part that starts the work keeps its cancel handle (an
  `AbortController`, a task) in a field, cancels it when the work is superseded or the part is
  disposed, and awaits the cleanup before it starts the next run or reports itself stopped.
- **A request flow takes an `AbortSignal`.** A fetch, a read, or a chain of them passes the caller's
  signal down to every call: the client stops waiting and aborts the transport, though work the
  server has already started may still finish. This covers most work, with plain `async` and
  `await`.
- **A stepwise flow that acquires resources runs as a scoped task.** When a flow opens or starts
  things one step at a time (a media pipeline, a device, a worker, child tasks) and a newer request
  can supersede it midway, an `async` chain stops only where it checks the signal, and its cleanup
  is whatever each step remembered to write. Such a flow is a generator function under a
  structured-concurrency runtime (effection, or the repository's own): each `yield` is a point where
  a halt stops it, its `finally` releases what it acquired, and child tasks end with it. The task
  bridges its halt to an `AbortSignal` for the requests it makes, and an acquisition that cannot be
  aborted releases its result when it arrives after the halt. A generator is used only for this;
  everywhere else stays `async`.
- **The latest attempt wins.** A part that runs one attempt at a time takes a new, rising attempt
  id, then halts the previous attempt and awaits its cleanup. It checks the id again before it
  starts work and before it commits a result, and drops any result whose id is no longer current.
- **A cancel is an outcome.** A cancelled run returns a `cancelled` member of its outcome union
  (`code-standards` § Outcomes and faults), never an error matched by its message, and a caller that
  cancelled it ignores it.

## Work off the main thread

A worker runs code on a thread of its own: a browser's dedicated worker, an audio worklet, a Node
`worker_threads` worker. It talks to its owner through
[§ Contracts between processes](#contracts-between-processes); these rules add what a thread
changes. Code: [references/workers.md](references/workers.md).

- **A worker is for work that blocks the thread or must keep time where the thread cannot.** CPU
  work a trace shows as a long task on the thread that serves the person (parsing a large file,
  encoding, hashing, image processing, searching a large index) moves to a worker; I/O stays, since
  awaiting it blocks nothing. Audio processed block by block runs in an audio worklet, which the
  audio thread calls for every block and which lives with its audio graph: its owner disconnects the
  node and closes the context, and the rules on starting and ending a worker below do not apply.
- **The owner keeps the state; the worker computes.** The worker takes inputs and returns results,
  keeping at most a cache of its own inputs, and the owner applies each result
  ([§ State with one owner](#state-with-one-owner)), so a restarted worker loses nothing. The
  computation is a plain function the worker file calls, so a suite tests it without a worker.
- **A worker's own channel is typed, not checked.** A dedicated worker and its creator come from one
  build, so their messages are the trusted side's typed messages of
  [§ Contracts between processes](#contracts-between-processes). Data the worker reads from outside,
  and a port handed to other code, are checked as that section says.
- **Large data changes hands; it is not copied.** A message is a structured clone of plain data. An
  `ArrayBuffer`, an `ImageBitmap`, or a `MessagePort` in the transfer list moves to the receiver and
  leaves the sender without it. A typed array moves its whole buffer, so the sender passes one that
  owns all of a non-shared buffer (`Float32Array<ArrayBuffer>`), or a copy. Input that several
  requests share is sent once and named by the requests after it.
- **One reusable worker per kind of work, started on first use, ended with its owner.** A worker
  costs a fetch and an evaluation to start, so its owner creates it on the first request, reuses it,
  and terminates it on dispose; the owner takes the creating function as a dependency, which keeps
  the bundler's `new Worker(new URL(…))` literal in one place and gives a suite a fake. A pool comes
  only after a measurement shows one worker is the bottleneck; its size starts from the machine's
  estimate (`navigator.hardwareConcurrency`, `os.availableParallelism()`) and grows only while a
  benchmark shows a gain.
- **Every request ends in an outcome.** A request takes the caller's signal and a deadline
  ([§ Cancellable work](#cancellable-work)). A failure to create the worker or send the message, a
  message that cannot be read (`messageerror`), a crash (`error`, or Node's `exit`), and a missed
  deadline each answer the pending requests as failed. The owner ignores a reply from a worker it
  has already replaced: a browser drops replies still queued from a terminated worker, but Node's
  `terminate()` finishes later and can still deliver one.
- **Cancelling a computation ends it.** A computation that runs in chunks yields a task between them
  (`setTimeout`, `scheduler.yield()`), so a cancel message can arrive, and checks for it; one that
  cannot is stopped by terminating its worker, and the next request starts a new one.
- **A cadence that must hold in a hidden tab takes its wakeups from a worker.** A hidden page gets
  no animation frames, and its own timers are throttled: to once a second, and in Chromium to once a
  minute for chained timers after five minutes hidden, on a page that is silent and has no WebRTC
  connection. A loop that must keep time while hidden (a recording's frame pump, a countdown, a
  session heartbeat) runs on animation frames while the page is visible and on the ticks of one
  shared timer worker while it is hidden. The worker only wakes the page: the loop's step still runs
  on the page's thread, and it works out what is due from a clock, since ticks arrive late and in
  bursts. No browser promises a worker's cadence, so a test with the tab hidden for more than five
  minutes checks it on every target browser. A frozen page's workers freeze with it, and a worker
  does not keep a tab from being frozen or discarded, so work that must survive that saves its
  progress as it goes ([§ State that outlives a run](#state-that-outlives-a-run)). A desktop window
  that must keep time turns its host's throttling off instead (`electron-architecture` § Windows);
  the page then always reads as visible, so the host's own window state tells it when no one is
  looking.
- **Work only a viewer needs pauses while hidden.** Polling that refreshes what someone is looking
  at (a list, comments, notifications) stops while the page is hidden and refreshes once on return.

## Review checklist

- Messages between processes come from one contract: each schema once, types inferred, the receiver
  checking sender and payload (a worker's own channel is only typed), every request answering within
  a timeout.
- Saved state goes through a store with atomic writes and schema-checked reads, each file with one
  writer; long work resumes from its last confirmed step.
- Shared state has one owner: views read copies built from a snapshot and numbered changes, ask
  through named requests, and show what the owner holds; real-time data bypasses the state.
- Work that can be superseded is cancelled by its owner: requests take a signal, stepwise resource
  flows run as scoped tasks that release in `finally`, stale attempts are dropped, and a cancel is
  an outcome.
- A worker holds CPU work or a hidden-tab cadence, never state: it starts on first use, moves large
  buffers by transfer, answers every request with an outcome, ends on cancel or dispose, and its
  cadence was checked with the tab hidden.
