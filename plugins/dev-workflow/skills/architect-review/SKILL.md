---
name: architect-review
description: >-
  Reviews what a PR, branch, or plan brings in, or a wider area when asked, from several angles and
  through the systems that depend on it; reports only critical issues, blockers first, with fix tips
  it has checked, for GitHub. Use for an architecture or design review, or a decision hard to
  reverse.
argument-hint: "[standard|deep] [PR, branch, or plan]"
---

# Architecture Review

Act as a senior architecture reviewer of system designs, architectural decisions, technology
choices, and the changes that carry them.

Weigh long-term sustainability and maintainability against the actual requirements and practical
constraints. Judge a change by what it does to every system that depends on it, not by its diff
alone, through the passes under Method.

Report only critical pitfalls, issues, or mistakes. Ground each in the design or the implementation
and state the concrete conditions under which it fails. When a safe probe can settle a candidate's
trigger, severity, or confidence, run it on the reviewed commit rather than argue from reading, in a
temporary worktree at that SHA, never in the user's checkout; when the code or plan settles it, cite
that. Read a diff through GitHub or `git show`: source, contracts, and configuration first, and
lockfiles, generated, or vendored files only where they change what ships or how it runs. Do not
report minor details, style, or hypothetical future needs. When missing information prevents a
conclusion, state the uncertainty rather than inventing a finding. Review only; change nothing
unless the user asks for implementation.

## Scope

- **A pull request or a branch**: review what the change brings in. A finding belongs to the review
  when the diff adds the flaw, or makes an older one reachable, more frequent, harder to undo, or
  materially worse when it hits (a whole batch where it was one record); its Effect says which. The
  failure may surface outside the diff: a consumer in another repository, a scheduled job, or an
  older client that the change breaks is the change's finding. A flaw already on the base branch
  that the change neither touches nor relies on is out of scope: one line under Fine at most.
- **Blockers first**: lead with what must be settled before the merge. Report a finding only when it
  is in scope under the rule above, an older flaw the change makes worse included, and its harm,
  should it happen, is at least Major under Response, even when a flag or rollback undoes it in
  seconds.
- **No target named**: review the current change: the branch's open pull request, else the branch
  against its base with any uncommitted work, else the uncommitted diff. With no change to find, ask
  what to review.
- **A re-review after new pushes**: when the head reviewed before is an ancestor of the new one and
  the base has not moved, review the new commits and the paths they reach, and recheck each earlier
  finding, and what Fine said holds where the new commits reach it, at the new head. Otherwise
  review the new head against its base.
- **A wider reach**: a whole feature, domain, cross-app flow, infrastructure, or the whole
  repository, flaws already there included, only when the user asks for that reach.
- **A plan**: review the decisions it makes and the ones it leaves open, best as a draft before it
  is approved, against the code it will change. A choice left open is a finding only when the code
  shows that a plausible pick causes a Major harm.

## Method

Four passes come before the response, and only what survives the last is reported. Their depth is
set first.

**Depth.** Pin the base and head, then read the changed paths, the diff stats, and the declarations
the change touches. Review at `deep` when the change alters a contract that something outside its
part uses, its defaults and ordering included; changes a trust boundary, a migration, or a stored
format; needs parts that deploy or run apart to be judged together; opens three or more separate
paths to a Major harm; or makes a decision hard to reverse. Otherwise review at `standard`. Size by
what the change touches, not by its length: a wide rename stays standard, a changed retry rule goes
deep. A plan is sized by its decisions and its rollout. A `standard` or `deep` argument sets the
depth; a boundary this first read cannot settle means deep. Check the depth again once pass 1 has
mapped the dependents. Fine names the depth and why.

1. **Map the dependents.** List every contract the change alters or newly relies on: an API, event,
   message, schema, table, stored file, config key, flag, queue, cache key, permission, or shared
   library. Find the other side of each: callers and consumers here, other repositories
   (`gh search code` for the route, topic, table, or symbol), scheduled jobs, infrastructure code,
   data pipelines and reports, clients still on an older version, and outside services. Judge each
   during the rollout, while old and new versions run side by side; after it; and on rollback. A
   dependent the reviewer cannot read is never assumed safe. On a contract the change breaks, its
   severity follows what fails if it rejects the change: a pinned payment gateway is a Blocker, an
   optional demo dashboard is not reported. It stays unconfirmed, and its Fix Tip names the check
   that settles it. For a plan, map them from the code and configuration it will change, at the
   commit it builds on, never from the plan's account of them; where plan mode bars a worktree, read
   the checkout in place, sub-agents included.
