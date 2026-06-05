# Release process — overview

This page describes how a regulated CCTC system goes from merged code to a
running production deployment, and the durable evidence each release leaves
behind. The authoritative source is
[`docs/release-process.md`](https://github.com/CCTC-team/.github/blob/main/docs/release-process.md)
in the `.github` repo; this page is the wiki orientation and tracks it.

The model has one governing principle: **production accepts no inbound
connection.** Nothing — no laptop, no CI runner — pushes to or SSHes into a
production server. Instead, CI builds and **signs the repo's container image(s)**
— one per deployable component (e.g. a Blazor host *and* its F# API) — pushes
each to GHCR by immutable `sha256` digest, and an agent *on the server* pulls
them. The server only ever makes **outbound** calls to GitHub and the registry.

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
> answered by **one GitHub Release page** plus the **GHCR image it references
> by digest** — not by SSH-ing into a server, not by reconciling a registry
> against a wiki.

## Who this applies to

**Mandatory for every repo whose `regulatory_tier` org property is set to
anything other than `none`** (`gcp-critical`, `gcp-supporting`,
`data-protection`). A repo with `regulatory_tier` **missing or `none`** is out
of scope — the release workflow gates on the tier and simply skips it. Such a
repo may adopt the same workflow as good practice, but the regulated
obligations below are not enforced on it.

The process is delivered the same opt-in way as the rest of the
[[Compliance-Framework|compliance framework]]: a reusable workflow + thin
caller + compliance-drift delivery, gated by `regulatory_tier`. Two release
obligations are **regulated-only** (a validation summary report and an SBOM);
the remaining build/package/publish/sign steps are general best practice. See
[[Release-Build-Contract]] for the per-target scope.

> The `.github` repo provides the **reusable** parts of this model: the
> [`release.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/release.yml)
> reusable workflow, the build-target contract, the manifest schema, the
> hardened `Released` board gate, and the tag-immutability ruleset. The
> **on-server pull-agent itself is the designed model, not yet built** — it is
> specified in
> [`docs/release-process.md`](https://github.com/CCTC-team/.github/blob/main/docs/release-process.md)
> and will live in a separate server-structure repo; no agent code ships in
> `.github`.

> **This page assumes one repo produces the release.** Releasing a *system*
> that spans several repos (e.g. a UI + API + DTO monorepo alongside a
> standalone shared service) is covered on [[Release-Multi-Repo]].

## The three layers

A regulated change is tracked by **three independent layers**. Keeping them
distinct is what makes a release statement defensible.

| Layer | Question it answers | Where it lives |
| --- | --- | --- |
| **Project board status** | Where is this *feature* in its V&V lifecycle? | The [[Project-Board-Enforcement|Regulated Feature Lifecycle board]] (`Triage … Released`). Forward-only. |
| **Milestone** (`vX.Y.Z`) | Which requirements does this *release* cover? | A GitHub Milestone; **one milestone = one release**. SemVer, closed on publish. |
| **Release** | What was *published*, and with what evidence? | A GitHub Release on a signed `vX.Y.Z` tag. |

A regulated issue therefore carries both a board *status* and a *milestone*.
One milestone groups the requirement set for exactly one release — that is what
lets a release note say *"release 1.4.0 validated REQ-024/031/040 covering CtQ
factor FRM129-…"*, a claim a stream of per-commit micro-tags could never make.
Release notes are generated from the milestone's closed issues, **not** from
GitHub's default since-last-tag generator, so they are scoped to a requirement
set rather than an arbitrary commit range.

```mermaid
flowchart LR
    T["Triage"] --> RL["Risk linked"] --> RD["Requirement defined"] --> DV["In development"] --> CR["Code review"] --> VV["V&V tests pass"] --> UA["👤 User acceptance<br/>(feature-level)"] --> QA["👤 QA approved<br/>(feature-level)"] --> REL["Released"]
    class UA,QA,REL relhi
    classDef relhi fill:#dfe9ff,stroke:#3b6ea5,stroke-width:2px,color:#3b6ea5
```

> **👤 = a human sign-off.** `User acceptance` and `QA approved` require a
> named approver; the other transitions are routine workflow / automated
> promotions. (`Redundant` / `Archived` are side-exits reachable from any
> stage, omitted here for clarity.)

> **Board `User acceptance` / `QA approved` are per-issue, feature-level
> sign-offs**, done during development in a dev/test environment. They are
> *not* the release authorisation. `User acceptance` is a feature-level
> acceptance check (an end-user representative confirms the feature meets the
> URS) — deliberately **not** called PQ, because a Performance Qualification can
> only be performed once the release candidate is built. The release-level
> Performance Qualification — the human review of the assembled, built version
> on a qualified environment — happens at the release-authorisation gate (below). A feature can be `QA approved` on the board long
> before its milestone is built and qualified for release.

## End-to-end flow — the pull-agent model

When all of a milestone's issues are merged and `QA approved`, a signed
`vX.Y.Z` tag is pushed. That triggers the reusable release workflow, which
builds and signs the image **once** in a hardened runner. An agent on the
server later pulls that exact image by digest — CI never pushes into the server.

```mermaid
flowchart TB
    MS["Milestone vX.Y.Z<br/>QA-approved issues = release scope"] ==> TAG["push SIGNED tag vX.Y.Z<br/>(git tag -s)"]
    TAG ==> CI

    subgraph CI["CI — reusable release.yml (hardened runner, OIDC identity)"]
        direction TB
        C0["gate on regulatory_tier"] --> C1["check build-target contract"] --> C2["verify the tag is signed"] --> C3["build → package (OCI image(s),<br/>one per component) → publish:registry (GHCR, by digest)"] --> C4["sbom (one per image) → grype vuln-scan"] --> C5["sign the release manifest<br/>(tag → per-component digest)"] --> C6["validation-docs → SHA256SUMS<br/>→ milestone-scoped notes + CtQ matrix"] --> C7["gh release create:<br/>evaluate ⇒ DRAFT · active+approvers_team ⇒ DRAFT+issue · active ⇒ PUBLISHED"]
    end

    C7 == "image pushed by digest" ==> GHCR[("GHCR<br/>ghcr.io/…@sha256:…<br/>(signed manifest + SBOMs on the Release)")]
    C7 --> GATE{{"👤 ChatOps /approve on the authorisation issue<br/>non-author qa-approvers member · bound to the image digest"}}
    GATE --> AG

    subgraph AG["On-server pull-agent (designed model — not yet built)"]
        direction TB
        P0["poll for the approved, PUBLISHED Release"] --> P1["ssh-keygen -Y verify the<br/>signed release manifest"] --> P2["pull image BY DIGEST"] --> P3["docker compose up -d --no-deps<br/>→ verify:production"] --> P4["append audit-log line<br/>(prior digest, new digest, verification, boot)"]
    end

    GHCR -. "agent pulls outbound · no inbound into production" .-> P2
    P4 == "published Release + evidence" ==> RELG["satisfies the hardened<br/>Released precondition<br/>⇒ card advances to Released"]
    class GATE human
    classDef human fill:#ffe8c2,stroke:#b8860b,stroke-width:2px,color:#7a5b00
```

> **No arrow points *into* production.** The agent makes only **outbound** calls
> to GitHub and GHCR. The image digest is the "same bytes" guarantee — the exact
> immutable artifact CI built and signed into the manifest, and the agent verifies and runs.

The load-bearing features:

- **CI builds and signs the image; the server only verifies and runs it.** The
  split between **CI targets** (`build`, `package`, `publish:registry`,
  `validation-docs`, `sbom`) and **agent targets** (`deploy:*`, `verify:*`) is
  the heart of the model. The trustworthy image is built once in a hardened
  runner with an OIDC identity and pushed to GHCR by digest, with the digests
  recorded in a signed manifest. Building on the server would put the signature
  over a build bundle rather than the running image. See [[Release-Build-Contract]].
- **The same bytes, by digest.** The image deployed is referenced by its
  immutable `sha256` digest. Those digests are carried in the **SSH-signed release
  manifest**. The agent verifies the manifest signature against its
  `allowed_signers`
  (`ssh-keygen -Y verify -I release@cctc-team -n cctc-release …`) before pulling —
  a manifest not signed by the org release key fails verification. (ALCOA+
  **Original**: the bytes signed are the bytes shipped.) GitHub attestations are
  **not** used — they need GitHub Enterprise Cloud; see the risk assessment linked
  below.
- **The authorisation gate is a ChatOps `/approve`.** GitHub Environment required
  reviewers are an Enterprise feature for private repos and this org is on Team, so
  the gate is built from issue comments instead. When `approvers_team` is set on an
  `active` release, the build cuts a **draft** and opens a digest-bound
  authorisation issue; a separate `issue_comment` run publishes the draft when a
  `qa-approvers` member who is **not** the release author comments `/approve`,
  recording **who**, **when** (UTC, from the comment), bound to the exact **image
  digest(s)** in the issue record. This aligns with the board's
  **`QA approved → Released`** transition and fires only after *both* `User
  acceptance` (feature-level sign-off in a dev/test environment) and `QA
  approved` (independent QA). The formal Performance Qualification is performed
  on the built release candidate at this gate. The `/approve` is the gate and the
  *technical* evidence, but **not** a full electronic signature on its own — see
  [[#release-authorisation|Release authorisation]].
- **Evaluate → active rollout.** In `evaluate` mode the workflow cuts a **draft**
  Release with the full artifact set; the agent **ignores drafts**, so nothing
  auto-deploys. In `active` mode it fails on critical/high vulnerabilities and
  cuts a **published** Release — or, with `approvers_team` set, a **draft** plus
  an authorisation issue that publishes on `/approve`; the agent then deploys the
  verified digest. See [[#rollout-evaluate--active|Rollout]] below.

## What every regulated Release carries

Each published regulated Release is the inspector-facing record. A repo ships
**one or more component images** (e.g. a Blazor host *and* an F# API); each is
listed by digest in the signed manifest and SBOM'd independently, and the agent
deploys the set atomically. The **images live in GHCR** (referenced by digest),
not as Release assets; the evidence below is attached to or recorded on the Release.

| Artifact | What it is | Clause it answers |
| --- | --- | --- |
| **Image digest(s)** (`ghcr.io/…@sha256:…`, one per component) | The exact, immutable artifact(s) that run | ICH E6(R3) §4.3.4 (validated state is the thing deployed); ALCOA+ *Original* |
| **Signed release manifest** (one per release) | The `tag → per-component digest` map, SSH-signed by the org release-signing key; the agent verifies it against `allowed_signers` before deploying | ICH E6(R3) §4.3.5 (controlled release); ALCOA+ *Attributable* |
| **SBOM** (per image) | CycloneDX bill of materials, one per image, attached to the Release and checksummed | Cyber Essentials / supply-chain; dependency vulnerability posture |
| **Validation report** | CtQ → URS → V&V → acceptance → QA summary for the milestone | ICH E6(R3) §4.3.4 (validation evidence) |
| **CtQ traceability matrix** | CtQ factor (FRM129) ref + tier → Risk → Requirement → `.feature` → acceptance/QA approver, read from `.compliance.yml` | ICH E6(R3) Principle 6 (CtQ); ALCOA+ *Complete* |
| **`SHA256SUMS`** | Checksums over the attached file assets | ALCOA+ *Accurate*, tamper evidence |
| **Release authorisation record** | Approver identity + UTC + image digest, from the `/approve` on the authorisation issue | ICH E6(R3) §4.3.5; ALCOA+ *Contemporaneous*, *Attributable* |

**Inspector "where is X" shortcut:** the images are in **GHCR** (by digest); the
signed release manifest, validation report, SBOM, checksums, notes and
authorisation block are on the **GitHub Release**; the formal re-authenticated
e-signature of record is in the application's signature flow or the CTU QMS/eTMF
(see [[#release-authorisation|Release authorisation]]).

> **Why no GitHub attestation.** GitHub artifact attestations are deliberately
> **not** used: persisting them for a private repo requires GitHub Enterprise
> Cloud, which this org does not hold. Origin is instead proven by the **SSH-signed
> release manifest** (org signing key, verified by the agent against
> `allowed_signers`) plus content-addressed digests — equivalent origin + integrity
> with no licence. See the risk assessment and key setup in CCTC-team/.github
> `docs/release-provenance-risk-assessment.md` / `docs/release-signing-setup.md`.

Long-term (25-year) retention is a records-management process the CTU's QMS
owns; these Release assets and the GHCR image are the *inputs* to that archive
export. GitHub and GHCR are the working store, **not** the archive of record.

## Release authorisation

Production authorisation is a **ChatOps `/approve`** by a `qa-approvers` member who
is **not** the release author, bound to the image digest carried in the
authorisation issue. (A GitHub `production` Environment with required reviewers —
the obvious mechanism — is an Enterprise feature for private repos; this org is on
Team, so the gate is built from issue comments instead, the same way attestations
were replaced by the signed manifest. Membership is verified server-side with an
org-read token; the comment carries no authority by itself.) It is **the gate and
the technical evidence** — Attributable (the member's GitHub identity),
Contemporaneous (timestamped server-side in UTC from the comment), and
Version-bound (the immutable `sha256` digest *is* the record-version hash that ICH
E6(R3) e-signatures require).

It is **not, by itself, the org electronic signature of record**: an issue-comment
approval does **not** force re-authentication at the point of signing (an active
session suffices), so that requirement is unmet. The formal electronic signature
of record — re-authentication + explicit meaning + signer identity *and role* +
binding to the released digest — is captured **outside** the GitHub approval, in
the application's own signature flow or the CTU QMS/eTMF, **referencing the
release image digest**. So the formal signature and the technical gate point at
the same immutable artifact.

This residual gap is documented and accepted, not hidden. The full mapping of
the six e-signature requirements to what GitHub satisfies versus what the
QMS/app supplies is in
[`docs/release-authorisation.md`](https://github.com/CCTC-team/.github/blob/main/docs/release-authorisation.md).

## Conventions

- **Versioning is SemVer** — `vMAJOR.MINOR.PATCH`. A `-rc`/`-beta` suffix marks
  a prerelease; the agent never auto-deploys a prerelease or a draft to
  production.
- **One milestone per release.** Assign every issue in the release to its
  milestone; close the milestone when the Release publishes.
- **Tags are signed and immutable.** The `tag` build target produces a signed
  annotated tag (`git tag -s`); the release workflow **refuses an unsigned tag**.
  A `cctc-tag-immutability` ruleset (`target: tag`, `refs/tags/v*`,
  `non_fast_forward` + `deletion`, all regulated tiers, currently in evaluate
  mode) prevents a published `v*` tag from being moved or deleted, matching the
  immutability of the image digest. See [[Branch-Protection-Rulesets]].

## Rollout: evaluate → active

The release pipeline graduates from `evaluate` to `active` like the other
regulated controls, watched for a cycle before each step is turned on. Unlike
the board checks it flips by a different mechanism: the caller workflow's
`enforcement:` input (and, for the agent, enabling the on-server timer).

**`evaluate`** (the starting point):

- The release workflow runs end to end and cuts a **draft** Release with the
  full artifact set — image digest, signed release manifest, SBOM(s), validation
  report, CtQ traceability matrix, `SHA256SUMS`. The team inspects this output
  for real, but nothing is published.
- The vulnerability scan **warns** on critical/high findings but does not fail.
  It does **fail the build in either mode if the scan itself does not complete**
  (e.g. grype's vulnerability DB fails to download) — an unscanned image is never
  certified clean.
- The pull-agent **ignores drafts**, so nothing auto-deploys to production. The
  draft is for human inspection only.

**`active`** (after a clean evaluate cycle):

- The workflow cuts a **published** Release. If `approvers_team` is set, it
  instead cuts a **draft** and opens a digest-bound authorisation issue;
  publication waits for a `/approve` from a non-author member of that team.
- The vulnerability scan **fails** the release on any critical/high finding, and
  (as in `evaluate`) also fails closed if the scan does not complete.
- The pull-agent sees the published, approved Release, verifies its **signed
  release manifest** against `allowed_signers`, pulls the image **by digest**, and
  deploys it — recording the deploy in its append-only audit log.

The hardened `Released` board precondition (a card may reach `Released` only
behind a *published* Release carrying the validation report) stays in `evaluate`
until the workflow has cut one green published Release **and** the agent has done
one verified staging pull-deploy — otherwise it would block legitimate cards
behind a gate whose upstream cannot yet be produced.

The current per-control status is the rollout table in the repository
[`README.md`](https://github.com/CCTC-team/.github/blob/main/README.md#release-pipeline-rollout-log).

## How it fits the rest of the framework

- **[[Project-Board-Enforcement]]** — the board's `Released` precondition is
  satisfied *only* by a published Release (non-draft) carrying the validation
  report; a bare tag does not satisfy it.
- **[[GxP-Traceability-Gate]]** — supplies the per-change Risk ID / Requirement
  ID linkage that the release's CtQ traceability matrix aggregates at the
  milestone level, read from `.compliance.yml`.
- **[[Branch-Protection-Rulesets]]** — signed commits on `main`; the
  `cctc-tag-immutability` ruleset makes published `v*` tags immutable.
- **[[ALCOA-and-Signed-Commits]]** — the signed release tag carries the same
  cryptographic attribution the commit rulesets already require.
- **[[Compliance-Framework]]** — delivery, `regulatory_tier` gating, and the
  evaluate→active rollout are identical to the existing compliance machinery.

## What this is not

- **Not the local/dev build.** A build run on a developer laptop is never a
  release path. The authoritative release is the hardened CI workflow; the build
  *tool* merely provides callable targets it invokes. See
  [[Release-Build-Contract]].
- **Not a push deploy.** Nothing pushes to or SSHes into production. CI builds,
  signs and publishes the image to GHCR by digest; the on-server agent verifies
  and **pulls** it.
- **Not the QMS evidence pack.** URS, FS, IQ/OQ, training records and the full
  validation file live in the QMS. The Release *carries the release-specific
  evidence and points at* the QMS pack and the formal e-signature of record; it
  does not replace them.
- **Not the long-term archive.** GitHub Releases and the GHCR image are durable
  but are the working store; the 25-year archive of record is a QMS export.
