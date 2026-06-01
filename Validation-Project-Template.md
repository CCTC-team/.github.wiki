# Validation project template

A regulated repo needs more than well-formed source code — it needs
the per-feature audit trail an MHRA / ICH E6(R3) inspector reads:
which User Requirement was implemented, which risk it addresses,
which functional script and test artefact prove it, who approved it,
and when QA signed it off. CCTC keeps that audit trail on a **GitHub
Project (v2) board** seeded from a single template project.

The template is [`[TEMPLATE] Regulated Feature Lifecycle`](https://github.com/orgs/CCTC-team/projects/30)
(Project number **30** under the `CCTC-team` org).

## What the template provides

A Projects v2 board carrying the custom fields that an inspector needs
to see on every regulated feature card:

| Field | Type | Purpose |
| --- | --- | --- |
| **Title** | text | Card title — one User Requirement per card |
| **Status** | single-select | Workflow column (Triage → Risk linked → Requirement defined → In development → Code review → V&V tests pass → User acceptance → QA approved → Released) |
| **Risk ID** | text | Identifier(s) from the org-level risk register that this requirement addresses |
| **Requirement ID** | text | Identifier from the URS document |
| **Test Type** | single-select | IQ / OQ / PQ / combinations / N/A |
<<<<<<< Updated upstream
| **Critical-to-Quality** | single-select | Whether the requirement is CTQ for the trial |
| **Acceptance Approver** | text | End-user representative who signed the feature-level user-acceptance check (the feature meets the URS in a dev/test environment). Must not be the code author or test author. **Not** the formal Performance Qualification — the genuine PQ is the release-gate sign-off on the built release candidate; see [[Release-Process]] |
=======
| **Critical-to-Quality** | single-select | The requirement's CtQ tier — `Critical`, `Important`, or `No` (mirrors the CtQ form's three-way classification; legacy `Yes` cards are treated as `Critical`) |
| **Acceptance Approver** | text | End-user representative who signed off user acceptance against the URS in a development/test environment. Must not be the code author or test author. This is feature-level acceptance, **not** the release-level Performance Qualification |
>>>>>>> Stashed changes
| **Acceptance Signoff Date** | date | When user acceptance was signed off |
| **QA Approver** | text | Named QA person who approved the validation effort |
| **QA Signoff Date** | date | When QA signed the feature off (must follow Acceptance Signoff Date) |
| **Deviation Ref** | text | Reference to a recorded deviation, if any |
| **Iteration / Start date / End date** | iteration / date | Planning fields |
| **Size / Estimate** | single-select / number | Sizing fields |
| **Linked pull requests** | system | Auto-linked PRs that close the issue |
| **Parent issue / Sub-issues progress** | system | Issue hierarchy |

These fields collectively form the per-feature traceability record. A
regulated repo's project board is the artefact a QA lead exports when
an inspector asks "show me the validation history for feature X".

## Why card = one User Requirement

The framework's authoring rule — repeated in [`regulated_feature.yml`](https://github.com/CCTC-team/.github/blob/main/.github/ISSUE_TEMPLATE/regulated_feature.yml)
— is **one card = one User Requirement = one issue = one Risk ID +
Requirement ID pair**.

That granularity is deliberate:

- It makes the **traceability gate** ([[GxP-Traceability-Gate]])
  enforceable. The gate reads the Risk ID and Requirement ID from the
  closing issue's body. Bundling multiple requirements into one issue
  breaks the 1:1 link an inspector follows.
- It matches the QMS shape. URS documents enumerate requirements
  individually; the project card lines up with one URS row.
- It keeps deviations atomic. A deviation against one requirement
  doesn't drag others into the same record.

## How the three artefacts fit together

For every regulated feature there are three places the same data
lives, populated in this order:

1. **Issue** — opened with `regulated_feature.yml`. The
   issue **body** carries the canonical `Risk ID:` and
   `Requirement ID:` lines (the regex the gate parses keys off those
   exact labels). The issue auto-receives the `regulated` and
   `validation` labels.
2. **Project card** — the issue is added to the repo's copy of the
   validation project, and the **Risk ID** and **Requirement ID**
   custom fields on the card are filled to mirror the issue body.
   This is what reviewers and QA see at a glance on the board.
3. **PR** — the PR that implements the feature uses `Closes #N` to
   link the issue. The traceability gate reads the closing-issue
   linkage from the PR sidebar, walks back to the issue body, and
   confirms the Risk ID / Requirement ID lines are populated.

If any of the three is missing or out of sync, the gate (or a
reviewer) catches it. The issue is the source of truth — the project
card mirrors it for visibility, the PR references it for linkage.

## Copying the template for a new repo

