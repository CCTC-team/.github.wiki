# ALCOA+ and signed commits

This page mirrors the inspector-facing rationale at
[`docs/alcoa-sdlc-rationale.md`](https://github.com/CCTC-team/.github/blob/main/docs/alcoa-sdlc-rationale.md).
It exists so that `required_signatures` in both category rulesets has
a written, deliberate justification — not a reflex.

The developer-facing setup guide is the partner document
[`docs/commit-signing-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/commit-signing-setup.md).

## The objection

ALCOA+ was originally written for **clinical trial data** — case
report forms, lab results, patient diaries, audit-trail entries in
the EDC. A developer writing code for an EDC is not signing a patient
record. So why does `required_signatures` belong in the
branch-protection rulesets for `critical-trial` *and*
`trial-governance` / `personal-data` repos, rather than only at the
data layer?

## The answer: ALCOA+ extends up the chain of trust

In modern computerised clinical trials, regulators (FDA, EMA, MHRA)
treat the software managing trial data as a critical component of
the trial's compliance footprint. The frameworks that explicitly
bridge SDLC practice to data integrity:

- **GAMP 5** classifies EDCs and similar systems as computerised
  systems whose source code directly impacts patient safety and
  data integrity.
- **ICH E6(R3)** extends GCP expectations to the lifecycle of
  computerised systems, not only the data they hold.
- **MHRA GxP Data Integrity Guidance (2018)** applies ALCOA+
  principles to "the lifecycle of GxP records", which includes the
  systems that generate and modify those records.

A bug or unauthorised change in EDC code could silently corrupt
clinical data — flipping a `>` to a `<` in a validation script,
dropping an audit-trail column in a migration. The code itself is
therefore part of the chain that must be **attributable, traceable,
and unforgeable**.

## ALCOA+ mapped from trial data to repo hygiene

| ALCOA+ principle | Traditional (trial data) | Modern (regulated code) | Control in the rulesets |
| --- | --- | --- | --- |
| **Attributable** | Who recorded the patient's adverse event? | Who wrote this data-integrity script? | `required_signatures` — commit signing cryptographically binds the change to an identity |
| **Legible** | Can a regulator read the CRF? | Is the source code readable; are PR approvals preserved? | PR-required rule + audit log retention |
| **Contemporaneous** | Was the BP logged at the time taken? | Was the code reviewed and approved before merge? | `pull_request` rule with `dismiss_stale_reviews_on_push` |
| **Original** | First entry, or transcription? | Untampered source; build pulled from `main`? | `non_fast_forward`, `required_linear_history` (critical-trial), branch-deletion block |
| **Accurate** | Is the dosage correct? | Does the code do what it should? | Required status checks (per-repo, as CI lands) |

## The chain of trust

The integrity of the patient record depends on a chain of evidence:

1. **Patient data** must have an immutable audit trail — the EDC's
   own audit log.
2. **To trust that log**, the *features* of the EDC must themselves
   be validated — URS / FS / IQ / OQ / PQ documentation.
3. **To trust those features**, the *source code* implementing them
   must have an immutable, attributable history — GitHub rulesets,
   signed commits, PR approvals.

A developer signing a commit is not signing a patient record. They
are cryptographically certifying the integrity of the machine that
holds the patient record. That is why `required_signatures` is
enforced for `critical-trial` repos — but it is also why the same
rule applies to `trial-governance` and `personal-data` repos:
attributability does not weaken because the data nexus is softer.
UK-GDPR Art 5(1)(f) (integrity and confidentiality) makes the same
demand for personal data, and trial-governance systems (eTMF, CTMS,
QMS) are themselves validated computerised systems under
ICH E6(R3).

## What this justifies in the rulesets

- `required_signatures` in **both** `cctc-critical-trial` and
  `cctc-regulated-non-critical` — attributability applies to every
  regulated category, not only the GCP-strictest.
- `require_last_push_approval` and zero bypass actors in
  `cctc-critical-trial` only — these implement segregation of duties
  as required by ICH E6(R3) Principle 10 (Roles and Responsibilities)
  and §3.10 (Quality Management), reinforced by MHRA GxP Data
  Integrity Guidance. (ICH E6(R3) §3.16 *Data and Records* covers
  record keeping and audit trails — the right cite for the signing /
  attributability rule above, not for the four-eyes rule.) The
  non-critical regulations have no direct four-eyes equivalent.
- The decision **not** to require signed commits for repos with
  `system_category == none` — those systems sit outside the chain of
  trust and the control would be unjustified friction.

## Developer setup

Full instructions in [`docs/commit-signing-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/commit-signing-setup.md).
Summary:

- **Default recommendation: SSH signing.** Reuses the SSH key already
  used for `git push`. Zero day-to-day friction.
- GPG is the alternative for developers who already manage GPG keys
  for other reasons (email, package signing). More moving parts.
- **The same SSH key must be registered twice** in GitHub Settings →
  SSH and GPG keys — once as an Authentication Key, once as a
  Signing Key. GitHub treats the two roles independently.
- After `commit.gpgsign true` is set, verify with `git log
  --show-signature -1` and look for the green **Verified** badge on
  GitHub. If the badge says **Unverified**, the commit email
  doesn't match a verified email on the GitHub account.

## Runner-side signing

The org-automation workflows in this repo run on `ubuntu-latest`
GitHub-hosted runners and don't need a runner-side signing key —
each workflow either commits via its GitHub App + Contents API
(GitHub signs those commits server-side, attributing them to the
App) or doesn't commit at all (e.g. `sync-property-topics.yml`
only calls the topics API).

Runner-side signing only becomes a concern if a future workflow
performs a **Git CLI push or commit** from a runner checkout:

| Workflow pattern | Signing needed on runner? |
| --- | --- |
| Commits via a GitHub App and the Contents API | **No** — GitHub signs these commits server-side; the Verified badge attributes them to the App. |
| Runs `git commit && git push` from a runner checkout (auto-formatters, codegen) | **Yes** — set up GPG/SSH signing under the runner-service user. |
| Read-only or non-pushing steps only (`gh pr create`, `gh issue comment`, tests) | **No** — no commit produced. |

See [`docs/commit-signing-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/commit-signing-setup.md)
for the per-runner setup if you ever do need it.

## Verifying org-wide adoption

Org admins can spot-check the latest commit on every repo's `main`:

```bash
gh repo list CCTC-team --no-archived --json name --jq '.[].name' \
  | while read -r repo; do
      status=$(gh api "/repos/CCTC-team/$repo/commits/main" \
        --jq '.commit.verification.verified' 2>/dev/null)
      printf '%-40s %s\n' "$repo" "${status:-no main}"
    done
```

A row reading `false` means the latest commit on `main` is unsigned —
that author still needs to complete the setup. Run this before
flipping either category ruleset from `evaluate` to `active`.
