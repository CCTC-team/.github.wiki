# Project board enforcement

The [[GxP-Traceability-Gate]] protects the **issue → PR → merge** path —
no PR touching `validated_paths` merges without a Risk ID + Requirement
<<<<<<< Updated upstream
ID on the closing issue. But the QA / acceptance reviewer doesn't approve from
the PR; they approve from the **project board** (a copy of
=======
ID on the closing issue. But the QA / acceptance reviewer doesn't approve
from the PR; they approve from the **project board** (a copy of
>>>>>>> Stashed changes
[[Validation-Project-Template]]). Until this subsystem landed, the
board was a visualisation only — a card could be dragged from
`Triage` straight to `QA approved` without going through code review,
V&V, user acceptance, or QA.

Project board enforcement is the layer that holds the board to its own
rules. It runs alongside the existing gates, never replaces them:

| Path | Gate | What it stops |
| --- | --- | --- |
| Issue → PR → merge | [[GxP-Traceability-Gate]] | Untraceable merges into validated paths |
| Issue → PR → merge | [[Branch-Protection-Rulesets]] | Force-push, no-review, unsigned commits on `main` |
| Card moves through the lifecycle board | **this page** | Skipped steps, missing approver fields, body↔card drift, illegal field edits |

## How it works

A 5-minute polling workflow
([`project-enforcement.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/project-enforcement.yml))
fetches each project listed in
[`.github/project-enforcement.yml`](https://github.com/CCTC-team/.github/blob/main/.github/project-enforcement.yml)
via the ProjectV2 GraphQL API, diffs the result against a snapshot
stored on the `_project-state` orphan branch in this repo, and
dispatches each detected change (added card, removed card, field
change) to a suite of checks.

A second workflow
([`project-card-promote.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/project-card-promote.yml))
is reusable and called from regulated repos via the
[`project-card-promote-caller.yml`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/project-card-promote-caller.yml)
template. It moves cards *forward only* through the *automatic*
states (`Code review` and `V&V tests pass`) when a PR is opened or
its check_suite goes green. Human-attested states (`User acceptance`,
`QA approved`, `Released`) are never reached by automation.

A third workflow
([`project-audit.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/project-audit.yml))
runs at 02:00 UTC, applies a global invariants pass, and maintains
one rolling `Project enforcement drift — <board name>` issue per
project in `CCTC-team/.github`. The issue is closed when findings
clear and reopened when they reappear.

```mermaid
flowchart LR
    subgraph "Every 5 minutes"
      P[project-enforcement.yml<br/>poller] --> S[_project-state branch<br/>JSON snapshot]
      P --> CH[Checks:<br/>transition, drift,<br/>preconditions]
    end
    subgraph "On every PR event"
      C[caller workflow<br/>in regulated repo] --> PR[project-card-promote.yml]
      PR -->|"forward-only"| BD[Project board]
    end
    subgraph "Once a day"
      A[project-audit.yml<br/>nightly] --> S
      A --> I[Rolling drift issue<br/>in .github]
    end
    CH --> BD
```

## What it enforces

### State-machine transitions

The lifecycle order is a forward-only chain:

```
Triage → Risk linked → Requirement defined → In development →
Code review → V&V tests pass → User acceptance → QA approved → Released
```

Plus two side-exit statuses: `Redundant` and `Archived`.

| Move | Legal? |
| --- | --- |
| Forward one column | yes |
| Forward more than one column | no |
| Backward (any number of columns) | yes |
| Anywhere → `Redundant` or `Archived` | yes |
| `Redundant` / `Archived` → `Triage` | yes |
| `Redundant` / `Archived` → any column past `Triage` | no |

Backward moves are always allowed so an over-eager human can correct a
mistaken advance. The side-exit constraint prevents a card from
laundering its history by being archived and dropped back into a later
column.

The state machine lives in
[`scripts/project_enforcement/state_machine.py`](https://github.com/CCTC-team/.github/blob/main/scripts/project_enforcement/state_machine.py).

### Per-column preconditions

When a card *enters* a status, the preconditions for that status must
hold. Each precondition is its own module under
[`scripts/project_enforcement/checks/preconditions/`](https://github.com/CCTC-team/.github/tree/main/scripts/project_enforcement/checks/preconditions)
so each can graduate from `evaluate` to `active` independently.

| Entering | Requires |
| --- | --- |
| `Risk linked` | `Risk ID` card field non-empty *and* matches the issue body's `Risk ID:` line |
| `Requirement defined` | `Requirement ID` card field non-empty *and* matches issue body; `Critical-to-Quality` set to one of `Critical` / `Important` / `No` |
| `In development` | Assignee present; `Iteration` set; `Test Type` set; if `Critical-to-Quality=Critical` (or legacy `Yes`) then `Test Type ∈ {PQ, OQ+PQ, IQ+OQ+PQ}`; if `Important` then `Test Type` must be set and ≠ `N/A` (PQ not required); if `No` there is no `Test Type` constraint |
| `Code review` | At least one open linked PR on the source repo |
| `V&V tests pass` | Linked PR's overall status-check rollup (`statusCheckRollup.state`) is `SUCCESS` on the latest head; `Feature link:` URL resolves (HEAD 200) to a `.feature` path on the source repo's default branch |
<<<<<<< Updated upstream
| `User acceptance` | Both `User acceptance checklist:` boxes ticked in the issue body; `Acceptance Approver` set, is a valid GitHub user, ≠ issue author and ≠ any PR commit author. (Feature-level acceptance in a dev/test environment — **not** the formal PQ, which is the release-gate sign-off on the built RC; see [[Release-Process]].) |
=======
| `User acceptance` | Both `User acceptance checklist:` boxes ticked in the issue body; `Acceptance Approver` set, is a valid GitHub user, ≠ issue author and ≠ any PR commit author |
>>>>>>> Stashed changes
| `QA approved` | Both `QA review checklist:` boxes ticked; `QA Approver` set, is a valid GitHub user, and ≠ {issue author, PR commit authors, `Acceptance Approver`}; `QA Signoff Date` set, not in future, ≥ `Acceptance Signoff Date`; `Deviation Ref` non-empty if any linked-PR check-run ever ended in `FAILURE` / `TIMED_OUT` / `CANCELLED` / `ACTION_REQUIRED` / `STARTUP_FAILURE` and the check-run name's segments include one of the tracked tokens (see note below) |
| `Released` | Linked PR merged into the source repo's default branch; release tag/draft referencing the merge SHA exists |

**How the Deviation Ref check-run match works.** The tracked tokens are
`gxp-traceability`, `compliance`, and `gate`. A check-run counts only
if one of its **name segments** equals a tracked token exactly. The
match is done in two passes: first the rendered check-run name is
split on whitespace and `/`; if no segment matches, each segment is
re-split on `-` and the re-joined hyphenated form is tested against
the **compound** tracked names only (`gxp-traceability`,
`compliance`) — the bare `gate` token is deliberately excluded from
this secondary pass so that a check called `aggregate-coverage`
cannot match `gate`. Substring matches do not count, so
`generate-sbom` does **not** match `gate`, and `compliance-utils /
build` does **not** match `compliance`. The GitHub-rendered name is
`<workflow> / <job>`, so typical matches are `gxp-traceability /
gate`, `compliance / validate`, or a workflow job literally called
`gate`. The walk over the linked
PR's commit history is paginated end-to-end, so PRs with more than
100 commits are covered without truncation — long-lived regulated
branches cannot evade the gate by accumulating history past page one.

### Field drift

Independent of status transitions, four checks fire on individual
field edits:

| Check | What it watches | Outcome |
| --- | --- | --- |
| `drift_id_mirror` | `Risk ID` / `Requirement ID` field change diverges from issue body | Comment naming both values; issue body is canonical |
<<<<<<< Updated upstream
| `drift_date_sanity` | `Acceptance Signoff Date` / `QA Signoff Date` change | Reject future dates, dates before the issue was opened, Acceptance-after-QA |
| `drift_approver_identity` | `Acceptance Approver` change on a card at or past `User acceptance`, or `QA Approver` change on a card at or past `QA approved` | Audit-trail comment (never reverts — change may be a legitimate correction) |
| `drift_type_quality` | `Test Type` / `Critical-to-Quality` change leaves an inconsistent pair (e.g. `CtQ=Yes` + `Test Type=N/A`) | Comment |
=======
| `drift_date_sanity` | `Acceptance Signoff Date` / `QA Signoff Date` change | Reject future dates, dates before the issue was opened, acceptance-after-QA |
| `drift_approver_identity` | `Acceptance Approver` change on a card at or past `User acceptance`, or `QA Approver` change on a card at or past `QA approved` | Audit-trail comment (never reverts — change may be a legitimate correction) |
| `drift_type_quality` | `Test Type` / `Critical-to-Quality` change leaves an inconsistent pair (e.g. `CtQ=Critical` + `Test Type=N/A`, or `CtQ=Important` + `Test Type=N/A`) | Comment |
>>>>>>> Stashed changes

### PR-driven forward promotion

The reusable [`project-card-promote.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/project-card-promote.yml)
workflow, called from regulated repos via the caller template, makes
two and only two moves automatic:

- **PR opened** on a regulated issue → move card to `Code review`
  (only if currently at `In development` or earlier).
- **`check_suite.completed`** with `conclusion: success` (the webhook
  payload is lowercase) on the PR's head SHA → move card to
  `V&V tests pass` (only if currently at `Code review` or earlier).

PR merge does **nothing automatic** — promotion past `V&V tests pass`
is a human decision (see [[Validation-Project-Template]]).

Each caller in a regulated repo reads `vars.LIFECYCLE_PROJECT_NUMBER`
(the per-repo variable that names which lifecycle board the repo
attaches to). If the variable is unset, the reusable workflow no-ops on
its guard step and prints a step-summary line on every PR run so the
gap is visible.

The decision logic lives in
[`scripts/project_enforcement/promote.py`](https://github.com/CCTC-team/.github/blob/main/scripts/project_enforcement/promote.py)
and has unit tests; the workflow shells into it so the choice of
"move / skip" is testable without driving GitHub.

### Nightly audit

[`project-audit.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/project-audit.yml)
catches anything the per-event checks miss — cards added before the
system existed, polling-window gaps, history rewrites.

For every card on every project listed in `project-enforcement.yml`:

- At `QA approved` / `Released`: all of `Risk ID`, `Requirement ID`,
<<<<<<< Updated upstream
  `Test Type`, `Critical-to-Quality`, `Acceptance Approver`, `Acceptance Signoff Date`,
  `QA Approver`, `QA Signoff Date` must be set; three distinct
  identities across {issue author, Acceptance Approver, QA Approver}.
=======
  `Test Type`, `Critical-to-Quality`, `Acceptance Approver`,
  `Acceptance Signoff Date`, `QA Approver`, `QA Signoff Date` must be
  set; three distinct identities across {issue author, Acceptance
  Approver, QA Approver}.
>>>>>>> Stashed changes
- At `Released`: a linked merged PR exists.
- At `User acceptance` or later: every item in the issue body's
  `User acceptance checklist:` is ticked. Same for the
  `QA review checklist:` at `QA approved` / `Released`.
- At `In development`: cards with no `updated_at` change in 14 days
  emit a soft "stuck" warning.

It also runs an **unmonitored-clone discovery** pass: walks
`organization.projectsV2` and reports any project whose `Status`
options are a superset of the canonical lifecycle but which is *not*
in the `projects:` list of `project-enforcement.yml`. This is a soft
signal only — never enforces, never moves cards, never creates issues
on the unmonitored project. The goal is "you forgot to add this to
the config" visibility.

The issue body also carries a **Recent bypasses honoured** section
listing every `process-override:approved` event the bot honoured in
the last 30 days. Each entry names the timestamp, the linked issue,
and the old/new status the bypass authorised. The 30-day rolling
window is enforced at **audit-render time** (not just at
snapshot-write time), so pausing the poller does not widen the
disclosure window — stale events are filtered out the moment the
audit reads them.

Findings + bypass entries are written to a rolling
`Project enforcement drift — <board name>` issue in `CCTC-team/.github`.
The issue body is replaced on every run, not appended, so it never
grows unbounded. Zero findings *and* zero recent bypasses → the issue
is closed; new findings (or a fresh bypass) after a close → the issue
is reopened.

## Configuration

[`.github/project-enforcement.yml`](https://github.com/CCTC-team/.github/blob/main/.github/project-enforcement.yml)
is the single switchboard:

```yaml
projects:
  - owner: CCTC-team
    number: 31
    name: "[TEST] Regulated Feature Lifecycle"

checks:
  transition:                  evaluate
  drift_id_mirror:             evaluate
  drift_date_sanity:           evaluate
  drift_approver_identity:     evaluate
  drift_type_quality:          evaluate

preconditions:
  Risk linked:         evaluate
  Requirement defined: evaluate
  In development:      evaluate
  Code review:         evaluate
  V&V tests pass:      evaluate
  User acceptance:     evaluate
  QA approved:         evaluate
  Released:            evaluate

bypass_label: "process-override:approved"
default_branch_fallback: main
```

### Modes

Every check carries one of three modes:

| Mode | Behaviour |
| --- | --- |
| `off` | Handler skips the check entirely. Default for every new check. |
| `evaluate` | Handler runs the check, posts a comment on the linked issue, and applies the `process-violation` label. **Never reverts.** Use this to watch a check for a cycle of real data before turning it on. |
| `active` | As above, plus **revert** the offending field write via `updateProjectV2ItemFieldValue`. Honour the bypass label. |

### Adding a new project

Add an entry to `projects:`. The handler resolves field IDs by name
at the start of each run, so the same config works against a freshly
cloned board (each clone has fresh IDs). For a regulated repo whose
cards live on the new board, also set the
`LIFECYCLE_PROJECT_NUMBER` repo variable to the new project number —
otherwise the PR-driven promoter will no-op for that repo.

### Bypassing once

If a card genuinely needs to skip a step (e.g. a tooling-only change
that has no regulatory impact but landed on a regulated repo), an org
admin applies the `process-override:approved` label to the linked
issue. The next run of the handler:

1. Skips the revert for that one transition.
2. **Removes the label** so it can't be reused.
3. Appends a `{ts, repo, number, item_id, old_status, new_status}`
   record to the snapshot's `bypass_events` list. The nightly audit
   reads this list and renders it under a *Recent bypasses honoured*
   heading in the rolling drift issue. The 30-day window is applied
   both at snapshot-write time (handler) and at audit-render time
   (`audit._filter_recent_bypasses`), so the window holds even if the
   poller has been paused — operators cannot accidentally widen the
   bypass-disclosure window by stopping the cron.

Bypasses are single-use by construction. No standing exemptions.

## Evaluate → active rollout

Every check ships in `evaluate` mode so violations are observed in
production before they block. The order of graduation matches the
[`README.md` rollout log](https://github.com/CCTC-team/.github/blob/main/README.md):

1. `transition` flips to `active` first — it has the cleanest signal
   (one boolean: is this jump legal?).
2. The lower-risk preconditions follow:
   `Risk linked`, `Requirement defined`, `In development`, `Code review`.
3. The four human-attestation gates last:
   `V&V tests pass`, `User acceptance`, `QA approved`, `Released`.
4. Drift checks graduate independently, one at a time, after their
   evaluate output stops surfacing false positives.

Record the flip in the table at the bottom of `README.md` with the
date and the audit-issue number proving the evaluate week was clean.

## Provisioning the token

The poller, promoter, and audit all need a GitHub App token with
`read:project`, `write:project`, `read:org`, plus repo-level
Contents/Issues/PRs. Two options live in
[`docs/project-enforcement-app-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/project-enforcement-app-setup.md):

- **Option A** — expand the existing `CCTC Compliance Drift` App with
  Projects + Members + Issues:write scopes. One App to rotate; the
  audit log no longer distinguishes drift writes from enforcement
  writes.
- **Option B** — provision a separate `CCTC Project Enforcement` App
  with the full scope set. One more App; clean audit-log attribution
  and independent rotation cadence.

See [[GitHub-Apps]] for the App table.

## Related pages

- [[Validation-Project-Template]] — the board this subsystem enforces
- [[GxP-Traceability-Gate]] — the PR-level sibling control
- [[Compliance-Framework]] — how this fits the eight-step architecture
- [[Compliance-Drift-Workflow]] — pushes the caller template into
  regulated repos
- [[GitHub-Apps]] — the token that drives all three workflows
- [[Labels]] — `process-violation` + `process-override:approved`
