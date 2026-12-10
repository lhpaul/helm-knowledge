# issue_174 — Specification

> **Status: ready.** Implements [ADR-048](../decisions/048-ad-hoc-pr-review-item.md)
> (Accepted 2026-12-10, decided by the owner: D1–D4 as recommended). Risk:
> **high** (new webhook trigger that runs agents on the Helm host, and
> opt-in remediation that pushes to a branch Helm did not create).

## Context

Helm's review loop ([ADR-036](../decisions/036-pr-review-loop-external-adapter.md)
to [ADR-044](../decisions/044-mechanical-review-scope-gates.md)) runs internal
reviewers in parallel, the configured external reviewer, the adjudicator, a
remediation pass, sticky-finding tracking and the stop rules with a lifetime
budget. It only runs for a Helm item that reached `code-review` from
`in-development` on a `helm/impl/<externalId>` branch.

Small fixes and improvements are often made outside the Helm workflow: on a
second development machine, on a hand-named branch, with no tracker item,
spec or plan. Their PRs get no Helm review (lhpaul/helm#174). Today an agent runs ADF's local
reviewer by hand (Helm `AGENT.md`, "Reviewer loop básico"), which needs the
reviewer CLIs and logins on whichever machine opened the PR.

ADF covers this case with a standalone reviewer loop (`/run-reviewer-loop`,
Protocol 93) that targets any open PR. This spec adds the equivalent to Helm.
It reuses the existing loop and adds a new way in. It does not port ADF's
implementation.

## Goal

From any machine that can label a GitHub PR, the owner can ask the running
Helm instance to review a PR in a registered product's code repo. The review
runs on the Helm host with that product's reviewers and review config. The
result is posted on the PR. Helm never merges.

## Behaviour

### Trigger

- Adding the label `helm:review` to an open PR requests a review. Helm acts on
  the `pull_request` webhook with `action: labeled`, which reaches the
  existing signed `POST /api/webhooks/github` route. No new public route and
  no operator token are needed on the requesting machine.
- A secondary trigger, `POST /api/reviews` with a PR URL behind the operator
  token ([ADR-045](../decisions/045-api-operator-auth.md)), does the same
  thing for the dashboard and scripts. The API runs the eligibility checks
  itself, records an operator grant for `helm:review` on the review item and
  queues the pass directly. Only then, if the label is absent, does it add
  the label (with Helm's own GitHub credentials), so both paths show the same
  state on the PR. Before adding the label, it records a pending marker
  (PR, label and time). The first `helm:review` `labeled` event for that PR
  whose sender is Helm's own GitHub login, arriving within 10 minutes, consumes
  the marker. Helm treats that event as its own echo: it is not
  permission-checked, creates no second grant and queues no pass. Any other
  `labeled` event is handled normally, including one from the same login
  with no matching marker.
- **Explicit requests.** Each explicit request queues one pass at the PR's
  current head, unless a pass for that head is already queued or running. An
  explicit request is a new `labeled` event (a re-delivery of the same
  webhook delivery does not count) or an API call. A request at a head that
  already has a completed pass runs a fresh pass, because reviewers are not
  deterministic and the owner asked again.
- Removing `helm:review` cancels a queued pass and stops further passes. A
  pass that is already running finishes its review and posts its result,
  but pushes nothing (see "Remediation guard").

### Eligibility (checked before any agent runs)

1. The base repository is a `code_repos` entry of a product in the instance's
   registry. Otherwise Helm ignores the event and logs one line (no PR
   comment, since the repo is not Helm's).
2. The PR is open and its head branch lives in the same repository as its
   base. Fork PRs are refused, because reviewers run agents against the
   checked-out head.
3. The requester is authorized (see "Authorization" below). Otherwise Helm
   comments once that the request was refused and removes the label.
4. The head branch does not start with `helm/`. That prefix is reserved for
   Helm's own branches (`helm/spec/*`, `helm/plan/*`, `helm/impl/*` and any
   future ones), which belong to Helm's workflow. Helm comments that the
   request is refused and does nothing else.
5. The head branch is not `release/*`, matching ADF's release exemption. Helm
   comments and does nothing else.

### Authorization

GitHub lets users with only the triage role add labels, so the presence of a
label never authorizes anything by itself.

- **Grants.** A `labeled` event for `helm:review` or `helm:review-fix` grants
  that permission only if its `sender` has write, maintain or admin permission
  on the repository, checked through the GitHub API when the event is
  handled. An API request grants `helm:review` as the operator. Helm stores
  each grant on the review item with the login and the time. A grant is
  separate per label, and the order in which the labels are added does not
  matter.
- **Refusal.** A `labeled` event whose sender lacks permission, or whose
  permission lookup fails, grants nothing. Helm comments once, removes that
  label and leaves any earlier grant untouched.
- **Revalidation.** Before every pass starts, including passes queued by a
  `synchronize` event, Helm re-checks the current permission of each stored
  grantee the pass depends on: the `helm:review` grant for any pass, plus the
  `helm:review-fix` grant if the pass would remediate. An operator grant is
  not re-checked through GitHub. If a check shows the permission was revoked,
  or the lookup fails, the pass does not run (fails closed). Helm clears that
  grant, removes the matching label and comments once. If only the
  remediation grant fails, the pass runs findings-only.
- **Removal.** Removing a label clears its grant. Re-adding it needs a new
  grant.
- Remediation runs only while `helm:review-fix` is present and has a valid
  grant.

### Review item

- Helm records one review item per PR, keyed by repo and PR number, with an
  `externalId` that satisfies `EXTERNAL_ID_REGEX` (for example
  `pr-<repo>-<number>`; the exact format is a plan decision). It is stored in
  the product's item store and visibly distinguished from tracked items.
- A review item has no tracker issue. Helm writes nothing to the issue
  tracker for it: no stage writeback ([ADR-033](../decisions/033-tracker-writeback.md))
  and no project item.
- It carries the same durable state as a tracked item where that applies:
  review-loop ledger ([ADR-042](../decisions/042-cumulative-review-loop-budget.md)),
  resolved product decisions, accepted findings
  (`helm:accept-finding`, [ADR-043](../decisions/043-sticky-fidelity-churn-controls.md))
  and usage records ([ADR-046](../decisions/046-usage-record-storage.md)).
- When the PR is merged or closed, the review item ends. Queued work is
  dropped, and it never moves to `merged`/`released` or triggers release
  logic.

### Review context

There is no spec or plan. Reviewers and the adjudicator receive:

- the PR title, body and diff against its base at the exact head SHA;
- the code repo's `REVIEW.md` and agent guidance, as today;
- the product's knowledge context that does not depend on an item:
  `strategy.md`, ADRs, `false-positives.md` and settled product decisions.

Spec- or plan-dependent checks, such as contract drift
([ADR-027](../decisions/027-contract-drift-validation.md)) and spec fidelity,
are skipped and reported as "not applicable: no spec" in the summary. They are
never reported as passed.

### Passes

- **Findings-only (default).** A pass runs the configured internal reviewers
  and external reviewer at the current head and adjudicates, then posts or
  updates the `helm:review-loop-summary` comment with the findings, their
  severity and the reviewed SHA. No commits are pushed.
- **New head.** While `helm:review` is on the PR, each new head
  (`pull_request` `synchronize`) queues one pass for the latest head only. A
  pass for an outdated head that is still queued is dropped. A pass that is
  running finishes, and its result is marked as belonging to the old SHA.
- **One pass at a time.** At most one pass runs per review item. Events that
  arrive while a pass runs leave at most one follow-up pass queued, for the
  latest head. When the running pass ends, that follow-up is dropped if the
  running pass already reviewed that head.
- **Helm's own pushes.** A remediation pass records every SHA it pushes on
  the review item before pushing. A `synchronize` event whose head is a SHA
  recorded by the running pass queues nothing, because that pass re-reviews
  its own push as part of the loop. Ledger updates come only from the
  running pass.
- **Remediation (opt-in, see D2).** With `helm:review-fix` also on the PR and
  a valid remediation grant (see "Authorization"), the loop runs as it does for tracked items: remediation pushes fix commits to
  the PR branch, then a re-review runs, under the same stop rules and
  budgets.
- **Remediation guard.** Immediately before dispatching each remediation
  step, and again immediately before each push, the running pass re-checks
  that `helm:review` and `helm:review-fix` are both still on the PR and that
  both grants are still valid (fresh permission lookup, failing closed). If
  either check fails, the pass pushes nothing, discards the unpushed
  remediation output and finishes as findings-only, saying why in the
  summary.
- **Budget.** The ADR-042 ledger applies unchanged. `cyclesTotal` counts
  completed remediation passes only, and `max_cycles`,
  `max_cycles_cumulative`, the no-progress rule and the post-exhaustion
  review probe behave as they do for tracked items. Findings-only passes run
  no remediation, so they never touch the ledger. Their cost is bounded
  instead by at most one pass per explicit request or new head, with
  superseded queued heads dropped.
- **Exhaustion.** When the lifetime budget or the no-progress rule escalates,
  Helm posts the `helm:review-loop-escalation` comment and stops dispatching
  remediation for the item. Later passes (new heads or explicit requests) run
  findings-only even if `helm:review-fix` is present, and say so in the
  summary. Removing and re-adding either label does not reset the ledger
  (D3). Only the operator reset defined in ADR-042 §7 does.

### Outcome

- **Label lifecycle.** Helm removes `ready-for-human-review` when a pass is
  queued for the PR, whether from a new head or from an explicit request at
  the same head. It adds the label only when a pass completes clean for the
  head that is current at completion.
- **Clean**, meaning no blocking findings at the current head: Helm adds
  `ready-for-human-review`, as defined in Helm's `docs/review-labels.md`.
- **Needs fixes:** Helm posts the summary with blocking findings, and
  `ready-for-human-review` stays off.
- **Unavailable**, when a reviewer times out, fails or has no evidence for the
  head: Helm says so in the summary and never reports clean.
- Helm never merges, approves or requests changes as a GitHub review.

## Decisions taken by the owner (2026-12-10)

- **D1 — Trigger labels.** `helm:review` requests a review and
  `helm:review-fix` allows remediation. Neither collides with the
  `helm:<stage>` labels Helm uses on Linear.
- **D2 — Remediation on ad-hoc PRs.** Findings-only by default. Remediation
  runs only while `helm:review-fix` is present. It pushes from the Helm host
  to a branch the owner may still be editing on another machine, so the owner
  pulls before continuing.
- **D3 — Budget on re-request.** Removing and re-adding `helm:review` or
  `helm:review-fix` does not reset the lifetime budget (same as ADR-042).
  Only the operator reset in ADR-042 §7 does. The budget counts remediation
  passes only, so after exhaustion the owner can still get findings-only
  reviews.
- **D4 — ADR.** [ADR-048](../decisions/048-ad-hoc-pr-review-item.md) records
  the review item kind and the label trust rule, and is accepted before the
  plan.

## Acceptance Criteria

Each criterion is covered by an automated test unless marked *manual*.

1. **Label trigger.** A signed `pull_request` `labeled` event adding
   `helm:review` to an eligible PR creates (or reuses) the review item and
   queues exactly one pass at the event's head SHA. Re-delivery of the same
   webhook delivery does not queue a second pass. Removing and re-adding the
   label at a head with a completed pass queues one fresh pass. A request
   while a pass for the same head is queued or running queues nothing.
2. **Eligibility.** Each case below queues no pass and runs no agent, with the
   stated visible effect:
   - repo not in the registry: ignored, logged, no comment;
   - fork head: comment, no pass;
   - `helm:review` sender without write permission (for example triage
     only), or permission lookup failure: comment, label removed, no pass
     (fails closed);
   - any head starting with `helm/` (including names other than
     `helm/spec/`, `helm/plan/` and `helm/impl/`): comment, no pass;
   - `release/*` head: comment, no pass;
   - closed PR: no pass.
3. **Other labels ignored.** `labeled` events for labels other than
   `helm:review` do not create items or queue passes. `helm:review-fix` only
   records or refuses a remediation grant (criterion 18).
4. **API trigger.** `POST /api/reviews` with a valid PR URL and the operator
   token records an operator grant and queues one pass at the current head
   (or none if one is queued or running for that head). It adds `helm:review`
   only if absent. The resulting `labeled` event from Helm's own login
   consumes the pending marker. It is not permission-checked, and it creates
   no second grant and no second pass, even when Helm's login is checked
   against a repository where it lacks write permission. A `labeled` event
   from the same login without a matching marker (for example after the
   marker expired) is handled as a normal request. Without the token it gets `401` (ADR-045). An invalid or ineligible
   URL gets `4xx` with a reason and creates nothing.
5. **No tracker writes.** Creating, reviewing and ending a review item makes
   no call to the issue-tracker adapter.
6. **Context.** The reviewer and adjudicator inputs contain the PR title,
   body, diff at the head SHA and the product knowledge context, and no spec
   or plan. Spec-dependent checks appear as "not applicable: no spec" in the
   summary.
7. **Findings-only.** Without `helm:review-fix`, a pass with blocking findings
   posts or updates the summary, pushes no commit and does not add
   `ready-for-human-review`.
8. **Clean.** A pass with zero blocking findings at the current head adds
   `ready-for-human-review`, and the summary names the reviewed SHA.
9. **New head.** A `synchronize` event removes `ready-for-human-review` and
   queues one pass for the new head. Two pushes in quick succession result in
   one pass for the latest head. A result for an older head never adds the
   label.
10. **Unavailable reviewer.** A reviewer timeout or missing head evidence
    yields an "unavailable" summary and never adds `ready-for-human-review`.
11. **Remediation opt-in** (D2). With `helm:review-fix`, the loop
    runs remediation and re-review under the existing stop rules. Without the
    label, the remediation specialist is never dispatched.
12. **Budget.** Findings-only passes leave the ADR-042 ledger unchanged.
    Completed remediation passes increment `cyclesTotal` exactly as for
    tracked items, and the post-exhaustion probe behaves as in ADR-042. After
    an escalation, later passes run no remediation even with
    `helm:review-fix`, and the summary says so. Removing and re-adding either
    label leaves `cyclesTotal` unchanged.
13. **Cancel.** Removing `helm:review` drops queued passes. A running pass
    completes and posts its result.
14. **End.** A `closed` event (merged or not) ends the item and drops queued
    passes. No `merged`/`released` transition or release logic runs for it.
15. **Accept finding.** `helm:accept-finding` on an ad-hoc PR records the
    acceptance on its review item, and the next pass honours it.
16. **Dashboard.** Review items are listed separately from tracked items (or
    clearly marked), with PR link, last reviewed SHA, outcome and usage.
17. **Labels exist.** `scripts/ensure-review-labels.sh` creates `helm:review`
    and `helm:review-fix` in addition to `ready-for-human-review`.
18. **Remediation grant.** A `helm:review-fix` label added by a sender
    without write permission (before or after `helm:review`), or with a
    failed lookup, is removed with a comment and never enables remediation.
    A pass on a PR with `helm:review-fix` but no valid grant dispatches no
    remediation specialist.
19. **Revalidation on new heads.** A `synchronize` pass re-checks the stored
    grantees. If the `helm:review` grantee was revoked, or the lookup fails,
    no pass runs, the grant is cleared, the label is removed and Helm
    comments. If only the remediation grantee fails, the pass runs
    findings-only.
20. **Same-head re-request.** On a PR whose current head has a clean pass
    and `ready-for-human-review`, an explicit request removes the label when
    the pass is queued. The label is re-added only if the new pass is clean,
    and stays off if it needs fixes or is unavailable.
21. **Remediation guard.** Removing either label, or revoking either
    grantee's permission (or a failing lookup), while a remediation pass runs
    results in no further push. The check runs before the next remediation
    dispatch and before the push. The pass finishes findings-only and says
    so in the summary.
22. **Own pushes.** A `synchronize` event for a SHA the running pass pushed
    queues no pass. A push by someone else during a running pass leaves
    exactly one follow-up pass queued for the latest head. Two passes never
    run concurrently for one review item, and the ledger is only written by
    the running pass.
23. *Manual.* From a machine other than the Helm host: push a branch, open a
    PR in a registered repo, add `helm:review`, and observe the summary
    comment for the head SHA posted by the running instance. Push a fix and
    observe a re-review of the new head. Record both in the implementation
    PR.
24. **Gate.** `pnpm install --frozen-lockfile && pnpm lint && pnpm test` is
    green.

## Rollout

- Run the label script on each registered code repo, and confirm the repo
  webhook delivers "Pull requests" events (already required for merge
  reconciliation).
- Update Helm `AGENT.md` ("Reviewer loop básico") to point at `helm:review`
  for out-of-workflow PRs. Keep the manual local-reviewer instructions as a
  fallback for when the instance is down.
- `docs/review-labels.md` documents the new labels. CHANGELOG `[Unreleased]`
  gets an Added entry.

## Out of Scope

- Merging, approving, or GitHub "request changes" reviews.
- PRs from forks and repos outside the registry.
- Creating or linking tracker issues for ad-hoc PRs, and promoting an ad-hoc
  PR into a tracked item.
- Running the review on the machine that opened the PR, or any client CLI.
- Porting ADF's `pr-review-loop.sh`, its multi-phase draft/ready reviewer
  lists, or its CI loop. CI status is reported as already shown on GitHub,
  not driven by Helm.
- Changes to the review loop for tracked items.
