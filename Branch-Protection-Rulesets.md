# Branch protection — org-level rulesets

Branch protection at CCTC is enforced via **org-level Rulesets**, not
per-repo branch protection rules. Strictness is driven by
`regulatory_tier` (see [[Regulatory-Tier-Property]]) so that the
regulatory bucket — not a parallel ad-hoc classification — decides what
applies.

There are **four** rulesets in total: a baseline (live in `active`
across all repos), two category-specific branch rulesets keyed off
`regulatory_tier`, and a `target: tag` ruleset that makes published
version tags immutable. The three non-baseline rulesets are checked in
under `rulesets/` and currently run in `enforcement: evaluate`
(log-only); see "Flipping a ruleset from evaluate to active" below.

## Baseline ruleset (all repos)

Applies to every repo in the org. No bypass actors. Universal
guard-rails — accidents nobody should be able to commit to muscle
memory:

| Rule | Branches | Why |
| --- | --- | --- |
| Block force-push (`non_fast_forward`) | `main`, `develop` | Prevents history rewrites on shared branches |
| Block deletion | `main`, `develop` | Prevents accidental loss of the default/integration branch |

The baseline ruleset is applied and maintained directly in the
GitHub UI (`Organization → Settings → Rules`); the two category
rulesets live as JSON under `rulesets/` because they're the ones
that change more often.

## Ruleset A — `cctc-gcp-critical`

