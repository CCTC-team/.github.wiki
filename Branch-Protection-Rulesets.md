# Branch protection — org-level rulesets

Branch protection at CCTC is enforced via **org-level Rulesets**, not
per-repo branch protection rules. Strictness is driven by
`system_category` (see [[System-Category-Property]]) so that the
regulatory bucket — not a parallel ad-hoc classification — decides what
applies.

There are **three** rulesets in total: a baseline (live in `active`
across all repos) and two category-specific ones keyed off
`system_category`. The two category rulesets are currently in
`enforcement: evaluate` (log-only); see the flip-to-active conditions
below.

## Baseline ruleset (all repos)

Applies to every repo in the org. No bypass actors. Universal
guard-rails — accidents nobody should be able to commit to muscle
memory:

| Rule | Branches | Why |
| --- | --- | --- |
| Block force-push (`non_fast_forward`) | `main`, `develop` | Prevents history rewrites on shared branches |
| Block deletion | `main`, `develop` | Prevents accidental loss of the default/integration branch |

The baseline ruleset is **not** stored as JSON in this repo — it was
applied directly via the GitHub UI and is treated as a permanent
fixture. The two category rulesets *are* checked in, because they're
the ones we actively iterate on.

> **Audit gap to be aware of:** the baseline ruleset has no checked-in
> definition or recorded org-id in this repo. An inspector asking
> "show me the source of truth for the force-push and deletion
> rules" gets pointed at the GitHub UI rather than at version
> control. Worth exporting via `gh api /orgs/CCTC-team/rulesets/{id}`
> and committing under `rulesets/` at some point.

## Ruleset A — `cctc-critical-trial`

