# The loop, layer by layer

Each layer of a queue-fed scaling loop: what to do, the failure it prevents, and the numbers the
source systems run with. Proven and Lesson mean what [the skill](../SKILL.md) says they mean; this
file holds no mapped fact. Numbers are what those systems use, worth copying only with the relations
in § Timing relations, and only after checking them against the platform's own limits in
[proven/](proven/) or [mapped/](mapped/).

## Contents

- [Admission and backpressure](#admission-and-backpressure)
- [Durable queue](#durable-queue)
- [Claim or lease](#claim-or-lease)
- [Capacity signal](#capacity-signal)
- [Controller](#controller)
- [Sizing min and max](#sizing-min-and-max)
- [Actuator](#actuator)
- [Drain on scale-down](#drain-on-scale-down)
- [Release and redelivery](#release-and-redelivery)
- [Reaper and dead letters](#reaper-and-dead-letters)
- [Observability and alerts](#observability-and-alerts)
- [Tests](#tests)
- [Timing relations](#timing-relations)
- [The loop at a glance](#the-loop-at-a-glance)

## Admission and backpressure

Refuse at the door what the pool should not take. The systems refuse a second run of the same entity
while one is in flight (409), a run past the person's monthly budget (403), and new work when queue
depth reaches a threshold (503 at depth 500, the reading cached for 10 s). When the queue write
itself fails, they roll the job row back and answer 503, so no row waits for a message that does not
exist. For a rate-limited downstream API, one system holds a small set of lease slots (3, each with
a 30 min TTL and a 30 s heartbeat) and re-enqueues a refused job with a 75 s delay, at most 40
times, before failing it. All of this is proven.

Two parts are missing, so these are lessons. No loop caps jobs in flight per person, so one person's
burst queues everyone else behind it. And the depth refusal computes a retry-after of 60 s but never
sends it, so clients cannot back off on the server's terms.

## Durable queue

Give each job kind its own queue, so each gets its own visibility, retry count and dispatch limit.
Send long jobs to a separate queue and worker app from short ones. Keep the receive count before the
dead-letter queue small: 3 on almost every queue, 5 on the one whose jobs are slowed by a downstream
rate limit. One queue was documented at 100 receives, which at its 1800 s visibility lets a poisoned
job retry for about 50 hours. The code now sets 3. Retention is 4 days. All proven. What holds
across platforms is the bound on receive count × visibility, hours and not days; a platform whose
minimum count is higher than 3 takes its minimum.

## Claim or lease

Choose the retry policy per job kind first, because the claim follows from it.

At-least-once fits when a rerun costs only compute. The queue's visibility is the claim. The worker
extends it on a heartbeat (every 60 s on a 300 s visibility), and a redelivery reruns the job from
scratch. Proven.

At-most-once fits when a rerun spends money (paid model calls, provider credits). The worker claims
the job row with a conditional write, `status = running AND no worker yet`, and leaves the worker id
on the row, so a redelivered message can never claim it again. It renews a 90 s lease every 30 s. A
claim that fails deletes the message. Proven.

A job with many workers per entity (a build that can be re-enqueued) claims with a guarded update
plus a generation token, so only the latest request wins. Proven.

Run one heavy job per worker. Every loop here does.

A heartbeat must survive a transient error. One worker stopped extending its message on the first
error of any kind and kept running. The message reappeared, a second worker failed the claim and
deleted it, the queue read empty, and the controller scaled the pool to zero under the running job.
Retry the heartbeat, and fail the job loudly when it cannot hold. Lesson.

## Capacity signal

Read depth as two numbers: visible (waiting) and in flight (held by a worker). Never read the queue
by receiving from it to measure it. Each receive counts toward the dead-letter limit, even with
visibility 0. Proven.

The queue attributes API does not give the age of the oldest message. Both systems built an
age-based branch on it and left it inert, so a long-waiting backlog behind a full pool raises
nothing. Take age from the metrics service, or leave it out of the design. Lesson.

Where the platform scales (a container platform, a render fleet), the signal is request concurrency
or the fleet's own queue. Then the queue in front sets what the platform sees.

Show capacity as what is running now. One admin view shows the last scale event as capacity, and
says so in its own comment. Lesson.

## Controller

The formula both depth-driven loops use, with `normal` as the busy floor:

| Queue reads                        | Target                                                      |
| ---------------------------------- | ----------------------------------------------------------- |
| nothing visible, nothing in flight | `min`                                                       |
| nothing visible, some in flight    | `min(max(current, normal), max)`                            |
| some visible                       | `min(max(current, normal, ceil(visible / perWorker)), max)` |

Values: `normal` 2, `perWorker` 10, tick every 60 s. The backlog term was added after a pool sat at
2 workers against 36 waiting messages: the only path to `max` went through the inert age branch.
Scale-up must be computable from signals the controller actually reads. Proven.

Scale up at once, with no cooldown. Scale down only when the target is below current and the last
tick that saw any work is at least 300 s old. With a 60 s tick that is 5 quiet readings in a row, so
one approximate zero cannot remove workers. A lower `max` also waits for that window. Proven.

Write the target as an absolute count, never as a delta. A duplicate or overlapping controller run
then sets the same number and does no harm. Proven.

Run each tick as a short job whose time-to-live (30 s) is under the period (60 s), so ticks do not
overlap from the schedule alone. Retry transient network errors inside the tick (3 tries, 250 ms
more each time): DNS blips had failed whole ticks before. Keep secrets out of the scheduled command
line; the platform logs that line with its variables expanded. Proven.

Two gaps, both lessons. The controller keeps its last-busy time in an object store with a plain read
and write, so two runs can lose each other's update; use a conditional write. And a missing state
file counts as infinitely idle, so one zero reading after a bucket or key change scales straight to
`min`. Treat missing state as busy.

When `max` equals `normal`, the formula is a switch: 0 or 2. Both depth loops run that way. Choose
it on purpose, since the per-worker term then never acts.

Keep every controller job and worker app in code. Two of the controller's jobs and the worker apps
they size were set up by hand, outside the repository's manifests, so the manifests show one worker
where production runs several, and the scaling bounds of those apps cannot be read anywhere. Lesson.

## Sizing min and max

Each max in these systems comes from a hard limit. GPU services sit at 2 instances where the
project's GPU quota caps them. Calls to a rate-limited downstream API are held to 3 at once by lease
slots. The worker pool stops at 2 of the largest worker size, a bound its plan names as the cost
knob. A max above the quota is refused by the platform; one above a downstream limit only moves the
queue downstream. Proven.

Min is 0 for the pull workers, whose clients watch the job wait in a queue. The GPU services keep 1
warm instance each in production, where a cold start with model load takes minutes, and 0 in
development. The render fleet keeps 5 workers warm in production. Proven.

## Actuator

Set one process type's count through the platform API and keep its size. A worker on a platform that
kills processes not bound to a port within 60 s serves a health endpoint before it boots anything
else. A GPU service loads its models before it answers health, and its startup probe allows 40 s
plus 10 checks of 10 s, 140 s in all. A render fleet is declared as min and max workers. All proven.

## Drain on scale-down

On the stop signal, in this order. Stop taking new work: abort the long poll in progress, not just
the loop around it. Drain jobs in flight for 25 s. Hand back what remains at visibility 0, 2 s per
message at most. Close by 28 s and exit 0; this platform kills at about 30 s, and another's kill
grace sets other budgets (see its reference). Proven: the abort came from a job received 15 s after
the stop signal, and the release came from a job that then waited out a 30 min visibility.

A job longer than the drain budget cannot finish. It relies on its claim: redelivery under
at-least-once, lease expiry and the reaper under at-most-once. Wire the release into every consumer.
One of five consumer apps has it; the others wait 300 to 1800 s per lost message. Lesson.

Every deploy and every platform restart stops all workers at once, and the pull platform restarts
each worker about once a day. A job longer than the kill grace survives that only through its claim.
One system accepts the loss: the run shows as interrupted within about 2 minutes and is not retried,
since a rerun spends money. Deploy around long jobs, or make them resumable. Lesson.

## Release and redelivery

Bound every redelivery. A dead worker's message comes back at most one visibility (300 s) after its
last heartbeat. A released message comes back at once. Proven.

On a push queue, a non-2xx answer is retried: 10 attempts, backoff 1 s doubling to a 120 s cap,
about 343 s in all, with the retry window set to 1 s so attempts are the only limit. A handler
answers 2xx with `failed` for bad input, which a retry cannot fix, and 500 for anything else. It
skips a job already marked `succeeded`. Proven.

A client restarted mid-job looks up a running execution for the same inputs and resumes it instead
of starting another. Proven.

Write a terminal `failed` only when no retry will follow. One handler writes `failed`, answers 500,
and is retried. Its callers treat `failed` as final, so the user sees a failure while later attempts
keep spending GPU time. Lesson.

## Reaper and dead letters

A reaper closes what no worker will. The working one runs every 30 s and closes a job as interrupted
when its lease has expired, or when it is queued and no worker has been alive for 300 s. It never
closes a job only for waiting long. Its close is a conditional write. Workers publish their liveness
every 30 s. Proven.

Run the reaper in one place, apart from what it watches. One system moved its sweeps out of the web
processes into one scheduled job, to stop uncoordinated sweepers. Proven. The other runs its reaper
inside web, so nothing reaps while web is down. Lesson.

Map every dead end to a settled row. A message that reaches the dead-letter queue leaves its row in
progress until an admin cancels it by hand, after 24 h. A push task dropped after its last attempt
leaves its status `queued`, and the caller waits for its own deadline. Lesson.

## Observability and alerts

Log one structured line per tick: the two depths, the current count, the decision, the action. Keep
the last 200 scale events with the controller's state, and draw them as capacity over time. Estimate
the wait as `ceil(remaining jobs / workers) × average duration`, and mark the queue busy when that
passes 30 min. Long waits on a provider log "still waiting, gives up in N min" every 30 s. All
proven.

None of the five loops alerts on anything: dead-letter depth, oldest-message age, memory errors,
failed ticks. Each failure behind the skill's rules was found by reading code, not by a page.
Lesson.

A controller that stops running fails no tick. A disabled schedule, a revoked token, or a removed
add-on leaves the pool frozen where it was: at zero under a growing backlog, or at max until someone
looks at the bill. Alert on the absence of tick logs or state updates for a few periods, not only on
a failed tick. Lesson.

## Tests

The scaling decision is a pure function of the waiting and held counts, the current count, min and
max, tested as a table: idle goes to min, held work never scales down, 36 waiting gives 4, the floor
and the cap hold, and the list of queue attributes read stays frozen so no receive slips in. The
claim is tested against an emulated queue and table store: two workers racing for one job, a
redelivered message after a finished run, an expired lease, the reaper with and without a live
worker, and stop racing claim. Proven.

Neither system tests the controller's own I/O or its idle guard, the part the missing-state and
conditional-write lessons sit in. Lesson.

## Timing relations

Each inner budget must fit inside the outer one that would kill or redeliver the work.

| Relation                                  | Seen                          | OK  |
| ----------------------------------------- | ----------------------------- | --- |
| drain < close < kill grace < visibility   | 25 < 28 < ~30 < 300 s         | yes |
| release cap ≤ close − drain               | 2 ≤ 3 s                       | yes |
| heartbeat ≤ visibility / 3                | 60 or 30 on 300 s             | yes |
| lease renewal ≤ lease / 3                 | 30 on 90 s                    | yes |
| detection ≤ lease + reaper period         | 90 + 30 = 120 s, seen 86 s    | yes |
| tick time-to-live < tick period           | 30 < 60 s                     | yes |
| scale-down window = several ticks         | 300 s = 5 × 60 s              | yes |
| no-worker grace ≥ tick + run + boot       | 300 ≥ 60 + 30 + boot (≤ 60 s) | yes |
| startup probe budget ≥ model load         | 140 s                         | yes |
| inner wait < its function's timeout       | 13 < 15 min                   | yes |
| inner wait × attempts < step deadline     | 13 min × 4 = 52 < 120 min     | yes |
| job time cap < queue's extension limit    | 30 min < 12 h                 | yes |
| client deadline > cold start + load + job | floor 120 s vs minutes cold   | no  |
| dispatch deadline ≥ service timeout       | 600 vs 900, 600 vs 3600 s     | no  |
| dispatches ≤ max instances × concurrency  | 40 vs 20 × 1                  | no  |

The last three rows are lessons. A client step deadline learned from warm runs (3 × typical, floor
120 s) times out during a cold GPU start of minutes, while the job keeps running remotely. A
dispatch deadline shorter than the service's timeout lets the queue redispatch while the first
attempt still runs, on a second instance. Dispatches beyond capacity are refused and retried,
burning attempts until the task is dropped.

## The loop at a glance

```mermaid
flowchart LR
  accTitle: The controller counts held work as busy
  accDescr {
    Jobs pass admission into a durable queue and go to workers, which settle each job's row.
    A controller reads the queue's visible and in-flight counts every minute and sets an
    absolute worker count, scaling down only after 300 seconds with no work. Stopping workers
    drain and release jobs back to the queue, and a reaper settles jobs whose lease expired.
  }
  subgraph Work["Work path"]
    A["Admission: 409, budget, 503 at depth"]
    Q["Durable queue: a few receives, then dead letters"]
    W["Worker: claim, lease, heartbeat"]
    S["Job store"]
  end
  subgraph Control["Control path"]
    C["Controller every 60 s: up at once, down after 300 s idle"]
    P["Actuator: absolute count, min to max"]
  end
  R["Reaper every 30 s, one place"]
  A --> Q
  Q -->|"one job"| W
  W -->|"done: settle row, delete"| S
  Q -->|"visible + in flight count as busy"| C
  C --> P
  P -->|"boot or stop"| W
  W -->|"stop: drain 25 s, release at visibility 0"| Q
  R -->|"lease expired: interrupted"| S
  linkStyle 3 stroke:#0969da,stroke-width:3px
```
