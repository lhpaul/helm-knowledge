# ADR-049: Server-owned review approval marker

**Date:** 2026-12-21
**Status:** Accepted (decided by the owner in lhpaul/helm#175: spec decisions
D1–D3 on 2026-12-10, plan decisions O1 and O2, and the PR B decisions on
2026-12-14)
**Related:** lhpaul/helm#175 (this decision), `specs/issue_175.md`,
`plans/issue_175.md`, lhpaul/helm#176 (PR A, orchestrator), lhpaul/helm#177
(PR B, API), lhpaul/helm#181 (PR C, dashboard and docs), lhpaul/helm#174,
ADR-036 (PR review loop and external adapter), ADR-040 (early artifact review
loop), ADR-042 (cumulative review-loop budget), ADR-043 (sticky fidelity and
accepted findings), ADR-045 (API operator auth), ADR-048 (review items for
PRs made outside the Helm workflow)

---

## Context

Agents sometimes stopped before the review loop finished and still reported a
PR as ready for human review (lhpaul/helm#175). The owner then reviewed, or
Helm Dev merged, a PR whose review never completed.

Before #175 the merge signal was the `ready-for-human-review` label, applied
by convention. No Helm code wrote it, so any agent or person could add it, or
simply claim readiness, without evidence. A label is also not tied to a
commit: it stays on a PR after a push that nobody reviewed. Helm Dev's merge
condition was a `RESULT=clean` that the agent itself observed from the local
reviewer.

The owner wanted a marker whose absence reliably means "not approved".

## Decision

**The Helm server owns review approval. One approval record per PR, kept in
Helm's store, is the merge gate. The `helm/review` commit status and the
`ready-for-human-review` label are mirrors of it.**

- **Record.** One JSON file per PR under
  `HELM_DATA_DIR/review-approvals/<owner>/<repo>/<number>.json`. It holds the
  PR's current head, the latest pass generation, the state (`pending`,
  `success` or `failure` with a reason) and the head that pass reviewed
  (`reviewedSha`). Helm writes the record before any GitHub write.
- **Gate.** A PR is approved only when the record's `state` is `success` and
  `reviewedSha` is the PR's current head. A PR without a record is not
  approved. Helm Dev, summaries and the dashboard read the record (through
  `GET /api/approvals/:owner/:repo/:number`, behind the operator token of
  ADR-045, or the item view), never the status or the label.
- **Generations and lifecycles.** Every queued pass gets the next generation
  and sets the record to `pending` at once, which revokes any earlier
  approval even if no GitHub write succeeds. Only the latest generation may
  write a result. A result from an older generation, an abandoned pass or an
  older head is recorded as superseded and changes nothing. A push that is
  not Helm's own starts a new lifecycle: the record is `pending` for the new
  head until a pass reviews it.
- **`helm/review` is a signal only.** A commit status belongs to a SHA, not
  to a PR, so PRs that share a SHA share one status. A failed write leaves
  the previous value, so an old `success` can stay visible while the record
  is already `pending`. Any account with write access can set a commit
  status. Making it a required check is an optional operator action,
  documented in the Helm repo's `docs/review-labels.md`, and it does not
  change the gate.
- **`ready-for-human-review` is a Helm-only mirror.** Helm adds it only when
  the record is `success` for the current head, and removes it when a pass is
  queued, when a new head arrives and when a pass fails. If another account
  adds it, Helm removes it and comments once (D2).
- **Single writer, no automatic merge.** Helm is the only writer of the
  record, the status and the label. Agents and people never apply or remove
  the label and never set the status. Helm never merges on its own: the
  record only tells a merger (the owner, or Helm Dev under its standing
  authorization) that the gate holds.
- **Scope.** Implementation PRs, and spec and plan PRs when
  `review.early_loop` is enabled (ADR-040, D3). Review items of ADR-048 use
  the same mechanism when #174 ships. PRs Helm's loop does not handle get no
  record, status or label.

Owner decisions applied in #175:

- **D1:** document how to make `helm/review` a required check, presented as a
  convenience signal with its limits, not as the gate. #175 changes no
  repository's protection.
