# issue_175 — Specification

> **Status: ready.** Owner decisions D1–D3 taken 2026-12-10 (all as
> recommended). Risk: **medium** (changes the merge signal that humans
> and Helm Dev rely on).

## Context

Agents sometimes stop before the review loop finishes and still report that a
PR is ready for human review (lhpaul/helm#175). The owner then reviews a PR
whose review never completed.

Helm's `docs/review-labels.md` defines `ready-for-human-review` as the merge
gate, but no Helm code applies it. It is applied by convention, so an agent
can add it, or simply claim readiness, without evidence. A label is also not
tied to a commit: it can stay on a PR after a push that was never reviewed.

The owner wants a marker whose absence reliably means "not approved".

## Goal

The approval marker is written only by the Helm server, only from a completed
clean review pass, and only for the exact head it reviewed. Anything else
leaves the marker absent or failed, with a visible reason.

## Behaviour

### Approval record (source of truth)

- Helm stores one approval record per PR (repo, PR number): the head SHA, the
  pass generation and the result (`pending`, `success`, `failure` with a
  reason). It is written in Helm's store before any GitHub write, and it is
  what Helm Dev, the dashboard and summaries read. The commit status and the
  label are mirrors of it.
- **Generations.** Each pass for a PR gets the next generation number when it
  is queued. Queuing a pass sets the record to `pending` for that generation,
  which invalidates any earlier approval at once, even if no GitHub write
  succeeds. Only the latest generation may write a result to the record, the
  status or the label. A result from an older generation is recorded as
  superseded and writes nothing. Helm starts at most one pass per PR at a
  time, but a pass it has abandoned (it exceeded its timeout, or Helm
  restarted while it ran) counts as finished for scheduling. Its process may
  still complete later, and that late result is fenced by its generation.
- **Lifecycle binding.** Approval holds only for the PR's current head and the
  latest generation. A `synchronize` event (including a push back to an
  earlier SHA) starts a new lifecycle: the record becomes `pending` for the
  new head until a pass reviews it. A `success` status that already exists on
  that SHA, from an earlier lifecycle or from another PR, does not count as
  approval for this PR.

### Commit status `helm/review`

- Helm sets a commit status with context `helm/review` on the head SHA that a
  review pass reviewed:
  - `pending` when a pass starts for that head;
  - `success` when the pass completes clean: zero blocking findings and every
    configured reviewer produced evidence for that head;
  - `failure` when the pass ends needing fixes, escalated (stop rules,
    ADR-036/042), or with any reviewer unavailable, timed out or missing
    evidence. The description names the reason.
- On `synchronize`, Helm writes `pending` on the new head right away, so a
  status left over from an earlier lifecycle or another PR is overwritten.
- A pass does not start until its `pending` write succeeds. If the write keeps
  failing, the pass stays queued, the record stays `pending`, and Helm
  retries. While that write fails, a stale `success` can remain visible on
  GitHub. The record, which is the gate, is already `pending`.
- A result from a superseded generation, or for a head that is no longer
  current, writes no status and changes nothing on the PR.
- **The status is a signal, not a gate.** Commit statuses are per SHA. They
  are shared by every PR pointing at that SHA, and a failed write leaves the
  previous value in place, so `helm/review` cannot prove approval of a
  specific PR. The approval gate is the record. Helm Dev, summaries and the
  dashboard read the record, never the status.

### Label `ready-for-human-review`

- Kept for visibility in PR lists. Helm adds it only when it sets `success`
  for the PR's current head.
- Helm removes it when a new head arrives (`synchronize`), when a pass is
  queued or started, and when a pass ends with `failure`.
- **Foreign label.** If the label is added by any identity other than Helm's
  own, Helm removes it and comments once that only Helm applies it (D2).

### Scope

- Applies to every PR that Helm's review loop handles: implementation PRs of
  tracked items and, once lhpaul/helm#174 ships, ad-hoc review items. #174's
  label lifecycle is implemented by this mechanism, not separately.
- Spec and plan artifact PRs (early artifact loop, ADR-040) get the same
  status and label rules (D3).

### Agents

- `AGENT.md` and specialist prompts state that agents never apply or remove
  `ready-for-human-review` or set `helm/review`, and that "ready for human
  review" may only be reported when the approval record is `success` for the
  PR's current head and latest generation.
- Helm Dev's merge conditions in `AGENT.md` require that record (read from
  the Helm API) for the head being merged, replacing the agent-observed
  `RESULT=clean`.

## Decisions taken by the owner (2026-12-10)

- **D1 — Required check.** Document how to make `helm/review` a required
  status check in branch protection. This item changes no repo's protection;
  that is an operator action. *Amended after review:* the docs present it as
  a convenience signal with its limits (a SHA shared across PRs, a stale
  value after a failed write), not as the approval gate. The gate is the
  approval record.
- **D2 — Foreign labels.** Helm removes a `ready-for-human-review` label added
  by any other identity and comments once.
- **D3 — Artifact PRs.** Spec and plan PRs get the same status and label
  rules.

## Acceptance Criteria

Each criterion is covered by an automated test unless marked *manual*.

1. **Pending.** Starting a pass sets `helm/review` `pending` on the reviewed
   SHA and removes `ready-for-human-review`.
2. **Success.** A pass with zero blockers and evidence from every reviewer for
   the current head sets `success` and adds the label.
3. **Failure reasons.** Needs fixes, each escalation reason, reviewer
   timeout, unavailable reviewer and missing or stale evidence each set
   `failure` with a description naming the reason, and leave the label off.
4. **Stale head.** A pass that completes after a new push writes no status
   on the old SHA. It does not add the label. The new head shows `pending`
   (written at `synchronize`) until its own pass completes.
5. **New push.** `synchronize` removes the label.
6. **Foreign label.** A `labeled` event for `ready-for-human-review` whose
   sender is not Helm's identity leads to removal and one comment. Helm's own
   additions are not removed.
7. **Status write failure.** When the `pending` write fails, the pass does
   not start and the record is already `pending`. With a previous `success`
   on the same SHA, the record reports `pending`, not approval. A failed
   result write leaves the record correct, and Helm retries the mirror.
8. **Out-of-order completion.** A pass is abandoned after its timeout, and a
   newer generation runs on the same SHA and fails. The abandoned pass then
   completes clean. The record, status and label show the newer failure, and
   the late result is recorded as superseded and writes nothing.
9. **Reused SHA.** A push back to an SHA that already has `helm/review`
   `success` (same PR or another PR) sets `pending` on it and leaves the
   record `pending` until a pass for this lifecycle completes. The earlier
   status is never treated as approval.
10. **Queued invalidation.** Queuing a pass at a head whose record is
    `success` sets the record to `pending` before any GitHub call.
11. **Dashboard.** The item view shows the latest `helm/review` state and
    reviewed SHA.
12. **Docs.** `docs/review-labels.md` documents the status and label rules,
    and how to make `helm/review` a required check, stating that it is a
    signal and not the approval gate (D1). `AGENT.md` documents the
    agent rules and the updated Helm Dev merge condition.
13. *Manual.* On a real PR: the status goes pending → success, the label
    appears, a push removes the label and sets `pending` on the new head, and
    a hand-added label is removed. Recorded in the implementation PR.
14. **Gate.** `pnpm install --frozen-lockfile && pnpm lint && pnpm test` is
    green.

## Out of Scope

- Changing branch protection or rulesets on any repo.
- The same change in ADF's `pr-review-loop.sh` (separate issue in ADF).
- CI status: `helm/review` reports review only.
