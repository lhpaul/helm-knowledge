# issue_175 — Implementation Plan

> **Status: draft.** Implements [specs/issue_175.md](../specs/issue_175.md)
> (Status: ready; owner decisions D1–D3 taken 2026-12-10) for
> lhpaul/helm#175. Awaiting the owner's review. Nothing is implemented yet
> and no code PR exists in `lhpaul/helm`. Code references are to
> `lhpaul/helm` `develop` as read on 2026-12-10. Related: lhpaul/helm#174
> ([plans/issue_174.md](issue_174.md), [ADR-048](../decisions/048-ad-hoc-pr-review-item.md)).

## Risk and deployment impact

- **Estimated risk: medium**, as in the spec. The change replaces the merge
  signal that humans and Helm Dev read, adds a per-PR record to Helm's store,
  and touches the review-loop result, the dispatch scheduler, the job store
  and the webhook route. Review behaviour itself (reviewers, remediation,
  stop rules, adjudication) does not change: every orchestrator change is an
  added result field or an optional callback whose default is today's
  behaviour, and the existing tests must stay green unchanged.
- **Security-relevant parts** are the generation fencing, the identity check
  for foreign labels and the read endpoint Helm Dev uses to merge. The API PR
  that carries them gets a second independent reviewer (the repo guidance
  calls for one on security boundaries).
- **Data migration: none.** Approval records are new files under
  `HELM_DATA_DIR`. A PR with no record has no approval, which is the correct
  reading for every PR reviewed before this ships.
- **New dependencies: none.** GitHub calls use the existing `fetch` helpers
  with timeouts.
- **Configuration on a deployed instance:**
  - the GitHub token must be able to write commit statuses (classic token:
    `repo`; fine-grained token: "Commit statuses: write") and labels and
    comments ("Pull requests: write", "Issues: write") on every code repo and
    on the knowledge repo. Labels and comments are already needed today;
    commit statuses are new;
  - the operator runs `scripts/ensure-review-labels.sh --repo <knowledge repo>`
    once, because D3 puts the label on spec and plan PRs;
  - one optional product setting, `review.loop.pass_timeout_sec` (see
    "Pass timeout"), with a default.
- **Workflows and deploy:** no change to `.github/workflows`, deploy or
  branch protection. Making `helm/review` a required check is documented
  only (D1); this item changes no repo's protection.
- **Rollback:** revert the code PRs. Approval-record files are inert once
  the code that reads them is gone. `helm/review` statuses already on
  commits stay as history and gate nothing unless an operator made the check
  required, in which case the operator removes it from branch protection
  first (the docs say so). The `ready-for-human-review` label goes back to
  being applied by convention, and the `AGENT.md` change is reverted with
  the docs PR.

## What the current code gives and lacks

Facts that shape the design (file references in `lhpaul/helm`):

1. **No code applies the gate label.** `ready-for-human-review` appears only
   in `docs/review-labels.md` and `scripts/ensure-review-labels.sh`
   (`REQUIRED_LABELS`). Agents apply it by hand, following `AGENT.md`
   ("Reviewer loop básico").
2. **No commit-status writer.** Helm only reads combined statuses
   (`apps/api/src/services/coderabbit-review-loader.ts`). There is no label,
   status or authenticated-login helper; `authorHasWriteAccess`
   (`apps/api/src/services/github-pr.ts`) is the only permission read.
3. **The loop result carries no verdict or reviewed head.**
   `runCodeReviewLoop` (`packages/orchestrator/src/review-loop/code-review-loop.ts`)
   returns `CodeReviewLoopResult` with `status: 'done' | 'error' | 'deferred'`,
   `escalated` and `escalationReason` (`StopRuleEscalationReason`:
   `max_cycles`, `max_cycles_cumulative`, `no_progress`,
   `adjudication_conflict`, `external_escalate`, `external_repeated_skip`).
   `done` is returned both for a clean external result and for an external
   reviewer that is not configured, and `error` covers reviewer fan-out
   errors, escalations and remediation errors alike. Nothing says which head
   the final review looked at.
