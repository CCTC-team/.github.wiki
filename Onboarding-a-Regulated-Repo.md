# Onboarding a regulated repo

Use this page when an existing CCTC repo needs to enter the compliance
framework — typically because the work it does has been re-scoped to
touch trial data, trial metadata, or personal data.

## The six things a regulated repo needs

1. `.github/compliance.schema.json` — canonical schema copy
2. `.compliance.yml` — repo-specific metadata (declare
   `validated_paths` if you've decided your validated set; otherwise
   omit and accept the gate's strict-mode default)
3. `README.md` carrying `<!-- compliance:banner -->`
4. `CONTRIBUTING-regulated.md` — canonical contributing rules
5. `.github/workflows/compliance.yml` — caller for the metadata
   validator
6. `.github/workflows/gxp-traceability.yml` — caller for the
   per-PR traceability gate (`enforcement: evaluate` initially)

All six are auto-installable by the drift workflow. You don't have to
hand-commit any of them — set the property, wait for drift, merge the
PR.

Beyond the six in-repo files, the repo needs one **out-of-repo**
artefact:

7. A **validation project** — a Projects v2 board copied from
   [`[TEMPLATE] Regulatory Compliance`](https://github.com/orgs/CCTC-team/projects/30)
   (Project number 30, org-level). One card per User Requirement.
   See [[Validation-Project-Template]] for the copy-and-name procedure.
   The traceability gate works without the board (it reads the
   issue body), but QA reads the board, so every regulated repo
   should have one.

## Step 1 — Set the org property

An org admin sets `system_category` on the repo:

```bash
gh api -X PATCH /orgs/CCTC-team/properties/values --input - <<'JSON'
{
  "repository_names": ["the-repo"],
  "properties": [
    { "property_name": "system_category", "value": "critical-trial" }
  ]
}
JSON
```

Pick the value carefully — see the table on [[Compliance-Framework]]:

| Value | Use when |
| --- | --- |
| `critical-trial` | Captures, transforms, or validates trial data |
| `trial-governance` | Trial metadata only (eTMF, CTMS, QMS, project trackers) |
| `personal-data` | Personal data with no trial nexus |

Use `none` (or leave unset) for pure infrastructure.

After the property is set, the next `sync-property-topics.yml` run
(daily at `23 3 * * *` UTC, or trigger manually with
`gh workflow run sync-property-topics.yml -f repos="the-repo"`) will
add the matching topic pill to the repo home page so the category is
visible at a glance. See [[System-Category-Property]].

## Step 2 — Let drift run

The nightly schedule (`37 4 * * *` UTC) will pick the repo up. If
you don't want to wait:

```bash
gh workflow run compliance-drift.yml -f repos="the-repo"
```

The workflow will open a PR titled **"Restore compliance scaffolding
(automated)"** on the branch `compliance-drift/auto`. The PR body
lists exactly what drifted — for a fresh onboarding that's all six
of:

- schema drift
- caller workflow missing
- compliance metadata missing (stubbed)
- README banner missing
- CONTRIBUTING-regulated.md drift
- gxp-traceability caller workflow missing (stubbed)

## Step 3 — Fill in the stubbed `.compliance.yml`

The auto-stubbed `.compliance.yml` is structurally valid but
inspector-shaped only after a human fills in the `TODO` fields. At
minimum:

- `regulatory_pillars[].notes` for `uk-statutory` (trial activity
  description) and `infra-security` (hosting posture)
- `csv_evidence` — URL or repo path to the validation pack
- `contacts.qa_lead` — actual person, not `TODO@cctc-team`
- `contacts.data_protection_officer`

For `critical-trial` repos, also verify the inspector-readiness
fields are honest:

- `audit_trail_kind` — `extractable` is the inspector-expected answer
- `account_model` — `named` is the safe answer; flag `shared` or
  `mixed` for remediation
- `pid_boundary` — usually `separated` for an EDC

Bump `last_reviewed` to today (or whatever date you actually did the
review), and merge the PR. This is now the audit-trail entry for
"repo X entered regulation on date Y".

## Step 4 — Verify the validator runs

After merge, the next PR against `main` will trigger
`.github/workflows/compliance.yml`, which calls the reusable
[[Compliance-Check-Workflow]]. Make sure it passes:

```bash
gh run list --workflow=compliance.yml --repo CCTC-team/the-repo -L 1
```

If it fails, the workflow Summary tab shows the full `.compliance.yml`
contents next to the error annotations — fix the YAML, push, re-run.

## Step 5 — Copy the validation project template

Open [`[TEMPLATE] Regulatory Compliance`](https://github.com/orgs/CCTC-team/projects/30)
(Project 30, org-level) and copy it via the "…" menu → **Make a
copy**. Name the copy `<repo-name> — Validation`, place it under the
`CCTC-team` org, and connect it to the regulated repo.

Add the regulated repo so issues opened from
[`feature.yml`](https://github.com/CCTC-team/.github/blob/main/.github/ISSUE_TEMPLATE/feature.yml)
/ [`validation.yml`](https://github.com/CCTC-team/.github/blob/main/.github/ISSUE_TEMPLATE/validation.yml)
can be added to the board. Each card mirrors the Risk ID and
Requirement ID from the issue body and carries the additional QA
fields (Test Type, Critical-to-Quality, Approver, QA Signoff Date,
Deviation Ref) listed in [[Validation-Project-Template]].

The board is **not** what the traceability gate reads (the gate reads
the issue body directly), but it is what QA reads when assembling the
audit evidence. Every regulated repo should have one.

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
  outside the `feature.yml` template and is missing the parseable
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
- One of Ruleset A or B, depending on `system_category`, currently
  in `enforcement: evaluate` — the rules will appear in the listing
  but will not block pushes yet. Check the **org-level Insights
  panel** at `Organization → Settings → Rules → Insights` for any
  evaluate-mode violations.

If the category ruleset doesn't appear at all, the
`repository_property` condition isn't matching — re-check the
`system_category` value on the repo. See [[Branch-Protection-Rulesets]]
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

## What does **not** need doing during onboarding

- **Labels** — already pushed by the nightly label-sync workflow.
  No action needed.
- **CODEOWNERS** — if the repo wants reviewer routing, add a
  `.github/CODEOWNERS` file by hand; this is repo-by-repo, not
  inherited. The rulesets' `require_code_owner_review` is a no-op
  when CODEOWNERS is empty, so adding it is non-blocking but
  recommended for `critical-trial` repos.
- **Required status checks** — added per-repo once CI workflow names
  are stable. Not part of the org rulesets.

## De-regulating a repo

Set `system_category` back to `none`:

```bash
gh api -X PATCH /orgs/CCTC-team/properties/values --input - <<'JSON'
{
  "repository_names": ["the-repo"],
  "properties": [
    { "property_name": "system_category", "value": "none" }
  ]
}
JSON
```

After this:

- The drift workflow stops touching the repo on its next run.
- Both rulesets stop targeting the repo (the
  `repository_property` condition filters by `system_category`).
- The repo's existing `.compliance.yml`, schema copy, banner, and
  contributing doc are **not** deleted — drift doesn't remove what
  it once added. Clean up by hand on a regular PR with a clear
  rationale in the description.

De-regulating should be a deliberate, written-down decision —
typically a system retirement or a scope change confirmed by QA.
