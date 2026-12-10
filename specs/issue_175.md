# issue_175 — Specification

> **Status: draft.** Owner decisions D1–D3 below are open; each lists a
> recommended default. Risk: **medium** (changes the merge signal that humans
> and Helm Dev rely on; can be made a required check).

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

### Commit status `helm/review`

- Helm sets a commit status with context `helm/review` on the head SHA that a
  review pass reviewed:
  - `pending` when a pass starts for that head;
  - `success` when the pass completes clean: zero blocking findings and every
    configured reviewer produced evidence for that head;
  - `failure` when the pass ends needing fixes, escalated (stop rules,
    ADR-036/042), or with any reviewer unavailable, timed out or missing
    evidence. The description names the reason.
- A status is tied to its commit, so a new push leaves the new head without
  `helm/review` until a pass reviews it.
- If a pass completes for a head that is no longer current, Helm still sets
  the status on the reviewed SHA but changes nothing on the PR (see the label
  below).

### Label `ready-for-human-review`

- Kept for visibility in PR lists. Helm adds it only when it sets `success`
  for the PR's current head.
- Helm removes it when a new head arrives (`synchronize`), when a pass is
  queued or started, and when a pass ends with `failure`.
- **Foreign label.** If the label is added by any identity other than Helm's
  own, Helm removes it and comments once that only Helm applies it. See D2.

### Scope

- Applies to every PR that Helm's review loop handles: implementation PRs of
  tracked items and, once lhpaul/helm#174 ships, ad-hoc review items. #174's
  label lifecycle is implemented by this mechanism, not separately.
- Spec and plan artifact PRs (early artifact loop, ADR-040) get the same
  status. See D3.

### Agents

- `AGENT.md` and specialist prompts state that agents never apply or remove
  `ready-for-human-review` or set `helm/review`, and that "ready for human
  review" may only be reported when `helm/review` is `success` on the current
  head.
- Helm Dev's merge conditions in `AGENT.md` require `helm/review` `success`
  on the head being merged, replacing the agent-observed `RESULT=clean`.

## Decisions for the owner

- **D1 — Required check.** Recommended: document how to make `helm/review` a
  required status check in branch protection, but do not change any repo's
  protection in this item (that is an operator action).
- **D2 — Foreign labels.** Recommended: remove and comment. Alternative: leave
  it and rely on the status alone.
- **D3 — Artifact PRs.** Recommended: include spec/plan PRs, so the rule is
  the same everywhere.

## Acceptance Criteria

Each criterion is covered by an automated test unless marked *manual*.

1. **Pending.** Starting a pass sets `helm/review` `pending` on the reviewed
   SHA and removes `ready-for-human-review`.
2. **Success.** A pass with zero blockers and evidence from every reviewer for
   the current head sets `success` and adds the label.
3. **Failure reasons.** Needs fixes, each escalation reason, reviewer
   timeout, unavailable reviewer and missing or stale evidence each set
   `failure` with a description naming the reason, and leave the label off.
4. **Stale head.** A pass that completes after a new push sets the status on
   the old SHA only. It does not add the label, and the new head has no
   `helm/review` status until its own pass.
5. **New push.** `synchronize` removes the label.
6. **Foreign label.** A `labeled` event for `ready-for-human-review` whose
   sender is not Helm's identity leads to removal and one comment. Helm's own
   additions are not removed.
7. **Status write failure.** If the status or label API call fails, Helm logs
   it and retries per its existing GitHub write policy. It never reports
   success elsewhere (summary comment, dashboard) while the status write
   failed.
8. **Dashboard.** The item view shows the latest `helm/review` state and
   reviewed SHA.
9. **Docs.** `docs/review-labels.md` documents the status and label rules,
   and how to make `helm/review` a required check. `AGENT.md` documents the
   agent rules and the updated Helm Dev merge condition.
10. *Manual.* On a real PR: the status goes pending → success, the label
    appears, a push removes the label and leaves the new head without status,
    and a hand-added label is removed. Recorded in the implementation PR.
11. **Gate.** `pnpm install --frozen-lockfile && pnpm lint && pnpm test` is
    green.

## Out of Scope

- Changing branch protection or rulesets on any repo.
- The same change in ADF's `pr-review-loop.sh` (separate issue in ADF).
- CI status: `helm/review` reports review only.