The template lives at org scope as a normal Projects v2 board with
the **template** flag set. To seed a new validation board for a
regulated repo:

1. Open [`[TEMPLATE] Regulated Feature Lifecycle`](https://github.com/orgs/CCTC-team/projects/30).
2. Use the **"…" menu → Make a copy** (or **Copy this project**, in
   some UI versions). Name the copy after the repo, e.g.
   `<repo-name> — Validation`.
3. Place the copy under the `CCTC-team` org (not under a personal
   account) so the rest of the team can find it.
4. Add a **repository connection** to the regulated repo so issues
   opened in that repo can be added to the board.
5. Optionally, configure a **default workflow** that auto-adds new
   issues with the `regulated` label to the board.

The copy inherits every custom field on the template at copy time.
Subsequent changes to the template (new fields, renamed options) do
**not** retroactively propagate — copies are independent.

Equivalent via the CLI:

```bash
# Get the template's node id
TEMPLATE_ID=$(gh project view 30 --owner CCTC-team --format json | jq -r '.id')

# Copy via GraphQL — drops you a new project under the same owner
gh api graphql -f query='
  mutation($projectId: ID!, $ownerId: ID!, $title: String!) {
    copyProjectV2(input: {
      projectId: $projectId,
      ownerId: $ownerId,
      title: $title,
      includeDraftIssues: false
    }) {
      projectV2 { id number url }
    }
  }' \
  -F projectId="$TEMPLATE_ID" \
  -F ownerId="$(gh api /orgs/CCTC-team --jq .node_id)" \
  -F title="<repo-name> — Validation"
```

## What happens when the template needs to change

Changes to the template (a new field, a renamed status column, an
extra option in a single-select) **do not** propagate to existing
copies. Treat the template as a starting point, not as a source of
truth that flows downstream.

If a change is significant enough that every existing copy needs to
adopt it, the propagation is manual:

1. Edit the template so any *new* copies inherit the change.
2. For each existing copy, decide whether to edit the copy in place
   (preserves card history) or replace the copy from the new template
   (loses history; usually wrong).
3. Record the change in the QMS so the migration is part of the audit
   trail.

For this reason, the template's field set is intentionally
conservative — it carries the fields every regulated repo needs and
no more. Repo-specific fields should be added to the *copy*, not the
template.

## Naming convention for repo copies

A consistent name pattern keeps the org-wide project list legible:

```
<repo-name> — Validation
```

The em dash + the word *Validation* distinguishes the V&V board from
any product / planning boards the same repo might also own. The
template name itself is bracketed `[TEMPLATE] Regulated Feature Lifecycle`
so it sorts alongside any other template projects under the same
naming convention.

## Listing every validation copy

```bash
gh project list --owner CCTC-team --format json \
  | jq -r '.projects[] | select(.title | endswith("— Validation")) | "\(.number)\t\(.title)\t\(.url)"'
```

This is the org-level register of every regulated repo's validation
board — useful when QA does the annual sweep.

## What the template is **not**

- **Not a substitute for the QMS.** The QMS holds the URS, the FS,
  the IQ/OQ/PQ pack, the risk register, training records. The project
  card mirrors selected fields so reviewers and the traceability gate
  can read them in-platform; the canonical record lives in the QMS.
- **Not a tracker for ordinary bugs.** Use ordinary issues for bugs
  and chores. Validation cards represent **validated requirements** —
  one card per URS row, and only for repos with
  `regulatory_tier != none`.
- **Not a per-repo opt-in.** Nothing in the framework rejects a
  regulated repo for not having a copy of the template. The
  traceability gate enforces the issue-level Risk ID / Requirement ID
  populate, which is sufficient by itself.

> **Board moves are enforced.** Once a regulated repo *does* attach its
> cards to a lifecycle board (recorded by setting the
> `LIFECYCLE_PROJECT_NUMBER` repo variable, and by adding the board to
> `.github/project-enforcement.yml`), each card move is policed by the
> polling [[Project-Board-Enforcement]] subsystem: skipped steps,
> missing approver fields, segregation-of-duties violations, body↔card
> drift, and stuck cards all surface as comments + a
> `process-violation` label, then (as checks graduate) reverts.
> See that page for the full enforcement matrix.

## Related pages

- [[Project-Board-Enforcement]] — the polling + audit subsystem that
  holds card moves on this board to the lifecycle rules.
- [[GxP-Traceability-Gate]] — the PR-level workflow that reads the
  Risk ID / Requirement ID lines the project template implies.
- [[Compliance-Schema]] — the `.compliance.yml` fields that
  declare which paths the gate considers in-scope.
- [[Community-Health-Files]] — the `regulated_feature.yml` issue
  template that seeds the values mirrored onto each card.
