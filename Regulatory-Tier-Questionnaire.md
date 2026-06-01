# Regulatory tier questionnaire and proforma

Before a repo can be assigned a `regulatory_tier` value — and before
any of the compliance scaffolding starts protecting it — somebody has
to decide *which* category applies and *why*. This page is the wiki
mirror of that process.

- Canonical questionnaire: [`docs/regulatory-tier-questionnaire.md`](https://github.com/CCTC-team/.github/blob/main/docs/regulatory-tier-questionnaire.md)
- Per-repo proforma template: [`templates/compliance/regulatory-tier-assessment.md`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/regulatory-tier-assessment.md)

If anything here disagrees with the repo, **the repo wins** — open a
wiki PR to bring it back into line.

## Why bother

There is no MHRA-published categorisation form. ICH E6(R3), the
MHRA GxP Data Integrity guidance, and the MHRA Inspectorate's
CSV-for-GCP posts all expect the sponsor to operate a risk-based,
proportionate process — they do not prescribe a form. CCTC's
questionnaire is that form, derived from those sources plus GAMP 5
(ISPE 2nd ed.) for software classification.

An inspector will not be satisfied by a `regulatory_tier` value alone.
They will want to see:

- **The decision** — which value was chosen.
- **The reasoning** — what evidence supports the choice; what was
  considered and ruled out; who signed off.

The questionnaire produces the decision. The proforma captures the
reasoning. Together they are the audit trail of the categorisation.

## When to run it

Run the questionnaire **at the inception of any new software
artefact** that might enter the regulated estate, *before* the org
custom property is set. Re-run it whenever any of the following
triggers fires.

**Software-classification triggers** — the system's own profile changes:

- The trial picks up FDA, EMA, or EU-site exposure.
- An off-the-shelf system gains custom code (Cat 4 → 5).
- A pseudonymised system starts holding direct PID
  (`pid_boundary: separated → commingled`).
- A `data-protection` system gains a trial nexus, or vice versa.
- A funder contract changes the security obligations
  (`infra-security` becomes mandatory).
- The calendar review hits — see `review_cadence_months` in
  `.compliance.yml`.

**Trial-level RBQM triggers** — the trial's risk picture changes around
a system whose `regulatory_tier` may be unchanged. These come from the
trial's risk-based quality management lifecycle (ICH E6(R3) Principle 7),
not from the software itself, but they can still alter what the system
must safeguard:

- A **substantial modification** to the trial protocol that changes the
  system's Critical-to-Quality / risk posture.
- A **safety review** outcome (IDMC/TSC) or new safety signal affecting
  data the system handles.
- A **serious breach** or serious GCP non-compliance involving the
  system.
- **Audit or inspection findings** touching the system or its validation.
- A change to the trial's **monitoring plan, KRIs or QTLs** that relies
  on the system's outputs.

A trial-level RBQM trigger may require updating `ctq_factors` and/or
`governing_documents` in `.compliance.yml` — re-confirming the CtQ
tiering and QMS citations — even when the regulatory category itself is
unchanged. See [[Compliance-Schema]].

The completed proforma is committed to the regulated repo (typically
at `docs/compliance/regulatory-tier-assessment.md`) and its git
history is the audit trail of every re-assessment. Do **not**
overwrite previous decisions silently — append to the re-assessment
history table at the bottom of the proforma.

## The four sections at a glance

The questionnaire is four lettered sections; each pins down one part
of `.compliance.yml`.

| Section | Pins down | Output values |
| --- | --- | --- |
| **A** — decision tree | `regulatory_tier` | `gcp-critical` / `gcp-supporting` / `data-protection` / `none` |
| **B** — software classification | `gamp_category` | `3` / `4` / `5` (the schema's `allOf` restricts `gcp-critical` to `4` or `5`) |
| **C** — regulatory pillars | `regulatory_pillars[]` | `in-scope` / `partial` / `out-of-scope` for each of `uk-statutory`, `mhra-csv-di`, `infra-security`, `international-ehr-standards`, `eu-ct-regulation`, `samd-aimd` |
| **D** — inspector-readiness (`gcp-critical` only) | `audit_trail_kind`, `account_model`, `pid_boundary`, `retention_years`, the `requirements.*` block (all schema-required for `gcp-critical`), plus optional `csv_evidence` URL | per-field enums — see [[Compliance-Schema]] |

Stop at the first **Yes** in Section A — the question that triggers
is the category. "I'm not sure" is never `none`; escalate to QA.

The 19 worked examples in the canonical document cover the
non-obvious calls — read those before assigning a category to a
repo whose shape is similar to one of:

- SQL data-integrity scripts around a system upgrade (row 3)
- Read-only EDC dashboards (row 7)
- Shared libraries consumed by multiple regulated repos (row 8)
- Sample chain-of-custody reconciliation tools (row 18)
- CT.gov-fed site status dashboards (row 19)

## Who completes it

| Role | Responsibility |
| --- | --- |
| Technical lead | Drafts the proforma, fills in every section, links the evidence |
| QA lead (`contacts.qa_lead`) | Reviews and signs off; their signed commit on the proforma is the attributable QA signature |
| Sponsor contact | Informed of the outcome; named in the proforma sign-off block |

Disagreements escalate to the sponsor contact named in
`contacts.sponsor_contact`.

## How the output flows downstream

1. The completed proforma drives the **values** that go into
   `.compliance.yml` — see [[Compliance-Schema]] for the per-field
   spec.
2. An org admin sets the `regulatory_tier` org custom property to
   match — see [[Regulatory-Tier-Property]].
3. The nightly drift workflow ([[Compliance-Drift-Workflow]]) stubs
   the rest of the scaffolding (schema copy, banner, contributing
   doc, caller workflows).
4. The category rulesets ([[Branch-Protection-Rulesets]]) start
   gating the repo based on the chosen category.
5. The GxP traceability gate ([[GxP-Traceability-Gate]]) starts
   enforcing Risk ID / Requirement ID linkage on every PR touching
   `validated_paths`.

The proforma is the *upstream* artefact that justifies all five
downstream gates. Without it, an inspector cannot trace why this
repo is being treated the way it is.

## Cross-checks before sign-off

The proforma carries a sign-off checklist; the QA reviewer must
tick each before signing the commit. Key items:

- The `regulatory_tier` in the proforma matches the org custom
  property.
- The values in `.compliance.yml` (schema, GAMP, pillars,
  inspector-readiness fields) match what the proforma decided.
- If `regulatory_tier == gcp-critical`, the schema's `allOf`
  block is satisfied (GAMP ∈ {4, 5}, `requirements` present,
  all five inspector-readiness fields set).
- The `csv_evidence` link in `.compliance.yml` resolves and the
  pack covers URS / FS / IQ / OQ / PQ + risk assessment.
- CODEOWNERS in this repo covers `/.compliance.yml` and the
  proforma path, so any later narrowing routes through QA review.
