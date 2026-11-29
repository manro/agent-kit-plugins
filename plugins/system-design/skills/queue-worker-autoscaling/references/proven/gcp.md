# Google Cloud: proven settings

> **Proven.** These settings run in production behind the push loop in [the skill](../../SKILL.md):
> Cloud Tasks in front of GPU services on Cloud Run, with Cloud Workflows for multi-step jobs.
> Google Cloud mechanisms no system here runs are in [mapped/gcp.md](../mapped/gcp.md), not here.

## Submit

- **A CPU job hub** behind an API gateway turns each request into an HTTP task with an OIDC token:
  min 1 instance in production (3 in development), max 20, concurrency 80, timeout 120 s. The
  gateway's deadline to the hub is 120 s.
- **One task queue per job kind**, logging every dispatch (sampling 1.0).
- **Multi-step jobs** run as Cloud Workflows executions that fan out to the same hub, with per-job
  timeouts of 1800 to 3600 s. A callback ends the wait; polling the execution covers a lost
  callback.

## Task queues

| Setting               | Value                                                        |
| --------------------- | ------------------------------------------------------------ |
| Concurrent dispatches | 2 to 40 per job kind                                         |
| Dispatches per second | 1 on most queues; 2 and 10 on a few                          |
| Attempts              | 10; 1 for a judge whose rerun is pointless                   |
| Backoff               | 1 s doubling to a 120 s cap, 5 doublings: about 343 s in all |
| Retry window          | 1 s, so attempts are the only limit                          |
| Dispatch deadline     | 600 to 1800 s per job kind                                   |

## GPU services

- **One request per instance** (`containerConcurrency: 1`), CPU always allocated, startup CPU boost.
- **Min 0 in development; min 1 on most services in production**, where a cold start with model load
  takes minutes. Max 2 to 20, with 2 where the project's GPU quota caps a service.
- **Request timeout** 900 to 3600 s by job kind.
- **Models load before the service answers health**; the startup probe allows 40 s plus 10 checks of
  10 s.
- **The handler** answers 2xx with `failed` for bad input, which a retry cannot fix, and 500 for
  anything else; it skips a job already marked `succeeded`. Job status lives in a bucket as one file
  per job, which the caller polls every 1 s for 30 s, then every 5 s.

## Lessons seen here

- **Dispatch deadlines shorter than the service's timeout**: 600 s against 900 to 3600 s on several
  job kinds, so a long job can be dispatched again while it runs.
- **More dispatches than instances**: one queue allows 40 concurrent dispatches over 20 instances of
  concurrency 1.
- **`failed` written before a retry**, which callers read as final.
- **No remote cancel**: the caller's stop only stops polling.
- **A client deadline learned from warm runs**, floor 120 s, against cold starts of minutes.
