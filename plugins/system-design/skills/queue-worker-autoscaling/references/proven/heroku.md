# Heroku: proven settings

> **Proven.** These settings run in production behind the pull loop in [the skill](../../SKILL.md).
> Platform behaviour the systems rely on without having measured it is marked _platform_.

The pull loop's queue is SQS; its settings are in [proven/aws.md](aws.md). The layers and timing
relations these values satisfy are in [the loop layers](../loop-layers.md).

## Controller

- **A scheduled one-off**: a Cron To Go job every minute (`*/1 * * * *`) on a Standard-1X one-off
  dyno, time-to-live 30 s, retries 2. Cron To Go retries only on Heroku API errors.
- **Reads** `ApproximateNumberOfMessages` and `ApproximateNumberOfMessagesNotVisible` with
  `GetQueueAttributes`, the only queue permission it holds for measuring.
- **Sets** the formation through the Platform API (`GET` and `PATCH /apps/<app>/formation`, version
  3): one process type, quantity only, the size kept.
- **Keeps state** in one object-store file per queue: the last busy time, the last action, and the
  last 200 scale events, which an admin view draws as capacity over time.
- **Runs as a switch**: `--min 0 --max 2`, with the busy floor at 2, so the target is 0 or 2. The
  script's defaults are min 2, max 10, and 10 messages per worker.
- **Reads its API token from a config var**, never from the command line: the scheduler logs the
  command with its variables expanded.
- **Retries network errors** inside the tick: 3 attempts, 250 ms more wait each time, on DNS and
  connection errors.

## Workers

- **Every consumer runs as the `web` process type**, the queue consumer inside it. `exec` in the
  Procfile hands the process the stop signal directly.
- **A `web` dyno must bind `$PORT` within 60 s** _(platform)_, so a pure worker serves a health
  endpoint before it boots anything else.
- **The kill grace is about 30 s** _(platform)_: the stop signal, then a kill. The shutdown budget
  fits inside it: drain 25 s, close by 28 s, release 2 s per message.
- **Dynos restart about once a day and on every deploy** _(platform)_, so a job longer than the kill
  grace survives only by its claim.
- **One heavy job per dyno** on the largest dyno sizes; a render worker takes one message at a time.

## What the loop costs and waits

| Measure                  | Value                                                              |
| ------------------------ | ------------------------------------------------------------------ |
| At rest                  | zero workers, plus one short one-off a minute                      |
| First capacity           | up to one tick (60 s) plus dyno boot; the no-worker grace is 300 s |
| Scale-down after a burst | the 300 s quiet window plus up to one tick: 300 to 360 s           |
| Max                      | 2 workers of the largest size, the cost bound                      |

## Lessons seen here

- **Hand-made apps and jobs drift.** Two controller jobs and the worker apps they size were set up
  by hand: the formation manifest shows one worker where production runs several, and those apps'
  bounds are in no file.
- **The scheduler's own failure is silent.** Nothing alerts when ticks stop; see the loop layers'
  alerts section.
