# Outcomes and errors

Details for [Code Standards](../SKILL.md).

## Outcomes and faults

An outside system's ordinary answers are values; only what no caller plans for throws.

- **An expected outcome is a union member.** Not found, denied, signed out, offline, busy: a call to
  a store, a service, or a tool returns a discriminated union its caller must switch on, and a state
  the user must act on carries what to tell them:

  ```ts
  type RecordReadOutcome =
    | { status: "found"; recordText: string }
    | { status: "missing" }
    | { status: "denied" | "failed"; message: string };

  type SignInState =
    | { status: "signedIn"; accountName: string }
    | { status: "signedOut"; reason: string; fix: string };
  ```

  The type checker then fails a caller that forgets a case; a thrown "missing" fails at run time, on
  the path nobody tried.

- **A fault throws a typed error** ([§ Typed errors](#typed-errors)): a bug, a broken invariant, bad
  input the entry layer maps to an exit code, an outside answer the code cannot interpret.
- **The adapter decides which is which, once.** It catches the vendor's error, maps the cases its
  callers plan for to outcomes (`ENOENT` → `{ status: "missing" }`), and wraps the rest in its typed
  error with `{ cause }`. Code above it never reads a vendor error code or an HTTP status.
- **A process boundary never rejects.** A request that crosses into another process or a UI answers
  `{ isOk: true; data: T } | { isOk: false; code: "refused" | "failed" | "timeout" }`, so the asking
  side can always tell what happened; the failure's detail stays in the answering side's log.
- **An error says whether retrying helps.** Its one-line doc comment names what a caller should do —
  wait for the network, fetch a fresh URL, sign in again, give up — and retry logic decides by the
  class: a request the other side rejected (HTTP 4xx) is never retried as a passing fault.
- **No call to the outside can hang.** Every network read and process wait has a timeout
  (`AbortSignal.timeout(REQUEST_TIMEOUT_MS)`); when it fires, the caller gets its fault or its
  `timeout` outcome.

## Typed errors

A failure a caller may handle differently is its own class:

```ts
/** Bad or missing flags: the runner prints the command's usage after the message. */
class CliUsageError extends Error {
  override readonly name = "CliUsageError";
}
```

- **The name carries its scope**: `<Scope><What>Error`, with the package or concept that throws it
  first (`CliUsageError`, `ZipEntryMissingError`, `LintArgsError`), never a bare `UsageError` or
  `ParseError` that two packages would both define.
- **`override readonly name` repeats the class name** as a literal. `error.name`, the stack header,
  and the log line then show the class instead of `Error`, and a caller can narrow on the literal
  where `instanceof` fails: two bundled copies of one lib each define their own class. The checker
  fails an error class whose name does not end in `Error` or whose `name` field is anything else.
- **The class holds no logic.** It adds a field initializer at most; the message arrives through
  `Error`'s constructor, and a wrapped failure keeps its origin as
  `new XError(message, { cause: error })`.
- **It lives in the layer that throws it**, in its own `<scope>.error.ts` file, the class name
  without its `Error` (`cli-usage.error.ts` holds `CliUsageError`, `env.error.ts` holds `EnvError`),
  default-exported and keyed by the class like any class module.
- Catch it by its class or its `name` at the entry layer, which maps it to an exit code or a
  response; code below rethrows what it cannot handle.
