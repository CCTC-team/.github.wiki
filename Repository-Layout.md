# Repository layout

Complete file-by-file reference. Anything below that links out points at
the canonical copy in `CCTC-team/.github` on `main`.

## Root

| Path | Purpose |
| --- | --- |
| `README.md` | Narrative overview of the whole repo. Mirrors most of this wiki's content. |
| `SECURITY.md` | Org-wide vulnerability reporting policy. Inherited by every repo in the org that does not ship its own. See [[Community-Health-Files]]. |
| `labels.json` | Canonical label set applied to every repo by the label-sync workflow. See [[Labels]]. |
| `compliance.schema.json` | JSON Schema for `.compliance.yml`. The drift workflow pushes a copy of this file into every regulated repo. See [[Compliance-Schema]]. |
| `release-targets.schema.json` | JSON Schema for the per-repo `.github/release-targets.yml` build-target manifest the release workflow binds to. See [[Release-Build-Contract]]. |

## `profile/` — org GitHub home page

| Path | Purpose |
| --- | --- |
| `profile/README.md` | Rendered by GitHub on the [organisation home page](https://github.com/CCTC-team). Lists the public REDCap External Modules; the rest of the org's estate is internal. |

## `.github/` — community defaults for the org

These files are inherited by every other repo in the org (public and
private) that does not define its own equivalent. See
[[Community-Health-Files]] for the inheritance rules in detail.

| Path | Purpose |
| --- | --- |
| `.github/CODEOWNERS` | Reviewers for **this** repo. CODEOWNERS is *not* inherited across the org — see [[Community-Health-Files]]. |
| `.github/pull_request_template.md` | Default PR template carrying the clinical/compliance checklist. |
| `.github/ISSUE_TEMPLATE/bug_report.yml` | Standard bug report form with severity, environment, application, PID-acknowledgement fields. |
| `.github/ISSUE_TEMPLATE/feature_request.yml` | Lightweight feature request form (deferred during alpha/beta). |
| `.github/ISSUE_TEMPLATE/regulated_feature.yml` | Regulated feature (V&V) form. Captures Risk ID, Requirement ID, `User spec:` (a `.spec` URS file) and `Feature link:` (Gherkin `.feature` files). Auto-applies `regulated` + `validation` labels. Body fields are parsed and read by the GxP traceability gate. |
| `.github/ISSUE_TEMPLATE/config.yml` | Disables blank issues; adds security advisory + support email contact links. |
| `.github/project-enforcement.yml` | On/evaluate/active switchboard read by the project-enforcement poller + audit. Lists every monitored lifecycle board and the per-check / per-status mode. See [[Project-Board-Enforcement]]. |

## `.github/workflows/` — org automation

| Path | Purpose |
| --- | --- |
| `.github/workflows/sync-labels.yml` | Nightly + on-change run of [`scripts/sync-labels.sh`](https://github.com/CCTC-team/.github/blob/main/scripts/sync-labels.sh). Uses the `CCTC Label Sync` App token. See [[Labels]] and [[GitHub-Apps]]. |
| `.github/workflows/sync-property-topics.yml` | Daily + on-change run of [`scripts/sync-property-topics.sh`](https://github.com/CCTC-team/.github/blob/main/scripts/sync-property-topics.sh). Mirrors the org `regulatory_tier` property onto each repo as a topic pill so the value is visible on the repo home page. Uses the `CCTC Property Sync` App token. See [[Regulatory-Tier-Property]] and [[GitHub-Apps]]. |
| `.github/workflows/compliance-check.yml` | **Reusable** workflow regulated repos opt into via `uses:`. Validates `.compliance.yml`, banner, review date. See [[Compliance-Check-Workflow]]. |
| `.github/workflows/compliance-drift.yml` | Nightly drift correction; runs [`scripts/compliance-drift.sh`](https://github.com/CCTC-team/.github/blob/main/scripts/compliance-drift.sh) under the `CCTC Compliance Drift` App. See [[Compliance-Drift-Workflow]]. |
| `.github/workflows/gxp-traceability.yml` | **Reusable** PR gate that enforces Risk ID + Requirement ID traceability on changes touching `validated_paths`. Opt-in via caller. See [[GxP-Traceability-Gate]]. |
| `.github/workflows/project-enforcement.yml` | 5-minute poller that diffs each regulated lifecycle board against a snapshot on the `_project-state` branch and dispatches each card change to the checks under `scripts/project_enforcement/`. See [[Project-Board-Enforcement]]. |
| `.github/workflows/project-card-promote.yml` | **Reusable** PR-driven forward-only promoter (`Code review` / `V&V tests pass`). Callers live in regulated repos. See [[Project-Board-Enforcement]]. |
| `.github/workflows/project-audit.yml` | Nightly (02:00 UTC) sweep that maintains a rolling `Project enforcement drift` issue per board and discovers unmonitored lifecycle clones. See [[Project-Board-Enforcement]]. |
| `.github/workflows/release.yml` | **Reusable** release workflow: builds the repo's container image(s) — one per component — pushes each to GHCR by digest, generates an SBOM per image, signs a release manifest over the digests, and cuts a Release with the validation evidence. Opt-in via caller. See [[Release-Process]] and [[Release-Build-Contract]]. |

All nine workflows run on `ubuntu-latest` GitHub-hosted runners.

## `scripts/`

| Path | Purpose |
| --- | --- |
| `scripts/sync-labels.sh` | Idempotent label sync. Iterates `labels.json` and calls `gh label create --force` against each repo. See [[Labels]]. |
| `scripts/sync-property-topics.sh` | Reads the `regulatory_tier` org property and reconciles each repo's topic list so the current value appears as a topic pill on the repo home page. See [[Regulatory-Tier-Property]]. |
| `scripts/compliance-drift.sh` | Iterates regulated repos via the `regulatory_tier` custom property; restores missing scaffolding and opens (or refreshes) a single drift PR per repo. See [[Compliance-Drift-Workflow]]. |
| `scripts/project_enforcement/` | Python package consumed by the three project-enforcement workflows: snapshot/diff, field resolver, state machine, side-effects (`actions.py`), evidence fetcher, body parser, checkbox parser, transition + drift checks, eight per-status preconditions, the nightly audit, and the PR-promoter decision logic. 200+ unit tests. See [[Project-Board-Enforcement]]. |
| `scripts/release/` | Python package used by the release + compliance-check workflows: the build-target contract checker (`contract.py`), the manifest accessors (`manifest.py`), the milestone-scoped CtQ-anchored notes generator (`notes.py`), and the grype SBOM-scan summariser (`sbom_scan.py`). Pure, unit-tested. See [[Release-Build-Contract]] and [[Release-Process]]. |
| `scripts/ops/rename-pq-review-to-user-acceptance.sh` | One-time, dry-run-by-default, idempotent board-migration script. Renames the lifecycle board's `PQ review` status option to `User acceptance` and the `PQ Approver` / `PQ Signoff Date` fields to `Acceptance Approver` / `Acceptance Signoff Date`, in place (preserving option IDs). Run at cutover, only once the matching code change has merged to `main`. |

## `rulesets/`

These files are the JSON for the org-level rulesets, committed in the
repo as the source of truth. They are applied via
`gh api -X POST /orgs/CCTC-team/rulesets`. See
[[Branch-Protection-Rulesets]].

| Path | Purpose |
| --- | --- |
| `rulesets/cctc-gcp-critical.json` | Strictest branch ruleset. Applies to `regulatory_tier == gcp-critical`. Targets `main`, `develop`, `release/*`. Zero bypass. |
| `rulesets/cctc-regulated-non-critical.json` | Branch ruleset for `regulatory_tier in [gcp-supporting, data-protection]`. Targets `main`, `develop`. `OrganizationAdmin` bypass. |
| `rulesets/cctc-tag-immutability.json` | `target: tag` ruleset over `refs/tags/v*` for all regulated tiers. Blocks tag deletion + force-update so a published `v*` tag is immutable. Zero bypass. |

All three files carry `"enforcement": "evaluate"` (log-only). Flip to
`"active"` and re-apply with `PUT /orgs/CCTC-team/rulesets/{id}` to
start blocking. See [[Branch-Protection-Rulesets]].

## `templates/compliance/` — files pushed into regulated repos

The drift workflow copies these into each regulated repo (or opens a PR
that does). Edit them here to change the rules for the whole org.

| Path | Purpose |
| --- | --- |
| `templates/compliance/.compliance.yml.example` | Starter metadata file. The drift workflow stubs this into a regulated repo that doesn't have one yet, templating `last_reviewed` to today. |
| `templates/compliance/CONTRIBUTING-regulated.md` | Engineer-facing behavioural rules for working in a regulated repo. Drift keeps this byte-identical across repos. |
| `templates/compliance/README-banner.md` | The `<!-- compliance:banner -->` block prepended to a regulated repo's README. Drift adds it when missing. |
| `templates/compliance/caller-workflow.yml` | Caller pointing at the reusable `compliance-check.yml`. Drift adds this to repos that don't have it (then leaves it alone — repos own their callers). |
| `templates/compliance/gxp-traceability-caller.yml` | Caller for the reusable `gxp-traceability.yml` gate. Stubbed by drift in `enforcement: evaluate` if missing; **never overwritten** so a repo's flip to `active` is sticky. See [[GxP-Traceability-Gate]]. |
| `templates/compliance/project-card-promote-caller.yml` | Caller for the reusable `project-card-promote.yml` workflow. Stubbed by drift if missing; **never overwritten**. Reads `vars.LIFECYCLE_PROJECT_NUMBER` from the regulated repo; no-ops if unset. See [[Project-Board-Enforcement]]. |
| `templates/compliance/release.yml` | Release-notes auto-categorisation config, shipped as `.github/release.yml`. Stubbed by drift if missing. See [[Release-Process]]. |
| `templates/compliance/release-caller.yml` | Caller for the reusable `release.yml` workflow (`on: push` of a `v*` tag). Stubbed by drift if missing; **never overwritten** so a repo's `enforcement`/`approvers_team` tuning is sticky. See [[Release-Process]]. |
| `templates/compliance/release-authorize-caller.yml` | Caller for the reusable `release-authorize.yml` workflow (`on: issue_comment`). Publishes a gated draft release on a `/approve` from a non-author `qa-approvers` member; needs the `QA_ORG_READ_TOKEN` secret. Stubbed by drift if missing; **never overwritten**. See [[Release-Process]]. |
| `templates/compliance/release-targets.yml.example` | Worked build-target manifest. Drift stubs it as `.github/release-targets.yml` if missing, TODO-flagged for the owner to fill in. See [[Release-Build-Contract]]. |
| `templates/compliance/regulatory-tier-assessment.md` | Per-repo proforma capturing the categorisation decision *and* the reasoning. Copied by hand into each regulated repo at `docs/compliance/regulatory-tier-assessment.md` and signed by QA. Not auto-installed by drift — it is the human decision the rest of the framework depends on. See [[Regulatory-Tier-Questionnaire]]. |

## `docs/` — narrative documentation

| Path | Purpose |
| --- | --- |
| `docs/alcoa-sdlc-rationale.md` | Inspector-facing rationale for why signed commits are enforced across all regulated repos. Mirrored on the wiki at [[ALCOA-and-Signed-Commits]]. |
| `docs/risk-proportionality-rationale.md` | Companion to `alcoa-sdlc-rationale.md`: inspector-facing rationale (ICH E6(R3) Principle 7) for why a uniform `gcp-critical` ruleset + traceability-gate floor is the *proportionate minimum*, with per-feature proportionality living above it. Referenced from the README branch-protection strategy. |
| `docs/commit-signing-setup.md` | Developer-facing SSH/GPG signing setup, including the self-hosted runner cases. |
| `docs/release-process.md` | The milestone/Release/pull-agent model and the regulated-Release artifact set (inspector-facing). Mirrored on the wiki at [[Release-Process]]. |
| `docs/release-authorisation.md` | The ChatOps `/approve` release gate (the Team-compatible replacement for an Enterprise `production` Environment) + technical evidence, and the electronic-signature residual gap. See [[Release-Process]]. |
| `docs/release-authorisation-token-setup.md` | How to provision the `QA_ORG_READ_TOKEN` (org Members:read) the authorisation workflow uses to verify `qa-approvers` membership server-side, and why the default `GITHUB_TOKEN` cannot. See [[Release-Process]]. |
| `docs/compliance-drift-app-setup.md` | Step-by-step provisioning runbook for the `CCTC Compliance Drift` GitHub App. |
| `docs/project-enforcement-app-setup.md` | Provisioning runbook for the token the three project-enforcement workflows share. Presents two options (expand the Compliance Drift App vs. stand up a separate `CCTC Project Enforcement` App) side-by-side; the user picks one before secrets are created. See [[Project-Board-Enforcement]] and [[GitHub-Apps]]. |
| `docs/regulatory-tier-questionnaire.md` | The four-section decision tree (`regulatory_tier`, `gamp_category`, `regulatory_pillars`, inspector-readiness) with 19 worked examples and borderline-case rationale. Source of the categorisation method. Mirrored on the wiki at [[Regulatory-Tier-Questionnaire]]. |
