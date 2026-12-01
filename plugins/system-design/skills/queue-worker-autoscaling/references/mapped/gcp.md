# Google Cloud: mapped, not proven

> **Mapped, not proven.** From Google Cloud documentation checked on 2026-11-29. No system behind
> this skill runs these mechanisms, so nothing here is a rule. Verify each fact on its linked page
> before relying on it, and name any design choice that leans on one as a risk to verify.

The platform-neutral rules are in [the skill](../../SKILL.md) and
[the loop layers](../loop-layers.md). The Google Cloud parts that are proven (a task queue in front
of GPU Cloud Run services, Cloud Workflows fan-out) are in [proven/gcp.md](../proven/gcp.md); this
page does not repeat them except where the documentation gave a different fact.

## Contents

- [Replacing the controller](#replacing-the-controller)
- [Per layer](#per-layer)
- [Native fixes for lesson rules](#native-fixes-for-lesson-rules)
- [Where Google Cloud differs from the proven numbers](#where-google-cloud-differs-from-the-proven-numbers)
- [Not confirmed on an official page](#not-confirmed-on-an-official-page)
- [Sources](#sources)

## Replacing the controller

**Cloud Run worker pools with CREMA.** Fits pull workers that run for minutes. Worker pools are GA
(2026-04-14) with a manual instance count (default 1, 0 stops it, a change makes no new revision)
([manual scaling][cr-wp], [release notes][cr-rn]). CREMA is a separate Cloud Run service built on
KEDA that polls a `gcp-pubsub` trigger and sets the count; the tutorial uses a 30 s poll and 10
messages per instance ([CREMA][cr-crema], [tutorial][cr-crema-t]). The backlog metric counts held
messages, scale-up has no cooldown, and `stabilizationWindowSeconds` sets a quiet window. Falls
short: CREMA's launch stage is unstated; the pages do not say which instance is removed, so drain on
SIGTERM; a pool must have one CREMA only ([README][crema-gh]). CPU autoscaling of pools is preview
(2026-11-18), 300 s window, min 1, and CPU does not see a queue ([CPU][cr-wpcpu]).

**GKE HPA or KEDA.** Fits pods and GPU node pools. HPA on `num_undelivered_messages` as an external
metric through the metrics adapter ([tutorial][gke-ps]). Scale-up window 0, scale-down window 300 s
by default, 15 s sync ([HPA][gke-hpa]). Min and max are fields. To and from zero needs GKE 1.37 or
later, stage unstated ([zero][gke-z]); KEDA also reaches zero ([KEDA][gke-keda]). Falls short: HPA
does not pick an idle pod to remove; protect with a SIGTERM drain, a PodDisruptionBudget and
`safe-to-evict: "false"` ([autoscaler][gke-ca]).

**Compute Engine MIG.** Fits VM workers or long jobs. Single instance assignment divides the backlog
by messages per VM; Google says this metric includes work in progress, since metrics that exclude it
"drop-down to 0" and scale in too early ([MIG metrics][mig-mon]). Scale-in uses the peak over a
stabilization period and `maxScaledInReplicas` over a time window ([decisions][mig-dec]). Falls
short: the removed VM is chosen by unlisted factors; defaults for the periods are unstated.

**Cloud Run jobs.** Fits a burst that drains and exits: N tasks (max 10,000), each pulling until
empty, retries 0 to 10 (default 3), task timeout default 10 min, max 168 h ([jobs][cr-jobs]). Falls
short: no depth-driven scaling; the starter picks the task count once.

**Scheduled custom controller.** Cloud Scheduler calls a service or function that reads the metric
and sets an absolute count (pool `instances`, MIG resize, replicas). Keeps the skill's exact
formula, floor and 300 s window. Scheduler is at-least-once, 1 min minimum, never two outstanding
runs, and a manual run bypasses that guard ([overview][sch-ov], [cron][sch-cron],
[dedup][sch-dedup]). The signal lags up to about 3 min.

Batch fits the managed-fleet shape: one job per burst, no controller ([Batch][batch]).

## Per layer

| Layer                | Mechanism                                                | Setting                                                        | Against the proven loop                              | Source                                    |
| -------------------- | -------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------- |
| Admission            | Cloud Tasks and Pub/Sub give none                        | read depth from metrics                                        | not covered                                          | [metrics][met-pz]                         |
| Queue, pull          | Pub/Sub subscription                                     | ack 10 to 600 s; retention 10 min to 31 d, default 7 d         | holds; retention longer than 4 d                     | [props][ps-props]                         |
| Queue, push          | Cloud Tasks                                              | 500/s and 5,000 concurrent max; deadline 15 s to 30 min        | holds                                                | [queue][ct-q], [task][ct-task]            |
| Claim or lease       | ack deadline, client lease extension                     | libraries extend to 1 h by default                             | differs: extension is automatic                      | [lease][ps-lease]                         |
| At-most-once         | exactly-once delivery                                    | pull only, one region; stage unstated                          | differs: a store claim is still needed for paid work | [EOD][ps-eod]                             |
| Signal               | `num_undelivered_messages`, `oldest_unacked_message_age` | 60 s sample, up to 120 s delay                                 | differs: one number, held work inside it             | [metrics][met-pz]                         |
| Controller           | CREMA, HPA, MIG, Scheduler tick                          | see above                                                      | holds with a longer lag                              | [pattern][ps-as]                          |
| Actuator             | pool `instances`, MIG resize, replicas                   | absolute count                                                 | holds                                                | [manual scaling][cr-wp]                   |
| Drain                | SIGTERM; pod grace; MIG graceful shutdown                | Cloud Run 10 s; GCE 1 s to 6 h                                 | differs: 10 s on Cloud Run                           | [contract][cr-contract], [GCE][gce-gs]    |
| Release, redelivery  | nack, ack deadline expiry                                | dead letter attempts 5 to 100                                  | differs: not 3                                       | [DLT][ps-dlt]                             |
| Reaper, dead letters | dead-letter topic plus its own subscription              | `dead_letter_message_count`                                    | differs: settling the row is still your code         | [DLT][ps-dlt]                             |
| Alerts               | alerting policy                                          | retest window; missing-data mode                               | holds, native                                        | [alerts][mon-alert], [Pub/Sub][ps-mon]    |
| Scheduled jobs       | Cloud Scheduler                                          | retries 0 to 5; attempt deadline 15 s to 30 min, default 3 min | differs: no time-to-live, set the deadline           | [retry][sch-retry], [quota][sch-quota]    |
| GPUs and cold start  | Cloud Run GPU, GKE node auto-provisioning                | start about 5 s; scale to zero; 3 GPUs first quota             | differs: seconds, not minutes, plus model load       | [GPU][cr-gpu], [best practice][cr-gpu-bp] |

## Native fixes for lesson rules

- **Keep the hold alive through transient errors**: partly. Libraries extend the lease on their own,
  and expired ack IDs fail with an error under exactly-once ([lease][ps-lease], [EOD][ps-eod]).
  Failing the job when extension fails is still your code.
- **Missing controller state means busy**: partly. Autoscalers keep the current count when a metric
  is missing, and Google says an absent metric is not an empty queue ([pattern][ps-as]). A missing
  state file of your own controller is not covered.
- **Alert on a silent controller, dead letters and oldest age**: yes for the last two, with
  `oldest_unacked_message_age` and `dead_letter_message_count`; a silent controller needs a
  Scheduler or request-error alert, with no ready metric found ([Pub/Sub][ps-mon]).
- **Stop cancels remote work**: partly. A Cloud Run job execution can be cancelled (GA 2023-11-14)
  ([release notes][cr-rn]); a dispatched HTTP task cannot, and a deadline only stops the wait
  ([task][ct-task]).
- **Dispatch deadline at or above the handler's timeout**: not fixed. Dispatch deadline caps at 30
  min while a Cloud Run request timeout reaches 60 min ([timeout][cr-to]); cap the handler at 30 min
  or use pull.
- **Conditional write for controller state**: yes. Cloud Storage `ifGenerationMatch` returns 412 on
  a mismatch, 0 means create if absent ([preconditions][gcs-pre]); Firestore transactions retry on
  conflict, 270 s limit ([transactions][fs-tx]).
- **Never scale in a worker that holds a job**: partly. The backlog metric counts held work
  ([MIG][mig-mon]); MIG graceful shutdown cannot be skipped on autoscaler delete ([GCE][gce-gs]);
  GKE has `safe-to-evict` and a budget ([autoscaler][gke-ca]). Cloud Run and CREMA pages do not say
  which instance goes.

## Where Google Cloud differs from the proven numbers

- Cloud Run SIGTERM grace is 10 s for services, pools and jobs, not 30 s; a drain budget is about 7
  s ([contract][cr-contract]). GKE spot nodes give 30 s, up to 120 s ([spot][gke-spot]).
- Dead-letter attempts run 5 to 100, so "about 3" cannot be set ([DLT][ps-dlt]).
- Metric lag: 60 s sampling plus up to 120 s delay; Pub/Sub says backlog may have gaps of minutes
  ([metrics][met-pz], [monitoring][ps-mon]).
- GPU instances start in about 5 s; one blog figure is about 19 s to first token for a small model,
  so model load dominates ([GPU][cr-gpu], [blog][blog-gpu]).
- Cloud Run scale-down is the platform's: idle instances kept up to 15 min, 10 min for GPUs
  ([autoscaling][cr-as]).
- Pending requests wait up to the larger of 10 s and 3.5 times average startup, then fail with 429
  ([autoscaling][cr-as]).
- Cloud Tasks retention is 31 days and dispatch deadline default is 10 min ([quota][ct-quota]).

## Not confirmed on an official page

- Pub/Sub default ack deadline: the properties page says 10 s, the exactly-once page says 60 s.
- Exactly-once delivery launch stage; CREMA launch stage.
- Cloud Tasks defaults for dispatch rate, concurrency, attempts and retry duration.
- Whether oldest age counts leased messages; any in-flight metric for Cloud Tasks.
- Which instance CREMA or a pool scale-in removes; whether Cloud Run jobs may overlap.
- A nack or zero-second extension as "release at once"; GKE default pod grace; Batch retry cap.

## Sources

[ps-props]: https://docs.cloud.google.com/pubsub/docs/subscription-properties
[ps-lease]: https://docs.cloud.google.com/pubsub/docs/lease-management
[ps-eod]: https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery
[ps-dlt]: https://docs.cloud.google.com/pubsub/docs/dead-letter-topics
[ps-mon]: https://docs.cloud.google.com/pubsub/docs/monitoring
[ps-as]: https://docs.cloud.google.com/pubsub/docs/metrics-autoscaling-best-practices
[met-pz]: https://docs.cloud.google.com/monitoring/api/metrics_gcp_p_z
[mon-alert]: https://docs.cloud.google.com/monitoring/alerts/using-alerting-ui
[ct-q]: https://docs.cloud.google.com/tasks/docs/reference/rest/v2/projects.locations.queues
[ct-task]:
  https://docs.cloud.google.com/tasks/docs/reference/rest/v2/projects.locations.queues.tasks
[ct-quota]: https://docs.cloud.google.com/tasks/docs/quotas
[cr-as]: https://docs.cloud.google.com/run/docs/about-instance-autoscaling
[cr-to]: https://docs.cloud.google.com/run/docs/configuring/request-timeout
[cr-contract]: https://docs.cloud.google.com/run/docs/container-contract
[cr-rn]: https://docs.cloud.google.com/run/docs/release-notes
[cr-wp]: https://docs.cloud.google.com/run/docs/configuring/workerpools/manual-scaling
[cr-wpcpu]: https://docs.cloud.google.com/run/docs/configuring/workerpools/cpu-autoscaling
[cr-crema]: https://docs.cloud.google.com/run/docs/configuring/workerpools/crema-autoscaling
[cr-crema-t]: https://docs.cloud.google.com/run/docs/tutorials/autoscale-workerpools-pubsub
[crema-gh]: https://github.com/GoogleCloudPlatform/cloud-run-external-metrics-autoscaling
[cr-jobs]: https://docs.cloud.google.com/run/docs/create-jobs
[cr-gpu]: https://docs.cloud.google.com/run/docs/configuring/services/gpu
[cr-gpu-bp]: https://docs.cloud.google.com/run/docs/configuring/services/gpu-best-practices
[blog-gpu]:
  https://cloud.google.com/blog/products/serverless/cloud-run-gpus-are-now-generally-available
[sch-ov]: https://docs.cloud.google.com/scheduler/docs/overview
[sch-cron]: https://docs.cloud.google.com/scheduler/docs/configuring/cron-job-schedules
[sch-retry]: https://docs.cloud.google.com/scheduler/docs/configuring/retry-jobs
[sch-quota]: https://docs.cloud.google.com/scheduler/quotas
[sch-dedup]: https://docs.cloud.google.com/scheduler/docs/configuring/deduplicate-job-requests
[gke-ps]: https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/autoscaling-metrics
[gke-hpa]: https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler
[gke-z]: https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/scale-to-from-zero-hpa
[gke-keda]: https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/scale-to-zero-using-keda
[gke-ca]: https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler
[gke-spot]: https://docs.cloud.google.com/kubernetes-engine/docs/concepts/spot-vms
[mig-mon]: https://docs.cloud.google.com/compute/docs/autoscaler/scaling-cloud-monitoring-metrics
[mig-dec]: https://docs.cloud.google.com/compute/docs/autoscaler/understanding-autoscaler-decisions
[gce-gs]: https://docs.cloud.google.com/compute/docs/instances/graceful-shutdown-overview
[batch]: https://docs.cloud.google.com/batch/quotas
[gcs-pre]: https://docs.cloud.google.com/storage/docs/request-preconditions
[fs-tx]: https://docs.cloud.google.com/firestore/native/docs/manage-data/transactions
