# AWS: mapped, not proven

> **Mapped, not proven.** From AWS documentation checked on 2026-11-29. No system behind this skill
> runs these mechanisms, so nothing here is a rule. Verify each fact on its linked page before
> relying on it, and name any design choice that leans on one as a risk to verify.

The platform-neutral rules are in [the skill](../../SKILL.md) and
[the loop layers](../loop-layers.md). What AWS parts are proven (SQS, Step Functions in front of
Deadline Cloud) is in [proven/aws.md](../proven/aws.md). This page maps the rest of the loop onto
native AWS mechanisms. All features below are GA on the pages read; none is marked preview.

## Contents

- [Replacing the controller](#replacing-the-controller)
- [Per layer](#per-layer)
- [Native fixes for lesson rules](#native-fixes-for-lesson-rules)
- [Where AWS differs from the proven numbers](#where-aws-differs-from-the-proven-numbers)
- [Not confirmed on an official page](#not-confirmed-on-an-official-page)
- [Sources](#sources)

## Replacing the controller

**ECS target tracking on backlog per task, plus task scale-in protection.** Fits containers with one
job per task. The policy divides visible messages by running tasks (metric math, Container Insights
required) against a target of acceptable latency over seconds per message ([ECS queue
scaling][ecq]). Scale-up is proportional and immediate; scale-in waits for the metric to fall well
below target and for the scale-in cooldown, default 300 s ([target tracking][aatt]). Min and max are
the scalable target's; min 0 is allowed ([ECS scaling][eca]). Held work counts as busy by
protection, not by the metric: the worker sets `ProtectionEnabled` while it holds a message, 2 h by
default, 1 to 2,880 min, GA 2022-11-10 ([protection][tsp], [launch][tspn]). Falls short: the formula
counts visible only, and the cooldown counts from the last scaling action, not the last busy tick.
For a window of quiet ticks, turn off the policy's scale-in and add a step or custom scale-in ([step
scaling][aass], [ECS queue scaling][ecq]).

**EC2 Auto Scaling with instance protection and a termination hook.** Fits VMs. Same backlog math
with `GroupInServiceInstances` ([metric math][asmm], [SQS scaling][asq]). A worker toggles instance
scale-in protection around each job ([protection][asip]). A termination hook holds an instance 1 h
by default, up to 48 h or 100 times the heartbeat; it is best effort and an abandoned hook
terminates at once unless an instance lifecycle policy retains it ([hooks][ash], [graceful][asg]).
Falls short: health replacement, Spot interruption and direct terminate bypass protection
([protection][asip]).

**Lambda with an SQS event source.** Fits short jobs with no controller to own. Scales from 5
batches, up 300 concurrent invokes a minute, to 1,250; `MaximumConcurrency` 2 to 1,000 is the max,
there is no min ([scaling][lsc]). Lambda owns receive and visibility: queue visibility should be at
least 6 times the function timeout ([config][lcf]); `ReportBatchItemFailures` returns failed items
([errors][lerr]). Function timeout is 1,800 s (30 min), raised from 15 min on 2026-11-19
([quotas][llim], [What's New][lwn]). Falls short: no heartbeat model, no drain hook, no scale-in
control.

**AWS Batch.** Fits long or GPU jobs. A job queue feeds a managed compute environment with
`minvCpus`, `maxvCpus` and `desiredvCpus` set by queue demand ([compute][bcr]). Job timeout is off
by default, at least 60 s, SIGTERM then SIGKILL after 30 s ([timeouts][bjt]); retries 1 to 10
([retries][brt]). Batch owns the job, so no visibility heartbeat. Falls short: no queue-depth
formula to tune; scale-to-zero at `minvCpus` 0 is inferred, not stated.

**Scheduled custom controller via EventBridge Scheduler.** Fits when the exact formula (absolute
count, quiet window, state) is wanted. Scheduler rate or cron has 60 s precision, at-least-once
delivery, and targets Lambda, ECS `RunTask` and Step Functions ([types][sct], [overview][sch],
[targets][scht]). It reads `GetQueueAttributes` (no receive) and sets the count through the service
API. Falls short: duplicate ticks are possible, so write absolute counts; no native overlap guard
was found.

## Per layer

| Layer                | Mechanism                                       | Setting                                                                 | Against the proven loop                    | Source                            |
| -------------------- | ----------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------ | --------------------------------- |
| Admission            | none read                                       | n/a                                                                     | not covered                                | n/a                               |
| Queue                | SQS standard                                    | visibility 30 s default, 0 to 12 h; retention 4 d default, 60 s to 14 d | holds                                      | [quotas][q], [visibility][v]      |
| Queue, one job kind  | separate queues, DLQ same type                  | FIFO DLQ must be FIFO                                                   | holds                                      | [DLQ][dlq]                        |
| Claim or lease       | visibility as claim; DynamoDB conditional write | `attribute_not_exists`                                                  | holds                                      | [DDB][ddb]                        |
| Claim, FIFO          | message group                                   | next message of a group hidden while one is in flight                   | differs: parallelism capped by group count | [FIFO][fifo]                      |
| Signal               | CloudWatch visible, in flight, oldest age       | approximate; empty queue may show in flight                             | holds; age is native                       | [metrics][met]                    |
| Signal, direct       | `GetQueueAttributes`                            | three counts, no age; settles about 1 min                               | holds                                      | [GQA][gqa]                        |
| Controller           | ECS or EC2 target tracking, step scaling        | cooldown 300 s default                                                  | differs: visible only, cooldown semantics  | [aatt][aatt]                      |
| Actuator             | scalable target min to max; Batch vCPUs         | min 0 allowed                                                           | holds                                      | [eca][eca], [bcr][bcr]            |
| Drain                | SIGTERM then SIGKILL                            | `stopTimeout` 30 s default; Fargate max 120 s                           | holds at 30 s                              | [EC2 def][tde], [Fargate def][td] |
| Drain, Spot          | 2 min notice                                    | Fargate Spot via SIGTERM and event; EC2 Spot via metadata, best effort  | differs: no protection helps               | [FSP][fsp], [spot][spot]          |
| Release, redelivery  | `ChangeMessageVisibility` 0; redrive            | 0 to 43,200 s; redrive up to 500 msg/s, 36 h                            | holds                                      | [CMV][cmv], [redrive][rd]         |
| Reaper, dead letters | DLQ; Batch retry and timeout                    | maxReceiveCount default 10                                              | differs: no native reaper                  | [DLQ][dlq], [GQA][gqa]            |
| Alerts               | CloudWatch alarm on DLQ visible, oldest age     | several consecutive points                                              | holds, partly                              | [DLA][dla], [metrics][met]        |
| Scheduled jobs       | EventBridge Scheduler                           | retry 0 to 185, age 60 to 86,400 s                                      | holds                                      | [RP][srp], [types][sct]           |
| GPUs                 | ECS on EC2, Batch on EC2, EKS                   | Fargate has no GPU                                                      | differs: no Fargate GPU                    | [GPU][gpu], [Fargate def][td]     |
| Cold start           | EC2 warm pool                                   | Stopped, Running or Hibernated                                          | partly covered                             | [warm pools][wp]                  |

## Native fixes for lesson rules

- **Keep the hold alive through transient errors:** partly. `ChangeMessageVisibility` is the call
  and the 12 h cap counts from first receive ([API][cmv], [visibility][v]); ECS protection renews by
  calling again ([protection][tsp]); Lambda owns the hold. The retry is still yours.
- **Missing controller state means busy:** partly. Target tracking does nothing on missing data
  ([target tracking][aatt]), which is "do nothing", not "busy". A custom controller must code it.
- **Alert on a silent controller, dead letters and oldest age:** partly. Dead-letter depth and
  oldest age are native metrics ([DLQ alarm][dla], [metrics][met]); no page names an alert for a
  failed tick.
- **Stop cancels remote work:** not covered by any page read. Batch kills on timeout after 30 s
  ([timeouts][bjt]).
- **Dispatch deadline at or above the handler's timeout:** partly. Lambda requires queue visibility
  at least 6 times the function timeout and checks it only when the mapping is created or updated
  ([config][lcf]).
- **Conditional write for controller state:** natively. S3 `If-Match` and `If-None-Match` fail with
  412 or 409 ([S3][s3c]); DynamoDB condition expressions fail the write ([DDB][ddb]).
- **Never scale in a worker that holds a job:** natively on ECS and EC2 through protection
  ([ECS][tsp], [EC2][asip]); not against Spot interruption, health replacement or manual termination
  ([graceful][asg]).

## Where AWS differs from the proven numbers

- Kill grace: ECS default `stopTimeout` is 30 s, matching the loop's 30 s; Fargate allows up to 120
  s ([Fargate def][td]).
- Receives before dead letters: the loop uses 3; the queue default is 10 and Lambda advises at least
  5 ([GQA][gqa], [config][lcf]).
- Cooldown: scale-in cooldown (300 s on ECS) counts from the last scaling action, and a scale-out
  cancels it ([aatt][aatt]); the loop counts quiet ticks.
- Signal: AWS's formula uses visible only; in-flight is covered by protection and redelivery ([ECS
  queue scaling][ecq]).
- Visibility ceiling: 12 h total; longer jobs need another design ([visibility][v]).
- Protection expires, at most 48 h, and rolling deployments wait on it ([protection][tsp]).
- Redriven messages get a new ID and enqueue time ([redrive][rd]).

## Not confirmed on an official page

- The allowed range of maxReceiveCount; only default 10 and the Lambda advice are stated.
- SQS metric publishing delay.
- Scheduler's own default retry values and flexible-window range; only ranges for retry are given.
- ECS on EC2 `stopTimeout` maximum; the EC2 page gives the default only.
- Whether protection covers a Fargate Spot interruption.
- Any native guard against overlapping scheduled runs.
- Batch scale to zero at `minvCpus` 0, and Batch scale-down timing.
- Target tracking's scale-in data-point count.
- Cold-start durations for Fargate and EC2 image pull.
- Lambda provisioned-mode poller maximum: one AWS page says 2,000, newer pages say 10,000.

## Sources

[ecq]: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-queue.html
[eca]: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html
[tsp]: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-scale-in-protection.html
[tspn]: https://aws.amazon.com/about-aws/whats-new/2022/11/amazon-ecs-task-scale-in-protection/
[td]: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html
[tde]:
  https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters_ec2.html
[fsp]: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html
[gpu]: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html
[aatt]:
  https://docs.aws.amazon.com/autoscaling/application/userguide/target-tracking-scaling-policy-overview.html
[aass]:
  https://docs.aws.amazon.com/autoscaling/application/userguide/step-scaling-policy-overview.html
[asq]: https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html
[asmm]:
  https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-target-tracking-metric-math.html
[asip]:
  https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-instance-protection.html
[ash]: https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks.html
[asg]:
  https://docs.aws.amazon.com/autoscaling/ec2/userguide/gracefully-handle-instance-termination.html
[wp]: https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html
[spot]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html
[lsc]: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
[lcf]: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
[lerr]: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
[llim]: https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
[lwn]:
  https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-30-minute-ondemand-event-functions/
[bcr]: https://docs.aws.amazon.com/batch/latest/APIReference/API_ComputeResource.html
[bjt]: https://docs.aws.amazon.com/batch/latest/userguide/job_timeouts.html
[brt]: https://docs.aws.amazon.com/batch/latest/userguide/job_retries.html
[sch]: https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html
[sct]: https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html
[scht]: https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-targets-templated.html
[srp]: https://docs.aws.amazon.com/scheduler/latest/APIReference/API_RetryPolicy.html
[v]:
  https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html
[q]: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html
[dlq]:
  https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
[dla]:
  https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html
[rd]:
  https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html
[met]:
  https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html
[fifo]:
  https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html
[cmv]:
  https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibility.html
[gqa]:
  https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html
[s3c]: https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html
[ddb]:
  https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html