4. **One loop job reviews several heads.** A `reviewer-fanout` job runs the
   bounded review ↔ remediation loop (ADR-036). Remediation pushes through
   `pushReviewerPatches` (`packages/orchestrator/src/specialists/code-workspace.ts`)
   and the artifact loop through `early-remediator.ts`, then the loop reviews
   the new head in the same job. `runExternalReviewWithStopRule` already
   re-reads the head with `resolveCurrentHeadRevision` and retries when it
   moved (#117).
5. **Spec and plan PRs use the same loop.** `runEarlyArtifactReviewLoop`
   wraps `runCodeReviewLoop` with the knowledge repo and `helm/spec/<id>` or
   `helm/plan/<id>` (ADR-040), dispatched as `spec-draft-reviewer` and
   `plan-draft-reviewer` (`packages/orchestrator/src/dispatcher.ts`).
6. **Synchronize handling is per item and stage.** The webhook route
   (`apps/api/src/routes/webhooks.ts`, `pull_request_synchronized` branch)
   schedules a review only for `helm/impl/*` in `code-review` and for
   `helm/spec|plan/*` in a draft stage, and ignores pushes whose sender is in
   the hard-coded `ORCHESTRATOR_SENDER_LOGINS` (`helm-bot`). Helm's commits
   carry `helm-bot` as git author, but the push is made with the configured
   token, so the webhook `sender` is the token's account.
7. **The parser drops label events.** `webhook-parser.ts`
   (`packages/adapters/src/github-projects/`) turns every `pull_request`
   action other than `synchronize`, draft `opened`/`reopened` and merged
   `closed` into `unknown`.
8. **Jobs.** `JobStore.createJobIfNoRunning` (`apps/api/src/services/job-store.ts`)
   allows one running job per `(productSlug, externalId)` and treats the same
   `targetRevision` in `running` or `done` as a duplicate. A push back to an
   earlier SHA is therefore deduped against the old, finished job.
   `Job.status` is `running | done | error | cancelled | deferred`.
9. **No pass timeout.** No job has a deadline. Specialist sessions have their
   own timeouts (`specialists/timeout.ts`), but a job that hangs stays
   `running` until the process restarts, when `reconcileOrphanedJobs` marks
   it `error` (called from `apps/api/src/index.ts`).
10. **Deferred external reviews.** A pass whose external reviewer is still
    analysing ends `deferred` and parks an intent in the review-dispatch
    outbox; readiness or `check_run` resumes it as a new job, and
    `sweepExpiredPendingExternalReviews` drops intents older than
    `max_defer_sec` (`apps/api/src/services/dispatch-scheduler.ts`,
    `review-dispatch-outbox.ts`).
11. **Dispatch entry points.** `scheduleItemDispatch` creates the job and
    `runDispatchJob` runs it; `persistReviewDispatchIntent` and
    `replayPendingReviewDispatchForItem` hold and replay dispatches that
    could not start.
12. **Dashboard.** `GET /api/products/:slug/items/:externalId`
    (`apps/api/src/routes/products.ts`) returns the `ItemState`, and
    `apps/web/src/views/ItemDetail.tsx` shows the stage and history only.
13. **Prompts.** No specialist prompt mentions the gate label today.

## Design

### Approval record and store

A new `ReviewApprovalStore` (`apps/api/src/services/review-approval-store.ts`)
keeps one JSON file per PR at
`data/review-approvals/<owner>/<repo>/<number>.json`, written with
`writeJsonAtomic` (`@helm/storage`). Owner and repo are lowercased and
validated (`[a-z0-9-]{1,39}` and `[a-z0-9._-]{1,100}`, not `.` or `..`); the
number is a positive integer. All mutations of one record run through a
per-PR in-process queue, as `JobStore` does for job files (single writer).

The record:

| Field | Meaning |
| --- | --- |
| `owner`, `repo`, `prNumber` | The PR (record key). |
| `productSlug`, `externalId`, `artifact` | Owner of the PR in Helm: `impl`, `spec`, `plan`, or `review` (a #174 review item). |
| `headSha` | The PR's current head as Helm last learned it (queue, `synchronize`, own push). |
| `lifecycle` | Incremented on every new `synchronize` that is not Helm's own push. |
| `lifecycleStart` | The push that started the current lifecycle: `{ before, after }`. |
| `handledDeliveries` | The last 100 `X-GitHub-Delivery` ids of `synchronize` events applied to this record. |
| `generation` | Latest pass generation for this PR. |
| `state` | `pending`, `success` or `failure`. |
| `reason` | Failure reason code (below), or why the record is `pending`. |
| `reviewedSha` | For `success` and `failure`: the head the pass reviewed. |
| `pass` | Latest generation's pass: `queuedAt`, `startedAt`, `deadlineAt`, `jobId`, `lifecycle` (the record's `lifecycle` when the pass was queued), `ownPushes` (the pass's own pushes, each `{ before, sha, consumed }`), `closed` (a result or abandonment was recorded). |
| `statusTarget` | The status the record calls for: `{ sha, state, reason }`, or `null` when no status may be written (`head_unverified`). Set by each record mutation, so retries and restarts read the same target. |
| `mirror` | Last status and label writes: `{ sha, state, generation, lifecycle, ok, attempts, nextAttemptAt }` for the status and `{ applied, ok, attempts }` for the label, plus `dirty` (a reconcile is owed; set in the same atomic write as every record mutation). |
| `superseded` | Late or stale results: `generation`, result, reviewed SHA, time. Last 20. |
| `foreignLabelComment` | Id of the one comment posted for foreign labels (D2). |

**Generations** (spec "Approval record"):

- `queuePass(pr, head, trigger)` increments `generation`, sets
  `state: pending`, `headSha: head`, a fresh `pass`, and the label's desired
  state to absent. It writes the record **before any GitHub call** (spec
  criterion 10). It is called wherever a review pass is queued:
  `scheduleItemDispatch` and `persistReviewDispatchIntent` for
  `reviewer-fanout`, `spec-draft-reviewer` and `plan-draft-reviewer`, and
  #174's review-item queue. A dispatch refused as a duplicate (same
  dedupe key, see "Dedupe per lifecycle") queues nothing.
- **Single assignment.** A generation's result slot takes one value. The
  first of: the pass result, abandonment after its deadline, or the restart
  orphan sweep. Any later result for that generation, and any result for a
  generation lower than `generation`, is appended to `superseded` and writes
  nothing to the record, the status or the label (spec criterion 8).
- **Lifecycle binding.** A result is applied only if its `reviewedSha`
  equals the record's `headSha` and the PR's live head, read through the
  API at completion. Otherwise it is superseded (spec criterion 4). A read
  failure is treated as a mismatch: the record gets `failure` with reason
  `head_unverified` and `statusTarget: null`, so no status is written on
  either SHA, by this call, a retry or after a restart. The label is still
  removed. The next `synchronize` or queued pass sets a new
  `statusTarget`.

**Reasons.** `needs_fixes`, `escalated:<StopRuleEscalationReason>`,
`reviewer_unavailable`, `reviewer_timeout`, `missing_evidence`,
`pass_timeout`, `pass_interrupted`, `pass_error`, `head_unverified`. The
status description is a fixed short text per reason (under GitHub's 140
characters, for example "Escalated: no progress (ADR-036)"). It never
carries internal messages or paths.

### Pass results from the loop (orchestrator)

`CodeReviewLoopResult` gains `approval?: { verdict, reason?, reviewedSha? }`,
computed at each return of `runCodeReviewLoop`. Existing fields and
behaviour are unchanged; the API decides what to write.

- **`clean`** only when all of these hold:
  - the final fan-out ran every configured internal reviewer for one head,
    with `fanout.status !== 'error'`;
  - the external reviewer returned `clean` for that same head, or is
    `not_configured` (no evidence is required from a reviewer that is not
    configured);
  - zero blocking findings remain after false-positive and accepted-finding
    suppression;
  - `resolveCurrentHeadRevision` at the end returns that head. A failed
    lookup means `missing_evidence`.

  `reviewedSha` is that head.
- **`needs_fixes`**: blocking findings remain and the pass ends without
  remediating them. This happens in #174's findings-only pass; tracked
  items remediate until clean or escalation.
- **`escalated`**: every `escalateFromStopRule` exit, the external
  `escalate` outcome and adjudication conflicts, with their reason.
- **`reviewer_unavailable`** / **`reviewer_timeout`**: a fan-out error, an
  external `skipped: unavailable` that ends the pass, or a specialist session
  timeout (`resolveSpecialistTimeoutMs`). The fan-out error text tells them
  apart.
- **`missing_evidence`**: an external result for another head that is still
  stale after `MAX_HEAD_CHANGE_RETRIES`, or a failed head lookup.
- **`deferred`**: no verdict. The record stays `pending` (below).
- **`held`**: the `pending` write for the next cycle's head failed (see
  `onReviewHead`). No verdict; the record stays `pending` and the pass is
  replayed.

