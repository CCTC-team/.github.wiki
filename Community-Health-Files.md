# Community health files

GitHub treats a small set of files in an org-level `.github` repo as
*community defaults* — any other repo in the org that does **not** ship
its own equivalent inherits these. `CCTC-team/.github` is **public**,
so the defaults propagate to every repo in the org, public and private
alike. (A private `.github` repo would only propagate to other private
repos in the same org — GitHub's platform rule, not a CCTC choice.)

## What inherits, what doesn't

**Inherited (every repo in the org):**

- `.github/ISSUE_TEMPLATE/*` and `.github/ISSUE_TEMPLATE/config.yml`
- `.github/pull_request_template.md`
- `SECURITY.md`
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `FUNDING.yml`
  (the repo does not currently ship these, but if added they would
  inherit)

**Not inherited — handled separately:**

| Thing | Where it actually lives |
| --- | --- |
| **Labels** | `labels.json` synced by workflow — see [[Labels]] |
| **CODEOWNERS** | Each repo that needs CODEOWNERS must ship its own |
| **Branch protection / required reviews** | Org-level Rulesets — see [[Branch-Protection-Rulesets]] |
| **Repo scaffolding** (CI workflows, `.editorconfig`, etc.) | Handled by hand-copying from the closest existing project; no template repos (see deliberate non-decision in `README.md`) |

## Issue templates

All three forms live under [`.github/ISSUE_TEMPLATE/`](https://github.com/CCTC-team/.github/tree/main/.github/ISSUE_TEMPLATE).
One of them (`regulated_feature.yml`) is the regulated form that
populates the Risk ID / Requirement ID lines the
[[GxP-Traceability-Gate]] enforces — keep it open before opening a
PR against a regulated repo.

### `bug_report.yml`

Fields collected:

- **Severity** (Critical → Low) with patient-safety framing
- **Environment** (Production / Staging / UAT / Development / Alpha test / Beta test)
- **Application / Component** (free-text)
- **What happened / Steps to reproduce / Expected behaviour**
- **Browser / OS** (optional)
- **Patient data acknowledgement** — required checkbox that the
  reporter has not included PID

Labels auto-applied: `bug`, `triage`.

### `feature_request.yml`

Fields collected:

- **Problem statement / Proposed solution**
- **Users affected** (multi-select — All users, Admins, Trial Admins,
  Sponsor/Site users, Public users, Clinicians)
- **Suggested priority** (Critical → Low; "Critical" is reserved
  for compliance/system-unusable cases)
- **Alternatives considered** — including non-development solutions

Labels auto-applied: `enhancement`, `triage`. Note: feature requests
are deferred during active alpha/beta testing phases until V&V is
complete.

### `regulated_feature.yml` — regulated feature (V&V)

The regulated-feature form for any GxP-regulated repo. **One card =
one User Requirement**, matching the [[Validation-Project-Template]]
convention.

Fields collected:

- **Risk ID** (required, free-text) — ID(s) from the org-level risk
  register that this requirement addresses. Comma-separated if
  multiple. Example: `RISK-014, RISK-022`.
- **Requirement ID** (required) — identifier from the URS document.
  Example: `REQ-024`.
- **Brief description** — plain-English summary of the feature.
- **User spec:** — URL to a `.spec` file on the default branch. The
  exact label `User spec:` is parsed by the GxP traceability gate; do
  not rename.
- **Feature link:** — one URL per line, Gherkin `.feature` files
  proving the requirement. Same parsing contract — keep the label.
<<<<<<< Updated upstream
- **User acceptance checklist** — an end-user representative (not the code
  author, not the test author) confirms the feature meets the URS in
  a development/test environment. This is feature-level acceptance, not
  the formal PQ (which is the release-gate sign-off on the built release
  candidate; see [[Release-Process]]).
- **QA review checklist** — QA (not the code author, not the test
  author, not the acceptance reviewer) confirms the URS → V&V →
  user-acceptance evidence chain is intact and any deviations are documented.
=======
- **User acceptance checklist** — an end-user representative (not the
  code author, not the test author) confirms the feature meets the URS
  in a development/test environment. This is feature-level acceptance,
  **not** the release-level Performance Qualification.
- **QA review checklist** — QA (not the code author, not the test
  author, not the acceptance reviewer) confirms the
  URS → V&V → user-acceptance chain is intact and any deviations are
  documented.
>>>>>>> Stashed changes

Labels auto-applied: `regulated`, `validation`. The `regulated` label
is the marker the [[GxP-Traceability-Gate]] looks for on a closing
issue; opening the issue via this template ensures it is set.

After creating the issue, add it to the repo's copy of the
[[Validation-Project-Template]] and mirror **Risk ID**, **Requirement
ID**, **Test Type**, **Critical-to-Quality**, **Acceptance Approver**,
**Acceptance Signoff Date**, **QA Approver**, **QA Signoff Date**,
**Deviation Ref** onto the card.

### `config.yml`

Two effects:

1. `blank_issues_enabled: false` — forces issue creators through one
   of the structured forms above.
2. Adds two **contact links** above the chooser:
   - **Security vulnerability** → routes to a private security
     advisory (see `SECURITY.md`)
   - **Support question** → `mailto:cuh.cctu-ct-prog@nhs.net` for
     "help using" rather than "defect report"

## Pull request template

[`.github/pull_request_template.md`](https://github.com/CCTC-team/.github/blob/main/.github/pull_request_template.md)
auto-fills every new PR with these sections:

1. **Summary** — what changed and why, with a `Closes #` line
2. **Type of change** — checkbox list (bug / feature / refactor / docs
   / build-CI / security-compliance)
3. **Testing** — unit / integration / manual coverage checkboxes plus
   environments tested
4. **Clinical / compliance checklist** — four mandatory acknowledgements:
   - No PID in code, tests, fixtures, logs, or screenshots
   - Audit-trail behaviour preserved
   - Access control / authorisation reviewed
   - Changes documented in operations / architecture doc
5. **Reviewer notes** — focus areas and deploy-time risks

This template is the inherited default. Repos can ship their own
`pull_request_template.md` to override.

## Security policy (`SECURITY.md`)

[`SECURITY.md`](https://github.com/CCTC-team/.github/blob/main/SECURITY.md)
governs vulnerability reporting **for every repo in the org**. Key
points:

- **No public issues for vulnerabilities.** Reports go via the private
  security advisory route (or `cuh.cctu-ct-prog@nhs.net` if the
  reporter can't use GitHub).
- Reports should include: description + impact, repro, affected
  repo/component/version, suggested remediation.
- Acknowledgement target: **2 working days**.
- Patient-data clause: if a vulnerability involves actual or suspected
  PID exposure, the reporter must also notify the clinical-system
  owner and the information-governance team out-of-band per the
  org's incident-response procedure.

## CODEOWNERS (this repo only)

`.github/CODEOWNERS` in this repository protects the org-level files
themselves — it does **not** propagate. The current rules route every
file in this repo to `@CCTC-team/CCTC-team-maintainers`, with explicit
re-statements for governance-sensitive paths:

- `/.github/ISSUE_TEMPLATE/`
- `/.github/pull_request_template.md`
- `/SECURITY.md`
- `/labels.json`
- `/.github/workflows/`
- `/scripts/`

Order matters in CODEOWNERS — the last matching pattern wins. The
restatements ensure that even if the catch-all changed later, the
governance paths would still resolve to the maintainers team.

If a downstream repo needs CODEOWNERS, it must add its own.
