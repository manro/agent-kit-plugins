# AWS: proven settings

> **Proven.** These settings run in production behind [the skill](../../SKILL.md): SQS under the
> pull loop, and Step Functions in front of a Deadline Cloud fleet. AWS mechanisms no system here
> runs are in [mapped/aws.md](../mapped/aws.md), not here.

## SQS under the pull loop

- **One standard queue per job kind**, each with its own dead-letter queue. Retention 4 days, server
  side encryption on. Long poll 20 s on most queues, 0 on a few.
- **Visibility per job kind**: 300 s for short jobs, 600 s for renders, 1200 to 1800 s for long
  backend jobs.
- **Receives before dead letters: 3**, and 5 on the queue whose jobs a downstream rate limit slows.
  An earlier documented 100 allowed about 50 hours of retries on a 1800 s visibility.
- **Measured only with `GetQueueAttributes`**: visible and not visible. It has no age attribute, and
  `ReceiveMessage` would count toward the dead-letter limit.
- **Held by heartbeat**: `ChangeMessageVisibility` every 60 s on a 300 s visibility, or every 30 s
  for workers that also hold a lease. A message can be extended for at most 12 h.
- **Released on drain** with `ChangeMessageVisibility` to 0, at most 2 s per call.
- **Claimed for at-most-once** in DynamoDB: a conditional write on
  `status = running AND attribute_not_exists(worker)`, a 90 s lease renewed every 30 s, worker
  liveness renewed every 30 s. A failed claim deletes the message.
- **Controller state in S3** with a plain read and write. That is a lesson: S3 supports conditional
  writes, a mapped fact until a system here uses it.

## Step Functions in front of a Deadline Cloud fleet

- **A service-managed fleet** of on-demand workers: min 1, max 10 in development; min 5, max 50 in
  production.
- **A rendering Lambda** waits up to 13 min of its 15 min timeout; the state machine retries it up
  to 3 times; the caller's step deadline is 120 min.
- **The caller** polls `DescribeExecution` every 15 s, logs a heartbeat every 60 s, and on restart
  resumes a running execution for the same inputs instead of starting another.
- **Least privilege**: the caller's role may only start, describe, and stop executions.

## Lessons seen here

- **Stop stops the workflow, not the render.** `StopExecution` leaves the job running on the fleet.
- **Webhooks that must answer 2xx fail the job.** The state machine's progress and final webhooks
  call the caller's web tier; a deploy or outage there fails the render.
- **No alarm** on dead-letter depth or oldest-message age on any queue.
