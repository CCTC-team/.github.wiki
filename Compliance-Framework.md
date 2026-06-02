# Compliance framework — overview

CCTC develops software that handles UK clinical-trial data, trial
metadata, and personal data. Some of those repos are in scope for
formal regulatory inspection (MHRA, UK-GDPR, ICH E6(R3), etc.); some
are not. The compliance framework gives each repo a single,
machine-readable answer to "what bucket is this in, and what does
that mean for how we treat it?".

This page is the orientation; details split across:

- [[Regulatory-Tier-Questionnaire]] — the decision-tree and proforma a repo runs *before* anything else; it produces the values everything below acts on
- [[Regulatory-Tier-Property]] — the org custom property that drives everything
- [[Compliance-Schema]] — the `.compliance.yml` schema fields and rules
- [[Compliance-Check-Workflow]] — the reusable PR-time validator
- [[Compliance-Drift-Workflow]] — the nightly drift correction
- [[GxP-Traceability-Gate]] — the reusable PR gate enforcing per-change traceability
- [[Validation-Project-Template]] — the org-level Projects v2 template every regulated repo copies
- [[Project-Board-Enforcement]] — the polling subsystem that holds the lifecycle board to its own rules
- [[Release-Process]] — the release process: validate→authorise→distribute, build-once, durable inspectable Releases (implemented in this repo; the on-server pull-agent it describes is not yet built)
- [[Release-Build-Contract]] — the tool-agnostic build-target contract every regulated repo's build plugs into
- [[Release-Multi-Repo]] — how releasing a system spanning several repos (UI + API + shared package) works; decided for the worked example (one monorepo plus a shared-service repo), with the release-train orchestrator topologies retained as discussion
- [[Branch-Protection-Rulesets]] — how the same property gates merging
- [[ALCOA-and-Signed-Commits]] — why signed commits sit across all regulated repos

## The architecture

```mermaid
flowchart TD
    Q["<b>0. Regulatory-Tier questionnaire + signed proforma</b><br/><i>Human decision, committed in-repo as audit evidence</i>"]
    C["<b>1. regulatory_tier</b> (org custom property, schema-defined)<br/>gcp-critical • gcp-supporting • data-protection • none"]
    Y["<b>2. .compliance.yml</b><br/>in each regulated repo"]
    R["<b>3. Rulesets A and B</b><br/>org-level"]
    D["<b>4. Drift workflow</b><br/>nightly audit + PR"]
    CC["<b>5. compliance-check.yml</b> (reusable) — metadata validator<br/>Validates .compliance.yml on every PR"]
    GX["<b>6. gxp-traceability.yml</b> (reusable) — per-change traceability gate<br/>Reads validated_paths from .compliance.yml;<br/>requires Risk ID + Requirement ID on every closing regulated issue"]
    P["<b>7. Validation project</b> (copy of org-level Project 30)<br/>Mirrors Risk ID / Requirement ID onto a card<br/>plus QA fields (Test Type, Critical-to-Quality, Acceptance Approver, Acceptance Signoff Date, QA Approver, QA Signoff Date, Deviation Ref)"]
    PE["<b>8. project-enforcement</b> — polling + audit<br/>State machine, per-column preconditions, drift checks,<br/>PR-driven forward promoter, nightly drift issue"]

    Q -- "produces value for" --> C
    C --> Y
    C --> R
    C --> D
    Y --> CC
    CC --> GX
    GX --> P
    P --> PE
```

