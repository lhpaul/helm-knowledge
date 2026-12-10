# issue_174 — Specification

> **Status: ready.** Implements [ADR-048](../decisions/048-ad-hoc-pr-review-item.md)
> (Accepted 2026-12-10, decided by the owner). Scope is findings-only: Helm
> reviews and comments but never pushes to the PR. Automatic fixes on these
> PRs were cut from this item on 2026-12-10 and are a follow-up. Risk:
> **medium** (new webhook trigger that runs agents on the Helm host).

## Context

Helm's review loop ([ADR-036](../decisions/036-pr-review-loop-external-adapter.md)
to [ADR-044](../decisions/044-mechanical-review-scope-gates.md)) runs internal
reviewers in parallel, the configured external reviewer and the adjudicator,
plus remediation, sticky-finding tracking and stop rules. It only runs for a
Helm item that reached `code-review` from `in-development` on a
`helm/impl/<externalId>` branch.

Small fixes and improvements are often made outside the Helm workflow: on a
second development machine, on a hand-named branch, with no tracker item,
spec or plan. Their PRs get no Helm review (lhpaul/helm#174). Today an agent
runs ADF's local reviewer by hand (Helm `AGENT.md`, "Reviewer loop básico"),
which needs the reviewer CLIs and logins on whichever machine opened the PR.

ADF covers this case with a standalone reviewer loop (`/run-reviewer-loop`,
Protocol 93) that targets any open PR. This spec adds the review half of that
to Helm. It reuses Helm's reviewers and adjudicator through a new way in, and
does not port ADF's implementation.

## Goal

From any machine that can label a GitHub PR, the owner can ask the running
Helm instance to review a PR in a registered product's code repo. The review
runs on the Helm host with that product's reviewers and review config. The
result is posted on the PR. Helm never pushes to the PR and never merges.

## Behaviour

### State rule: events trigger, current state decides

GitHub can deliver webhook events late, more than once or out of order. Helm
therefore uses events only as triggers and never as state. Before each action
below, Helm reads the current state fresh from the GitHub API (PR open or
closed, current head SHA, whether `helm:review` is present) and from the
review item (active or ended, grant valid, queued passes, latest decision).
Actions fall into two kinds, treated differently:

- **Granting actions** are queueing a pass, starting a pass and adding
  `ready-for-human-review`. Helm takes one only if the current state allows
  it: PR open, `helm:review` present, item active, and a valid grant bound
  to the latest application. A request (label event, API call or decision)
  queues a pass at the PR's current head at handling time, never at the SHA
  in the event payload. An event that finds the item ended, the label absent
  or the PR closed takes no granting action. If the read fails, Helm takes
  none (fails closed).
- **Cleanup actions** are removing `ready-for-human-review`, dropping queued
  passes and clearing a grant that is no longer valid. Helm takes them
  whenever the current state calls for them, whatever triggered the read,
  including for ended items. Cleanup is reconciled to the current state, not
  to the event: Helm drops a queued pass because `helm:review` is absent now
  or the grant is invalid now, not because a removal event arrived. A
  delayed event for an older application therefore cannot undo a newer,
  valid request. If the read fails, Helm still removes
  `ready-for-human-review` when it can, because removing it is always safe.

### Trigger

- Adding the label `helm:review` to an open PR requests a review. Helm acts on
  the `pull_request` webhook with `action: labeled`, which reaches the
  existing signed `POST /api/webhooks/github` route. No new public route and
  no operator token are needed on the requesting machine.
- A secondary trigger, `POST /api/reviews` with a PR URL behind the operator
  token ([ADR-045](../decisions/045-api-operator-auth.md)), does the same for
  the dashboard and scripts. In this order, the API:
  1. runs the eligibility checks itself;
  2. if `helm:review` is absent, records the echo marker (see "API echo")
     and adds the label with Helm's own GitHub credentials;
  3. records an operator grant on the review item, bound to the label
     application that is now the latest (see "Authorization");
  4. queues the pass at the current head, under the state rule.

  If adding the label fails, the API records no grant, queues nothing and
  returns an error. The label is therefore present before any pass is
  queued, so the state rule holds for both paths.
- **API echo.** Before adding the label, the API records a marker
  (PR, label and time). The first `helm:review` `labeled` event for that PR
  whose sender is Helm's own GitHub login and that arrives within 10 minutes
  consumes the marker. Helm treats that event as its own echo: it is not
  permission-checked, records no second grant and queues no pass. Any other
  `labeled` event is handled normally, including one from the same login
  with no matching marker.
- **Explicit requests.** An explicit request is a new `labeled` event (a
  re-delivery of the same webhook delivery does not count) or an API call.
  Each one queues one pass at the PR's current head, unless a pass for that
  head is already queued or running. A request at a head that already has a
  completed pass runs a fresh pass, because reviewers are not deterministic
  and the owner asked again.
- Removing `helm:review` clears the grant, removes `ready-for-human-review`,
  cancels a queued pass and stops further passes. A pass that is already
  running finishes and posts its result, but does not add the ready label.

### Eligibility (checked before any agent runs)

1. The base repository is a `code_repos` entry of a product in the instance's
   registry. Otherwise Helm ignores the event and logs one line (no PR
   comment, since the repo is not Helm's).
2. The PR is open and its head branch lives in the same repository as its
   base. Fork PRs are refused, because reviewers run agents against the
   checked-out head.
3. The request has a valid grant (see "Authorization"). Otherwise Helm
   comments once that the request was refused and removes the label.
4. The head branch does not start with `helm/`. That prefix is reserved for
   Helm's own branches (`helm/spec/*`, `helm/plan/*`, `helm/impl/*` and any
   future ones), which belong to Helm's workflow. Helm comments that the
   request is refused and does nothing else.
5. The head branch is not `release/*`, matching ADF's release exemption. Helm
   comments and does nothing else.

### Authorization

GitHub lets users with only the triage role add labels, so the presence of the
label never authorizes anything by itself.

- **Grant.** A `helm:review` `labeled` event triggers an evaluation of the
  latest `helm:review` application on the PR. A review is granted only if
  that application's actor (the user who added the label) has write,
  maintain or admin permission on the repository, checked through the GitHub
  API when the event is handled. The webhook delivery does not identify which
  application produced it, so Helm never relies on the delivery's `sender`
  to attribute one. An API request grants as
  the operator. Helm stores the grant on the review item with the login and
  the time.
- **Bound to one label application.** A grant is valid only for the
  `helm:review` application it came from. A label grant is bound to the
  latest application at the time it is evaluated and credited to that
  application's actor. One application yields at most one grant and one
  request, however many deliveries refer to it. An API grant is bound to the
  application the API created or observed (see "Trigger"). Under the state rule, before queueing or starting a pass and
  before adding the ready label, Helm confirms from GitHub that the latest
  `helm:review` application on the PR is the bound one. If the label was
  removed and re-added since, by anyone, the old grant is invalid. A later
  application is granted only on its own actor's permission, so a delayed
  event can never authorize an application by an actor without write
  permission. How
  applications are identified and read from GitHub (for example the PR's
  issue events) is a plan decision; if that read fails, Helm takes no
  granting action.
- **Plan requirements for binding.** The plan must define the binding
  mechanism and show it handles at least these orderings, each with a test:
  - **API race.** Between the API adding the label and recording its grant,
    a triage-only user removes and re-adds it. The API's grant must bind only
    to the application it created, or that it observed when the label was
    already present, and must fail closed if the latest application has
    changed. It must never bind to an application it did not create or
    observe.
  - **Delayed removal.** An `unlabeled` event for an older application
    arrives after a newer authorized application. It must not clear the
    newer grant or drop its work. Cleanup follows the current state, per the
    state rule.
- **Refusal.** If the latest application's actor lacks permission, or the
  permission lookup fails, nothing is granted. Helm comments once and removes the
  label.
- **Revalidation.** Before every pass starts, including passes queued by a
  `synchronize` event, Helm re-checks the stored grantee's current
  permission. An operator grant is not re-checked through GitHub. If the
  permission was revoked, or the lookup fails, the pass does not run (fails
  closed): Helm clears the grant, removes the label and comments once.

### Review item

- Helm records one review item per PR, keyed by repo and PR number, with an
  `externalId` that satisfies `EXTERNAL_ID_REGEX` (for example
  `pr-<repo>-<number>`; the exact format is a plan decision). It is stored in
  the product's item store and visibly distinguished from tracked items.
- A review item has no tracker issue. Helm writes nothing to the issue
  tracker for it: no stage writeback ([ADR-033](../decisions/033-tracker-writeback.md))
  and no project item.
- It stores its grant, resolved product decisions, accepted findings and
  usage records ([ADR-046](../decisions/046-usage-record-storage.md)). It
  has no remediation, so the ADR-042 ledger is never written for it.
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

- **What a pass does.** A pass runs the configured internal reviewers and
  external reviewer at the current head and adjudicates. It then posts or
  updates the `helm:review-loop-summary` comment with the findings, their
  severity and the reviewed SHA. The remediation specialist is never
  dispatched, and Helm never pushes to the PR branch.
- **New head.** While `helm:review` is on the PR with a valid grant, each new
  head (`pull_request` `synchronize`) queues one pass for that head.
- **One pass at a time.** At most one pass runs per review item. Events that
  arrive while a pass runs leave at most one follow-up pass queued, for the
  latest head; a queued pass for an older head is dropped. A pass reviews a
  head with a given set of recorded decisions and accepted findings. When the
  running pass ends, the follow-up is dropped only if the running pass
  already reviewed that head and started after the latest decision or accept
  was recorded. A follow-up queued because of a decision recorded during the
  running pass is kept, even at the same head. A running pass's result is
  marked with the SHA it reviewed.
- **Cost.** There is no cycle budget, because the author does the fixing.
  Cost is bounded by at most one pass per explicit request or new head, with
  superseded queued heads dropped. Usage is recorded per pass.

### Human decisions on the PR

The adjudicator can still escalate a product decision. Answering it, and
accepting a finding, work on review-item PRs as they do on impl PRs. This
relies on ADR-048's scoped change to the authority rule that
[ADR-043](../decisions/043-sticky-fidelity-churn-controls.md) §4 shares with
product decisions ([ADR-037](../decisions/037-review-adjudicator.md)):

- **Authority.** GitHub write access on the code repo and an open PR that has
  an active review item. This replaces the `helm/impl/*` head-ref condition
  for these PRs only. An unauthorized or unmatched comment is ignored, as
  today.
- **Unchanged.** The marker formats, the MEDIUM-and-below ceiling for
  `helm:accept-finding`, fingerprint matching, and storage on the item.
- **Effect.** A recorded decision or accepted finding queues one pass at the
  current head, under the same one-pass-at-a-time rule.

### Outcome

- **Label lifecycle.** Helm removes `ready-for-human-review` when a pass is
  queued for the PR, whether from a new head, an explicit request or a
  decision. A pass that completes clean adds the label only if, at
  completion and per the state rule, all of these hold: the PR is open,
  `helm:review` is present, the review item is active with a valid grant,
  the pass's head is still the PR's current head, no follow-up pass is
  queued, and no decision or accepted finding was recorded after the pass
  started. Otherwise it posts its result and does not add the label.
- **Clean**, meaning no blocking findings at the current head: Helm adds
  `ready-for-human-review`, as defined in Helm's `docs/review-labels.md`.
- **Needs fixes:** Helm posts the summary with blocking findings, and
  `ready-for-human-review` stays off. The author fixes and pushes, which
  queues the next pass.
- **Unavailable**, when a reviewer times out, fails or has no evidence for the
  head: Helm says so in the summary and never reports clean.
- Helm never merges, approves or requests changes as a GitHub review.

## Decisions taken by the owner (2026-12-10)

- **D1 — Trigger label.** `helm:review` requests a review. It does not collide
  with the `helm:<stage>` labels Helm uses on Linear.
- **D2 — No automatic fixes in this item.** Originally accepted as opt-in
  through a second label. After review showed that pushing to a branch Helm
  did not create needs its own authorization design, the owner cut it from
  this item. It is a follow-up.
- **D3 — Budget.** Originally about resetting the ADR-042 budget on
  re-request. Without remediation the ADR-042 ledger does not apply, and cost
  is bounded per request and per head (see "Passes").
- **D4 — ADR.** [ADR-048](../decisions/048-ad-hoc-pr-review-item.md) records
  the review item kind, the label trust rule and the scoped authority change,
  and is accepted before the plan.

## Acceptance Criteria

Each criterion is covered by an automated test unless marked *manual*.

1. **Label trigger.** A signed `pull_request` `labeled` event adding
   `helm:review` to an eligible PR, by a user with write permission,
   creates (or reuses) the review item, stores the grant and queues exactly
   one pass at the PR's current head, read from GitHub when the event is
   handled (not the SHA in the payload). Re-delivery of the same webhook delivery
   does not queue a second pass. Removing and re-adding the label at a head
   with a completed pass queues one fresh pass. A request while a pass for
   the same head is queued or running queues nothing.
2. **Eligibility.** Each case below queues no pass and runs no agent, with the
   stated visible effect:
   - repo not in the registry: ignored, logged, no comment;
   - fork head: comment, no pass;
   - label added by a user without write permission (for example triage
     only), or a failed
     permission lookup: comment, label removed, no pass (fails closed);
   - any head starting with `helm/` (including names other than
     `helm/spec/`, `helm/plan/` and `helm/impl/`): comment, no pass;
   - `release/*` head: comment, no pass;
   - closed PR: no pass.
3. **Other labels ignored.** `labeled` events for labels other than
   `helm:review` do not create items or queue passes.
4. **API trigger.** `POST /api/reviews` with a valid PR URL and the operator
   token adds `helm:review` first if it is absent, then records an operator
   grant and queues one pass at the current head (or none if one is queued
   or running for that head). If adding the label fails, it records no grant,
   queues nothing and returns an error. The resulting `labeled` event from Helm's own login
   consumes the pending marker. It is not permission-checked, and it records
   no second grant and no second pass. A `labeled` event from the same login
   without a matching marker (for example after the marker expired) is
   handled as a normal request. Without the token the API gets `401`
   (ADR-045). An invalid or ineligible URL gets `4xx` with a reason and
   creates nothing.
5. **No tracker writes.** Creating, reviewing and ending a review item makes
   no call to the issue-tracker adapter.
6. **Context.** The reviewer and adjudicator inputs contain the PR title,
   body, diff at the head SHA and the product knowledge context, and no spec
   or plan. Spec-dependent checks appear as "not applicable: no spec" in the
   summary.
7. **Never pushes.** No pass on a review item dispatches the remediation
   specialist or pushes to the PR branch, whatever the findings or labels.
   The ADR-042 ledger is not written.
8. **Needs fixes.** A pass with blocking findings posts or updates the
   summary and leaves `ready-for-human-review` off.
9. **Clean.** A pass with zero blocking findings at the current head adds
   `ready-for-human-review`, and the summary names the reviewed SHA.
10. **New head.** A `synchronize` event on a PR with a review item (active
    or not, with or without a grant) removes `ready-for-human-review`. With an
    active item and valid grant, it queues one pass for the new head. Two pushes in quick succession result in
    one pass for the latest head. A result for an older head never adds the
    label.
11. **One at a time.** Two passes never run concurrently for one review item.
    A push during a running pass leaves exactly one follow-up pass queued for
    the latest head.
12. **Revalidation.** Before a pass starts, Helm re-checks the stored
    grantee. If the permission was revoked or the lookup fails, no pass runs,
    the grant is cleared, the label is removed and Helm comments.
13. **Stale clean result.** A decision recorded during a running pass queues
    a follow-up and removes `ready-for-human-review`. If the running pass then
    completes clean at the same head, it does not add the label. Only the
    follow-up's outcome decides it: added if clean, off if it needs fixes or
    is unavailable.
14. **Same-head re-request.** On a PR whose current head has a clean pass
    and `ready-for-human-review`, an explicit request removes the label when
    the pass is queued. The label is re-added only if the new pass is clean,
    and stays off if it needs fixes or is unavailable.
15. **Unavailable reviewer.** A reviewer timeout or missing head evidence
    yields an "unavailable" summary and never adds `ready-for-human-review`.
16. **Cancel.** Removing `helm:review` clears the grant, removes
    `ready-for-human-review` and drops queued passes. A later push leaves the
    ready label off. A running pass completes and posts its result but does not add
    `ready-for-human-review`, even if it is clean.
17. **End.** A `closed` event (merged or not) ends the item and drops queued
    passes. A running pass that completes after closure does not add
    `ready-for-human-review`. No `merged`/`released` transition or release
    logic runs for it.
18. **Grant binding.** An authorized user adds `helm:review`, then a
    triage-only user removes and re-adds it, and the authorized `labeled`
    event is delivered last. No pass is queued for the re-added label, the
    triage user's own event is refused as in criterion 2, and no ready label
    is added. An API grant followed by a remove and re-add by a triage-only
    user is likewise invalid.
19. **Binding orderings.** The two orderings in "Plan requirements for
    binding" (API race, delayed removal) each have a test that shows the
    stated outcome: no grant bound to an application the API did not create
    or observe, and no cancellation of a newer authorized application by an
    older removal.
20. **Cleanup on ended items.** A `synchronize` event on a PR whose review
    item has ended, or whose label is absent, removes
    `ready-for-human-review` and queues nothing.
21. **Out-of-order delivery.** If a push is processed before a delayed
    `labeled` event, the request reviews the PR's current head, not the
    head in the delayed payload. A delayed event that arrives after the label
    was removed or the PR was closed queues nothing. If the GitHub state read
    fails, nothing is queued and no label is added.
22. **Human decisions.** On a review-item PR, a `helm:accept-finding` comment
    from a user with write access, for a MEDIUM-or-below finding, is stored
    on the review item and queues one pass that honours it. If the accept is
    recorded while a pass for the same head is running, the follow-up pass
    still runs after it and honours the accept. A product decision
    answer is handled the same way. A comment from a user without write
    access, or on a PR without an active review item, is ignored. A HIGH or
    CRITICAL accept is ignored, as in ADR-043. The rules for `helm/impl/*`
    PRs are unchanged.
23. **Dashboard.** Review items are listed separately from tracked items (or
    clearly marked), with PR link, last reviewed SHA, outcome and usage.
24. **Label exists.** `scripts/ensure-review-labels.sh` creates `helm:review`
    in addition to `ready-for-human-review`.
25. *Manual.* From a machine other than the Helm host: push a branch, open a
    PR in a registered repo, add `helm:review`, and observe the summary
    comment for the head SHA posted by the running instance. Push a fix and
    observe a re-review of the new head. Record both in the implementation
    PR.
26. **Gate.** `pnpm install --frozen-lockfile && pnpm lint && pnpm test` is
    green.

## Rollout

- Run the label script on each registered code repo, and confirm the repo
  webhook delivers "Pull requests" events (already required for merge
  reconciliation).
- Update Helm `AGENT.md` ("Reviewer loop básico") to point at `helm:review`
  for out-of-workflow PRs. Keep the manual local-reviewer instructions as a
  fallback for when the instance is down.
- `docs/review-labels.md` documents the new label. CHANGELOG `[Unreleased]`
  gets an Added entry.

## Out of Scope

- Automatic fixes (remediation) on review-item PRs, and any push by Helm to
  them. This is a follow-up item; it needs its own design for authorization
  bound to the current label, a re-check right before each push, and a check
  that the PR is still open.
- Merging, approving, or GitHub "request changes" reviews.
- PRs from forks and repos outside the registry.
- Creating or linking tracker issues for ad-hoc PRs, and promoting an ad-hoc
  PR into a tracked item.
- Running the review on the machine that opened the PR, or any client CLI.
- Porting ADF's `pr-review-loop.sh`, its multi-phase draft/ready reviewer
  lists, or its CI loop. Helm does not drive CI; GitHub's own checks remain
  the source of CI status.
- Changes to the review loop for tracked items.