Two optional callbacks are added to `RunCodeReviewLoopParams` and threaded
through `dispatchStageHandler` options, like `onExternalReviewPending`:

- `onReviewHead(sha)`: called before each fan-out cycle with the head it
  will review. The API writes `pending` on that SHA and moves the record's
  `headSha` within the same generation, but only if the pass is still
  bound (below) and `sha` is the head the pass was queued for or one of its
  `ownPushes`. Any other SHA means someone else pushed: the call is refused
  and the pass is marked unbound. The loop **awaits** the callback and does
  not start the cycle until it resolves. The callback resolves only after
  the `pending` status for that SHA has been written through the mirror
  queue, with the same three attempts as `startPass`. If they all fail, the
  callback reports `held`. The loop then returns at once with verdict
  `held`, before any reviewer runs on that head. The API leaves the record
  `pending` for the same generation and puts the dispatch back in the
  review-dispatch outbox with its generation, as for a failed `startPass`.
  The retry sweep replays it once the write succeeds. A review of a new
  head therefore never starts while GitHub may still show an earlier
  `success` for that head.
- `onBeforeOwnPush(sha)`: called by `pushReviewerPatches` and the
  early-remediator push after the commit and before `git push`, with the
  branch tip it pushes onto (`before`) and the new commit (`sha`). The API
  adds an unconsumed entry to `pass.ownPushes` and awaits the write, so the `synchronize`
  webhook for Helm's own push always finds it. It is refused for an unbound
  pass.

**Lifecycle fencing.** A pass is bound to its generation and to the
`lifecycle` captured when it was queued (`pass.lifecycle`). Once a
`synchronize` from anyone but the pass itself increments the record's
`lifecycle`, the pass is unbound for good. `onReviewHead`,
`onBeforeOwnPush` and `completePass` from an unbound pass change nothing,
and its result is superseded. A pass that kept running after an external
push can therefore never move the record to the new head or approve it,
even if it reviews that head later. The new lifecycle needs a new
generation.

Tracked items that pass no callbacks behave exactly as today.

### Approval service (new `apps/api/src/services/review-approval.ts`)

All writes to the record and its mirrors go through this service. Each
operation writes the record first, then the status, then the label.

**Mirror fencing.** A check before a GitHub call does not fence the call
itself: an invalidation can land while an older `success` write is in
flight. So the service never sends a mirror write from the operation that
requested it. It works like this:

- record mutations go through the per-PR record queue and take effect at
  once. The gate is correct as soon as the record is written, which keeps
  spec criterion 10;
- every mirror write for a PR runs on a second per-PR queue, the mirror
  queue, one at a time. After each record mutation the service enqueues
  `reconcileMirrors(pr)` there;
- `reconcileMirrors` reads the **latest** record when it runs, not the one
  that requested it, and writes the status and label that record implies;