JSON: [`rulesets/cctc-gcp-critical.json`](https://github.com/CCTC-team/.github/blob/main/rulesets/cctc-gcp-critical.json)

- **Scope:** repos with `regulatory_tier == gcp-critical`
- **Target branches:** `main`, `develop`, `release/*`
- **Mode:** `evaluate` (log-only)
- **Bypass actors:** none (`bypass_actors: []`)
- **Ruleset id:** `16892559`

Rules:

| Rule | Setting | Regulatory driver |
| --- | --- | --- |
| Require PR | `required_approving_review_count: 1` | ICH E6(R3) Principle 10 (Roles and Responsibilities) + §3.10 (Quality Management); MHRA GxP-DI segregation of duties |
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

### Preconditions for flipping Ruleset A to active

Both of the following must be true before flipping to `active`:

1. A **clean Insights window** on `Organization → Settings → Rules →
   Insights` — no violations are being logged in evaluate mode.
2. **CODEOWNERS** (or an equivalent reviewer assignment) is set up
   for each `gcp-critical` repo such that any PR routes to at least
   one reviewer who is not the PR author. ICH E6(R3) Principle 10 +
   §3.10 (reinforced by MHRA GxP-DI segregation of duties) cannot be
   satisfied by a single person, and zero bypass actors means a PR
   with no available reviewer cannot merge once the ruleset is
   active. (§3.16 *Data and Records* is the right cite for the
   signing / audit-trail rule, not for four-eyes review.)

## Ruleset B — `cctc-regulated-non-critical`

JSON: [`rulesets/cctc-regulated-non-critical.json`](https://github.com/CCTC-team/.github/blob/main/rulesets/cctc-regulated-non-critical.json)

- **Scope:** repos with `regulatory_tier in [gcp-supporting, data-protection]`
- **Target branches:** `main`, `develop`
- **Mode:** `evaluate` (log-only)
- **Bypass actors:** `OrganizationAdmin` (`bypass_mode: always`)
- **Ruleset id:** `16889857`

Rules:

| Rule | Setting | Regulatory driver |
| --- | --- | --- |
| Require PR | `required_approving_review_count: 1` | System validation (`gcp-supporting`); UK-GDPR Art 5(1)(f) integrity (`data-protection`) |
| Dismiss stale reviews on push | `dismiss_stale_reviews_on_push: true` | Cheap uplift over a bare PR-required rule, no regulatory downside |
| Signed commits | `required_signatures` | UK-GDPR Art 5(1)(f) integrity; ALCOA+ attributability applies across all regulated categories — see [[ALCOA-and-Signed-Commits]] |

This ruleset deliberately does **not** re-assert `non_fast_forward` or
`deletion` — the baseline ruleset already covers them on `main` and
`develop`, and Ruleset B only targets those two branches anyway.

### Bypass actor — why `OrganizationAdmin` and not a named user

GitHub's REST API documents `actor_type: "User"` as supported in the
bypass-actor schema. In practice, **the API rejects `User` for
org-level rulesets** — the bypass type only works for repo-scoped
rulesets. The viable options at org scope are:

- `OrganizationAdmin` — bypass granted to anyone with the org-admin
  role. `actor_id` is ignored and passed `null`. Simplest, and the
  option currently in use.
- `Team` — bypass granted to members of a named team. Cleaner when
  you want a specific named break-glass distinct from the broader
  admin set. Get the team id with
  `gh api /orgs/CCTC-team/teams/<team-slug> --jq .id` and set
  `{ "actor_id": <id>, "actor_type": "Team", "bypass_mode": "always" }`.

Every bypass event is captured in the **org audit log**. An incident
record should accompany each one.

### Preconditions for flipping Ruleset B to active

A **clean Insights window** on `Organization → Settings → Rules →
Insights` — no violations being logged in evaluate mode.

## Ruleset C — `cctc-tag-immutability`

JSON: [`rulesets/cctc-tag-immutability.json`](https://github.com/CCTC-team/.github/blob/main/rulesets/cctc-tag-immutability.json)

A separate **`target: tag`** ruleset (not part of the branch rulesets
above), introduced with the release pipeline (see [[Release-Process]]).

- **Scope:** all regulated repos (`regulatory_tier in [gcp-critical,
  gcp-supporting, data-protection]`)
- **Target refs:** `refs/tags/v*`
- **Mode:** `evaluate` (log-only)
- **Bypass actors:** none (`bypass_actors: []`)

Rules:

| Rule | Setting | Why |
| --- | --- | --- |
| Block tag deletion | `deletion` | A published version tag is a release record — it must not vanish |
| Block tag force-update | `non_fast_forward` | A `v*` tag can never be moved or re-pointed, matching the immutability of the released image digest |

**Zero bypass actors** — a released version tag is immutable, full
stop. This is the inspection-resilience payoff of the release pipeline:
the signed `v*` tag, the published GitHub Release, and the GHCR image
digest are all fixed and mutually consistent. The release workflow
additionally refuses to publish an *unsigned* tag, and the `tag` build
target must use `git tag -s` (see [[Release-Build-Contract]]).

### Preconditions for flipping Ruleset C to active

A **clean Insights window** in evaluate mode. Until flipped to `active`,
tag immutability is documented intent, not an enforced control — a tag
could still be moved or deleted.

## Ruleset for `regulatory_tier == none`

There is no category-specific ruleset for `none`. Baseline only:
force-push and deletion blocked on `main`/`develop`, direct push to
`main` still permitted. No regulatory driver.

## Out of scope for both category rulesets

**Required status checks** are per-repo, not org-wide. Workflow names
vary (a build job called `ci/build` in one repo might be `test` in
another), so status-check enforcement is added repo by repo as CI
lands rather than baked into the org ruleset.

## Applying a ruleset

The JSON in `rulesets/` carries the desired `"enforcement"` value
(currently `"evaluate"` for both files). To apply for the first time:

```bash
gh api -X POST /orgs/CCTC-team/rulesets \
  --input rulesets/cctc-regulated-non-critical.json

gh api -X POST /orgs/CCTC-team/rulesets \
  --input rulesets/cctc-gcp-critical.json

gh api -X POST /orgs/CCTC-team/rulesets \
  --input rulesets/cctc-tag-immutability.json
```

### Verifying a ruleset is live

```bash
gh api /orgs/CCTC-team/rulesets \
  --jq '.[] | select(.name == "cctc-gcp-critical")'
```

### Updating a ruleset

Use `PUT /orgs/CCTC-team/rulesets/{id}` with the modified JSON. Get
the id from the verification query above (or from the IDs documented
at the top of each ruleset section here).

### Flipping a ruleset from evaluate to active

Once the preconditions in the relevant ruleset section above are
met:

1. Edit `rulesets/<name>.json`: `"enforcement": "evaluate"` →
   `"enforcement": "active"`.
2. `gh api -X PUT /orgs/CCTC-team/rulesets/<id> --input rulesets/<name>.json`.
3. Commit the JSON change so the in-repo file matches the live state.

The general pattern: apply with `"enforcement": "evaluate"`, watch
`Organization → Settings → Rules → Insights` until no further
violations are being logged, then flip to `"active"` using the steps
above.
