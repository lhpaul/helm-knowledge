# ADR-048: Review items for PRs made outside the Helm workflow

**Date:** 2026-12-10
**Status:** Accepted (2026-12-10, decided by the owner: option A,
findings-only; automatic fixes cut from this decision the same day)
**Related:** lhpaul/helm#174 (this decision), `specs/issue_174.md`, ADR-033
(tracker writeback), ADR-036 (PR review loop and external adapter), ADR-037
(review adjudicator), ADR-042 (cumulative review-loop budget), ADR-043
(sticky fidelity and accepted findings), ADR-045 (API operator auth), ADR-046
(usage record storage)

---

## Context

Helm's review loop (ADR-036 to ADR-044) only runs for a tracked item that
reached `code-review` on a `helm/impl/<externalId>` branch. Every item comes
from the issue tracker, has a spec or plan, and lives on a branch Helm created.

Small fixes and improvements are often made outside that workflow: on a
second development machine, on a hand-named branch, with no tracker item,
spec or plan. Their PRs get no Helm review unless an agent runs ADF's local
reviewer by hand. That requires reviewer CLIs and logins on whichever machine
opened the PR.

Reviewing such a PR in Helm means accepting things Helm has not had so far:

- an item with no tracker issue;
- an item with no spec or plan to review against;
- agents running on a branch Helm did not create, started by a GitHub event
  rather than by Helm's own workflow.

## Decision

**Option A: a findings-only "review item" kind, started by a PR label.**

- A review item is keyed by repo and PR number, stored in the product's item
  store and marked as distinct from tracked items. It has no tracker issue,
  and Helm never writes to the tracker for it (ADR-033 does not apply). It
  stores its grant, resolved decisions, accepted findings (ADR-043) and usage
  records (ADR-046).
- **Findings-only.** Helm reviews, adjudicates and comments. It never
  dispatches remediation and never pushes to the PR branch. The author fixes
  and pushes, and each new head gets one pass. Without remediation, the
  ADR-042 ledger does not apply. Cost is bounded at one pass per explicit
  request or new head, with one pass running per item at a time.
- It is started by the `helm:review` label on the PR, delivered through the
  existing signed GitHub webhook. `POST /api/reviews` behind the operator
  token (ADR-045) is a secondary trigger. It adds the label first, then
  records an operator grant and queues the pass, and ignores the label event
  that echoes its own action.
- **Trust rule.** Agents run only when all of these hold: the base repo is a
  registered product's `code_repos` entry, the head lives in the same repo
  (no forks), and a stored grant exists from someone with write, maintain or
  admin permission. The label alone never grants anything, because GitHub's
  triage role can add labels without write permission. The grant is the
  permission of the user who made the latest label application, checked
  through the GitHub API when the `labeled`
  event is handled, or the operator through the API. A grant is bound to one
  application of the label: if the label was removed and re-added since, the
  old grant is invalid. It is re-checked before
  every pass, including passes queued by new pushes. A revoked permission or
  a failed lookup stops the pass (fails closed). `helm/*` and `release/*`
  heads are refused.
- **Scoped authority change.** The authority rule for `helm:accept-finding`
  (ADR-043 §4), which ADR-043 shares with product-decision answers (ADR-037),
  requires write access on the code repo, an open impl PR and a `helm/impl/*`
  head. For PRs that have an active review item, the head condition is
  replaced by "the PR has an active review item". Write access, the
  MEDIUM-and-below ceiling for accepts, marker formats and matching are
  unchanged. The rule for `helm/impl/*` PRs is unchanged.
- **State rule.** Webhook events only trigger work. Before acting, Helm reads
  the current PR state from GitHub and the review item's state. Granting
  actions (queueing or starting a pass, adding `ready-for-human-review`)
  happen only if that state allows them, and never if the read fails.
  Cleanup actions (removing the ready label, dropping queued passes, clearing
  an invalid grant) are reconciled to the current state, whatever event
  triggered the read, so a stale event cannot undo a newer valid request.
- Reviewers judge the PR title, body and diff against the code repo's
  `REVIEW.md` and the product knowledge. Spec- and plan-dependent checks are
  reported as not applicable, never as passed.
- The item ends when the PR is closed or merged. It never enters
  `merged`/`released`.

Owner decisions:

- **D1:** the trigger label is `helm:review`.
- **D2:** no automatic fixes in this decision. Opt-in remediation through a
  second label was first accepted, then cut after review. Pushing to a branch
  Helm did not create needs authorization bound to the current label, a
  re-check right before each push, and a check that the PR is still open.
  That design is a follow-up and would amend this ADR.
- **D3:** superseded by D2. The ADR-042 budget only counts remediation, so it
  does not apply.
- **D4:** this ADR is accepted before the plan.

## Options

### A. Review item kind with a label trigger (chosen)

- Pros: reuses the existing reviewers, external reviewer, adjudicator and
  summary comments. Works from any machine that can label a PR, with no client
  install and no operator token on that machine. No new public route.
- Cons: a second item kind that code paths must tell apart (tracker
  writeback, stage transitions, release logic, dashboard). It also widens
  who can start agent runs on the host: anyone with write permission on a
  registered repo, not only the operator. Findings-only output gives up the
  loop's automatic convergence: the author has to fix and push.
- Mitigation: the trust rule above fails closed, and Helm never pushes, so a
  wrongly granted review costs only usage and a comment.

### B. Create a tracker item for every ad-hoc PR and run the normal pipeline

- Pros: no new item kind. The tracker shows every reviewed change.
- Cons: the pipeline assumes a spec, a plan and a `helm/impl/*` branch Helm
  created. Faking them or adding stage-skipping exceptions is more invasive
  than a separate kind. It also clutters the backlog with items that never
  needed planning.

### C. A portable skill or command that runs the loop on the machine that opened the PR

- Pros: no server change. Fits Helm Core's "instructions over integrations"
  direction.
- Cons: needs reviewer CLIs, logins and configuration on every development
  machine, which is the friction this decision removes. It also does not share
  Helm's adjudicator or product knowledge.

### D. Operator API endpoint only

- Pros: only the operator can start runs, so no label trust rule is needed.
- Cons: the requesting machine needs network reach to the API and the
  operator token. Kept as a secondary trigger instead.

## Consequences

- Positive: out-of-workflow PRs get the same review quality and evidence
  rules as tracked work, from any machine.
- Negative: more item-kind branching in the API and dashboard. More agent
  runs, and so more usage, on the host. One more place where the
  accept-finding authority rule applies.
- Neutral: CI is not driven by Helm for review items. GitHub's own checks
  remain the source.

## Revisit when

- Automatic fixes on review items are designed (the D2 follow-up).
- Collaborators other than the owner get write access to registered repos and
  label-triggered runs need a narrower allowlist.
- Fork PRs need review (requires an isolated runner).
- Review items should be promoted to tracked items, or linked to existing
  issues.
- Helm Core replaces the server's review loop.
