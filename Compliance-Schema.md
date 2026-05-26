# `.compliance.yml` schema

The canonical schema is [`compliance.schema.json`](https://github.com/CCTC-team/.github/blob/main/compliance.schema.json)
at the repo root. The drift workflow copies it into each regulated repo
at `.github/compliance.schema.json` so the validator can run against it
locally without cross-repo authentication.

## Required vs. optional fields

**Always required** (regardless of category):

- `schema_version`
- `system_category`
- `regulatory_pillars`
- `gamp_category`
- `last_reviewed`

**Additionally required for `system_category == critical-trial`** (via
the `allOf` conditional in the schema):

- `requirements` (with at least `audit_trail`, `validation_documentation`,
  `change_control` inside)
- `retention_years`
- `audit_trail_kind`
- `account_model`
- `pid_boundary`

**Additionally required for `system_category == trial-governance`:**

- `retention_years`

Everything else is optional. `additionalProperties: false` is enforced
at the top level *and* inside every nested object — unknown fields fail
validation.

## Field reference

### `schema_version` (integer ≥ 1)

The schema version this YAML targets. The validator workflow declares
which versions it accepts via the `supported_schema_versions` input —
currently `"1"`. See the schema-evolution ritual in
[[Compliance-Framework]].

### `system_category` (enum)

One of `critical-trial`, `trial-governance`, `personal-data`, `none`.
**Must match** the value of the `system_category` org custom property
on this repo — keep them in sync by convention; nothing currently
auto-checks the match.

See [[System-Category-Property]].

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
`critical-trial` — a pure GAMP-3 system cannot be critical-trial by
definition (no configuration or code to validate).

### `retention_years` (integer 1–50)

Minimum retention period in years. UK CT Regs require **25 years** for
trial records. Required for `critical-trial` and `trial-governance`;
optional for `personal-data` (where UK-GDPR storage-limitation drives
*shorter* retention, not longer).

### `audit_trail_kind` (enum)

Inspector-readiness field; required for `critical-trial`.

| Value | Meaning |
| --- | --- |
| `extractable` | Audit trail can be exported in a structured form for inspection |
| `read-only` | Visible inside the system but not exportable |
| `append-only` | Records can be added but never modified or deleted |
| `none` | No audit trail |

MHRA Inspectorate expects `extractable` for `critical-trial`.

### `account_model` (enum)

Inspector-readiness; required for `critical-trial`.

| Value | Meaning |
| --- | --- |
| `named` | Every account is a named individual |
| `named-with-roles` | Named accounts plus role assignments |
| `shared` | Some accounts are shared between humans |
| `mixed` | Mostly named, some shared |

MHRA position: shared accounts break ALCOA+ attributability for any
GCP-relevant action. `shared` or `mixed` on a `critical-trial` repo is
an inspector finding waiting to happen.

### `pid_boundary` (enum)

Inspector-readiness; required for `critical-trial`.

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

Required for `critical-trial`. Inside, every sub-field is its own enum:

- `audit_trail` ∈ {`required`, `recommended`, `not-applicable`}
- `electronic_signatures` ∈ {`required`, `recommended`, `not-applicable`}
- `validation_documentation` ∈ {`required`, `recommended`, `not-applicable`}
- `change_control` ∈ {`formal`, `lightweight`, `not-applicable`}
- `access_review_frequency` ∈ {`monthly`, `quarterly`, `biannual`, `annual`}

The `critical-trial` conditional additionally requires that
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

## Worked example

The stub in [`templates/compliance/.compliance.yml.example`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/.compliance.yml.example)
shows a complete `critical-trial` posture for a UK academic CTU EDC.
The drift workflow uses this file as the seed when stubbing
`.compliance.yml` into a regulated repo that doesn't have one. Every
`TODO` in the seed is a field the repo owner must hand-fill before the
file is inspector-defensible — the stub just gets the structure right.

Key choices in the example, worth mirroring:

- All six `regulatory_pillars` listed, with `out-of-scope` ones
  carrying a notes line.
- `gamp_category: 5` — most CCTC repos are custom code.
- `retention_years: 25` — UK CT Regs minimum.
- `requirements.change_control: formal` — critical-trial systems
  don't get to use lightweight change control.
- `review_cadence_months: 6` — twice a year, tighter than the
  validator's 12-month default; reflects the pace of regulatory
  change in clinical trials.