JSON: [`rulesets/cctc-critical-trial.json`](https://github.com/CCTC-team/.github/blob/main/rulesets/cctc-critical-trial.json)

- **Scope:** repos with `system_category == critical-trial`
- **Target branches:** `main`, `develop`, `release/*`
- **Mode:** `evaluate` (log-only) — pending flip to `active`
- **Bypass actors:** none (`bypass_actors: []`)
- **Org id:** `16892559`

Rules:

| Rule | Setting | Regulatory driver |
| --- | --- | --- |
| Require PR | `required_approving_review_count: 1` | ICH E6(R3) §3.16 |
| Approver ≠ last pusher | `require_last_push_approval: true` | Segregation of duties |
| Dismiss stale reviews on push | `dismiss_stale_reviews_on_push: true` | Approval reflects the *final* code, not an earlier version |
| Code-owner review | `require_code_owner_review: true` (no-op if CODEOWNERS empty) | Routes review to the responsible party as CODEOWNERS gets populated |
| Signed commits | `required_signatures` | 21 CFR Part 11 §11.10(d)(e), ALCOA+ attributability — see [[ALCOA-and-Signed-Commits]] |
| Linear history | `required_linear_history` | Clean audit trail; merge commits obscure who approved what |
| Force-push block | `non_fast_forward` | Re-asserted so `release/*` branches inherit the safety floor |
| Deletion block | `deletion` | Same reason |

`required_review_thread_resolution: false` — i.e. unresolved review
comments do *not* block the merge, by design. Reviewers can still
withhold approval; we don't need both gates.

The JSON re-asserts `non_fast_forward` and `deletion` even though the
baseline ruleset already provides them, because the baseline targets
`main` and `develop` only and this ruleset extends the same floor to
`release/*`.

### Flip-to-active conditions for Ruleset A

Both of the following must be true:

1. A **clean Insights window** on `Organization → Settings → Rules →
   Insights` — no violations are being logged in evaluate mode.
2. A **non-developer approver** is set up for each `critical-trial`
   repo. ICH E6(R3) §3.16 four-eyes review cannot be satisfied by a
   single person, and zero bypass actors means a solo developer cannot
   merge anything once Ruleset A is active. This is an organisational
   gap to close (CCTC operations, not this repo) before flipping.

The ruleset itself is no longer the blocker — the organisational
reviewer gap is.

## Ruleset B — `cctc-regulated-non-critical`

JSON: [`rulesets/cctc-regulated-non-critical.json`](https://github.com/CCTC-team/.github/blob/main/rulesets/cctc-regulated-non-critical.json)

- **Scope:** repos with `system_category in [trial-governance, personal-data]`
- **Target branches:** `main`, `develop`
- **Mode:** `evaluate` (log-only) — pending flip to `active`
- **Bypass actors:** `OrganizationAdmin` (`bypass_mode: always`)
- **Org id:** `16889857`

Rules:

| Rule | Setting | Regulatory driver |
| --- | --- | --- |
| Require PR | `required_approving_review_count: 1` | System validation (`trial-governance`); UK-GDPR Art 5(1)(f) integrity (`personal-data`) |
| Dismiss stale reviews on push | `dismiss_stale_reviews_on_push: true` | Cheap uplift over a bare PR-required rule, no regulatory downside |
| Signed commits | `required_signatures` | UK-GDPR Art 5(1)(f) integrity; ALCOA+ attributability applies across all regulated categories — see [[ALCOA-and-Signed-Commits]] |

This ruleset deliberately does **not** re-assert `non_fast_forward` or
`deletion` — the baseline ruleset already covers them on `main` and
`develop`, and Ruleset B only targets those two branches anyway.

### Bypass actor — why `OrganizationAdmin` and not a named user

GitHub's REST API documents `actor_type: "User"` as supported in the
bypass-actor schema. In practice, **the API rejects `User` for
org-level rulesets** (the bypass type only works for repo-scoped
rulesets). The viable options at org scope are:

- `OrganizationAdmin` — bypass granted to anyone with the org-admin
  role. `actor_id` is ignored and passed `null`. Simplest; currently
  used.
- `Team` — bypass granted to members of a named team. Cleaner when
  more than one person holds the admin role and you want a specific
  named break-glass. Get the team id with
  `gh api /orgs/CCTC-team/teams/<team-slug> --jq .id` and set
  `{ "actor_id": <id>, "actor_type": "Team", "bypass_mode": "always" }`.

The plan is to **switch Ruleset B's bypass to a one-person Team** once
CCTC has more than one org admin. Today the org admin set is
effectively a single person, so the broader `OrganizationAdmin` scope
collapses to the same thing.

Every bypass event is captured in the **org audit log**. An incident
record should accompany each one.

### Flip-to-active conditions for Ruleset B

A **clean Insights window**. (Original preconditions listed naming a
single break-glass user; that was downgraded to `OrganizationAdmin`
after the API rejection above. The signed-commits prerequisite was
met when commit signing was set up for `rmh54` on 2026-05-26.)

## Ruleset for `system_category == none`

There is no category-specific ruleset for `none`. Baseline only:
force-push and deletion blocked on `main`/`develop`, direct push to
`main` still permitted. No regulatory driver.

## Out of scope for both category rulesets

**Required status checks** are per-repo, not org-wide. Workflow names
vary (a build job called `ci/build` in one repo might be `test` in
another), so status-check enforcement is added repo by repo as CI
lands rather than baked into the org ruleset.

## Applying a ruleset

The JSON in `rulesets/` currently carries `"enforcement": "evaluate"`
— matching the live state of both rulesets in the org. Once the
flip-to-active preconditions above are met for a ruleset, edit the
JSON to `"enforcement": "active"`, commit, and `PUT` it (see
[[Operations-Runbook]]).

Org admins apply each ruleset for the first time with one API call
after the relevant preconditions are met:

```bash
gh api -X POST /orgs/CCTC-team/rulesets \
  --input rulesets/cctc-regulated-non-critical.json

gh api -X POST /orgs/CCTC-team/rulesets \
  --input rulesets/cctc-critical-trial.json
```

### Evaluate-mode rollout

Recommended for multi-developer estates, and the rollout path actually
used for both current rulesets. Apply with `enforcement: evaluate`
first, watch `Organization → Settings → Rules → Insights` for a
couple of weeks; once violations are gone, edit the JSON to
`"enforcement": "active"` and re-apply with
`PUT /orgs/CCTC-team/rulesets/{id}`.

Single-developer estates can skip evaluate mode and go straight to
active — there's only one person who could trip a violation, and
they can fix their own setup quickly.

### Verifying a ruleset is live

```bash
gh api /orgs/CCTC-team/rulesets \
  --jq '.[] | select(.name == "cctc-critical-trial")'
```

### Updating a ruleset

Use `PUT /orgs/CCTC-team/rulesets/{id}` with the modified JSON. Get
the id from the verification query above (or from the IDs documented
at the top of each ruleset section here).

## Current state (2026-05-26)

| Ruleset | Id | Mode |
| --- | --- | --- |
| Baseline | (UI-applied) | `active` |
| `cctc-regulated-non-critical` | `16889857` | `evaluate` |
| `cctc-critical-trial` | `16892559` | `evaluate` |