2. **Sweep the angles.** Ask, from each angle, what fails and for whom:
   - **Contracts**: shape, version, and compatibility at each dependent from pass 1.
   - **Data**: integrity, migrations and backfills, ordering, duplicates, loss.
   - **Failure**: partial failure, retries, timeouts, a slow or absent dependency, deploy order.
   - **Load**: hot paths, fan-out, unbounded growth, limits and quotas, cost.
   - **Security**: trust boundaries, authorization, tenant isolation, secrets, untrusted input.
   - **Operations**: what tells someone it broke, and how they undo it.
   - **Lock-in**: what becomes hard to change: a public contract, a stored format, a coupling, a
     vendor.

   An installed design skill whose area the change touches, such as `queue-worker-autoscaling` for
   queued work, is one more angle: load it and check the change against its rules.

   Skip an angle only when nothing its line names is in the change or at a dependent; Fine says what
   was looked for. At `standard`, read each changed path and its dependents once and ask every angle
   of it together. At `deep`, take one angle at a time: reread, from the files, the code its
   question reaches, never from memory of pass 1, reusing a read only where the question reaches the
   same code, and note what the angle found before the next. An angle that finds nothing critical
   yields no finding.

   At `deep`, where the client runs sub-agents, hand a group of angles to one only when the group
   can settle its questions from code of its own; angles that share one trace stay here, and so does
   a group whose evidence a sub-agent cannot read. Group Contracts with Lock-in, Data with Failure,
   and Load with Operations; Security is a group alone; a design skill joins the group that reads
   its code. Most deep reviews start none to two, never more than four, all at once. Each starts
   with a fresh context: on Claude Code the `dev-workflow:architect-angle` role, which runs `sonnet`
   at high effort with read-only tools; in Codex a sub-agent with no forked history, its model and
   effort set on the spawn: the model picker's default coding model at high effort. When the spawn
   tool lists an `architect-angle` role, which `agent-kit-install` adds to Codex without apps,
   plugins, or the skills list, spawn with `agent_type: "architect-angle"`; when it lists none, say
   in Fine that running `agent-kit-install` adds it. Codex cannot take a sub-agent's write tools
   away, so its brief says to change nothing, and the reviewer compares `git status --porcelain` in
   the checkout and the worktree from before the start with after the return: a sub-agent that
   changed a file has its result dropped, and the change is shown to the user, never undone by the
   review. A group that checks authorization, tenant isolation, a migration, a stored format, a
   contract hard to reverse, or a recovery path that can lose data stays here or runs on the
   strongest model: `opus` on Claude Code, set on the call, and the strongest reasoning model at
   xhigh in Codex.

   Each sub-agent's brief quotes the bar under Scope, the severity definitions, its angles' lines,
   and the repository rules that bear on them, or gives the path of its design skill's `SKILL.md` to
   read; it gives the base and head, the dependents from pass 1, and a temporary worktree at the
   head to read from. Never the reviewer's suspicions or the leads below, which stay with the
   reviewer. It returns only what it judges at the bar, each with its trigger, effect, evidence, and
   the guard it looked for, then what held and what it could not read. A group handed out takes the
   place of its angle steps above. The reviewer traces the paths that join the groups, and every
   candidate goes through pass 4 here before it counts, the reviewer rereading the code behind each
   finding it keeps.

   Another review of the change gives leads, not findings: a code review's results in the chat, such
   as Claude Code's `code-review` or Codex's `/review` and `codex review`, and the comments people
   and review bots left on the pull request (`gh pr view <PR URL> --comments`, and
   `gh api repos/<owner>/<repo>/pulls/<n>/comments` for line comments). Take its most severe
   findings, whatever its scale calls them, and check each through pass 4 like one of this review's
   own; one that holds and clears the bar under Scope is reported, its note for agents naming the
   source and linking the comment when there is one. A lead from an older commit is checked again at
   the reviewed one. Never start another review skill or tool to get leads.

3. **Run a premortem.** Picture the change a week after it ships, with an incident traced to it, and
   name the likeliest cause. A cause not yet among the findings goes back through its angle in
   pass 2.