- **D2:** Helm removes a `ready-for-human-review` label added by any other
  identity and comments once.
- **D3:** spec and plan PRs get the same status and label rules.
- **O1:** the merge condition switches to the approval record in PR C
  (lhpaul/helm#181), replacing the agent-observed `RESULT=clean`. Until #174
  ships, Helm's loop does not handle Helm Dev's own `feature/*` and `fix/*`
  PRs, so they have no record and every merge of those PRs goes to the
  owner.
- **O2:** the default pass timeout is 3 hours (10800 s), overridable per
  product with `review.loop.pass_timeout_sec`. A pass past its deadline is
  abandoned with `pass_timeout` and counts as finished for scheduling; its
  late result is superseded.
- **PR B decisions (lhpaul/helm#177):**
  - an external `needs_fixes` whose blockers are all suppressed (catalogued
    false positive or accepted finding, ADR-043) counts as clean, so an
    accepted blocker unblocks approval;
  - a head left unreviewed by the code reviewer's last mechanical push gets a
    new pass for that head;
  - the push of a pass that no longer owns the record (superseded, closed,
    or not extending the recorded head) is refused; the newer pass reviews
    and remediates;
  - mirror fencing stays as planned, with an accepted limitation: the record
    can change while a label write is in flight, so for a short window the
    label can show on a PR whose record is already `pending`. The record
    stays correct, and the queued reconcile and the retry sweep remove the
    label.

## Options

### A. Server-owned record as the gate, status and label as mirrors (chosen)

- Pros: approval is bound to one PR, one head and one generation, and its
  absence means "not approved". Revocation is immediate and does not depend
  on GitHub. Only Helm writes it, from a completed pass.
- Cons: a new per-PR store under `HELM_DATA_DIR`, generation fencing, a retry
  sweep for mirror writes, and a read endpoint behind the operator token. A
  merger must call Helm's API instead of reading GitHub alone. The token
  needs the commit-status permission. Mirrors can briefly disagree with the
  record.

### B. The `ready-for-human-review` label as the gate

- Pros: visible in PR lists, no new storage or endpoint.
- Cons: not tied to a commit, so it survives unreviewed pushes. GitHub's
  triage role can add labels without write permission, and a person's token
  looks like Helm when the same person adds it by hand. This is the
  convention that failed in #175.

### C. The `helm/review` commit status as the gate (for example a required check)

- Pros: native to GitHub, works with branch protection, bound to a commit.
- Cons: bound to a SHA, not a PR, so a reused SHA carries another PR's or an
  earlier lifecycle's result. A failed write leaves a stale `success`. Any
  writer with repository access can set it. Kept as a signal (D1).

### D. Keep the agent-observed `RESULT=clean` from the local reviewer

- Pros: no server change, and Helm Dev keeps merging its own PRs.
- Cons: it is the agent's own claim, which is the failure #175 is about. The
  spec replaces it, so keeping it would need a spec amendment (rejected as O1
  option A).

## Consequences

- Positive: "ready for human review" now has a single, server-written source.
  An unfinished, failed, timed-out or superseded pass can no longer look
  approved, and a new push revokes approval at once.
- Negative: until #174 ships, every merge of Helm Dev's own `feature/*` and
  `fix/*` PRs needs the owner (O1). Deployed instances need a token that can
  write commit statuses on every code repository and on the knowledge
  repository; without it passes are held and never start. The label and the
  status can lag the record for a short time.
- Neutral: CI is not part of the record; `helm/review` reports review only.
  Records for PRs reviewed before #175 do not exist, which reads correctly as
  "not approved". Rolling back the code leaves the record files inert;
  a repository that made `helm/review` required must drop that check first.

## Revisit when

- #174 ships and Helm Dev's own PRs get records, or its review items change
  how passes are queued.
- Helm Core replaces the server's review loop, or the approval marker needs
  to work without the Helm API (for example ADF's `pr-review-loop.sh`).
- GitHub offers a PR-scoped, writer-restricted check that could carry the
  gate itself.
- The 3-hour default pass timeout abandons real reviews too often, or keeps
  hung passes blocking PRs too long.
