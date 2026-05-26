# Repository layout

Complete file-by-file reference. Anything below that links out points at
the canonical copy in `CCTC-team/.github` on `main`.

## Root

| Path | Purpose |
| --- | --- |
| `README.md` | Narrative overview of the whole repo. Mirrors most of this wiki's content. |
| `SECURITY.md` | Org-wide vulnerability reporting policy. Inherited by every private repo that does not ship its own. See [[Community-Health-Files]]. |
| `labels.json` | Canonical label set applied to every repo by the label-sync workflow. See [[Labels]]. |
| `compliance.schema.json` | JSON Schema for `.compliance.yml`. The drift workflow pushes a copy of this file into every regulated repo. See [[Compliance-Schema]]. |
| `.gitignore` | Excludes sandbox/agent overlays (host dotfiles bind-mounted by the Claude Code sandbox) and IDE/Claude state. |

## `.github/` — community defaults for the org

These files are inherited by every other private repo in the org that
does not define its own equivalent. See [[Community-Health-Files]]
for the inheritance rules in detail.

| Path | Purpose |
| --- | --- |
| `.github/CODEOWNERS` | Reviewers for **this** repo. CODEOWNERS is *not* inherited across the org — see [[Community-Health-Files]]. |
| `.github/pull_request_template.md` | Default PR template carrying the clinical/compliance checklist. |
| `.github/ISSUE_TEMPLATE/bug_report.yml` | Standard bug report form with severity, environment, application, PID-acknowledgement fields. |
| `.github/ISSUE_TEMPLATE/feature_request.yml` | Feature request form (deferred during alpha/beta). |
| `.github/ISSUE_TEMPLATE/validation.yml` | GCP Validation & Verification record form. |
| `.github/ISSUE_TEMPLATE/config.yml` | Disables blank issues; adds security advisory + support email contact links. |

## `.github/workflows/` — org automation

| Path | Purpose |
| --- | --- |
| `.github/workflows/sync-labels.yml` | Nightly + on-change run of [`scripts/sync-labels.sh`](https://github.com/CCTC-team/.github/blob/main/scripts/sync-labels.sh). Uses the `CCTC Label Sync` App token. See [[Labels]] and [[GitHub-Apps]]. |
| `.github/workflows/compliance-check.yml` | **Reusable** workflow regulated repos opt into via `uses:`. Validates `.compliance.yml`, banner, review date. See [[Compliance-Check-Workflow]]. |
| `.github/workflows/compliance-drift.yml` | Nightly drift correction; runs [`scripts/compliance-drift.sh`](https://github.com/CCTC-team/.github/blob/main/scripts/compliance-drift.sh) under the `CCTC Compliance Drift` App. See [[Compliance-Drift-Workflow]]. |

## `scripts/`

| Path | Purpose |
| --- | --- |
| `scripts/sync-labels.sh` | Idempotent label sync. Iterates `labels.json` and calls `gh label create --force` against each repo. See [[Labels]]. |
| `scripts/compliance-drift.sh` | Iterates regulated repos via the `system_category` custom property; restores missing scaffolding and opens (or refreshes) a single drift PR per repo. See [[Compliance-Drift-Workflow]]. |

## `rulesets/`

Both files are the *final-state* JSON for the org-level rulesets,
committed in the repo as the source of truth. They are applied via
`gh api -X POST /orgs/CCTC-team/rulesets`. See
[[Branch-Protection-Rulesets]].

| Path | Purpose |
| --- | --- |
| `rulesets/cctc-critical-trial.json` | Strictest ruleset. Applies to `system_category == critical-trial`. Targets `main`, `develop`, `release/*`. Zero bypass. |
| `rulesets/cctc-regulated-non-critical.json` | Applies to `system_category in [trial-governance, personal-data]`. Targets `main`, `develop`. `OrganizationAdmin` bypass. |

> **Note:** both rulesets are currently live in `enforcement: evaluate`
> (log-only) — see [[Branch-Protection-Rulesets]] for the flip-to-active
> conditions.

## `templates/compliance/` — files pushed into regulated repos

The drift workflow copies these into each regulated repo (or opens a PR
that does). Edit them here to change the rules for the whole org.

| Path | Purpose |
| --- | --- |
| `templates/compliance/.compliance.yml.example` | Starter metadata file. The drift workflow stubs this into a regulated repo that doesn't have one yet, templating `last_reviewed` to today. |
| `templates/compliance/CONTRIBUTING-regulated.md` | Engineer-facing behavioural rules for working in a regulated repo. Drift keeps this byte-identical across repos. |
| `templates/compliance/README-banner.md` | The `<!-- compliance:banner -->` block prepended to a regulated repo's README. Drift adds it when missing. |
| `templates/compliance/caller-workflow.yml` | Three-line caller pointing at the reusable `compliance-check.yml`. Drift adds this to repos that don't have it. |

## `docs/` — narrative documentation

| Path | Purpose |
| --- | --- |
| `docs/alcoa-sdlc-rationale.md` | Inspector-facing rationale for why signed commits are enforced across all regulated repos. Mirrored on the wiki at [[ALCOA-and-Signed-Commits]]. |
| `docs/commit-signing-setup.md` | Developer-facing SSH/GPG signing setup, including the self-hosted runner cases. |
| `docs/compliance-drift-app-setup.md` | Step-by-step provisioning runbook for the `CCTC Compliance Drift` GitHub App. |
