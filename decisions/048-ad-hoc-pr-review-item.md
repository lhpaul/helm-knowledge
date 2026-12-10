# ADR-048: Review items for PRs made outside the Helm workflow

**Date:** 2026-12-10
**Status:** Accepted (2026-12-10, decided by the owner: option A with the
recommended defaults D1–D4)
**Related:** lhpaul/helm#174 (this decision), `specs/issue_174.md`, ADR-033
(tracker writeback), ADR-036 (PR review loop and external adapter), ADR-042
(cumulative review-loop budget), ADR-043 (sticky fidelity and accepted
findings), ADR-045 (API operator auth), ADR-046 (usage record storage)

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

Reviewing such a PR in Helm means accepting three things Helm has not had so
far:

- an item with no tracker issue;
- an item with no spec or plan to review against;
- agents running, and possibly pushing, on a branch Helm did not create,
  started by a GitHub event rather than by Helm's own workflow.

## Decision

**Option A: a "review item" kind, started by a PR label.**

- A review item is keyed by repo and PR number, stored in the product's item
  store and marked as distinct from tracked items. It has no tracker issue,
  and Helm never writes to the tracker for it (ADR-033 does not apply). It
  keeps the review-loop ledger (ADR-042), resolved decisions, accepted
  findings (ADR-043) and usage records (ADR-046).
- It is started by the `helm:review` label on the PR, delivered through the
  existing signed GitHub webhook. `POST /api/reviews` behind the operator
  token (ADR-045) is a secondary trigger that applies the same label.
- **Trust rule.** Agents run only when all of these hold: the base repo is a
  registered product's `code_repos` entry, the head lives in the same repo
  (no forks), and a stored grant exists from someone with write, maintain or
  admin permission. A label alone never grants anything, because GitHub's
  triage role can add labels without write permission. `helm:review` and
  `helm:review-fix` each need their own grant: the sender's permission,
  checked through the GitHub API when the `labeled` event is handled, or the
  operator through the API. Grants are re-checked before every pass,
  including passes queued by new pushes. A revoked permission or a failed
  lookup stops the pass (fails closed). `helm/*` and `release/*` heads are
  refused.
- Reviewers judge the PR title, body and diff against the code repo's
  `REVIEW.md` and the product knowledge. Spec- and plan-dependent checks are
  reported as not applicable, never as passed.
- The item ends when the PR is closed or merged. It never enters
  `merged`/`released`.

Owner defaults:

- **D1:** the labels are `helm:review` (request) and `helm:review-fix` (allow
  remediation).
- **D2:** findings-only by default. Remediation runs only while
  `helm:review-fix` is present.
- **D3:** the ADR-042 ledger applies unchanged and counts completed
  remediation passes only. Removing and re-adding `helm:review` or
  `helm:review-fix` does not reset it. Only the operator reset in ADR-042 §7
  does. After exhaustion, passes run findings-only. Findings-only passes do
  not use the ledger, and their cost is bounded at one pass per explicit
  request or new head.
- **D4:** this ADR is accepted before the plan.

## Options

### A. Review item kind with a label trigger (chosen)

- Pros: reuses the whole existing loop (fan-out, external reviewer,
  adjudicator, remediation, stop rules, ledger, summary and escalation
  comments). Works from any machine that can label a PR, with no client
  install and no operator token on that machine. No new public route.
- Cons: a second item kind that code paths must tell apart (tracker
  writeback, stage transitions, release logic, dashboard). It also widens
  who can start agent runs on the host: anyone with write permission on a
  registered repo, not only the operator.
- Mitigation: the trust rule above fails closed. Findings-only is the
  default, so a label alone never makes Helm push.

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
  Helm's adjudicator, ledger or stop rules.

### D. Operator API endpoint only

- Pros: only the operator can start runs, so no label trust rule is needed.
- Cons: the requesting machine needs network reach to the API and the
  operator token. Kept as a secondary trigger instead.

## Consequences

- Positive: out-of-workflow PRs get the same review quality and evidence
  rules as tracked work, from any machine.
- Negative: more item-kind branching in the API and dashboard. More agent
  runs, and so more usage, on the host. With `helm:review-fix`, Helm pushes
  to a branch the owner may still be editing elsewhere, so the owner must
  pull before continuing.
- Neutral: CI is not driven by Helm for review items. GitHub's own checks
  remain the source.

## Revisit when

- Collaborators other than the owner get write access to registered repos and
  label-triggered runs need a narrower allowlist.
- Fork PRs need review (requires an isolated runner).
- Review items should be promoted to tracked items, or linked to existing
  issues.
- Helm Core replaces the server's review loop.