- every record mutation sets `mirror.dirty: true` in the same atomic file
  write. `reconcileMirrors` clears it only after both mirrors match the
  record it read, and only if no newer mutation happened since. A crash
  between the record write and the reconcile therefore leaves the debt in
  the file, never in memory alone.

An invalidation that lands during an older `success` write therefore
enqueues a reconcile that runs after that write finishes. The reconcile
writes `pending` and removes the label, so GitHub ends in the invalidated
state. The single API process is the only writer, as for `JobStore`.

- **`queuePass`** as above. Its mirror reconcile removes the label (a
  failure is recorded and retried).
- **`startPass(generation)`**, called by `runDispatchJob` before
  `dispatchStageHandler` for review specialists, and by #174's review-item
  pass:
  1. If `generation` is no longer the latest, cancel the job as superseded.
  2. Write `helm/review` `pending` on `headSha`, with three attempts and
     backoff. If all fail, the job ends `cancelled` with reason
     `status_write_failed`. The dispatch is put back in the review-dispatch
     outbox with its generation, and the record stays `pending` (spec
     criterion 7). The pass does not start.
  3. Remove the label, set `pass.startedAt` and `pass.deadlineAt`.
- **`completePass(generation, approval)`**, called by `runDispatchJob` with
  the loop result, or with `pass_error` when the job throws:
  - a superseded or stale result goes to `superseded`;
  - `clean` gives `state: success` with `reviewedSha`. Then status
    `success` on that SHA, then the label;
  - every other verdict except `deferred` and `held` gives `state: failure` with the
    reason. Then status `failure` with the reason text, then the label is
    removed;
  - `held` leaves the record `pending` and the pass open, and replays it
    from the outbox (see `onReviewHead`);
  - `deferred` leaves the record `pending` and the pass open. The outbox
    intent carries the generation. A resume continues the same generation
    if it is still the latest; otherwise it is superseded. When
    `sweepExpiredPendingExternalReviews` drops the intent, the generation
    closes with `reviewer_timeout`.
- **`onSynchronize(pr, before, after)`**. The parser's
  `pull_request_synchronized` variant gains the payload's `before` SHA.
  - **Own push.** `onBeforeOwnPush` accepts an entry only while the pass is
    bound and its `before` equals the record's `headSha`, so an entry
    always extends the head Helm knows. The webhook and the pass's next
    `onReviewHead` can then arrive in either order:
    - **webhook first:** `headSha` is still `before`. The event matches the
      unconsumed entry with the same `before` and `sha`; the entry is
      consumed and `headSha` moves to `sha`;
    - **callback first:** `onReviewHead(sha)` already moved `headSha` to the
      entry's `sha` and marked the entry `applied`. The delayed webhook
      matches the same unconsumed entry by `before` and `sha` and only
      consumes it. Nothing else changes.

    In both cases the pass must still be bound. A consumed entry never
    matches again, so a later push back to that SHA by anyone is foreign. So
    is any event that matches no unconsumed entry of the bound pass.

    The pass's `ownPushes` stay in the record after the pass completes,
    until the next `queuePass` replaces `pass`. A delayed own-push webhook
    that arrives after completion still matches its entry and only consumes
    it. A matched own push never writes `pending` or removes the label by
    itself. It changes the record only when `headSha` moves (webhook
    first), and then enqueues `reconcileMirrors`, which writes what the
    record implies. If the pass already completed clean at that SHA, the
    record is `success` with `reviewedSha === headSha`. The reconcile then
    keeps the `success` status and the label, and no pass is scheduled.
  - **Redelivery.** Before any change, an event is dropped if either:
    - its `X-GitHub-Delivery` id is in `handledDeliveries` (GitHub keeps the
      id on a redelivery); or
    - its `after` equals the record's `headSha` and its `before` and
      `after` equal `lifecycleStart`: a second delivery of the push that
      started the current lifecycle.

    A dropped event only enqueues `reconcileMirrors` and never changes the
    lifecycle, the record or the schedule. A real return to an earlier SHA
    (A → B → A) is not dropped: when it arrives `headSha` is B, not A.
    Each applied event records its delivery id in the same atomic write as
    its record change.
  - **Foreign push.** Every other event increments `lifecycle`, sets
    `lifecycleStart`, so the open
    pass, if any, is unbound and its result will be superseded. The record
    becomes `pending` with reason `new_head`.

  For a **foreign push**, Helm writes `pending` on the new head right away,
  even if that SHA already has `success` from another lifecycle or PR. The
  record's `statusTarget` becomes `pending` on that SHA for the new
  lifecycle, and Helm removes the label (spec criteria 5 and 9). A matched
  own push is handled as above.

  **No stranded lifecycle.** For a foreign push the approval decision is
  made by matching against own pushes, not by the sender. For PRs with an
  approval record, the `ORCHESTRATOR_SENDER_LOGINS` filter no longer
  decides whether a review is scheduled. A foreign push then does one of
  two things:
  - **The item is in its review stage** (`code-review`, or the draft stage
    with the early loop on): Helm calls `scheduleItemDispatch` with the
    lifecycle `dedupeKey`. If a pass is still running, the dispatch goes to
    the review-dispatch outbox through `persistReviewDispatchIntent`, which
    calls `queuePass`. When the running review job ends, `runDispatchJob`
    calls `replayPendingReviewDispatchForItem` for the item. Today, replay
    runs only on item creation and stage webhooks, so this call is new. The
    outbox dispatch then starts as soon as the item is free, and an
    abandoned pass frees it at its deadline.
  - **The item is not in its review stage:** the record stays `pending`
    with reason `new_head`. That is not approval, and it is shown as
    "awaiting review" on the dashboard. The next dispatch into the review
    stage queues a pass for the current head.

  In both cases the record never holds approval for a head no pass
  reviewed.
