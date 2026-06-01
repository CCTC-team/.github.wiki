# Release process — overview

> **Status: target design, being implemented.** This page describes the
> **end-state** release process CCTC is adopting for regulated software —
> the standard every `regulatory_tier != none` repo will be held to. It is
> the goal an in-progress implementation works toward. Until a given repo's
> release workflow is live and flipped to `active`, that repo's releases
> follow its existing/interim process. Unlike the rest of this wiki (where,
> if the wiki and the repo disagree, **the repo wins**), for the release
> process **this page is the specification the repos are being brought into
> line with** — it is reviewed and refined here first, then implemented.

CCTC already has the *development* half of a defensible regulated SDLC:
the [[Regulatory-Tier-Property|Regulatory-Tier-Property]] that classifies
each repo, signed commits and branch-protection
[[Branch-Protection-Rulesets|rulesets]], the
[[GxP-Traceability-Gate|per-change traceability gate]], and the
[[Project-Board-Enforcement|Regulated Feature Lifecycle board]]. This page
defines the *release* half: how a validated version actually ships, and the
durable evidence it leaves behind.

The detail of *how a repo's build must be structured* to plug into this
process is on [[Release-Build-Contract]].

## What this achieves

The single sentence an MHRA inspector should be able to act on:

> **"Show me what you released and the evidence it was validated"** is
> answered by **one GitHub Release page** — not by SSH-ing into a server,
> not by reconciling a registry against a wiki.

To make that true, the process guarantees seven things. These are the
outcomes to hold the design to:

| # | Guarantee | Why it matters (regulatory anchor) |
| --- | --- | --- |
| 1 | **Validate → authorise → distribute, never the reverse.** Nothing is pushed to a registry, deployed to production, tagged, or published until it has been validated, scanned, and explicitly authorised. | ICH E6(R3) change-control-before-release; the opposite (ship-then-document) authorises nothing. |
| 2 | **Build once, promote the same bytes.** One artifact is built in a hardened runner, identified by its SHA-256 digest, and *that exact digest* is what gets validated, attested, deployed to every environment, and published. | ALCOA+ **Original**; SLSA provenance is only meaningful when the bytes attested are the bytes shipped. |
| 3 | **A recorded electronic authorisation precedes every irreversible step.** A named approver (PQ/QA) signs off — who, UTC timestamp, meaning "approved for release" — *before* any push or production deploy. | ICH E6(R3) e-signature intent; segregation of duties. |
| 4 | **Every release is a durable, immutable, inspectable record.** A published GitHub Release over a signed, protected tag, with its evidence attached as assets. | ALCOA+ **Enduring / Available**; an immutable record of *what* shipped and *that it was validated*. |
| 5 | **Requirement-set traceability per release.** Each release is scoped to one milestone (one version = one defined requirement set) and carries a traceability matrix: requirement → risk → V&V evidence → PQ/QA approver + signoff date. | ICH E6(R3) traceability; "release 1.4.0 validated REQ-024…" is defensible, a stream of micro-tags is not. |
| 6 | **Uniformity across repos, tool-agnostic.** Every regulated repo is built and released the same defensible way regardless of build tool (FAKE, MSBuild, Cake, npm, Make…), via a single reusable workflow bound to a per-repo manifest. | "Every regulated system is built and released the same way" is itself an inspection story. |
| 7 | **A defined backout for every production change.** A failed production verification triggers a rollback to the prior released digest with migrations reversed — no half-shipped release left behind. | GAMP 5 change control requires a documented backout. |

## Who this applies to

**Mandatory for every repo whose `regulatory_tier` org property is set to
anything other than `none`** (`gcp-critical`, `gcp-supporting`,
`data-protection`). A repo with `regulatory_tier` **missing or `none`** is out
of scope — it may adopt the same workflow as good practice, but the
regulated obligations below are not enforced on it.

The process is delivered the same opt-in way as the rest of the
[[Compliance-Framework|compliance framework]]: a reusable workflow + thin
caller + compliance-drift delivery, gated by `regulatory_tier`. Two release
obligations are **regulated-only** (a validation summary report and an
SBOM); the remaining build/test/deploy/verify/sign steps are general best
practice expected of all software repos. See [[Release-Build-Contract]] for
the per-target scope.

> **This page assumes one repo produces the release.** Releasing a *system*
> that spans several repos (e.g. UI + API + a shared package) is an
> unresolved design question — see [[Release-Multi-Repo]].

## The three layers

A regulated change moves through **three independent layers**. Keeping them
distinct is what makes the audit story clean.

- **Project board status** — the *lifecycle* of one issue (one User
  Requirement), tracked on the [[Project-Board-Enforcement|Regulated
  Feature Lifecycle board]]. Forward-only.
- **Milestone** — the *release scope*. One milestone = one version =
  one defined requirement set. Issues are assigned to a milestone at triage.
  Milestones use SemVer `vMAJOR.MINOR.PATCH`, one per release, and are closed
  on publish. Release notes are generated from the milestone's closed
  issues — **not** GitHub's default since-last-tag generator — so the notes
  are scoped to a requirement set, not an arbitrary commit range.
