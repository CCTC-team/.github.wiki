# GxP traceability gate

[`.github/workflows/gxp-traceability.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/gxp-traceability.yml)
is a **reusable workflow** that enforces PR-level traceability on changes
that touch a regulated repo's validated state. Together with the
[[Validation-Project-Template|validation project template]] it is the
mechanism by which every code change to a validated artefact is tied
back to a Risk ID and a Requirement ID — the per-change link that an
ICH E6(R3) / GAMP 5 inspector expects.

The gate is the *enforcement* side of the framework. The
[[Compliance-Check-Workflow]] validates that the metadata file is
well-formed; this workflow validates that each in-scope PR can be
traced to a regulated issue with the right fields populated.

## What the gate checks

For every PR against `main` (or `develop`) in a regulated repo:

1. **Is the repo regulated?** If there is no `.compliance.yml` at the
   PR's base, the workflow exits success — the gate is not applicable.
2. **Is `system_category` set to something other than `none`?** If
   `none`, exit success.
3. **Compute in-scope changes.** Diff `base...head`, then intersect
   with `validated_paths` and subtract `exempt_paths` (both declared
   in `.compliance.yml` — see [[Compliance-Schema]]). If
   `validated_paths` is absent (older `schema_version: 1` files), the
   gate runs in **strict mode** — every changed file is considered
   in-scope. Absence never silently relaxes the rule.
4. **No in-scope changes?** Exit success and post a "gate not
   applicable" line to the PR step summary.
5. **Otherwise, require traceability linkage.** The PR must:
   - Close at least one issue (`Closes #N` / `Fixes #N` in the PR body
     or sidebar).
   - At least one closed issue must carry the `regulated` label.
   - Each regulated-labelled closed issue must have non-empty
     `Risk ID:` and `Requirement ID:` lines in its body.