- **`reconcileMirrors(pr)`**, run on the mirror queue after every record
  mutation and by the retry sweep. It reads the wanted status from the
  persisted `statusTarget` and does not re-derive it from `state`. A `null`
  target writes no status. The wanted label is present only for `success`
  with `reviewedSha === headSha` for the latest generation.
  - **Status.** Commit statuses are shared by every PR at a SHA, so another
    PR may have overwritten one since Helm last wrote it. The local
    `mirror` entry therefore never stands in for a write. The status is
    written whenever the `mirror` entry does not match `statusTarget` **and**
    the record's current `lifecycle` and `generation`. Every new lifecycle
    or generation sends a fresh write, even when the last write recorded the
    same SHA and state (spec criterion 9, push back to a SHA). Retries of
    one target are idempotent.
  - **Label.** It is a per-PR value, so it is written only when it differs
    from the `mirror` entry, plus after any `labeled` or foreign-label
    event.
- **`getApproval(owner, repo, n)`** returns the record for readers.

**Retry sweep.** An interval in the API process (60 s, started next to the
existing startup work in `apps/api/src/index.ts`) does three things:

- reconciles every record with `mirror.dirty` set, which covers failed
  writes and reconciles a crash interrupted. Retries after failures back
  off exponentially, capped at 15 minutes. At API startup a first sweep
  scans all records before the interval starts;
- replays outbox dispatches held back by a failed `pending` write, once the
  write succeeds;
- abandons passes past their deadline.

### Pass timeout and abandonment

The spec counts an abandoned pass as finished for scheduling, which needs a
deadline that does not exist today (fact 9).

- `pass.deadlineAt = startedAt + review.loop.pass_timeout_sec`. The setting
  is optional in the product config schema
  (`packages/shared/src/config/product-schema.ts`), with a default of 10800 s
  (3 hours): five cycles of three reviewers and a remediation, plus the
  external wait. The default is listed as an open decision.
- **Abandonment** (retry sweep): the job is marked `error` with
  `abandoned: pass timeout`, and the generation closes with
  `pass_timeout`. The record gets `failure`, the status `failure`, and the
  label is removed.
- `JobStore` gains an `abandoned` flag on the job. `createJobIfNoRunning`
  treats an abandoned job as not running, so the next pass can start (spec:
  at most one pass at a time, abandoned counts as finished). The final
  `updateJob` of an abandoned job's late completion keeps `status` and
  `error` and only appends a `lateResult`. Its approval result reaches
  `completePass` and is superseded by single assignment.
- **Restart.** After `reconcileOrphanedJobs`, open passes of the jobs it
  marked are closed with `pass_interrupted` (record and mirrors as for
  any failure). Nothing is re-dispatched automatically, which is today's
  behaviour for orphaned jobs.

### Dedupe per lifecycle

A push back to an earlier SHA must get a new pass (spec criterion 9). A
second request on an unchanged head must not be dropped either. But
`createJobIfNoRunning` dedupes on `targetRevision` (fact 8). It gains an
optional `dedupeKey` argument, defaulting to `targetRevision`, and review
dispatches pass `<sha>#<lifecycle>#<request>`:

- `<request>` is `sync` for a dispatch caused by a `synchronize`. Webhook
  redeliveries of the same push then collapse into one pass, which is
  today's duplicate protection.
- Every explicit request gets its own key, so it is never mistaken for an
  earlier pass on the same head:
  - a manual dispatch (`POST` dispatch route) and the outbox replay of a
    new request: a fresh id per request;
  - a settled-decision or accepted-finding re-dispatch: `decision:<id>`;
  - #174's label or API request: its request key.
- A resume of a deferred or held pass reuses that pass's key and
  generation. It continues the pass and is not a new request.

`queuePass` is called only after the dedupe accepts the dispatch. That is
a local check, so the record is still written before any GitHub call
(criterion 10). A refused duplicate creates no generation and leaves the
record as it is. Other dispatches are unchanged. #174's plan adds the same
argument, keyed there by request. Whichever item ships first adds it, and
the other reuses it.

### Commit status `helm/review`

- New helper `setCommitStatus(owner, repo, sha, state, description)`:
  `POST /repos/{o}/{r}/statuses/{sha}` with `context: 'helm/review'` and no
  `target_url`, so no instance host leaks onto public repos.
- Written only by the approval service on: `startPass` (`pending`),
  `onReviewHead` (`pending`), `onSynchronize` (`pending` on the new head),
  `completePass` (`success` or `failure` on `reviewedSha`), and
  `reconcileMirrors`.
- **A signal, not a gate.** Helm never reads `helm/review` back to decide
  anything. The dashboard, summaries, Helm Dev and the merge-condition
  endpoint read the record.

### Label `ready-for-human-review`