- **Release** — the *publication*. The durable, evidence-bearing record that
  this exact version was validated and released.

```mermaid
flowchart LR
    T["Triage"] --> RL["Risk linked"] --> RD["Requirement defined"] --> DV["In development"] --> CR["Code review"] --> VV["V&V tests pass"] --> UA["👤 User acceptance<br/>(feature-level)"] --> QA["👤 QA approved<br/>(feature-level)"] --> REL["Released"]
    class QA,REL relhi
    classDef relhi fill:#dfe9ff,stroke:#3b6ea5,stroke-width:2px,color:#3b6ea5
```

<<<<<<< Updated upstream
> **👤 = a human sign-off.** `User acceptance` and `QA approved` require a named
> approver; the other transitions are routine workflow / automated
=======
> **👤 = a human sign-off.** `User acceptance` and `QA approved` require a
> named approver; the other transitions are routine workflow / automated
>>>>>>> Stashed changes
> promotions.

`QA approved` issues that share a milestone feed the release pipeline;
`Released` is reached **only** when the pipeline publishes the qualifying
Release for that issue's merge commit. (`Redundant` / `Archived` are
side-exits reachable from any stage, omitted here for clarity.)

> **Board `User acceptance` / `QA approved` are per-issue, feature-level
<<<<<<< Updated upstream
> sign-offs**, done during development in a dev/test environment. They are
> *not* the release authorisation. `User acceptance` is a feature-level
> acceptance check (an end-user representative confirms the feature meets
> the URS) — deliberately **not** called PQ, because a Performance
> Qualification can only be performed once the release candidate is built
> and deployed to a qualified environment. The release-level Performance
> Qualification — the human review of the assembled, built version on a
> qualified environment — happens at the pipeline's authorisation gate
> (below). A feature can be `QA approved` on the board long before its
> milestone is built and qualified for release.
=======
> sign-offs**, done during development. They are *not* the release
> authorisation. The release-level Performance Qualification — the human
> review of the assembled, built version on a qualified environment —
> happens at the pipeline's authorisation gate (below). A feature can be
> `QA approved` on the board long before its milestone is built and
> qualified for release.
>>>>>>> Stashed changes

## The release pipeline — build once, validate → authorise → distribute

When all of a milestone's issues are merged and `QA approved`, a release
manager triggers the pipeline for that milestone. It builds the version
**once** and promotes that single artifact (by digest) through a qualified
release-candidate environment and an authorisation gate to production.

```mermaid
flowchart TB
    MS["Milestone vX.Y.Z<br/>QA-approved issues = release scope"] == "👤 release manager · workflow_dispatch" ==> A1

    subgraph JOBA["Job A — PRE-gate · build · validate · stage"]
        direction TB
        A1["build ONCE → pack<br/>record SHA-256 digest"] --> AL["lint → test"] --> A2["sbom → vuln-scan<br/>→ license-scan"] --> A3["attest provenance + SBOM<br/>over the digest"] --> A4["validation-docs<br/>(no report ⇒ fail)"] --> A5["deploy:staging (+ migrate)<br/>→ verify:staging → functional-tests"]
    end

    A5 == "deploy digest" ==> RCENV[("RC / PQ env<br/>pipeline-only · frozen<br/>production-equivalent")]
    A5 --> GATE{{"👤 AUTHORISATION GATE<br/>production Environment · required reviewer<br/>= PQ/QA approver — electronic signature"}}
    RCENV -. "👤 PQ assessor reviews the EXACT<br/>bytes during the gate pause" .-> GATE
    GATE --> Bp

    subgraph JOBB["Job B — POST-gate · distribute"]
        direction TB
        Bp["push to registry"] --> Bd["deploy:production (+ migrate)<br/>→ verify:production"] --> Bt["signed tag (git tag -s)<br/>verify signature"] --> Br["publish GitHub Release<br/>+ validation report · SBOM<br/>· provenance · SHA256SUMS"]
    end

    Bd == "deploy SAME digest" ==> PRODENV[("production")]
    Bd -. "verify fails ⇒ backout" .-> RB["rollback:<br/>redeploy prior digest<br/>+ reverse migrations"]
    DEVENV[("dev / integration<br/>nightly · OUT-OF-BAND")] -. "never reaches RC / prod<br/>(capability separation)" .-> RCENV
    Br == "published Release for merge SHA + validation asset" ==> RELG["satisfies the hardened<br/>Released precondition<br/>⇒ card advances to Released"]
    class GATE human
    classDef human fill:#ffe8c2,stroke:#b8860b,stroke-width:2px,color:#7a5b00
```

> **👤 = a human step** (amber). The release manager triggers the run, and
> the PQ/QA approver reviews the release candidate and records the
> authorisation at the gate. **Every other step is automated** — the human
> decisions are the trigger and the single authorisation that releases Job B.

The load-bearing features:

- **Job A is entirely pre-distribution.** Build, lint, test, SBOM,
  vulnerability + licence scan, provenance attestation, the validation
  summary report, and deployment to the release-candidate environment with
  staging verification + functional tests — all happen before anything is
  authorised or shipped. If validation fails, or (in `active` mode) a
  critical or high vulnerability is found, the release stops here.
- **The authorisation gate is the electronic signature.** Job B runs under
  a GitHub **Environment with required reviewers** (the PQ/QA approver
  group). The approval is recorded — who, UTC timestamp, "approved for
  release" — **before** any registry push or production deploy. This is the
  release authorisation; it precedes every irreversible step.
- **Three environment roles, not three always-on servers.** Dev /
  integration (nightly builds, out-of-band, never a release path) → a single
  **qualified release-candidate (RC) / PQ environment** that *only the
  pipeline* writes to and that stays frozen during the gate → production.
  The PQ assessor reviews the exact built artifact on the RC environment
  during the gate pause. Dev builds can never reach RC or production because
  the credentials for those environments exist only on the pipeline runner
  (capability separation, not a manual "remember to freeze" step).
- **Build-once / promote-the-same-digest.** The artifact deployed to RC,
  attested, pushed to the registry, and deployed to production all carry the
  same SHA-256 digest. The provenance attestation is over that digest. (The
  only alternative that preserves this guarantee is fully reproducible
  builds, which this design does not assume.)
- **A defined backout.** A failed `verify:production` triggers `rollback` to
  the prior released digest with migrations reversed, before the run fails.
- **Evaluate → active rollout.** In `evaluate` mode the pipeline cuts a
  **draft** Release and dry-runs distribution (no real push / prod deploy)
  so a team inspects the full output before any version ships; `active` mode
  publishes and enforces the gates. Same per-check rollout discipline as the
  rest of the framework.

## The evidence every regulated release carries

Each published regulated Release is the inspector-facing record. It carries,
as attached assets and metadata:

| Evidence | What it is | ALCOA+ / ICH anchor |
| --- | --- | --- |
| **Validation summary report** | URS → V&V → PQ → QA traceability for the released version | Attributable, Original, Accurate |
| **Traceability matrix** | Per requirement: issue → Risk ID → Requirement ID → `.feature` evidence → PQ/QA approver + signoff date | ICH E6(R3) traceability |
| **Release authorisation record** | The approver identity + UTC timestamp + "approved for release" from the Environment approval | ICH E6(R3) e-signature; Contemporaneous |
| **SBOM** | CycloneDX/SPDX inventory of the released artifact | Supply-chain transparency |
| **Build provenance attestation** | SLSA, sigstore-backed, keyless/OIDC-bound (GitHub Attestations — chosen over self-managed cosign keys to avoid signing-key custody), over the released digest; verifiable with `gh attestation verify` | Original; independently verifiable |
| **Checksums** | `SHA256SUMS` over every asset | Integrity / air-gapped verification |
| **Signed, immutable tag** | `git tag -s vX.Y.Z`, protected against deletion/move by a tag ruleset | Attributable, Enduring |

Long-term (25-year) retention is a records-management process the CTU's QMS
owns; these Release assets are the *inputs* to that archive export. GitHub is
the working store, **not** the archive of record.

## How it fits the rest of the framework

- **[[Project-Board-Enforcement]]** — the board's `Released` precondition is
  satisfied *only* by a published Release (non-draft) for the merge commit
  with the validation report attached. A bare tag does not satisfy it.
- **[[GxP-Traceability-Gate]]** — supplies the per-change Risk ID /
  Requirement ID linkage that the release's traceability matrix aggregates
  at the milestone level.
- **[[Branch-Protection-Rulesets]]** — `release/*` branches inherit the same
  review + signature rules as `main`; a tag ruleset makes published `v*`
  tags immutable.
- **[[ALCOA-and-Signed-Commits]]** — the signed release tag carries the same
  cryptographic attribution the commit rulesets already require.
- **[[Compliance-Framework]]** — delivery, `regulatory_tier` gating, and the
  evaluate→active rollout are identical to the existing compliance machinery.

## What this is not

- **Not the local/dev build.** A build run on a developer laptop, or a
  nightly dev deploy, is never a release path. The authoritative release is
  the hardened CI pipeline; the build *tool* merely provides callable targets
  it invokes. See [[Release-Build-Contract]].
- **Not the QMS evidence pack.** URS, FS, IQ/OQ, training records and the
  full validation file live in the QMS. The Release *carries the
  release-specific evidence and points at* the QMS pack; it does not replace
  it.
- **Not Installation/Operational Qualification.** `verify:staging` /
  `verify:production` are liveness/smoke checks. IQ/OQ of the RC and
  production environments are an environment-provisioning concern; the
  qualification step shown here is **PQ**, performed by the assessor at the
  gate.
- **Not the long-term archive.** GitHub Releases are durable but are the
  working store; the 25-year archive of record is a QMS export.