0. **Regulatory-Tier questionnaire + signed proforma.** The human
   categorisation decision, taken at the inception of new software
   (or whenever an existing repo's scope changes) and committed in
   the regulated repo at
   `docs/compliance/regulatory-tier-assessment.md`. The four-section
   decision tree in [`docs/regulatory-tier-questionnaire.md`](https://github.com/CCTC-team/.github/blob/main/docs/regulatory-tier-questionnaire.md)
   produces the values that populate the org property *and*
   `.compliance.yml`. The QA reviewer's signed commit on the
   proforma is the attributable sign-off. See
   [[Regulatory-Tier-Questionnaire]]. Without a signed proforma,
   the rest of the chain has no audit-trailed justification.

1. **`regulatory_tier` (org custom property).** GitHub-native, schema-
   defined, only org admins can change it. The four allowed values are
   `gcp-critical`, `gcp-supporting`, `data-protection`, `none`.
   Topics drift and files can be deleted; a custom property is harder
   to mutate by accident. Everything downstream reads from this
   property, not from a file in the repo.

2. **`.compliance.yml` in each regulated repo.** A YAML document
   validated against [`compliance.schema.json`](https://github.com/CCTC-team/.github/blob/main/compliance.schema.json).
   `regulatory_tier` is restated inside the YAML so the file is
   self-describing, but the org property is the actual driver — the
   schema requires them to match. The file also declares
   `validated_paths` / `exempt_paths` for the traceability gate
   (piece 6).

3. **Org-level rulesets (A and B).** Two JSON definitions in
   [`rulesets/`](https://github.com/CCTC-team/.github/tree/main/rulesets)
   keyed off `regulatory_tier`. Ruleset A applies to `gcp-critical`;
   Ruleset B to `gcp-supporting` and `data-protection`. See
   [[Branch-Protection-Rulesets]].

4. **`compliance-drift.yml` (nightly).** Lists every repo with
   `regulatory_tier != none`, restores any missing scaffolding, and
   opens a PR per drifted repo. **The PR history is the audit
   evidence** — drift-fix PRs must not be force-squashed out of
   existence. See [[Compliance-Drift-Workflow]].

5. **`compliance-check.yml` (reusable, per-PR).** Regulated repos opt
   in with a short caller. Validates files-present, schema-
   conformance, README banner, review-in-date, schema-version-
   supported. See [[Compliance-Check-Workflow]].

6. **`gxp-traceability.yml` (reusable, per-PR).** Sits next to the
   metadata validator. For PRs that touch `validated_paths`, requires
   each PR-closing regulated issue to carry non-empty Risk ID and
   Requirement ID lines — the per-change linkage an ICH E6(R3)
   inspector wants to see. Ships in `enforcement: evaluate` (log-only)
   and is flipped to `active` per repo. See [[GxP-Traceability-Gate]].

7. **Validation project (Projects v2).** Each regulated repo holds a
   copy of the org-level [`[TEMPLATE] Regulated Feature Lifecycle`](https://github.com/orgs/CCTC-team/projects/30)
   project. Card = one User Requirement. Custom fields (Risk ID,
   Requirement ID, Test Type, Critical-to-Quality, Acceptance Approver,
   Acceptance Signoff Date, QA Approver, QA Signoff Date, Deviation Ref)
   mirror the regulated issue body and
   provide the QA-facing audit-trail surface. See
   [[Validation-Project-Template]].

8. **Project board enforcement (polling + audit).** Pieces 5 and 6
   protect the issue→PR→merge path; piece 8 protects the **board**
   that QA / user-acceptance reviewers attest against. A 5-minute poller diffs every
   monitored project against a snapshot branch and runs three groups
   of checks on each card change: a state machine (forward moves
   advance one column at a time), per-column preconditions (acceptance
   checklists, segregation of duties, etc.), and field-drift checks
   (Risk ID body↔card mirror, signoff-date sanity). A reusable
   workflow lets regulated repos auto-promote cards forward through
   `Code review` and `V&V tests pass` on PR events. A nightly audit
   maintains a rolling drift issue per board. See
   [[Project-Board-Enforcement]].

## Categories and what they mean

[`README.md`](https://github.com/CCTC-team/.github/blob/main/README.md)
defines:

| Category | Meaning | Examples |
| --- | --- | --- |
| `gcp-critical` | Captures, transforms, or validates trial data. Full CSV + ALCOA+ applies. | EDC, IRT/randomisation, data-integrity scripts, REDCap External Modules touching data |
| `gcp-supporting` | Trial metadata, no patient data. System validation + document retention apply. | eTMF, CTMS, QMS, project trackers |
| `data-protection` | Personal data with no trial nexus. UK-GDPR / DPA only. | HR-adjacent tooling, contact databases |
| `none` | Pure infrastructure. No `.compliance.yml` expected. | Dev tooling, infra repos |

Don't pick a value from this table by intuition — work through the
decision tree in [[Regulatory-Tier-Questionnaire]]. The 19 worked
examples there cover the non-obvious cases (read-only dashboards,
shared libraries, sample chain-of-custody tools, CT.gov-fed status
boards) that consistently get under-classified when teams pattern-
match against a short table like the one above.

## Regulatory pillars

`.compliance.yml` does not enumerate every regulation paragraph by
paragraph. Instead it groups them into six **pillars**, each of which
bundles a related cluster of frameworks. An inspector wants to see
that you considered each pillar (and ruled out the ones that don't
apply with a `notes:` explanation) — not that you enumerated every
paragraph.

| Pillar | Bundles | UK academic posture |
| --- | --- | --- |
| `uk-statutory` | UK CT Regs 2004 (as amended by SI 2025/538), UK-GDPR, DPA 2018, NHS-DSPT, HRA Transparency, CAG-S251 (conditional on unconsented PID) | in-scope |
| `mhra-csv-di` | ICH E6(R3), MHRA GxP-DI, MHRA CSV-for-GCP | in-scope |
| `infra-security` | Cyber Essentials Plus, ISO 27001 | in-scope |
| `international-ehr-standards` | 21 CFR Part 11, EU Annex 11 | out-of-scope unless FDA/EMA submission |
| `eu-ct-regulation` | EU CTR 536/2014 | out-of-scope unless EU sites |
| `samd-aimd` | MHRA Software/AI as Medical Device | out-of-scope unless system makes clinical decisions |

Pillars with `out-of-scope` status should still appear in
`.compliance.yml` with a `notes:` field explaining why they were ruled
out. Silent omission is worse than a clear "considered and excluded".

## Why a "pillars" abstraction rather than listing every reg

CCTC's compliance citation register lives in the QMS / SOPs (a separate
quality system). Replicating that register inside source control would:

- Force a second round of edits whenever the QMS register changes
- Create drift between the two over time
- Tempt people to treat the repo file as authoritative when it isn't

Pillars are the right resolution for a per-repo file: enough to drive
the validator and signal scope, not so granular that it competes with
the QMS.

## Schema versioning and migration

`schema_version` in `.compliance.yml` is an **integer**, not a pinned
constant. The validator's `supported_schema_versions` input declares
which versions it accepts. The migration ritual for a breaking change:

1. Bump `schema_version` in `compliance.schema.json` and add the new
   value to `compliance-check.yml`'s `supported_schema_versions`
   default (keep the old one too).
2. Drift workflow pushes the new schema into every regulated repo
   automatically on its next nightly run.
3. Open PRs against regulated repos to migrate each `.compliance.yml`
   at the team's pace.
4. Once every repo is migrated, drop the old version from
   `supported_schema_versions` to retire it.

The validator currently accepts **version `1` only** (default `"1"`).
The schema is a **single initial version 1** that already includes
`validated_paths` / `exempt_paths` (the per-repo scope the
[[GxP-Traceability-Gate]] reads) and the `ctq_factors` /
`governing_documents` anchors required for `gcp-critical` (see
[[Compliance-Schema]]). The ritual above describes how a *future*
breaking change would be rolled out; an earlier `1`/`2`/`3` split was
collapsed back into version 1, so there is no v2 or v3 to migrate from.

## What this framework deliberately is not

- **Not an inspector evidence pack.** That lives in the QMS — URS,
  FS, IQ/OQ/PQ, traceability matrices, training records. The
  `csv_evidence` field in `.compliance.yml` *points to* that pack;
  it doesn't replace it.
- **Not a substitute for review.** Reviewers still have to read
  what changed. The framework enforces the floor (signed commits,
  PR-required, schema validation), not the ceiling.
- **Not retroactive.** Setting `regulatory_tier` on a previously
  unmanaged repo doesn't backfill audit evidence for changes that
  happened before the property was set.
