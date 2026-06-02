# CCTC-team `.github` — Wiki

This wiki documents the org-level [`.github`](https://github.com/CCTC-team/.github)
repository for the **CCTC-team** GitHub organisation. The repository is the
single source of truth for org-wide governance: community health files,
issue labels, branch protection rulesets, and the regulatory compliance
framework that UK clinical-trial repos opt into.

The repository is **public**, so community-health defaults (issue
templates, PR template, `SECURITY.md`) propagate to every repo in the
org — public and private alike. GitHub does not propagate a private
`.github` repo's defaults to public repos, so a public `.github` is
required for org-wide inheritance.

## What lives in this repo

The repository carries seven logically distinct subsystems. The wiki has
one or more pages for each.

| Subsystem | What it does | Wiki entry point |
| --- | --- | --- |
| Org profile | The README rendered on the org's GitHub home page | [[Repository-Layout]] |
| Community health files | Standard issue templates, PR template, security policy | [[Community-Health-Files]] |
| Label sync | Pushes a canonical label set to every org repo nightly | [[Labels]] |
| Compliance framework | Regulatory metadata + reusable PR validator + per-PR traceability gate + nightly drift correction for UK CTU repos | [[Compliance-Framework]] |
| Project board enforcement | 5-minute poller + nightly audit that hold the regulated lifecycle board to its own rules (state machine, preconditions, drift) | [[Project-Board-Enforcement]] |
| Branch protection | Org-level rulesets keyed off `regulatory_tier` | [[Branch-Protection-Rulesets]] |
| GitHub Apps | App tokens that drive the org-wide automation workflows | [[GitHub-Apps]] |

An eighth subsystem — release governance ([[Release-Process]],
[[Release-Build-Contract]]) — is now implemented in this repo: the
reusable `release.yml` workflow, the tool-agnostic build-target contract
and manifest schema, the hardened `Released` board gate, and the
tag-immutability ruleset. The on-server pull-agent that consumes a
published Release is specified on those pages but lives in a separate
server-structure repo and is not yet built.

## If you are a…

- **Developer pushing to a regulated repo** — read [[ALCOA-and-Signed-Commits]]
  for the why and follow [`docs/commit-signing-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/commit-signing-setup.md)
  to get set up.
- **Owner of a repo about to be tagged regulated** — read
  [[Regulatory-Tier-Questionnaire]] first (you need a signed
  proforma before the org property is set), then
  [[Onboarding-a-Regulated-Repo]].
- **Tech lead inception'ing new software** — run the
  [[Regulatory-Tier-Questionnaire]] *before* anything else; the
  outcome determines which gates the repo needs.
- **Org admin maintaining this repo** — start with
  [[Operations-Runbook]] and [[Repository-Layout]].
- **Inspector / QA lead reading for assurance** — read
  [[Compliance-Framework]], [[Regulatory-Tier-Questionnaire]],
  [[Compliance-Schema]], [[GxP-Traceability-Gate]],
  [[Validation-Project-Template]], [[Project-Board-Enforcement]],
  [[Release-Process]] and [[Release-Build-Contract]],
  [[Branch-Protection-Rulesets]] and [[ALCOA-and-Signed-Commits]] in
  that order.

## Conventions used in this wiki

- Code paths shown like `templates/compliance/.compliance.yml.example`
  are relative to the repo root unless otherwise stated.
- File references that link out go to `main`; the canonical content
  always lives in the repo, not the wiki. If something here disagrees
  with the repo, **the repo wins** — please open a PR against the
  wiki to bring it back in line.
- `CCTC-team` is the GitHub org slug. The full repo slug for this
  repository is `CCTC-team/.github`.

## Top-level map

```
.github/
├── README.md                       — narrative overview (the repo itself)
├── SECURITY.md                     — org-wide vulnerability reporting
├── labels.json                     — canonical label set
├── compliance.schema.json          — JSON Schema for .compliance.yml
├── release-targets.schema.json      — JSON Schema for .github/release-targets.yml
├── profile/
│   └── README.md                   — rendered on the org's GitHub home page
├── .github/
│   ├── CODEOWNERS                  — reviewers for this repo only
│   ├── pull_request_template.md
│   ├── ISSUE_TEMPLATE/             — bug, feature, regulated_feature, config
│   ├── project-enforcement.yml     — on/evaluate/active switchboard for
│   │                                 the project-board enforcement subsystem
│   └── workflows/                  — sync-labels, sync-property-topics,
│                                     compliance-check, compliance-drift,
│                                     gxp-traceability, project-enforcement,
│                                     project-card-promote, project-audit,
│                                     release
├── scripts/                        — sync-labels.sh, sync-property-topics.sh,
│   │                                 compliance-drift.sh
│   ├── project_enforcement/        — Python package: snapshot/diff, state
│   │                                 machine, preconditions, drift checks,
│   │                                 audit, PR promoter decision logic
│   └── release/                    — Python package: build-target contract
│                                     checker, manifest accessors, release-notes
│                                     + SBOM-scan tooling
├── rulesets/                       — JSON definitions of org-level rulesets
├── templates/compliance/           — files pushed into regulated repos
│                                     (.compliance.yml stub, README banner,
│                                     CONTRIBUTING-regulated.md, caller
│                                     workflows for compliance-check,
│                                     gxp-traceability, project-card-promote
│                                     and release, release-notes config,
│                                     release-targets manifest)
└── docs/                           — narrative documentation (rationale, setup)
```

A full per-file reference is on [[Repository-Layout]].