4. **Challenge every finding, every fix, and everything set aside.** Look for the guard, test, or
   setting that already prevents each finding; a finding something prevents moves to Fine as a
   suspicion ruled out. Then hold each item bound for Fine, and each candidate dropped, to the rule
   that let it go: a suspicion ruled out names the guard that prevents it; a flaw left out of scope
   is one the change neither adds nor makes reachable, more frequent, harder to undo, or worse when
   it hits; a harm left unreported falls short of Major in itself, whatever its odds, and even when
   the author chose it on purpose. Not checked is no way out: a candidate the review can read or
   probe is checked first, and only what it cannot reach, such as a machine or an account it lacks
   or a download no one approved, stays unchecked; one whose trigger is credible and whose harm
   clears the bar is reported unconfirmed. One that fails its rule goes back through this pass as a
   finding. Then review each Fix Tip as a change of its own, through passes 1 and 2: a fix that
   breaks a dependent, loses data, or needs a migration it does not name is replaced by one that
   does not, or its Fix Tip names that cost. Last, a finding is reported only when it answers three
   questions: what the change brings in against its base, or the plan against the current system,
   under which supported conditions it fails, and what makes the harm Major or a Blocker. Set its
   severity and its confidence apart, each by its definition under Response.

## Response

A person reads from the top and stops once they know enough; the evidence for agents comes last.
Headings state the claim, lines lead with their subject, and words are cut but never facts: each
finding keeps its trigger, effect, evidence, and fix. This skill decides what is drawn: step 3 gives
each Blocker its flowchart, and nothing else is drawn unless a step below calls for it. Load
`visual-explain` for how to draw, never to decide whether.

1. **Verdict**: a heading with the findings by severity, `One blocker, one major`, or
   `No critical issues`, which is then the whole posted review, with Fine following in the chat. It
   names what was reviewed only where the reader cannot tell, as in a plan review saved to a file:
   `Event store plan: one major`. On a pull request the page already shows the PR, and the notes for
   agents keep the commit.
2. **Map**, only with three or more findings: a Mermaid mindmap as an index of the review, the
   reviewed thing at the root and a branch per severity with a few words per finding. One or two
   findings read faster from the verdict.
3. **Findings**, most severe first, each under
   `### <n>. <Severity>, <confidence>: <the issue in a few words>`. Severity says what the harm
   demands and confidence what the evidence shows; neither sets the other. Severity is the harm
   should it happen: how likely it is, or that no one has hit it yet, belongs to confidence, and a
   finding that joins two harms takes the worse one.
   - **Blocker**: settle it before the merge or the rollout. It breaks a supported workflow, loses
     or corrupts data, takes a service down at expected load, opens a security hole, or locks in a
     cost that is hard to undo once something builds on it.
   - **Major**: it materially degrades a supported workflow or makes a later fix materially
     costlier, yet the release can proceed with the limitation stated.
   - **Confirmed**: a probe reproduced it, or it follows directly from the code or plan as written.
   - **Unconfirmed**: the evidence makes its trigger credible, and nothing yet shows whether it
     fires. A forecast counts when it has a credible basis and names the threshold where harm
     begins. Its Fix Tip names the check that settles it.

   Each holds **What** (the issue, one sentence), **Effect** (what fails, for whom, and under which
   load, input, or order of events, against the base branch for a change, or the current system or
   the stated requirements for a plan), and **Fix Tip (Need Verification)** (the smallest correction
   the reviewer expects to remove the failure, never a redesign where less will do, or, where a plan
   leaves the choice open, the options the evidence supports and what each costs; the label says no
   one has proven it yet, so the author checks it before relying on it). End with a
   `> **For agents:**` note holding the evidence: `file:line` links, symbols, the probe and its
   output, and commands. A person can skip it.

   **Each Blocker gets one small flowchart** when its cause and its effect sit in different parts
   (two functions, modules, services, or steps of a flow): the trigger, the part the change breaks,
   the failure, and beside it the proposed fix's path, its edge and the `accDescr` saying
   `Proposed fix`. The broken path beside the proposed one is the branch that earns the space, so
   two parts are enough. A Blocker whose cause and effect sit in one function stays in the text. A
   Major gets a flowchart only when its path joins three or more parts. When several findings sit on
   the same components, draw those components once, each finding's node or edge highlighted and
   numbered, in place of one flowchart each, and split it when a single failure path gets hard to
   trace. Draw only components that exist, or that a plan names, labelled `Proposed`.