The Risk ID and Requirement ID fields are populated automatically when
you open the issue with the [`regulated_feature.yml`](https://github.com/CCTC-team/.github/blob/main/.github/ISSUE_TEMPLATE/regulated_feature.yml)
issue template and mirrored onto the corresponding card in the
validation project — see [[Validation-Project-Template]].

## Enforcement modes

The gate's `enforcement` input mirrors the rulesets' `evaluate` /
`active` pattern (see [[Branch-Protection-Rulesets]]):

| Mode | Behaviour | When to use |
| --- | --- | --- |
| `evaluate` (default) | Violations emit `::warning::` annotations and a step summary. Workflow exits 0; **does not block merges**. | Rollout window while developers and `validated_paths` settle. Visible to reviewers but non-blocking. |
| `active` | Violations emit `::error::` and the workflow exits 1. | Once you've watched a cycle of real PRs in evaluate mode and the false-positive rate is zero. |

The mode is set in the caller workflow per repo — different repos can
sit in different modes at the same time.

## Opting in (caller workflow)

Drift will stub the caller into every regulated repo on its next run
(see [[Compliance-Drift-Workflow]]). The stub looks like
[`templates/compliance/gxp-traceability-caller.yml`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/gxp-traceability-caller.yml):

```yaml
name: GxP traceability

on:
  pull_request:
    branches: [main, develop]

jobs:
  gate:
    permissions:
      contents: read
      pull-requests: read
      issues: read
    uses: CCTC-team/.github/.github/workflows/gxp-traceability.yml@main
    with:
      enforcement: evaluate
```

The `permissions:` block on the caller is the narrowest scope the
reusable workflow needs (read code, read PR metadata, read closing
issues via GraphQL). The reusable workflow re-declares the same
permissions internally, but pinning them at the caller documents
intent and stops a later edit accidentally over-broadening the token.

## Why drift only stubs the caller — never overwrites it

Once a repo flips its caller from `enforcement: evaluate` to
`enforcement: active`, that is a deliberate per-repo decision driven
by that repo's QA lead. The drift workflow checks **existence only**
on this file and never overwrites it, so a nightly run cannot reset
the enforcement mode. If the caller is missing entirely, drift
stubs the template in (in `evaluate`) and opens its usual PR.

This is the same pattern as `.compliance.yml`: curated content,
stubbed when missing, never silently rewritten.

## Workflow inputs

All three are optional with sensible defaults:

| Input | Default | Override when |
| --- | --- | --- |
| `compliance_path` | `.compliance.yml` | Custom-named metadata file (rare) |
| `regulated_label` | `regulated` | Repo uses a different label to mark regulated issues |
| `enforcement` | `evaluate` | Per-repo decision — flip to `active` when ready |

## Path-scope declaration

Schema v2 adds two optional fields to `.compliance.yml`:

```yaml
validated_paths:
  - src/**
  - tests/**
  - user_requirement_specification/**
exempt_paths:
  - "**/README.md"
```

Both use gitignore-style globs (matched via the Python `pathspec`
library on the runner). Rules:

- **Per-repo declaration, not a central list.** Repo layouts vary —
  one repo's `src/` is another's `lib/`; a central glob can't predict
  them all. `.compliance.yml` is already QMS-controlled by the drift
  workflow, so it's the right home.
- **Strict-mode default.** If `validated_paths` is omitted, every
  changed file is in-scope. The absence of a declaration never
  silently relaxes the rule — strict is the safe default.
- **`exempt_paths` is subtractive.** It only excludes files that also
  match `validated_paths`. Use it sparingly for things like
  `**/README.md` or comment-only files inside a validated directory.
  Every addition should have a one-line rationale recorded somewhere
  an inspector can read (the repo's QMS, or a comment in
  `.compliance.yml`).
- **Code-review the declaration.** A developer narrowing
  `validated_paths` to skirt the gate is the obvious attack vector.
  CODEOWNERS in every regulated repo should cover `/.compliance.yml`
  so changes route to a QA reviewer.

See the field reference in [[Compliance-Schema]] for the schema
mechanics.

## Rollout sequence for a regulated repo

1. Ensure `validated_paths` is declared in the repo's
   `.compliance.yml` (or accept strict-mode for the migration window).
2. Drift stubs the caller in `evaluate` on its next nightly run.
   Merge the drift PR.
3. Watch a cycle (typically 1–2 weeks of real PRs) and confirm:
   - No false positives — every gated PR genuinely should be linked.
   - The `validated_paths` / `exempt_paths` set is right (PRs that
     change inert files like docs aren't being flagged).
4. Flip the caller to `enforcement: active`.
5. Add `gate / gate` to the repo's branch-protection required-status
   checks so an inspector can see the gate is gating.

Required status checks are **per-repo**, not org-wide — workflow
names vary by repo. Add via the repo's branch protection settings,
not via the org rulesets.

## The PR step summary

Every gate run (regardless of mode) writes a Markdown table to the
PR's "Summary" tab:

| Issue | Regulated | Risk ID | Requirement ID |
|---|---|---|---|
| #42 Capture eligibility tags | yes | RISK-014 | REQ-024 |
| #43 README polish | no | _missing_ | _missing_ |

Reviewers reading the PR can confirm at a glance which issues the
change traces to and which fields are populated. `_missing_` flags
the rows the gate would (or did) block on.

## Failure modes and how to read them

| Annotation / failure | What it means | Fix |
| --- | --- | --- |
| `PR closes no issues. A PR touching validated paths must include 'Closes #N' …` | The PR sidebar / body has no `Closes #N` / `Fixes #N` link to a regulated issue. | Add the linkage, or narrow `validated_paths` if the change is genuinely out-of-scope. |
| `PR closes issues but none carry the 'regulated' label.` | The linked issue is an ordinary bug / chore; it doesn't represent a validated requirement. | Open a regulated feature issue with [`regulated_feature.yml`](https://github.com/CCTC-team/.github/blob/main/.github/ISSUE_TEMPLATE/regulated_feature.yml), or apply the `regulated` label to an existing issue that genuinely is a validated requirement. |
| `Linked regulated issue #N is missing Risk ID, Requirement ID.` | The issue body is missing one or both of the parseable lines. | Edit the issue and add `Risk ID:` and `Requirement ID:` lines. If the issue was opened from `regulated_feature.yml` those fields are required at creation, so most missed cases are old, hand-created issues. |
| `Gate would have failed in active mode — emitting warnings, exiting 0 (evaluate).` | Informational; the gate is in `evaluate` mode and found violations it would have failed on. | Read the warnings above the line; decide whether to fix the PR now or defer until the flip to `active`. |

## What the gate deliberately does **not** check

- **Whether the linked issue is on a project board.** The Risk ID /
  Requirement ID fields on the project card are convenience for
  humans reading the board; the gate reads the issue body itself
  (which the issue template populates and the card mirrors).
- **Whether the Risk ID actually exists in the org's risk register.**
  The register lives in an Excel sheet outside GitHub; cross-checking
  would require an external integration the framework doesn't have.
  Reviewers verify this at PR review.
- **Whether the Requirement ID exists in a URS document.** Same
  rationale.
- **Test coverage of the changed files.** Out of scope — that belongs
  in the repo's own CI test suite, not in the traceability gate.

## How the gate fits with everything else

```
┌──────────────────────────────────────────────────────────────┐
│ system_category (org property) — drives whether gate runs    │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│ .compliance.yml — declares validated_paths / exempt_paths     │
│  (drift keeps the schema in sync; humans curate the values)   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│ gxp-traceability.yml (reusable) — gate                       │
│  reads .compliance.yml, reads closing issues via GraphQL,    │
│  enforces Risk ID + Requirement ID on regulated issues       │
└──────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌──────────────────────────────────────────────────────────────┐
│ regulated_feature.yml issue template                         │
│  populates Risk ID + Requirement ID in the issue body         │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│ Validation project (copied from Project 30) — mirrors        │
│  Risk ID, Requirement ID, Test Type, etc. as card fields     │
│  See [[Validation-Project-Template]].                        │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│ project-enforcement — polls the board every 5 min            │
│  Holds card moves to the lifecycle rules (state machine,     │
│  preconditions, drift). Sibling to this gate, not a          │
│  substitute. See [[Project-Board-Enforcement]].              │
└──────────────────────────────────────────────────────────────┘
```

The three issue / PR / card artefacts have to stay in sync at PR time
(this gate's job), and card moves on the board have to stay within the
lifecycle rules over time ([[Project-Board-Enforcement]]'s job). The
issue template makes the authoring path trivial — once the issue
exists the gate can find the required fields, a project card copy of
the issue inherits them, and the polling subsystem keeps them honest.
