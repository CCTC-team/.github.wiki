# `.compliance.yml` schema

The canonical schema is [`compliance.schema.json`](https://github.com/CCTC-team/.github/blob/main/compliance.schema.json)
at the repo root. The drift workflow copies it into each regulated repo
at `.github/compliance.schema.json` so the validator can run against it
locally without cross-repo authentication.

The **values** that populate the fields below are decided by the
upstream categorisation process — see
[[Regulatory-Tier-Questionnaire]]. This page documents what each field
means and the schema's constraints; the proforma documents *why* a
given value was chosen.

## Required vs. optional fields

**Always required** (regardless of category):

- `schema_version`
- `regulatory_tier`
- `regulatory_pillars`
- `gamp_category`
- `last_reviewed`

**Additionally required for `regulatory_tier == gcp-critical`** (via
the `allOf` conditional in the schema):

- `requirements` (with at least `audit_trail`, `validation_documentation`,
  `change_control` inside)
- `retention_years`
- `audit_trail_kind`
- `account_model`
- `pid_boundary`
- `ctq_factors`
- `governing_documents`

**Additionally required for `regulatory_tier == gcp-supporting`:**

- `retention_years`

Everything else is optional. `additionalProperties: false` is enforced
at the top level *and* inside every nested object — unknown fields fail
validation.

## Field reference

### `schema_version` (integer ≥ 1)

The schema version this YAML targets. The schema is a **single initial
version, `1`** — it already includes `validated_paths` / `exempt_paths`
and `ctq_factors` / `governing_documents`. The validator workflow
declares which versions it accepts via the `supported_schema_versions`
input — currently `"1"`. A version bump is reserved for a future
**breaking** change; the schema-evolution ritual is in
[[Compliance-Framework]].

> **Note for older docs.** Earlier drafts described a `1` → `2` → `3`
> migration that introduced path scoping at v2 and the CtQ/QMS anchors at
> v3. That history was **collapsed into a single version 1**; there is no
> v2 or v3. If you see `schema_version: 2` or `3` referenced anywhere,
> treat it as stale.

### `regulatory_tier` (enum)

One of `gcp-critical`, `gcp-supporting`, `data-protection`, `none`.
**Must match** the value of the `regulatory_tier` org custom property
on this repo — keep them in sync by convention; nothing currently
auto-checks the match.

See [[Regulatory-Tier-Property]].

### `regulatory_pillars` (array, minItems 1, uniqueItems true)

Array of objects, each with:

- **`pillar`** (enum, required) — one of `uk-statutory`,
  `mhra-csv-di`, `infra-security`, `international-ehr-standards`,
  `eu-ct-regulation`, `samd-aimd`. The schema's `description` field
  carries an authoritative explanation of what each pillar bundles.
- **`status`** (enum, required) — `in-scope`, `out-of-scope`, or
  `partial`.
- **`notes`** (string, optional) — rationale or scoping detail.
  Useful when `status` is `out-of-scope` (so an inspector can see
  you considered and ruled out) or `partial` (which sub-areas).

Best practice: include **all six pillars**, with the irrelevant ones
marked `out-of-scope` and a one-line note. Silent omission looks like
oversight; explicit rule-out shows the assessment happened.

### `gamp_category` (enum: 3, 4, 5)

The GAMP 5 software category:

| Value | Meaning | Example |
| --- | --- | --- |
| `3` | Off-the-shelf, unconfigured | Vanilla SaaS used as-is |
| `4` | Configured off-the-shelf | RAVE/REDCap as deployed with custom forms |
| `5` | Custom code | In-house apps, scripts, REDCap External Modules |

The conditional schema enforces `gamp_category ∈ {4, 5}` for
`gcp-critical` — a pure GAMP-3 system cannot be gcp-critical by
definition (no configuration or code to validate).

### `retention_years` (integer 1–50)

Minimum retention period in years. UK CT Regs (as amended by SI
2025/538, in force **28 April 2026**) require **25 years** for trial
records on applications submitted on or after that date; pre-amendment
trials remain on the **5-year** rule under the 2004 Regs. The
proforma's Section D rationale should cite which regime applies.
Required for `gcp-critical` and `gcp-supporting`; optional for
`data-protection` (where UK-GDPR storage-limitation drives *shorter*
retention, not longer).

### `audit_trail_kind` (enum)

Inspector-readiness field; required for `gcp-critical`.

| Value | Meaning |
| --- | --- |
| `extractable` | Audit trail can be exported in a structured form for inspection |
| `read-only` | Visible inside the system but not exportable |
| `append-only` | Records can be added but never modified or deleted |
| `none` | No audit trail |

MHRA Inspectorate expects `extractable` for `gcp-critical`.

### `account_model` (enum)

Inspector-readiness; required for `gcp-critical`.

| Value | Meaning |
| --- | --- |
| `named` | Every account is a named individual |
| `named-with-roles` | Named accounts plus role assignments |
| `shared` | Some accounts are shared between humans |
| `mixed` | Mostly named, some shared |

MHRA position: shared accounts break ALCOA+ attributability for any
GCP-relevant action. `shared` or `mixed` on a `gcp-critical` repo is
an inspector finding waiting to happen.

### `pid_boundary` (enum)

Inspector-readiness; required for `gcp-critical`.

| Value | Meaning |
| --- | --- |
| `separated` | System holds only pseudonymised / coded data; PID lives elsewhere |
| `commingled` | System holds direct PID |
| `none` | System handles no PID at all |

### `csv_evidence` (string, optional)

URL or repo path to the Computer System Validation pack — URS, FS,
IQ, OQ, PQ + risk assessment. Critical-trial GAMP 5 systems must be
able to point an inspector at this on demand.

### `requirements` (object)

Required for `gcp-critical`. Inside, every sub-field is its own enum:

- `audit_trail` ∈ {`required`, `recommended`, `not-applicable`}
- `electronic_signatures` ∈ {`required`, `recommended`, `not-applicable`}
- `validation_documentation` ∈ {`required`, `recommended`, `not-applicable`}
- `change_control` ∈ {`formal`, `lightweight`, `not-applicable`}
- `access_review_frequency` ∈ {`monthly`, `quarterly`, `biannual`, `annual`}

The `gcp-critical` conditional additionally requires that
`audit_trail`, `validation_documentation`, and `change_control` be
present (i.e. not omitted).

### `contacts` (object)

Optional. All sub-fields are optional strings:

- `qa_lead`
- `data_protection_officer`
- `sponsor_contact`

### `last_reviewed` (date string)

ISO date (YYYY-MM-DD) of the most recent formal review of this
metadata. Required. The validator rejects dates in the future and
dates older than `review_cadence_months` months ago.

### `review_cadence_months` (integer 1–24)

Maximum interval between reviews, in months. Optional; the validator
defaults to **12 months** if absent.

### `validated_paths` (array of glob strings, optional)

Gitignore-style globs declaring the paths inside this repo that
constitute the **validated state**. The [[GxP-Traceability-Gate]]
reads this list and enforces Risk ID + Requirement ID linkage on any
PR that changes a matching file.

- Patterns are matched on the runner using the Python `pathspec`
  library in `gitwildmatch` mode (the same algorithm `.gitignore`
  uses).
- **Strict-mode default.** Omit the field entirely and the gate
  treats *every* changed file as in-scope. Strict mode is the safe
  default for the migration window; declare explicit paths once you
  know what your validated set is.
- Quote any pattern containing whitespace (e.g.
  `"Feature Tests/**"`).
- Typical declarations:

  ```yaml
  validated_paths:
    - src/**
    - tests/**
    - user_requirement_specification/**
    - "Feature Tests/**"            # REDCap V&V repos
  ```

This field is a CI input — changes to it should route through
CODEOWNERS to a QA reviewer, because narrowing it skips the gate.

### `exempt_paths` (array of glob strings, optional)

Gitignore-style globs for files that sit inside a `validated_paths`
match but are **not themselves validated artefacts** — typically
READMEs, comments-only files, or generated docs. Subtracted from the
validated set when the gate decides whether a PR is in scope.

```yaml
exempt_paths:
  - "**/README.md"
  - "**/*.md"               # only if the URS is not itself in markdown
```

Use sparingly. Every entry weakens the gate; an inspector reading
your `.compliance.yml` should be able to see why each one is there.
Record the rationale in the repo's QMS for any non-obvious exemption.

### `release_targets_path` (string, optional)

Path to this repo's release-targets manifest — the binding between the
canonical build-target contract and this repo's actual build commands
(schema: [`release-targets.schema.json`](https://github.com/CCTC-team/.github/blob/main/release-targets.schema.json),
see [[Release-Build-Contract]]). Optional; the release workflow and the
[[Compliance-Check-Workflow]]'s contract check default to
`.github/release-targets.yml` when it is omitted. Override only if the
manifest lives elsewhere.

### `ctq_factors` (array, minItems 1, required for gcp-critical)

The Critical-to-Quality factors (CCTU/FRM129) this system supports or
safeguards. ICH E6(R3) Principle 6 treats fit-for-purpose validation of
a computerised system handling clinical data/endpoints as a CtQ factor;
this field anchors the system to its FRM129 entry so an inspector can
trace **CtQ factor → risk → requirement → V&V**. Each item is an object:

- **`frm129_ref`** (string, required) — the CtQ factor identifier on
  CCTU/FRM129 (trial-specific form ID + row, e.g. `FRM129-XYZ-001#3`).
- **`tier`** (enum, required) — `critical` (compromise breaks
  participant safety / result reliability) or `important` (significant
  but not critical). `'neither'` factors are simply not listed, so there
  is no `no`/`neither` value here — this is the schema-side mirror of
  two of the board's three `Critical-to-Quality` options.
- **`notes`** (string, optional) — rationale or scoping detail.

Required for `gcp-critical`; optional for every other tier.

### `governing_documents` (array, minItems 1, required for gcp-critical)

The QMS documents (SOPs, guidance, forms, templates) that govern this
system's validation and risk management — the pointer layer between
repo controls and the CTU QMS. The granular regulation register stays
in the QMS; this field just names the documents an inspector should
pull. Each item is an object:

- **`ref`** (string, required) — QMS document number, e.g.
  `CCTU/SOP040`, `CCTU/GD073`, `CCTU/FRM129`.
- **`title`** (string, optional) — human-readable document title.
- **`role`** (enum, required) — one of `risk-assessment`,
  `ctq-identification`, `csv`, `monitoring`, `change-control`, `other`.

Required for `gcp-critical`; optional for every other tier.

## Worked example

The stub in [`templates/compliance/.compliance.yml.example`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/.compliance.yml.example)
shows a complete `gcp-critical` posture for a UK academic CTU EDC.
The drift workflow uses this file as the seed when stubbing
`.compliance.yml` into a regulated repo that doesn't have one. Every
`TODO` in the seed is a field the repo owner must hand-fill before the
file is inspector-defensible — the stub just gets the structure right.

Key choices in the example, worth mirroring:

- `schema_version: 1` — the single current version; the `ctq_factors`
  and `governing_documents` blocks are present and required for
  `gcp-critical`.
- All six `regulatory_pillars` listed, with `out-of-scope` ones
  carrying a notes line.
- `gamp_category: 5` — most CCTC repos are custom code.
- `retention_years: 25` — UK CT Regs minimum.
- A `ctq_factors` entry pointing at a `FRM129` row with a `tier`, and
  `governing_documents` naming the risk-assessment SOP, the CtQ form,
  and the CSV SOP — the anchors into the QMS.
- `requirements.change_control: formal` — gcp-critical systems
  don't get to use lightweight change control.
- `review_cadence_months: 6` — twice a year, tighter than the
  validator's 12-month default; reflects the pace of regulatory
  change in clinical trials.
