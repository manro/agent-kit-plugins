---
name: queue-worker-autoscaling
description: >-
  Designs or reviews how queued work scales end to end: admission, queue, claim, a controller that
  counts held work as busy, drain, reaper, alerts, and the timeouts between them. Proven on Heroku,
  GCP and AWS, with mapped cloud notes. Use for workers, autoscaling, or async GPU or render jobs.
---

# Queue worker autoscaling

These rules come from five scaling loops in two production systems on three platforms: pull workers
on Heroku sized by a per-minute queue-depth controller over SQS, GPU services on Cloud Run fed by
Cloud Tasks, and a render fleet behind AWS Step Functions. The rules name no platform; each
platform's settings live in its own reference.

## Tags and references

| Tag    | Means                                                                         | Appears in                                    |
| ------ | ----------------------------------------------------------------------------- | --------------------------------------------- |
| Proven | A working part of those systems, or a fix they made after an incident         | rules, `loop-layers.md`, `references/proven/` |
| Lesson | A gap or failure found in them: the rule follows from it, the fix is unrun    | rules, `loop-layers.md`                       |
| Mapped | A platform mechanism from vendor documentation that none of those systems run | `references/mapped/` only                     |

Mapped facts never become rules. A design that leans on one names it as a risk to verify, and a
mapped fact moves to `references/proven/` only once a system runs it.

- [references/loop-layers.md](references/loop-layers.md): each layer in detail, the numbers the
  proven systems run with, the timing relations, and the loop drawn.
- Proven platform settings: [Heroku](references/proven/heroku.md),
  [Google Cloud](references/proven/gcp.md), [AWS](references/proven/aws.md).
- Mapped, not proven: [Google Cloud](references/mapped/gcp.md), [AWS](references/mapped/aws.md).

## When to use

**MUST** apply when designing, changing, or reviewing how a system adds and removes compute for
queued or asynchronous jobs: a worker pool and its controller, a task queue in front of a platform
that scales on requests, a render or batch fleet, or the retries, timeouts, drain, and cleanup
around them.

## Repository facts

- **Its platforms**, and which proven or mapped reference covers each.
- **Its job kinds**: for each, its queue, how long a job runs, and what a rerun costs (compute only,
  or money such as paid model calls or provider credits).
- **Where each job's state lives**, and which process writes its terminal status.
- **The platform's limits**: the kill grace after a stop signal, the startup deadline, the smallest
  dead-letter count it allows, instance and GPU quotas, downstream concurrency limits.
- **The controller**: what it reads, its schedule, its min and max, and where it keeps state.
- **Every timeout on a job's path**: client step deadline, dispatch deadline, visibility or ack
  deadline, lease, drain, handler timeout.
- **Its alerts**, if any.

Ask when the repository does not settle one: a guessed timeout breaks the relations this skill
checks.

## The principle

Put the work in a durable queue and the truth about each job in a database. A worker takes one job,
and shows it is still busy by holding that job (an invisible message, a lease, a held request). A
controller outside the workers sizes the pool from what the queue knows. It counts held work as
busy, scales up at once, scales down only after a quiet window several ticks long, and stays between
min and max. Every way a job can end (done, drained, crashed, retried out, dropped) settles its row
exactly once, and each timeout fits inside the one that would otherwise kill or redeliver the work.

## Three shapes, and when each fits

|                | Pull                                        | Push                                                | Fleet                                                       |
| -------------- | ------------------------------------------- | --------------------------------------------------- | ----------------------------------------------------------- |
| Queue          | message queue the workers pull              | task queue that pushes, rate-limited                | workflow + the fleet's job queue                            |
| Scales on      | waiting + held jobs                         | requests per instance                               | the fleet's own queue                                       |
| Controller     | yours, on a schedule                        | the platform's                                      | the vendor's                                                |
| Floor at rest  | zero workers, plus the controller tick      | min instances per service                           | min workers                                                 |
| First capacity | a tick + boot                               | cold start + model load                             | instance boot past the min                                  |
| Cancel         | the worker polls a cancel flag              | needs its own remote cancel                         | outer stop leaves the job running                           |
| Double run     | set by the retry policy                     | redispatch, or retry after `failed`                 | rerun after a cancel                                        |
| Proven on      | [Heroku + SQS](references/proven/heroku.md) | [Cloud Tasks + Cloud Run](references/proven/gcp.md) | [Step Functions + Deadline Cloud](references/proven/aws.md) |

Pull fits long jobs, minutes to an hour, that arrive in bursts, one per worker, where the platform
has no queue-driven scaling of its own. Nothing runs at rest, and cancel is clean because the worker
owns the job and checks a flag every few seconds. It pays a tick plus a boot before the first job,
and the quiet window plus a tick before scale-down.

Push fits inference behind an HTTP handler on a platform that scales on requests. The task queue
shapes what the platform sees: its concurrent-dispatch limit and dispatch rate keep scale-up
gradual. It trades a warm floor, an instance per service held around the clock, against cold starts
with model load, and it runs a job twice unless the dispatch deadline and the `failed` write agree
with the retry policy.

Fleet fits batch rendering on a vendor scheduler. The warm minimum absorbs small bursts; a burst
past it waits for instance boot, and that wait counts against the caller's own deadline. Stopping
the outer workflow does not stop the inner job.

## Workflow

1. **Name the job kinds**, and choose each one's retry policy before anything else: at-least-once
   when a rerun costs only compute, at-most-once with a conditional claim when it spends money. The
   claim follows from the policy.
2. **Pick a shape** per job kind, then its platform reference: the proven one where it exists, else
   the mapped one, each fact used from it named as a risk to verify. With neither, say so.