- Helm adds it only from `completePass` or `reconcileMirrors`, and only when
  the record is `success` with `reviewedSha === headSha` for the latest
  generation. It removes it on queue, start, `synchronize`, `failure`,
  abandonment and interruption. Removing an absent label counts as success.
- **Foreign label** (D2). The parser gains a `pull_request_labeled` variant:
  owner, repo, PR number, head ref and SHA, label name, `sender`. The route
  acts only on `ready-for-human-review` and only for a PR Helm handles: a
  record exists, or the head ref is `helm/impl|spec|plan/*` of a known item.
  - **Sender is not Helm's login.** Helm removes the label and posts one
    comment on the PR, marked `<!-- helm:foreign-ready-label -->` through
    the existing `upsertPRCommentByMarker` pattern
    (`packages/orchestrator/src/specialists/pr-helpers.ts`). Later
    occurrences update that same comment and do not post another. Then
    `reconcileMirrors` runs, so if the record is `success` for the current
    head, Helm re-adds the label as itself.
  - **Sender is Helm's login.** `reconcileMirrors` alone runs: a label that
    matches a `success` record stays (spec criterion 6, "Helm's own
    additions are not removed"); one that does not match is removed without
    a comment.
- **Helm's identity** is the token's own login from `GET /user`, cached per
  process. Where an operator runs Helm with a personal token, a label added
  by hand from that same account cannot be told apart from Helm's own. The
  mirror rule still removes it unless the record is `success`, so it never
  creates approval. The docs state this limit, and the manual check
  (criterion 13) uses a second account.

### Scope

- **Implementation PRs** (`reviewer-fanout`) and **spec and plan PRs**
  (`spec-draft-reviewer`, `plan-draft-reviewer`, D3) use the same calls.
  Artifact records live under the knowledge repo's owner and name.
  Statuses and labels go to the knowledge repo.
- **Review items (#174).** The review-item pass calls `queuePass`,
  `startPass` and `completePass` with `artifact: 'review'`. The #174 plan's
  ready-label steps become these calls (see "Relationship with #174").
- PRs Helm's loop does not handle get no record, status or label from Helm.
  That includes spec and plan PRs when `review.early_loop.enabled` is off.
- CI is out of scope: `helm/review` reports review only.

### Read API for Helm Dev and the dashboard

- `GET /api/approvals/:owner/:repo/:number` (operator token, ADR-045)
  returns `{ state, reason, headSha, reviewedSha, generation, updatedAt }`,
  or `404` when there is no record. Path segments are validated as in the
  store.
- `GET /api/products/:slug/items/:externalId` adds `approvals`: the records
  of the item's PRs (impl, spec, plan), each with `state`, `reviewedSha` and
  whether a mirror write is pending retry.

### Dashboard

`ItemDetail.tsx` gains a "Review approval" panel per PR: the `helm/review`
state from the record, the reviewed SHA (short, linking to the commit), the
reason on failure, and a "GitHub update pending" note while a mirror write
is retrying (spec criterion 11).

### Agents, prompts and docs

- **Prompts.** One shared rule is added to the implementer, remediation,
  early-remediator, spec and plan remediator, reviewer and adjudicator
  prompts: agents never apply or remove `ready-for-human-review` and never
  set `helm/review`, and they may report a PR as ready for human review
  only when Helm's approval record is `success` for the PR's current head
  and latest generation; otherwise they report it as not approved. It lives as one exported constant in a new
  `packages/orchestrator/src/specialists/approval-marker-rule.ts`.
- **`AGENT.md`**, in "Reviewer loop básico" and the Helm Dev auto-merge
  section:
  - agents never apply or remove the label or set the status;
  - "ready for human review" may only be reported when
    `GET /api/approvals/...` returns `success` with `reviewedSha` equal to
    the PR's current head (`gh pr view --json headRefOid`);
  - Helm Dev's merge condition 2 is that record for the head being merged,
    replacing the agent-observed `RESULT=clean`. It applies as soon as
    PR C merges (open decision O1 covers the effect on Helm Dev's own PRs
    until #174 ships).
- **`docs/review-labels.md`**: the status and label rules, Helm as the only
  writer, the foreign-label behaviour and the same-account limit. It also
  covers how to make `helm/review` a required check (branch protection or
  ruleset, "Require status checks", context `helm/review`). That section
  states that the check is a convenience signal, not the approval gate: a
  SHA shared across PRs carries one status, and a failed write leaves the
  previous value (D1).
- `docs/local-dev.md`: the new endpoint and the token permission.

### Summaries

`helm:review-loop-summary` (`packages/orchestrator/src/review-loop/summary.ts`,
posted through `postReviewLoopSummaryBestEffort`) says `**Result:** clean`
today. The orchestrator posts it before the API records the pass result, so
it cannot know whether the pass is approved.

- The result line is renamed to the review verdict for the reviewed SHA,
  for example "Review verdict at `<short sha>`: clean". It gains a fixed line
  saying that merge readiness is Helm's approval record, which `helm/review`
  mirrors, and that this comment does not grant approval.
- The API's `completePass` upserts one "Approval" line in the same comment
  from the record: `success` at a SHA, or `failure` with its reason. It
  uses the existing marker upsert. It is skipped for a superseded result,
  and its failure is recorded and retried like the other mirrors.
- Escalation comments (`escalation-comment.ts`) already say human review is
  required and do not change.
- `CHANGELOG.md` `[Unreleased]`: Added (status, label lifecycle, endpoint)
  and Changed (merge condition).

### Relationship with #174

- **Order: #175 first, then #174.** The spec makes #175 own the label
  lifecycle for every PR the loop handles, including review items. Building
  it first means #174 only calls it.
- **Shared code:**
  - `apps/api/src/services/github-review.ts`: #175 creates it with
    `addLabel`, `removeLabel`, `helmLogin`, `setCommitStatus` and the marker
    comment upsert; #174 adds `getPermission` and `latestLabelApplication`;
  - the `dedupeKey` argument of `createJobIfNoRunning`;
  - the `pull_request_labeled` parser variant. #174 adds `unlabeled` and
    `closed` and routes `helm:review`; #175 routes
    `ready-for-human-review`.
- **What changes in #174's plan when it is implemented:**
  - "Queueing removes the ready label" becomes `queuePass`;
  - "Completion adds the ready label only if…" becomes `completePass`.
    #174's extra conditions (nothing queued, no decision recorded after
    start) already make a result superseded, because a queued request is a
    newer generation;
  - the cleanup step "remove `ready-for-human-review`" becomes
    `reconcileMirrors`.

  #174's PR B description records this substitution. This plan does not
  edit `plans/issue_174.md`.
- If #174 is implemented first instead, its label code must be routed
  through this service when #175 lands. That would be extra work, so the
  recommended order is the one above.

## Tests (mapped to spec acceptance criteria)

| Test file | What it covers | Criteria |
| --- | --- | --- |
| `review-approval.test.ts` (new) | Service against a fake GitHub client with scripted failures: `startPass` writes `pending` and removes the label; clean result sets `success` and adds the label; every failure reason sets `failure` with its description and no label; result after a newer head writes nothing on the old SHA and leaves the new head `pending`; `pending` write failure keeps the pass queued and the record `pending` over a previous `success`; failed result write leaves the record correct and the sweep retries; abandoned generation, newer generation fails, late clean result is superseded and writes nothing; push back to an SHA with `success` from this or another PR leaves the record `pending`; queuing over `success` writes `pending` before any GitHub call (call-order spy). A push back to a SHA whose `mirror` entry already says `pending`, after another PR set `success` there, still sends a fresh `pending` write. After a remediation push, a failing `pending` write for the new head holds the pass: no reviewer runs, the record stays `pending` over an earlier `success`, and the outbox replay resumes once the write succeeds. A redelivered foreign `synchronize` (same delivery id, or a second delivery of the push that started the lifecycle) changes nothing and queues nothing, even after the pass for that lifecycle completed `success`, while A → B → A still starts three lifecycles. A crash simulated after a record mutation and before its reconcile (an older `success` and label on GitHub) is repaired by the startup sweep from `mirror.dirty`. `head_unverified` writes no status on completion, on sweep retries or after a simulated restart. Own push with the webhook before and after the pass's next `onReviewHead` (delayed webhook): neither ordering changes the lifecycle, and the pass's clean result is applied. An own-push webhook delivered after the pass completed clean at that SHA consumes the entry, and the `success` status, the label and the record are unchanged, with no new dispatch. An own-push entry is consumed by its first matching `synchronize`; a later push back to that SHA, or an event with another `before`, starts a new lifecycle and the running pass's clean result is superseded. Interleavings with a controllable fake: an invalidation (queue or foreign `synchronize`) lands while an older `success` status and label write is in flight, and GitHub ends with `pending` and no label. A pass that kept running after a foreign push calls `onReviewHead` with the new SHA and then completes clean: the record stays `pending` for the new lifecycle and the result is superseded. | 1–5, 7–10 |
| `review-approval-store.test.ts` (new) | Path validation, atomic writes, per-PR serialization, single assignment of a generation's result, `superseded` cap. | 7, 8, 10 |
| `webhooks.test.ts` (extended) | Foreign `synchronize` (any sender, including a login in `ORCHESTRATOR_SENDER_LOGINS`): `pending` on the new head, label removed, and a dispatch is scheduled, or held in the outbox while a pass runs and replayed when that job ends. With the item outside its review stage the record stays `pending`. Own push (matching `before` and `sha`): no lifecycle change. `labeled` from a foreign sender: removal and one comment (second occurrence updates it). From Helm's login with a `success` record: kept. Without one: removed, no comment. Other labels and PRs Helm does not handle are ignored. | 5, 6, 9 |
| `webhook-parser.test.ts` (extended) | The `pull_request_labeled` variant; the existing variants are unchanged. | 6 |
| `job-store.test.ts` (extended) | `dedupeKey` default equals today's behaviour; an abandoned job does not block a new one; a late update keeps the abandoned status and records `lateResult`. | 8, 9 |
| `dispatch-scheduler.test.ts` (extended) | Review dispatches call `queuePass` after the dedupe accepts and pass `<sha>#<lifecycle>#<request>`; a redelivered `synchronize` creates one pass, while a second manual or decision request on an unchanged head after a completed pass creates a new generation and runs; `startPass` failure cancels the job and holds it in the outbox; replay after a successful write; deferred passes keep their generation; an expired intent closes it with `reviewer_timeout`; orphan sweep closes passes with `pass_interrupted`; a review job's end replays the item's outbox dispatch. | 3, 7, 8 |
| `code-review-loop.test.ts` (extended) | `approval` verdict and `reviewedSha` for each exit: clean, external not configured, fan-out error, each escalation reason, external unavailable, stale external evidence, failed head lookup, deferred. `onReviewHead` and `onBeforeOwnPush` are called in order. When `onReviewHead` reports `held`, the loop returns `held` without running any reviewer on that head. Existing assertions unchanged. `summary.test.ts`: the verdict line names the reviewed SHA, the fixed "not approval" line is present, and no text says the PR is ready or approved. | 2, 3 |
| `code-workspace.test.ts`, early-remediator tests (extended) | `onBeforeOwnPush` runs after the commit and before `git push`; absent callback changes nothing. | 4, 5 |
| `review-approval.test.ts`, summary cases | `completePass` upserts the "Approval" line from the record: `success` at the SHA or `failure` with its reason; nothing for a superseded result; a failed upsert is retried. | 2, 3, 4 |
| Prompt tests of the listed specialists (extended) | Each prompt contains the shared approval-marker rule, including the readiness-report condition. | 12 |
| `approvals-route.test.ts` (new) | `GET /api/approvals/...`: `401` without token, `400` on invalid segments, `404` without record, record fields; item route includes `approvals`. | 11 |
| Web test for `ItemDetail` (existing pattern) | The panel shows state, short reviewed SHA, failure reason and retry note. | 11 |
| Docs check in the docs PR | `docs/review-labels.md` and `AGENT.md` sections exist and match the spec wording on signal vs gate (reviewed by the loop; no test file). | 12 |

Criterion 13 (manual) is run on the deployed instance against a real
implementation PR. The steps:

1. The status goes from `pending` to `success` and the label appears.
2. A push removes the label and puts `pending` on the new head.
3. A label added by hand from a second account is removed and gets one
   comment.

The steps and links are recorded in the last code PR. Criterion 14 (gate):
`pnpm install --frozen-lockfile && pnpm lint && pnpm test` green on every PR.

## Sequencing (repo `lhpaul/helm`, base `develop`)

1. **PR A: orchestrator, no change to review behaviour.**
   - The `approval` result field with its verdict mapping.
   - The `onReviewHead` and `onBeforeOwnPush` callbacks in the loop,
     `pushReviewerPatches` and the early-remediator push.
   - The shared prompt rule and the summary verdict wording.
   - Mergeable on its own: nothing reads the new field yet.
2. **PR B: API (the security-relevant PR, second independent reviewer).**
   - Approval store and service, `github-review.ts`.
   - Scheduler and job-store integration: `queuePass` and `startPass`
     calls, `dedupeKey`, deadline, abandonment, fencing, orphan handling.
   - The parser variants (`before` on synchronize, `pull_request_labeled`),
     the `synchronize` and `labeled` route changes, and the replay at job end.
   - The "Approval" line upsert in the summary comment.
   - The retry sweep, `review.loop.pass_timeout_sec` in the config schema,
     and the read endpoints.
3. **PR C: dashboard and docs.**
   - `ItemDetail` panel, `docs/review-labels.md`, `docs/local-dev.md`.
   - `AGENT.md` agent rules and the new merge condition (timing per O1).
   - The manual criterion 13 record.
4. **helm-knowledge (small PR):**
   - an ADR (next free number, ADR-049) recording the server-owned marker,
     the record as the gate and the status as a signal;
   - `operations/onboarding-product.md`: the token's commit-status
     permission and running the label script on the knowledge repo.

Each code PR carries its CHANGELOG fragment under `[Unreleased]`. #174's
code starts after PR B is merged.

## Stop conditions

Stop and ask the owner if:

- a loop exit cannot be mapped to a verdict without changing review
  behaviour (fan-out, remediation, stop rules or adjudication);
- the GitHub token on the deployed instance cannot write commit statuses
  and the fix needs a credential or permission change;
- the `synchronize` webhook can arrive for Helm's own push before
  `onBeforeOwnPush` is recorded. This would make Helm's own remediation
  supersede its own pass;
- abandonment or fencing needs a change to how non-review jobs run;
- an existing test has to change its expected behaviour, other than the
  summary wording planned above;
- a dependency is needed;
- the risk turns out high.

## Open decisions for the owner

- **O1 — Helm Dev merges between #175 and #174.** The spec makes the
  approval record Helm Dev's merge condition. PR C applies it as written.
  Before #174 ships, PRs that Helm Dev opens on `feature/*` or `fix/*`
  branches are not handled by Helm's loop, so they have no record. Helm Dev
  then cannot auto-merge them and escalates each merge to the owner.
  - **B (recommended, as the spec says).** Switch the condition in PR C
    and accept the escalations until #174 ships.
  - **C.** Hold PR C until #174's PR B is merged, so Helm Dev's PRs can get
    a record as soon as the condition switches. #175's mechanism (PR A and
    PR B) still ships first.
  - **A.** Keep `RESULT=clean` from the local reviewer until #174 ships.
    This needs an amendment to the spec, because the spec replaces that
    condition, so the plan does not take it.
- **O2 — Default pass timeout.** 10800 s (3 hours), overridable per product
  with `review.loop.pass_timeout_sec`. A shorter default abandons slow
  external reviews sooner. A longer one keeps a hung pass blocking the PR
  longer.
