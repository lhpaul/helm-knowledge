# issue_174 — Implementation Plan

> **Status: ready.** Implements [specs/issue_174.md](../specs/issue_174.md)
> under [ADR-048](../decisions/048-ad-hoc-pr-review-item.md) (Accepted
> 2026-12-10). Approved by the owner on 2026-12-10 after review (see the
> PR's review disposition). Nothing is implemented yet and no code PR exists in
> `lhpaul/helm`. Code references are to `lhpaul/helm` `develop` as read on
> 2026-12-10.

## Risk and deployment impact

- **Estimated risk: medium**, as in the spec. The change adds a
  webhook-triggered path that runs agents on the Helm host, a new
  authorization check, and a second item kind. It touches the webhook route,
  the item store and the review-loop entry points. Tracked items keep their
  behaviour: every change to shared code is behind an option whose default
  is today's behaviour, and the existing tests must stay green unchanged.
- **Security-relevant parts** are the grant check and binding, the fork and
  `helm/` refusals, and the guarantee that nothing pushes. The code PR that
  carries them gets a second independent reviewer (the repo guidance calls
  for one on security boundaries).
- **Data migration: none.** Existing item files have no `kind` and are read
  as tracked items. Review items are new files.
- **New dependencies: none.**
- **Configuration on a deployed instance:** none in `product.yaml` or the
  environment. The operator runs the label script on each registered code
  repo and confirms the repo webhook sends "Pull requests" events (already
  needed for merge reconciliation; `labeled`, `unlabeled` and `closed` are
  actions of that same event).
- **Workflows and deploy:** no change to `.github/workflows` or deploy.
- **Rollback:** revert the code PRs. Leftover review-item files are inert
  once the code that reads them is gone; the `helm:review` label stays on
  PRs and does nothing.

## What the current code gives and lacks

Facts that shape the design (file references in `lhpaul/helm`):

1. **Webhooks resolve a single product.** Every GitHub webhook branch uses
   `getProductConfig()`; there is no repo-to-product lookup
   (`apps/api/src/routes/webhooks.ts`, `services/index.ts`). The registry
   (`getProductRegistry()`) is only looked up by slug.
2. **PR-to-item mapping is branch-based only.** `parseArtifactBranch`
   (`packages/shared/src/spec-branch.ts`) maps `helm/{spec,plan,impl}/<id>`;
   anything else is ignored. The parser turns `labeled`, `unlabeled` and
   closed-unmerged PRs into `unknown`, and `synchronize` on a non-Helm branch
   is silently acknowledged.
3. **No webhook delivery dedupe.** `X-GitHub-Delivery` is never read.
4. **No label or issue-events client.** Only `authorHasWriteAccess`
   (`apps/api/src/services/github-pr.ts`, collaborator permission; accepts
   write, maintain, admin) exists, and it always targets the primary code
   repo, not the event's repo.
5. **The review loop pushes outside remediation.** For the code reviewer,
   `handleReviewerResult` always calls `pushReviewerPatches`
   (`packages/orchestrator/src/specialists/reviewer-fanout.ts`); there is no
   flag to turn it off.
6. **Adjudication only runs inside remediation.** `runAdjudicationPass` is
   private and reached only through `runRemediationPass`
   (`review-loop/code-review-loop.ts`).
7. **Branch and PR lookups assume `helm/impl/<id>`.** `findCodePRUrl`,
   workspace defaults, prompt text and the outbox replay all do. Workspace
   provisioning clones a branch tip, not a given SHA.
8. **Prompts lack PR context.** Reviewers and the adjudicator get no PR
   title or body, no `REVIEW.md` and no `strategy.md`. Without a spec, the
   test reviewer caps every finding at LOW/INFO because it can't tie it to
   an acceptance criterion.
9. **The summary comment is conditional.** `helm:review-loop-summary` is
   only posted when an external reviewer ran with advisories.
10. **Item creation writes back to the tracker** via `createItem`
    (`services/item-service.ts`); `ItemStore.create` itself does not.
11. **Jobs:** one running job per `(productSlug, externalId)`, and
    `createJobIfNoRunning` treats the same `targetRevision` in `running` or
    `done` as a duplicate (`services/job-store.ts`). Usage records are
    stored per job.
12. **Comment authority** (accept-finding and product decisions) requires
    the primary code repo and a `helm/impl/*` head
    (`webhooks.ts`, product decision and `handleAcceptFindingComment`), and
    re-dispatches only when the item is in `code-review`.
13. **Dashboard:** the Kanban groups items by `currentStage` and only shows
    enabled stages; the web `ItemState` type has no kind.

## Design

### Review item model

- `ItemState` gains `kind?: 'tracked' | 'review'` (absent means tracked) and,
  for review items, a `review` block: `owner`, `repo`, `prNumber`, `prUrl`,
  `status: 'active' | 'ended'`, `grant` (below), `queued` (at most one
  pending pass request: `requestedAt`, `reason`), `lastPass` (`headSha`,
  `startedAt`, `completedAt`, `outcome`), and `handledDeliveries` (the last
  50 `X-GitHub-Delivery` ids).
- **externalId:** `pr.<owner>.<repo>.<number>`, lowercased, validated with
  `EXTERNAL_ID_REGEX`. Tracker ids (`issue_N`, Linear `ABC-12`) contain no
  dots, so they cannot collide. Lookup by `(owner, repo, number)` is a direct
  file read.
- **Creation** goes through a new `ItemStore.createReviewItem()` that writes
  the file directly with `currentStage: 'code-review'` and a creation event
  `triggeredBy: 'webhook:review-label'` or `'api:reviews'`. It never calls
  `createItem`, so there is no tracker writeback. A review item never
  transitions.
- **Guards** (defensive, each with a test): `writebackStage`, the writeback
  backfill and tracker sync skip `kind: 'review'`. These refuse review items
  with `409` and a reason: `scheduleItemDispatch`, the transition, rollback
  and merge-reconciliation routes, and the release promotion. Every path that
  re-dispatches a tracked item in `code-review` checks `kind` first and sends
  review items to the review-item service instead.

### Product and repo resolution

A new `findProductByCodeRepo(owner, repo)` over `getProductRegistry()`
returns the product whose `code_repos` contains the repo (case-insensitive,
via `parseGitHubRepoUrl`). No match means ignore and log one line. A repo in
two products is refused and logged (configuration error). The review path
uses this product and **the PR's own repo** for every GitHub call, never
`code_repos[0]` or the primary repo. Tracked-item paths are unchanged.

### GitHub helpers (new `apps/api/src/services/github-review.ts`)

- `getPermission(owner, repo, login)`: generalizes `authorHasWriteAccess` to
  a given repo. The existing helper becomes a wrapper with the same
  behaviour.
- `getPullRequestState(owner, repo, n)`: open/closed, head SHA, head repo
  full name, labels. Reuses `resolveCurrentPullRequestState` where it fits.
- `addLabel` / `removeLabel` (removing an absent label is success).
- `latestLabelApplication(owner, repo, n, label)`: reads
  `GET /repos/{o}/{r}/issues/{n}/events` (`per_page=100`, following `Link`
  to the last page) and returns the most recent `labeled` event for the
  label, as `{ eventId, actor, createdAt }`. It also says whether an
  `unlabeled` event came after it. This is the binding source the spec
  leaves to the plan.
- `helmLogin()`: the token's own login (`GET /user`), cached per process.
- Every helper throws a typed error on a non-OK response. Callers follow the
  state rule: no granting action on error, cleanup where still possible.

### Grants and binding

- **From a label event.** The `labeled` webhook payload does not carry the
  issue-event id, so Helm cannot tell reliably which application produced a
  given delivery. The plan does not try to. A `labeled` event for
  `helm:review` only triggers an evaluation of the **latest application** on
  the PR:
  1. Read `latestLabelApplication`. If an `unlabeled` event follows it, there
     is no current application and nothing is granted.
  2. If a grant is already bound to that application's `eventId`, do
     nothing more: no new grant and no new request. This makes a delayed
     older event and the newer event that both map to one application
     produce a single pass. That includes the case where the same authorized
     user removes and re-adds the label.
  3. Otherwise check the latest application's **actor** with `getPermission`
     (write, maintain or admin). Grant only then, bound to that `eventId`:
     `{ source: 'label', login: actor, eventId, grantedAt }`. A triage-only
     actor gets the refusal comment and the label is removed (spec criterion
     2).

  The grant is attributed to the application's actor, not to the delivery's
  `sender`, as the spec's "Bound to one label application" now states.
  An event from one actor can never authorize an application by an actor
  without write permission (spec criterion 18). If authorized users A and B
  both add the label and A's event arrives late, the grant goes to B's
  application, which B was entitled to make anyway.
- **From the API**, per the spec's ordering:
  - Label absent: the whole sequence runs under the item lock, so two API
    calls for one PR never interleave. Record the echo marker, add the
    label, then read the label's issue events.
  - Bind only if, since the call started, there is **exactly one**
    `labeled` event for `helm:review`, its actor is `helmLogin()`, and no
    `unlabeled` event follows it.
  - Anything else is ambiguous, for example a person using the same login
    who removed and re-added the label during the call. In that case it
    fails closed: no grant, no pass, `409` (spec criterion 19, API race).
  - Label present: bind to the latest application observed at request time.
  - The grant stores `{ source: 'operator', eventId, grantedAt }`.
- **Validity check**, before any granting action: the PR is open, the label
  is present, the item is active, `latestLabelApplication().eventId` equals
  the bound `eventId`, and for label grants the login still has write
  permission. An operator grant skips the permission re-check.
- **`unlabeled` and other cleanup triggers** never clear a grant directly.
  They run reconciliation, which clears the grant only if the check above
  fails now. A delayed removal for an older application therefore leaves a
  newer valid grant alone (spec criterion 19, delayed removal).

### Review-item service (new `apps/api/src/services/review-items.ts`)

One entry point, `reconcileReviewItem(product, owner, repo, n, trigger)`,
called for every relevant event and API request. It runs under the item
lock and implements the spec's state rule:

1. Read the PR state and the item.
2. **Cleanup** (always, even for ended items, whatever the trigger):
   - remove `ready-for-human-review` if the head or base changed since the
     last clean pass, the label is absent or the PR is closed;
   - **label absent or PR closed**: clear the grant and drop `queued`,
     whichever application was bound (spec criteria 16 and 17);
   - **revalidation failure**: if the bound application is no longer the
     latest, drop `queued` and clear the grant. If the grantee's permission
     was revoked, or its lookup fails, also remove `helm:review` and comment
     once (an idempotent comment keyed by the grant's `eventId`), as in spec
     criterion 12. An operator grant skips the permission part;
   - mark the item `ended` if the PR is closed;
   - on a read failure, still try to remove the ready label.
3. **Granting** (only with a valid grant on an open PR with the label, and
   only for the request triggers listed below): record the request and
   queue a pass at the current head. Queueing removes the ready label (spec
   "label lifecycle").
4. **Start** the queued pass if no job runs for the item.

**What creates work.** Only these triggers create a request. Each carries a
request key, and the item keeps the keys it has already served
(`servedRequestKeys`, last 100). A trigger whose key was served creates
nothing.

| Trigger | Request key |
| --- | --- |
| A new grant on a label application | `label:<eventId>` |
| An API call | `api:<uuid>`, generated per call |
| A range change while granted: the current head SHA or base SHA differs from the item's `lastSeenRange` (`synchronize`, `edited` with a base change, or found during reconciliation) | `range:<base>..<head>#<seq>`, where `seq` increments on every range change |
| A recorded product decision or accepted finding | `decision:<id>` |

`lastSeenRange` (base SHA and head SHA) is updated on every reconciliation
that reads the PR, even without a grant. Repeated deliveries for the same
range find no change and create nothing. A return to an earlier commit (A,
then B, then A) is a change, so it gets a new `seq` and a pass. So is
re-targeting the PR to another base at the same head. The parser emits
`pull_request` `edited` events that change the base as
`pull_request_synchronized`, so they reach reconciliation.

**Suppression for an in-flight head.** An explicit request (label
application or API call) whose current head already has a queued or running
pass creates nothing, and its key is recorded as served. The spec requires
this. A decision or accepted finding is the exception:

- if a pass for the same head is **running** and started before the decision
  was recorded, the decision still queues a follow-up;
- if a pass for the same head is only **queued**, the decision is absorbed,
  because that pass will read it when it starts.

These triggers only clean up and start an already queued request. They never
create one: `unlabeled`, `closed`, merge, job completion, the startup sweep,
a refused event, and any reconciliation whose key was already served.

The queue has one slot. A newer request replaces an older queued one, and
both keys count as served when the pass that replaced them runs. A completed
pass therefore cannot queue another by itself. Work stays bounded at one
pass per label application, API call, new head or decision, as the spec
requires.

Pass start and completion re-run the validity check. Completion adds the
ready label only if the spec's conditions all hold (current head equals the
reviewed head, nothing queued, no decision recorded after the pass started).
A completed pass's job ending triggers reconciliation, which starts the
queued follow-up (spec criteria 11 and 13). On API startup, a sweep runs
reconciliation for active review items with a `queued` pass, after
`reconcileOrphanedJobs`.

**Re-request at the same head.** Review passes use the request key as the
job dedupe key, for example `<headSha>@label:<eventId>`, instead of the bare
SHA. That needs a new optional
`dedupeKey` argument to `createJobIfNoRunning`, defaulting to
`targetRevision` so tracked items are unchanged. The running lock still
serializes passes per item (spec criteria 1, 11 and 14).

### Findings-only pass (orchestrator)

A new exported `runReviewItemPass(params)` in
`packages/orchestrator/src/review-loop/review-item-pass.ts`, built from
existing pieces with no behaviour change for tracked items:

- **No push:** `fanoutReviewers` and `handleReviewerResult` gain
  `pushPatches?: boolean` (default `true`). The review-item pass sets it to
  `false`. A test spy asserts that `pushReviewerPatches`, the remediation
  specialist and `runGit push` are never called (spec criterion 7).
- **Base and diff:** at pass start Helm reads the PR's `base.ref` and
  `base.sha` with the head SHA, and passes them to the pass. The workspace
  fetches the base commit (`git fetch --depth=<n> origin <base.sha>`,
  deepening until a merge base exists or failing the pass as `unavailable`).
  The reviewer and adjudicator prompts name the exact range
  `<base.sha>...<head.sha>` and the base ref, and the instruction "diff
  against `origin/<default>`" is replaced for review items only. A PR whose
  base changes during the pass (a re-target) is handled like a head change:
  the pass ends `superseded`.
- **Workspace:** the review-item pass passes the PR's `branchName` and repo,
  and after cloning checks that `HEAD` equals the target SHA. If it doesn't
  (a push landed in between), the pass ends `superseded`: no summary verdict
  and no label, and reconciliation queues the newer head.
- **Adjudication without remediation:** extract `runAdjudicationPass` into an
  exported `adjudicateFindings(...)` that `runRemediationPass` also calls
  (pure refactor, covered by the existing loop tests). The review-item pass
  calls it when there are blockers and adjudication is enabled. A
  `HUMAN_REQUIRED` result becomes the product-decision comment as today.
- **External reviewer:** run once through `runExternalReviewWithStopRule`
  with its built-in waits, without deferral intents or outbox entries. A
  result still pending when the waits run out makes the outcome
  `unavailable` (spec criterion 15).
- **Summary:** always upsert `helm:review-loop-summary` with the reviewed
  SHA, an outcome of `clean`, `needs_fixes`, `unavailable` or `superseded`,
  the blocking findings and the line "Spec-dependent checks: not applicable
  (no spec)". The three per-reviewer comments stay as today.
- **No ledger, no transitions:** the pass takes no `transition` callback and
  never writes `reviewLoopLedger`.

### Prompt context for review items

The review-item pass adds an optional `prContext` to the reviewer and
adjudicator params. Tracked items pass none, so their prompts are
unchanged. It contains:

- the PR title and body (marked as data, not instructions), and the base
  ref, base SHA and head SHA that define the diff;
- an instruction to read `REVIEW.md` alongside the existing AGENT.md,
  CLAUDE.md and README.md;
- `strategy.md` and an index of ADR titles and statuses from the knowledge
  repo, fetched with the existing raw-fetch helper and size-capped (fetch
  failure: the pass notes "knowledge context unavailable" and continues);
- for the test reviewer, a replacement for "tie to an acceptance criterion":
  tie findings to behaviour the PR description or diff states. Without it,
  test findings could never block.

The false-positives catalog and settled decisions keep their current paths
(post-hoc demotion and the adjudicator block). With no spec, `fetchSpecForPlan`
is not called for review items, so its error handling is never reached
(spec criterion 6).

### Webhook changes

- **Parser:** new `NormalizedEvent` variants `pull_request_labeled` and
  `pull_request_unlabeled` (label name, sender, base and head repo, PR
  number) and `pull_request_closed` (closed and not merged). Closed and
  merged keeps emitting `pull_request_merged`. An `edited` event whose
  `changes.base` is set emits `pull_request_synchronized` for non-`helm/`
  branches, so a re-target reaches reconciliation. Other `edited` events
  stay `unknown`.
- **Route:**
  - Read `X-GitHub-Delivery`, and skip a delivery already in the item's
    `handledDeliveries` (spec criterion 1).
  - `labeled` with `helm:review` runs the eligibility checks: product found,
    same-repo head, not `helm/` or `release/*`, PR open. Then the grant
    check, then `reconcileReviewItem`. Refusals comment once and remove the
    label where the spec says so; the API echo is consumed per the spec.
  - `labeled` with any other label is ignored (spec criterion 3).
  - `unlabeled` (with `helm:review`), `synchronize` on a non-`helm/` branch,
    `pull_request_closed`, and `pull_request_merged` on a non-artifact branch
    run `reconcileReviewItem` if a review item exists. The merge
    reconciliation for artifact branches is unchanged.
- **Comment authority** (ADR-048 scoped change): in the product-decision
  and accept-finding handlers, an open PR with an **active review item**
  passes the head-ref check in place of `helm/impl/*`. Its repo and write
  check use the PR's repo through `getPermission`. Re-dispatch goes through
  `reconcileReviewItem` with reason `decision`. The `helm/impl/*` path is
  unchanged.

### API and dashboard

- `POST /api/reviews` `{ prUrl }` (operator token, ADR-045). The body is
  parsed with a Zod `.strict()` schema.
  - A new `parsePullRequestUrl` accepts only
    `https://github.com/<owner>/<repo>/pull/<number>`, with an optional
    trailing slash and nothing else (no query, fragment or extra segments).
  - Owner, repo and number are validated: `owner` against
    `[A-Za-z0-9-]{1,39}`, `repo` against `[A-Za-z0-9._-]{1,100}` but not `.`
    or `..`, and `number` as a positive integer below 2^31 with no leading
    zero.
  - Anything else gets `400` with a reason. `parseGitHubRepoUrl` is not used
    for this.
  - Helm then confirms through the API that the PR exists in that repo
    (`404` if not), runs eligibility, grants and reconciles as above, and
    returns the item and the queued head, or a `4xx` with a reason.
- `GET /api/products/:slug/reviews` lists review items with the PR link,
  last reviewed SHA, outcome and usage (aggregated from the item's jobs, as
  the per-item usage route does).
- `GET /api/products/:slug/items` excludes review items by default
  (`?kind=all` includes them).
- Web: a "Reviews" view per product (a tab next to the Kanban) and a review
  detail page (summary of passes, link to the PR). The Kanban filters out
  `kind: 'review'`. The web `ItemState` type gains `kind` and `review`.

### Labels and docs

- `scripts/ensure-review-labels.sh`: add `helm:review` to
  `REQUIRED_LABELS`.
- helm `AGENT.md` ("Reviewer loop básico"): point to `helm:review` and keep
  the manual reviewer as a fallback.
- `docs/review-labels.md`: the new label and who may apply it.
- `docs/local-dev.md`: `POST /api/reviews` and `GET .../reviews`.
- `CHANGELOG.md` `[Unreleased]`: Added.
- helm-knowledge (separate small PR): `operations/onboarding-product.md`
  notes that `labeled`, `unlabeled` and `closed` arrive on the existing
  "Pull requests" subscription, and to run the label script.

## Tests (mapped to spec acceptance criteria)

| Test file | What it covers | Criteria |
| --- | --- | --- |
| `review-items.test.ts` | Reconcile: granting vs cleanup, request keys, queue, follow-up, re-request, stale clean, cancel, end, startup sweep. Job completion, a delayed `unlabeled` and the startup sweep queue nothing on their own. Removing the label or closing the PR clears the grant and drops queued work. A base re-target at the same head removes the ready label and queues one pass. Repeated deliveries for one head create one pass, and A → B → A creates three. An API call or a label re-add while a pass for the current head is queued or running creates nothing. A decision during a running same-head pass creates one follow-up, and during a queued one creates none. Uses a fake GitHub client with scripted label events, permission responses and failures. | 1, 10–14, 16, 17, 20, 21 |
| `review-grants.test.ts` | Binding from label events and the API. The triage re-add ordering, a same-actor remove and re-add with a delayed older event (one grant, one pass), two authorized actors with a delayed event (one grant, credited to the latest actor), the API race including a same-login remove and re-add during the call (fails closed), delayed removal. Permission revoked and failed lookups clear the grant, remove the label and comment once. | 2, 4, 12, 18, 19 |
| `webhooks.test.ts` (extended) | New event handling, delivery dedupe, eligibility refusals and comments, other labels, comment authority on review items. Unchanged impl-path behaviour. | 1–3, 22 |
| `webhook-parser.test.ts` (extended) | The three new variants; closed and merged unchanged. | 1, 16, 17 |
| `reviews-route.test.ts` | `POST /api/reviews` ordering and echo, `401` without token, `4xx` cases; the list route. `parsePullRequestUrl` table: valid URL, trailing slash, other host, `http`, extra segments, query, fragment, `issues` instead of `pull`, zero, leading zero, huge number, invalid owner and repo, `.` and `..`. | 4, 23 |
| `item-store.test.ts`, `item-service.test.ts`, `writeback-backfill.test.ts`, `sync.test.ts` (extended) | `createReviewItem`; no tracker calls; guards refuse review items. | 5 |
| `review-item-pass.test.ts` (orchestrator) | No push or remediation, adjudication without remediation, external pending, summary content, `superseded` on head or base change. The prompts carry `prContext` with the `base.sha...head.sha` range, the base is fetched for a shallow clone, and a missing merge base is `unavailable`. | 6–9, 15 |
| `reviewer-fanout.test.ts`, `code-review-loop.test.ts` | Unchanged results with defaults (`pushPatches` true); the `adjudicateFindings` refactor is behaviour-neutral. | Regression |
| Web component tests (existing pattern) | Reviews view, and Kanban excludes review items. | 23 |
| `ensure-review-labels.sh` | Dry-run lists `helm:review`. | 24 |

The manual criterion 25 is run on the deployed instance from the second
machine and recorded in the last code PR. The gate (criterion 26):
`pnpm install --frozen-lockfile && pnpm lint && pnpm test`.

## Sequencing (repo `lhpaul/helm`, base `develop`)

1. **PR A: orchestrator, no behaviour change for tracked items.**
   - Adds `pushPatches`, the `adjudicateFindings` extraction, `prContext`,
     the head check option and `runReviewItemPass` with its tests.
   - Mergeable on its own, since nothing calls the new pass yet.
2. **PR B: API.**
   - Review-item model and store, GitHub helpers, grants and binding, the
     review-item service, parser and route changes, comment authority,
     `POST /api/reviews`, the list route, guards and the startup sweep.
   - The security-relevant PR: second independent reviewer.
3. **PR C: dashboard, label script and docs** (helm), plus the small
   helm-knowledge operations PR.

Each PR carries its CHANGELOG fragment under `[Unreleased]`. Usage per pass
is recorded through the job's `UsageRecordingRuntime` with stage `review`,
as for `reviewer-fanout` today.

## Stop conditions

Stop and ask the owner if:

- the issue-events API can't identify the latest label application reliably
  (missing event ids, ordering not guaranteed, or a page limit that hides
  recent events);
- making a pass findings-only needs a change to tracked-item behaviour
  beyond the default-preserving options above;
- a dependency is needed;
- the multi-product lookup conflicts with how an instance is deployed
  (for example two products sharing a code repo);
- an existing test has to change its expected behaviour;
- the risk turns out high.
