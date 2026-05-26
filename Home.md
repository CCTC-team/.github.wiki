# CCTC-team `.github` — Wiki

This wiki documents the org-level [`.github`](https://github.com/CCTC-team/.github)
repository for the **CCTC-team** GitHub organisation. The repository is the
single source of truth for org-wide governance: community health files,
issue labels, branch protection rulesets, and the regulatory compliance
framework that UK clinical-trial repos opt into.

The repository is **private**, so any defaults documented here propagate
only to other private repos in the org. Public repos do not inherit from
a private `.github` repo — that is a GitHub platform rule, not a CCTC
choice.

## What lives in this repo

The repository carries five logically distinct subsystems. The wiki has
one or more pages for each.

| Subsystem | What it does | Wiki entry point |
| --- | --- | --- |
| Community health files | Standard issue templates, PR template, security policy | [[Community-Health-Files]] |
| Label sync | Pushes a canonical label set to every org repo nightly | [[Labels]] |
| Compliance framework | Regulatory metadata + reusable PR validator + nightly drift correction for UK CTU repos | [[Compliance-Framework]] |
| Branch protection | Org-level rulesets keyed off `system_category` | [[Branch-Protection-Rulesets]] |
| GitHub Apps + runners | App tokens that drive the workflows, executed on self-hosted runners | [[GitHub-Apps]] |

## If you are a…

- **Developer pushing to a regulated repo** — read [[ALCOA-and-Signed-Commits]]
  for the why and follow [`docs/commit-signing-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/commit-signing-setup.md)
  to get set up.
- **Owner of a repo about to be tagged regulated** — read
  [[Onboarding-a-Regulated-Repo]].
- **Org admin maintaining this repo** — start with
  [[Operations-Runbook]] and [[Repository-Layout]].
- **Inspector / QA lead reading for assurance** — read
  [[Compliance-Framework]], [[Compliance-Schema]], [[Branch-Protection-Rulesets]]
  and [[ALCOA-and-Signed-Commits]] in that order.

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
├── .github/
│   ├── CODEOWNERS                  — reviewers for this repo only
│   ├── pull_request_template.md
│   ├── ISSUE_TEMPLATE/             — bug, feature, validation, config
│   └── workflows/                  — sync-labels, compliance-check, compliance-drift
├── scripts/                        — sync-labels.sh, compliance-drift.sh
├── rulesets/                       — JSON definitions of org-level rulesets
├── templates/compliance/           — files pushed into regulated repos
└── docs/                           — narrative documentation (rationale, setup)
```

A full per-file reference is on [[Repository-Layout]].
