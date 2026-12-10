# issue_174 — Implementation Plan

> **Status: draft.** Implements [specs/issue_174.md](../specs/issue_174.md)
> under [ADR-048](../decisions/048-ad-hoc-pr-review-item.md) (Accepted
> 2026-12-10). Nothing is implemented yet and no code PR exists in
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

- **From a label event:** on a `labeled` event for `helm:review`, Helm reads
  `latestLabelApplication`. It records a grant only if the latest
  application's actor equals the event `sender`, no `unlabeled` follows it,
  and `getPermission` returns write, maintain or admin. The grant stores
  `{ source: 'label', login, eventId, grantedAt }`. If the latest application
  belongs to someone else (a later re-add), this event grants nothing; that
  application gets its own event.
- **From the API**, per the spec's ordering:
  - Label absent: record the echo marker, add the label, then read
    `latestLabelApplication`. Bind only if the latest application's actor is
    `helmLogin()`, it was created after the request started, and no
    `unlabeled` follows. Otherwise fail closed: no grant, no pass, `409`
    (spec criterion 19, API race).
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
2. **Cleanup** (always, even for ended items):
   - remove `ready-for-human-review` if the head changed since the last
     clean pass, the label is absent or the PR is closed;
   - drop `queued` if the grant is no longer valid;
   - mark the item `ended` if the PR is closed;
   - on a read failure, still try to remove the ready label.
3. **Granting** (only with a valid grant on an open PR with the label):
   queue at most one pass at the current head. Queueing removes the ready
   label (spec "label lifecycle").
4. **Start** the queued pass if no job runs for the item.

Pass start and completion re-run the validity check. Completion adds the
ready label only if the spec's conditions all hold (current head equals the
reviewed head, nothing queued, no decision recorded after the pass started).
A completed pass's job ending triggers reconciliation, which starts the
queued follow-up (spec criteria 11 and 13). On API startup, a sweep runs
reconciliation for active review items with a `queued` pass, after
`reconcileOrphanedJobs`.

**Re-request at the same head.** Review passes use a dedupe key of
`<headSha>@<requestedAt>` instead of the bare SHA. That needs a new optional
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

- the PR title and body (marked as data, not instructions);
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
  merged keeps emitting `pull_request_merged`.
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

- `POST /api/reviews` `{ prUrl }` (operator token, ADR-045). It parses the
  URL with `parseGitHubRepoUrl`, runs eligibility, grants and reconciles as
  above, and returns the item and the queued head or a `4xx` with a reason.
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
| `review-items.test.ts` | Reconcile: granting vs cleanup, queue, follow-up, re-request, stale clean, cancel, end, startup sweep. Uses a fake GitHub client with scripted label events, permission responses and failures. | 1, 10–14, 16, 17, 20, 21 |
| `review-grants.test.ts` | Binding from label events and the API. The triage re-add ordering, the API race, delayed removal, permission revoked and failed lookups. | 2, 4, 12, 18, 19 |
| `webhooks.test.ts` (extended) | New event handling, delivery dedupe, eligibility refusals and comments, other labels, comment authority on review items. Unchanged impl-path behaviour. | 1–3, 22 |
| `webhook-parser.test.ts` (extended) | The three new variants; closed and merged unchanged. | 1, 16, 17 |
| `reviews-route.test.ts` | `POST /api/reviews` ordering and echo, `401` without token, `4xx` cases; the list route. | 4, 23 |
| `item-store.test.ts`, `item-service.test.ts`, `writeback-backfill.test.ts`, `sync.test.ts` (extended) | `createReviewItem`; no tracker calls; guards refuse review items. | 5 |
| `review-item-pass.test.ts` (orchestrator) | No push or remediation, adjudication without remediation, external pending, summary content, `superseded` on head mismatch, prompt `prContext`. | 6–9, 15 |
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
