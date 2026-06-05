# Onboarding a regulated repo

Use this page when:

- A **new software artefact is being inception'd** and you need to
  decide whether it belongs in the regulated estate at all, or
- An **existing CCTC repo** needs to enter the framework because
  the work it does has been re-scoped to touch trial data, trial
  metadata, or personal data.

In both cases the first thing to do is **not** to set the org
property — it is to run the categorisation questionnaire, complete
the proforma, and have QA sign it off. The org property is the
mechanical consequence of that decision, not the decision itself.

## The eight things a regulated repo needs

1. `docs/compliance/regulatory-tier-assessment.md` — completed
   proforma; QA-signed. **This is the entry ticket. Without it the
   org property has no audit-trailed justification.**
2. `.github/compliance.schema.json` — canonical schema copy
3. `.compliance.yml` — repo-specific metadata (declare
   `validated_paths` if you've decided your validated set; otherwise
   omit and accept the gate's strict-mode default)
4. `README.md` carrying `<!-- compliance:banner -->`
5. `CONTRIBUTING-regulated.md` — canonical contributing rules
6. `.github/workflows/compliance.yml` — caller for the metadata
   validator
7. `.github/workflows/gxp-traceability.yml` — caller for the
   per-PR traceability gate (`enforcement: evaluate` initially)
8. `.github/workflows/project-card-promote.yml` — caller for the
   forward-only PR-driven card promoter. Reads
   `vars.LIFECYCLE_PROJECT_NUMBER`; no-ops until you set the
   variable to the lifecycle board this repo's cards live on. See
   [[Project-Board-Enforcement]].

Items 2–8 are auto-installable by the drift workflow — once the
property is set, the nightly run will stub them. Item 1 is **not**
auto-installed: it is the human decision the rest of the system
depends on, and only the technical lead + QA reviewer can produce
it. Commit the proforma by hand (signed commit) before the property
is set.

Beyond those, the repo needs two **out-of-repo** artefacts:

9. A **validation project** — a Projects v2 board copied from
   [`[TEMPLATE] Regulated Feature Lifecycle`](https://github.com/orgs/CCTC-team/projects/30)
   (Project number 30, org-level). One card per User Requirement.
   See [[Validation-Project-Template]] for the copy-and-name procedure.
10. A **`LIFECYCLE_PROJECT_NUMBER` repo variable** pointing at the
    project number from #9, plus a `projects:` entry for that board
    in `.github/project-enforcement.yml`. Without these, the
    promoter caller from #8 no-ops on every PR and the audit's
    unmonitored-clone discovery flags the board. See
    [[Project-Board-Enforcement]].

## Step 0 — Run the categorisation questionnaire

Before any GitHub state changes, the technical lead drafts the
proforma at [`templates/compliance/regulatory-tier-assessment.md`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/regulatory-tier-assessment.md)
and works through the questionnaire at [`docs/regulatory-tier-questionnaire.md`](https://github.com/CCTC-team/.github/blob/main/docs/regulatory-tier-questionnaire.md).
The wiki orientation is at [[Regulatory-Tier-Questionnaire]].

Outcomes:

- Section A — `regulatory_tier` value (`gcp-critical` /
  `gcp-supporting` / `data-protection` / `none`).
- Section B — `gamp_category` (3 / 4 / 5; `gcp-critical` is
  restricted to 4 or 5).
- Section C — which `regulatory_pillars` are `in-scope` /
  `partial` / `out-of-scope`, with rationale per pillar.
- Section D — for `gcp-critical` only, the inspector-readiness
  fields (`audit_trail_kind`, `account_model`, `pid_boundary`,
  `retention_years`, `csv_evidence`, and the `requirements.*` block).

The QA reviewer named in `contacts.qa_lead` checks the cross-check
list at the bottom of the proforma and signs the commit that adds
it to the repo. **The signed commit is the QA signature** —
unsigned commits do not count as sign-off.

If Section A landed on `none`, stop here. The rest of this page
does not apply. Record the "considered and ruled out" decision in
the QMS so it is recoverable if the system later changes scope.

## Step 1 — Set the org property

With Step 0 signed off, an org admin sets `regulatory_tier` on the
repo:

```bash
gh api -X PATCH /orgs/CCTC-team/properties/values --input - <<'JSON'
{
  "repository_names": ["the-repo"],
  "properties": [
    { "property_name": "regulatory_tier", "value": "gcp-critical" }
  ]
}
JSON
```

Pick the value carefully — see the table on [[Compliance-Framework]]:

| Value | Use when |
| --- | --- |
| `gcp-critical` | Captures, transforms, or validates trial data |
| `gcp-supporting` | Trial metadata only (eTMF, CTMS, QMS, project trackers) |
| `data-protection` | Personal data with no trial nexus |

Use `none` (or leave unset) for pure infrastructure.

After the property is set, the next `sync-property-topics.yml` run
(daily at `23 3 * * *` UTC, or trigger manually with
`gh workflow run sync-property-topics.yml -f repos="the-repo"`) will
add the matching topic pill to the repo home page so the category is
visible at a glance. See [[Regulatory-Tier-Property]].

## Step 2 — Let drift run

The nightly schedule (`37 4 * * *` UTC) will pick the repo up. If
you don't want to wait:

```bash
gh workflow run compliance-drift.yml -f repos="the-repo"
```

The workflow will open a PR titled **"Restore compliance scaffolding
(automated)"** on the branch `compliance-drift/auto`. The PR body
lists exactly what drifted — for a fresh onboarding that's all seven
of:

- schema drift
- caller workflow missing
- compliance metadata missing (stubbed)
- README banner missing
- CONTRIBUTING-regulated.md drift
- gxp-traceability caller workflow missing (stubbed)
- project-card-promote caller workflow missing (stubbed)

The project-card-promote caller is stubbed but will **no-op** on every
PR until you set the repo variable in Step 4 below — it reads
`vars.LIFECYCLE_PROJECT_NUMBER` to know which lifecycle board this
repo's cards live on. See [[Project-Board-Enforcement]].

## Step 3 — Fill in the stubbed `.compliance.yml` from the proforma

The auto-stubbed `.compliance.yml` is structurally valid but
inspector-shaped only after a human fills in the `TODO` fields.
**The source of those values is the Step 0 proforma** — copy each
field across rather than re-deciding it here. At minimum:

- `regulatory_tier` and `gamp_category` — from proforma Sections A
  and B. The schema rejects a `gcp-critical` with `gamp_category:
  3`.
- `regulatory_pillars[]` with `status` and `notes` for each — from
  proforma Section C. Include all six pillars, including the
  `out-of-scope` ones.
- `csv_evidence` — URL or repo path to the validation pack, taken
  from the proforma's Section D row of the same name.
- `contacts.qa_lead` — actual person, not `TODO@cctc-team`.
- `contacts.data_protection_officer`.

For `gcp-critical` repos, also copy the inspector-readiness fields
from proforma Section D — `audit_trail_kind`, `account_model`,
`pid_boundary`, `retention_years`, and the `requirements.*` block
(`audit_trail`, `electronic_signatures`, `validation_documentation`,
`change_control`, `access_review_frequency`). The schema's `allOf`
conditional requires the `requirements` object to be present and
to carry at least `audit_trail`, `validation_documentation`, and
`change_control`.

Honesty checks worth re-stating:

- `audit_trail_kind` — `extractable` is the inspector-expected answer.
- `account_model` — `named` is the safe answer; flag `shared` or
  `mixed` for remediation.
- `pid_boundary` — usually `separated` for an EDC.
- `retention_years` — for trials with applications submitted on or
  after **28 April 2026** (SI 2025/538 commencement), use **25**.
  Pre-amendment trials remain on the 2004 Regs' 5-year rule;
  record which regime applies in the proforma rationale.

Bump `last_reviewed` to today (or whatever date you actually did the
review), and merge the PR. This is now the audit-trail entry for
"repo X entered regulation on date Y".

If any of these values disagrees with the proforma after filling in,
the proforma is wrong (the proforma is the decision; the YAML is a
restatement). Fix the proforma, re-sign, and copy across again.

## Step 4 — Verify the validator runs

After merge, the next PR against `main` will trigger
`.github/workflows/compliance.yml`, which calls the reusable
[[Compliance-Check-Workflow]]. Make sure it passes:

```bash
gh run list --workflow=compliance.yml --repo CCTC-team/the-repo -L 1
```

If it fails, the workflow Summary tab shows the full `.compliance.yml`
contents next to the error annotations — fix the YAML, push, re-run.

## Step 5 — Copy the validation project template and wire it up

Open [`[TEMPLATE] Regulated Feature Lifecycle`](https://github.com/orgs/CCTC-team/projects/30)
(Project 30, org-level) and copy it via the "…" menu → **Make a
copy**. Name the copy `<repo-name> — Validation`, place it under the
`CCTC-team` org, and connect it to the regulated repo.

Add the regulated repo so issues opened from
[`regulated_feature.yml`](https://github.com/CCTC-team/.github/blob/main/.github/ISSUE_TEMPLATE/regulated_feature.yml)
can be added to the board. Each card mirrors the Risk ID and
Requirement ID from the issue body and carries the additional QA
fields (Test Type, Critical-to-Quality, Acceptance Approver,
Acceptance Signoff Date, QA Approver, QA Signoff Date, Deviation Ref)
listed in
[[Validation-Project-Template]].

Then bring the board into project-board enforcement:

1. In `CCTC-team/.github`, edit
   [`.github/project-enforcement.yml`](https://github.com/CCTC-team/.github/blob/main/.github/project-enforcement.yml)
   and add a `projects:` entry naming this board (owner, number,
   display name). Merge the PR.
2. Set the repo variable so the PR-driven promoter knows which
   board this repo's cards live on:

   ```bash
   gh variable set LIFECYCLE_PROJECT_NUMBER -R CCTC-team/the-repo --body <project-number>
   ```

Without step 2 the project-card-promote caller workflow no-ops on
every PR and prints a step-summary line. Without step 1 the
unmonitored-clone discovery in the nightly audit will flag the
board.

See [[Project-Board-Enforcement]] for what the subsystem enforces
once the board is wired in.

## Step 6 — Watch the GxP traceability gate in evaluate mode

Drift will have stubbed `.github/workflows/gxp-traceability.yml` in
`enforcement: evaluate`. Open a PR that touches one of the paths you
expect to be validated, with a `Closes #N` link to a regulated issue,
and confirm the **Traceability gate** step summary appears on the
PR with the Risk ID / Requirement ID table populated.

Watch a cycle of real PRs (typically 1–2 weeks) for false positives:

- PRs flagged that shouldn't be — adjust `validated_paths` /
  `exempt_paths` in `.compliance.yml`.
- PRs that pass but shouldn't — usually means the issue was created
  outside the `regulated_feature.yml` template and is missing the parseable
  `Risk ID:` / `Requirement ID:` lines.

Once the gate is producing zero false positives, flip the caller's
`enforcement` to `active` and add the `gate / gate` status check to
the repo's branch protection. See [[GxP-Traceability-Gate]] for the
full rollout sequence.

## Step 7 — Confirm the ruleset applies

```bash
gh api /repos/CCTC-team/the-repo/rules/branches/main
```

This lists every rule currently active on `main` in the repo. You
should see:

- Baseline: `non_fast_forward`, `deletion` (always-on, `active` mode)
- One of Ruleset A or B, depending on `regulatory_tier`, currently
  in `enforcement: evaluate` — the rules will appear in the listing
  but will not block pushes yet. Check the **org-level Insights
  panel** at `Organization → Settings → Rules → Insights` for any
  evaluate-mode violations.

If the category ruleset doesn't appear at all, the
`repository_property` condition isn't matching — re-check the
`regulatory_tier` value on the repo. See [[Branch-Protection-Rulesets]]
for the flip-to-active conditions.

## Step 8 — Make sure committers can sign

Every developer pushing to the repo must have commit signing set up.
Once Ruleset A or B flips to `active`, unsigned commits will be
rejected at `git push` time and the developer experience is
"why isn't my push going through?". Front-run that:

- Send each committer to [`docs/commit-signing-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/commit-signing-setup.md).
- Spot-check the latest commit signature on `main`:
  ```bash
  gh api /repos/CCTC-team/the-repo/commits/main \
    --jq '.commit.verification.verified'
  ```
  Should print `true`.

## Step 9 — Grant the repo access to the release-signing key (repos that cut releases)

A regulated repo that ships a deployable artifact runs the org release
workflow, which **signs the release manifest** with the org signing key
(secret `RELEASE_SIGNING_KEY`). That secret is scoped to *selected*
repositories, so a newly onboarded repo must be **added to its repository
access list** — there is no new key and no `allowed_signers` change (one
key serves every regulated repo):

- **Org → Settings → Secrets and variables → Actions → `RELEASE_SIGNING_KEY`
  → Repository access → add the new repo.** (The release caller, pushed by
  drift, already passes the secret through — nothing per-repo to author.)
- Miss this and the repo's first `active` release fails at the signing step
  (an `evaluate` dry-run only warns and leaves the manifest unsigned).

Full key setup and rotation: [`docs/release-signing-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/release-signing-setup.md).

## Step 10 — Grant the QA-approver team **Read** on the repo

Every repo in regulatory scope grants the standing org team **`qa-approvers`**
**Read** access — and *only* Read:

```bash
gh api -X PUT orgs/CCTC-team/teams/qa-approvers/repos/CCTC-team/the-repo \
  -f permission=pull          # "pull" == Read
```

Why this is an onboarding step, and why Read:

- **`qa-approvers` is the QA sign-off role** across the regulated estate — the
  same role that signs the board's `QA approved` status and, for repos that cut
  releases, **authorises production publication** by commenting `/approve` on the
  digest-bound authorisation issue (the Team-compatible ChatOps gate that replaces
  an Enterprise-only `production` Environment approval — see [[Release-Process]] and
  [`docs/release-authorisation.md`](https://github.com/CCTC-team/.github/blob/main/docs/release-authorisation.md)).
  Granting Read at onboarding means the gate is wireable the moment the repo cuts
  its first release — no scramble later.
- **Read, never Write.** A release approver must not be able to change the
  artifact they authorise. Write would let them push code, merge PRs, or edit the
  release workflow — destroying the independence the QA gate exists to provide
  (segregation of duties, ICH E6(R3) §3.16). Commenting `/approve` on an issue
  needs only Read, which is the access ceiling for this team on every regulated
  repo.

Repos that never cut releases still grant the Read so the QA role has consistent,
audit-trailed visibility across the whole regulated estate.

### Step 10b — Grant the repo access to the `QA_ORG_READ_TOKEN` secret

A release-cutting repo also needs access to the org secret **`QA_ORG_READ_TOKEN`**
— the org-read token the authorisation workflow uses to verify `qa-approvers`
membership server-side (the default `GITHUB_TOKEN` cannot read org teams). It is
shared org-wide, so onboarding only grants the existing secret to the new repo.

**This is a standing, recurring control.** The secret's *Selected repositories*
list is the authoritative set of regulated release-cutting repos, and it must be
extended **every time a new repo enters the regulatory tier** — it does not
inherit or self-update. Miss it and the new repo's every `/approve` resolves to a
non-member, so its gated releases can never publish.

Grant it either way — **but mind the difference**:

- **UI** (Org → Settings → Secrets and variables → Actions → `QA_ORG_READ_TOKEN`
  → Repository access → *Selected repositories*): the picker **adds** the new
  repo to the existing list. Tick the new repo and save.
- **CLI**: `--repos` **replaces** the whole access set, so you must pass the
  **full** list of every release-cutting repo, not just the new one:

  ```bash
  # --repos REPLACES the access set — list every regulated release-cutting repo.
  gh secret set QA_ORG_READ_TOKEN --org CCTC-team --visibility selected \
    --repos CCTC-team/the-repo,CCTC-team/TrialView   # the complete set
  ```

The `release-authorize` caller (`.github/workflows/release-authorize.yml`) that
consumes it is stubbed automatically by the compliance-drift workflow — nothing
per-repo to author. Full provisioning:
[`docs/release-authorisation-token-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/release-authorisation-token-setup.md).

## What does **not** need doing during onboarding

- **Labels** — already pushed by the nightly label-sync workflow.
  No action needed.
- **CODEOWNERS** — if the repo wants reviewer routing, add a
  `.github/CODEOWNERS` file by hand; this is repo-by-repo, not
  inherited. The rulesets' `require_code_owner_review` is a no-op
  when CODEOWNERS is empty, so adding it is non-blocking but
  recommended for `gcp-critical` repos.
- **Required status checks** — added per-repo once CI workflow names
  are stable. Not part of the org rulesets.

## De-regulating a repo

Set `regulatory_tier` back to `none`:

```bash
gh api -X PATCH /orgs/CCTC-team/properties/values --input - <<'JSON'
{
  "repository_names": ["the-repo"],
  "properties": [
    { "property_name": "regulatory_tier", "value": "none" }
  ]
}
JSON
```

After this:

- The drift workflow stops touching the repo on its next run.
- Both rulesets stop targeting the repo (the
  `repository_property` condition filters by `regulatory_tier`).
- The repo's existing `.compliance.yml`, schema copy, banner, and
  contributing doc are **not** deleted — drift doesn't remove what
  it once added. Clean up by hand on a regular PR with a clear
  rationale in the description.

De-regulating should be a deliberate, written-down decision —
typically a system retirement or a scope change confirmed by QA.