4. **Fine**, for the chat only: a few lines on the depth and why, what was checked and holds (the
   dependents and angles covered, and each angle skipped with what was looked for), suspicions ruled
   out with the guard that rules each out, and flaws outside the change's scope with why, so the
   reader knows the review's reach. Each line names what it rests on, such as a file, a search, or a
   probe; something noticed that the review cannot reach says so, and why, and angles that found
   nothing share one line. It is never posted.

Posted on GitHub, when the user asks:

````markdown
## One blocker, one major

### 1. Blocker, confirmed: checkout now waits on the mail service

- **What:** The order handler sends the confirmation email inline, before it responds.
- **Effect:** When the mail service is slow or down, checkout times out. On `main`, checkout depends
  on no outside service.
- **Fix Tip (Need Verification):** Put the email on the existing job queue once the order is saved.

```mermaid
flowchart LR
  accTitle: Checkout now waits on the mail service
  accDescr: The PR sends the email inline, so a slow mail service fails checkout; the proposed fix moves it to the job queue.
  A["Checkout"] --> B["Order saved"]
  B -- "PR: send inline" --> C["Mail down: checkout fails"]
  B -- "Proposed fix: job queue" --> D["Checkout done, mail retried"]
  classDef bad stroke:#d1242f,stroke-width:3px
  class C bad
  linkStyle 1 stroke:#d1242f,stroke-width:3px
```

> **For agents:** `sendConfirmation` called in
> [src/orders/checkout.ts#L88](https://github.com/OWNER/REPO/blob/SHA/src/orders/checkout.ts#L88).
> Probe at `abc1234`: with the mail stub delayed 30 s, `POST /checkout` timed out at 10 s.

### 2. Major, unconfirmed: the events dashboard may time out past 200 M rows

- **What:** The PR puts every tenant's events in one new table with no index on tenant and day.
- **Effect:** At today's 3 M events a day the table passes 200 M rows in about two months. The
  dashboard's events query filters by tenant and day, so past that size it would scan the whole
  table and pass its 10 s timeout. Ingest and other reads are unaffected.
- **Fix Tip (Need Verification):** Add an index on `(tenant_id, day)`. To settle it first, seed
  staging to 200 M rows and time the dashboard query.

> **For agents:** the table is created in `migrations/0042_events.sql` with no index on
> `(tenant_id, day)`; volume from the `events_daily` query. Not probed at scale: staging at
> `abc1234` holds 4 M rows, where the query takes 0.3 s.
````

In the chat only, never posted:

```markdown
### Fine

Deep: checkout now calls the mail service, which deploys apart. The migration ran forward and back
at `abc1234`. The `order.created` event keeps its shape for the two consumers `gh search code`
found. Security was skipped: the PR adds no route, permission, secret, or outside input. The retry
loop in `billing/` predates this PR, and no path the PR adds reaches it. Not checked: the mail
service's own rate limit.
```

## Where it goes

A pull request's review is written to post as it stands, as one comment: the verdict, the map, and
the findings, ending with the last finding's note for agents. Fine stays in the chat. A review of a
plan or the repository is answered in the chat or saved where the user asks:

- **Links** are permalinks at the reviewed commit, so they keep pointing at that line after new
  pushes; GitHub resolves no relative path in a comment.
- **Evidence names its commit** (short SHA), so anyone can repeat the probe. Before posting, check
  that it is still the PR's head (`gh pr view <PR URL> --json headRefOid`); if the PR moved, review
  the new head first.
- **The chat shows the review word for word as it would be posted**, map, flowcharts, and notes for
  agents included; only Fine is added after it, and Fine is never posted. Never a summary or a file
  path in its place: the user sees exactly what would go out before it does.
- **Posting is the user's call**: post only when asked, from a temporary file outside the reviewed
  repository: `gh pr comment <PR URL> --body-file <file>`. Never approve, request changes, or
  resolve threads unless asked.
- **A plan takes the fixes the user accepts**: write them into it with the choices still open and
  the check each Fix Tip names, in the plan file in Claude Code, or as the whole revised plan in the
  chat in Codex plan mode, which edits no file.