3. **Size the pool.** Max is the tightest of the instance or GPU quota, the downstream concurrency
   limit, and the budget divided by one worker's cost. Min is zero unless the cold start breaks the
   slowest client deadline; then it is the warm floor that deadline needs, priced.
4. **Fill every layer** in [references/loop-layers.md](references/loop-layers.md): admission, queue,
   claim, signal, controller, actuator, drain, release, reaper, alerts, tests. A layer left out is a
   decision; write down why.
5. **Check every timing relation** in
   [references/loop-layers.md § Timing relations](references/loop-layers.md#timing-relations) with
   the platform's own values: its kill grace, its dead-letter minimum, its metric lag, the client's
   cold start.
6. **Walk the rules below**, most severe first, and the checklist.
7. **For a review**, map the system's loop onto the layers as a table: what it has, what it lacks,
   and the evidence at `file:line`. Report each broken rule with the failure it invites, severest
   first, and mark any advice that rests on a mapped fact.

## Rules, most severe first

| #   | Rule                                                                                        | Prevents                                                                                         | Tag    |
| --- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------ |
| 1   | Never scale in a worker that holds a job: count held work as busy                           | a job killed mid-run, its row left in progress after it dead-letters                             | Proven |
| 2   | Keep the hold alive through transient errors; fail the job loudly when it cannot hold       | a dropped hold that empties the queue and lets the controller scale to zero under the job        | Lesson |
| 3   | Missing controller state means busy, never idle forever                                     | one approximate zero after a state change scaling the pool to zero                               | Lesson |
| 4   | Alert on a silent controller, dead letters and oldest age                                   | a pool frozen at zero under a backlog, or at max for days; starvation found only by reading code | Lesson |
| 5   | Every end of a job has a settler: dead letter, dropped task, lost worker                    | rows stuck in progress until an admin or a client deadline notices                               | Lesson |
| 6   | Retry policy per job kind: rerun when it costs only compute, claim when it spends money     | a redelivery spending paid calls a second time                                                   | Proven |
| 7   | Terminal failure only when no retry follows                                                 | a user shown a failure while retries keep spending                                               | Lesson |
| 8   | Dispatch deadline at or above the handler's timeout                                         | one job running twice on two instances                                                           | Lesson |
| 9   | Stop cancels remote work, not only the local wait                                           | an instance held for up to an hour on a job nobody wants                                         | Lesson |
| 10  | Drain inside the kill grace: stop receiving, drain, release the rest at visibility 0        | a job landing on a dying worker and waiting out a long visibility                                | Proven |
| 11  | Deploys stop every worker: a job longer than the kill grace survives one only by its claim  | a long job lost on every deploy and platform restart, silently                                   | Lesson |
| 12  | One reaper, outside the processes it watches                                                | duplicate sweepers, and nothing reaping while the web tier is down                               | Proven |
| 13  | Dispatches within capacity: concurrent dispatches at most max instances × concurrency       | refused dispatches burning retries until the task is dropped                                     | Lesson |
| 14  | Client deadlines cover the cold start: cold start + model load + job, not warm runs alone   | a timeout while the job runs on, then a retry queued behind it                                   | Lesson |
| 15  | Scale up from signals the controller reads                                                  | a pool pinned at its floor while a backlog grows                                                 | Proven |
| 16  | Never measure a queue by receiving from it                                                  | the measurement itself sending jobs to the dead-letter queue                                     | Proven |
| 17  | Size max and min from limits: quota, downstream limit, budget, the client's cold-start wait | a max the platform or a downstream API refuses, or a floor nobody priced                         | Proven |
| 18  | Bound retries before dead letters: receive count × visibility in hours, not days            | a poisoned job retried for days                                                                  | Proven |
| 19  | Conditional write for controller state                                                      | two ticks losing each other's last-busy time                                                     | Lesson |
| 20  | Test the decision and the claim: a pure decision function, claim races on a fake queue      | a formula or claim change that breaks scale-down safety unseen                                   | Proven |

Rule 12 is proven by one system and missing in the other. Rule 18's count is 3 on the proven queue;
take the platform's own minimum where it is higher.

## Checklist

- [ ] Retry policy chosen per job kind: rerun is safe, or a conditional claim stops it.
- [ ] Each platform part from a proven reference, or a mapped one named as a risk to verify.
- [ ] Max from quota, downstream limit and budget; min from the cold-start wait, priced.
- [ ] Admission refuses duplicates, over-budget work and depth past a threshold, with Retry-After.
- [ ] A per-person cap on jobs in flight, or a stated reason to go without one.
- [ ] One queue per job kind; retries before dead letters bounded to hours.
- [ ] The controller reads waiting and held counts, never receives, and counts held work as busy.
- [ ] Scale-up immediate; scale-down after a window of at least 5 ticks; absolute target.
- [ ] Missing controller state means busy; state written with a conditional write.
- [ ] Hold or lease retried on errors, renewed at most a third of its timeout apart.
- [ ] Drain order inside the platform's kill grace; a plan for jobs that outlive a deploy.
- [ ] Every timing relation checked with the platform's values, cold start on the client included.
- [ ] Every terminal path (done, dead letter, dropped task, lost worker) settles the row once.
- [ ] One reaper, outside the processes it watches.
- [ ] Stop cancels remote work.
- [ ] Alerts on a silent controller, dead-letter depth, oldest age and memory errors.
- [ ] Tests: the decision as a pure function with table cases; claim races on a fake queue.
- [ ] Every controller job, worker app, and scaling bound kept in code, not set up by hand.
