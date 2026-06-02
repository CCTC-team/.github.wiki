# `compliance-check.yml` — reusable PR-time validator

[`.github/workflows/compliance-check.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/compliance-check.yml)
is a **reusable workflow** (`on: workflow_call`). Regulated repos opt
in by adding a three-line caller, and from then on every PR and every
push to `main` validates the repo's `.compliance.yml` and supporting
scaffolding.

## Opting in (caller workflow)

A regulated repo adds [`.github/workflows/compliance.yml`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/caller-workflow.yml):

```yaml
name: Compliance check

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  compliance:
    uses: CCTC-team/.github/.github/workflows/compliance-check.yml@main
```

That's it. The drift workflow will add this file automatically for any
regulated repo missing it — so in practice you set
`regulatory_tier != none`, wait for the nightly run, merge the drift
PR, and the validator is on.

## Workflow inputs

All four are optional with sensible defaults:

| Input | Default | Override when |
| --- | --- | --- |
| `schema_path` | `.github/compliance.schema.json` | The repo keeps the schema somewhere non-standard |
| `compliance_path` | `.compliance.yml` | Custom-named metadata file (rare) |
| `readme_path` | `README.md` | Top-level README is named differently |
| `supported_schema_versions` | `"1"` | Pinning to a narrower set during a future migration window, or expanding it as new schema versions land |
| `contract_enforcement` | `"evaluate"` | `active` to **fail** the check on a build-target contract violation; `evaluate` only warns |
| `tooling_ref` | `"main"` | Pin the `CCTC-team/.github` ref the contract checker is loaded from |

`supported_schema_versions` takes a **comma-separated** list. The
current default accepts version `1` only — the schema is a single
initial version 1 that already includes `validated_paths` /
`exempt_paths` (used by the [[GxP-Traceability-Gate]]) and the
`ctq_factors` / `governing_documents` anchors required for
`gcp-critical`. See the schema-evolution ritual in
[[Compliance-Framework]].

## What the validator runs

The `validate` job runs on `ubuntu-latest` with
`permissions: contents: read` and walks through eight checks in order
after two `actions/checkout@v6` steps — the caller repo, plus
`CCTC-team/.github` (at `tooling_ref`, into `_release-tooling`) so the
build-target contract checker is importable. The last check runs
`if: always()` to surface the metadata regardless of outcome:

### 1. Required files present

For each of `schema_path`, `compliance_path`, `readme_path`, and
`CONTRIBUTING-regulated.md`, the workflow runs `[ -f "$f" ]` and
emits a `::error file=...::` annotation per missing file before
failing. All missing files are reported in one run rather than
stopping at the first.

### 2. Install validator

Creates a Python venv at `/tmp/cjs` and installs
`check-jsonschema>=0.29` plus `pyyaml>=6` quietly. The venv is
ephemeral per run; no caching, because the install is fast and
caching introduces its own risk of stale dependencies.

### 3. Validate `.compliance.yml` against the schema

```bash
/tmp/cjs/bin/check-jsonschema \
  --schemafile "${{ inputs.schema_path }}" \
  "${{ inputs.compliance_path }}"
```

This is the structural check — required fields, enum values,
conditional rules (e.g. `gcp-critical` ⇒ `gamp_category ∈ {4,5}`).
Failures here usually mean a typo or a hand-edit that broke the YAML;
fix the file and push.

### 4. `schema_version` is supported

Loads the declared `schema_version` from the YAML and checks it
against the comma-separated `supported_schema_versions` input. The
check uses shell `case ",$SUPPORTED," in *,"$declared",*` rather than
regex so adjacent values don't accidentally match prefixes.

If the declared version is outside the supported set, fails with:

> `schema_version=X is not in supported set [Y,Z]. Upgrade the validator
> (compliance-check.yml) before bumping repo schemas.`

This is the rail that catches the wrong migration order — bumping a
repo's schema before the central validator has been taught about it.

### 5. README banner marker

Greps the README for the literal string `compliance:banner`. If
missing:

> `Missing '<!-- compliance:banner -->' marker. Regulated repos must
> carry the org banner.`

The drift workflow auto-prepends the banner when missing, so this
check should rarely fail in steady state.

### 6. Review is in date

Pulls `last_reviewed` and `review_cadence_months` (default 12) from
the YAML and computes `age_days = (now - last_reviewed) / 86400` plus
`max_days = cadence * 30`.

Two failure conditions:

- `age_days < 0` → `last_reviewed` is in the future. Fix it.
- `age_days > max_days` → review is overdue. The repo's QA lead
  should review the metadata and bump `last_reviewed` to today.

Success message:

> `Compliance metadata reviewed YYYY-MM-DD (N days ago, cadence M months).`

### 7. Build-target contract

For regulated repos (`regulatory_tier != none`), loads the
release-targets manifest (`release_targets_path`, default
`.github/release-targets.yml`) and runs the contract checker
(`scripts/release/contract.py` from the `_release-tooling` checkout)
to confirm every **mandatory** target for the tier is declared —
`tag`, `validation-docs`, `sbom`, `build`, `package`, and the rest (see
[[Release-Build-Contract]]). A missing manifest, a missing mandatory
target, or an unknown target name is flagged.

Gated by `contract_enforcement`: `evaluate` emits `::warning::` and
continues; `active` emits `::error::` and fails the job. This graduates
evaluate→active independently of the schema validation above, which
always hard-fails. `regulatory_tier: none` skips the check entirely.

### 8. Surface compliance summary

Always runs (`if: always()`). Appends the full `.compliance.yml`
contents to `$GITHUB_STEP_SUMMARY` under a heading and a YAML
fenced block. Reviewers can read the current metadata directly from
the PR's "Summary" tab without checking out the branch.

## What it deliberately does **not** check

- **`regulatory_tier` matches the org property.** Out of scope —
  this is a read-only inputs-side check that would need cross-repo
  permissions just to look up its own owning org's property. Drift
  detection covers the eventual consistency case.
- **`csv_evidence` URL is reachable.** Inspectors care that you have
  the pack, not that a URL resolved on a Tuesday. Network calls
  also make the workflow flaky.
- **PR description quality / `Closes #N` linkage.** That's the PR
  template's job, not this validator's.

## Failure modes and how to read them

| Annotation | Likely fix |
| --- | --- |
| `::error file=.compliance.yml::Required compliance file missing` | The drift workflow hasn't run since the repo was tagged. Wait for the next nightly run or trigger it manually. |
| Schema validation error mentioning a missing required field under `requirements` | The repo is `gcp-critical` and the YAML is missing one of `audit_trail` / `validation_documentation` / `change_control`. |
| `schema_version=X is not in supported set [...]` | The central validator's supported set has moved past the version the repo declares. Open a migration PR bumping `schema_version` in `.compliance.yml` and adding any newly required fields. |
| `last reviewed YYYY-MM-DD (N days ago), exceeds cadence` | QA lead needs to re-review and bump `last_reviewed`. |
