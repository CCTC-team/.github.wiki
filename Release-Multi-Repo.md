# Releasing a system that spans multiple repos

> **Status: DECIDED for the worked example; retained as discussion.** The
> structural decision for *this* system is recorded under
> [[#the-decision|The decision]] below. The surrounding analysis is kept
> deliberately: this is **one** worked example, and other apps may split
> differently, so the reasoning (what multi-repo breaks, repo roles, the
> shared-service case, the candidate topologies) stays here as reference.
> The agreed *target* process itself lives in [[Release-Process]] and
> [[Release-Build-Contract]]; fold anything newly binding into those.

## The question

The [[Release-Process|release process]] and the
[[Release-Build-Contract|build-target contract]] assume **one repo → one build →
one Release**, where that single repo may produce **one or more component
images** (a UI host and an API, an app and its docs) published together and
deployed atomically. That covers most apps. Real systems sometimes span
several *repos*. The motivating example:

- **`ui`** — the front end (deployable)
- **`api`** — the back end (deployable)
- **`dto`** — a shared package of data-transfer types, a **build-time
  dependency** of both `ui` and `api` (publishable library, not deployed)
- **`files`** — a supporting service that **ingests, stores and serves
  files**. Unlike the three above it is **not part of this system's release
  unit at all**: it is a **deployable service in its own right** that *this*
  app calls at **runtime**, and that **other, completely independent apps**
  also call. A shared platform dependency, not a component of one system.

The ideal expressed: **one process that builds all dependent parts** and
releases the system as a coherent, validated whole. How should the regulated
release process work when the code is split like this?

> The first three repos (`ui`/`api`/`dto`) are members of **one** system and
> are analysed as such below. The fourth (`files`) is a **different question**
> — a deployable service shared across *many* systems — and is treated in its
> own section, [[#a-fourth-repo-of-a-different-kind--a-shared-deployable-supporting-service|A fourth repo of a different kind]].

## What multi-repo breaks in the current single-repo assumptions

1. **"Same bytes, pulled by digest" survives per component — but the *unit of
   release* changes.** Each component is still built **once** in CI,
   pushed to GHCR by digest, and recorded in the signed release manifest. What is no longer single is *the
   release*: it becomes a **set** — `ui@digest` + `api@digest` +
   `dto@version/digest` — versioned, validated, authorised, and published
   **together**. The "released digest" becomes a **release manifest /
   bill-of-materials pinning every component's exact image digest**.
2. **PQ is inherently integrated-system level, not per-repo.** Performance
   Qualification qualifies the *system performing as intended* — `ui`+`api`+
   `dto` running together. Unit/contract tests per repo are necessary but
   qualify nothing on their own; the PQ at the `production` release-authorisation gate and
   the e-signature of record must be against the **assembled deployment of a
   specific combination of image digests**.
3. **Change control and traceability must cross repo boundaries.** One
   requirement (e.g. REQ-024) may be implemented across all three repos, so
   the traceability matrix can no longer be milestone-within-one-repo. And
   critically: **a change to the shared `dto` is a change to the validated
   state of every consumer** — bump `dto` and you may have invalidated `ui`
   and `api`.
4. **The diamond / pinning problem.** Same-bytes-by-digest means the bytes
   validated are the bytes shipped, so `api` and `ui` must be built against an
   *exact* `dto` digest, and the system release pins all three. Changing `dto` ⇒
   rebuild + re-validate the affected consumers ⇒ a new system release. The
   pinned manifest is what makes change-impact analysis tractable.

## The core reframe

> The heavyweight regulatory steps — **integrated PQ, the production release
> authorisation, and the durable system Release** — move *up* to an
> integrated/orchestrating level. Each component repo still does build-once +
> push-by-digest + test + SBOM + signed manifest, but a
> **library/component release is lighter** than a **deployable-system release**.

`dto` is consumed, not deployed: it produces a signed, SBOM'd, versioned
package and is *qualified in context* when the system that uses it is PQ'd —
it does not need its own PQ + production authorisation + agent deploy. This
exposes a notion the current contract lacks: **repo role — deployable service
vs publishable library** (a library has `publish:registry` to a package
registry, not an image the agent deploys).

## A fourth repo of a different kind — a shared, deployable supporting service

The three repos above are all **members of one system**: `dto` is built into
`ui`/`api`, and the whole set is released together. A **file
ingest/store/serve service consumed by this app *and* by other independent
apps** is a different animal, and it breaks a *different* set of assumptions
than `dto` did. The reframe above split repos into two roles — deployable
*service* vs publishable *library*. The file service fits **neither**, and
forces a **third role**.

| Role | Coupling | Build-once + push-by-digest + SBOM + signed manifest | Own PQ + production authorisation + Release | Appears in a system's BOM as… |
| --- | --- | --- | --- | --- |
| Deployable service (`ui`, `api`) | runtime, **owned by one system** | yes | yes — *inside the system's integrated PQ* | a built component (pinned image digest) |
| Publishable library (`dto`) | **build-time**, linked into consumers | yes | no — *qualified in context of its consumer* | a built component (pinned version/digest) |
| **Shared supporting service (`files`)** | **runtime, owned by no one system; consumed by many** | yes | **yes — standalone, on its own lifecycle** | an **external pinned dependency** (API version/contract + qualified endpoint), **not** a built component |

**Consequences specific to a shared runtime service:**

1. **It runs the *single-repo* process unchanged — for itself.** Because it is
   a standalone deployable with its own users, the existing [[Release-Process]]
   applies to it **directly**: build + sign the image once in CI → push to GHCR
   by digest → `production` release authorisation of the file service →
   on-server agent verifies and pulls the digest → durable Release. It does
   **not** fold into this app's release train as a built component the way `dto`
   does. The multi-repo orchestration question (topologies A/B/C below) is about
   composing **one** system; the file service sits **outside** any one train.

2. **"Qualified in context" does not rescue you here.** `dto` needs no PQ of
   its own because PQ-ing its consumer exercises it. A shared service is
   *deployed independently and serves consumers you do not control*, so it must
   be **qualified on its own**, *and* **each** consuming system must
   **separately** integration-qualify against a **pinned version/API contract**
   of it. Two PQ obligations, not one: the service's own, and the seam.

3. **The dependency is pinned by API version/contract, not a baked-in image
   digest.** `dto`'s diamond is resolved at *build* time (the consumer embeds
   an exact `dto` digest, so build-once = ship-once). The file service is
   reached at *runtime* over an interface. The consuming system's composition
   manifest therefore pins a **service version + interface contract** (and
   records the qualified endpoint/environment), not a byte-for-byte image it
   ships. **The validated seam is the contract**, so the contract must itself be
   a versioned, testable artifact.

4. **Change-impact fans out across *systems*, not just repos — a far wider
   blast radius.** A `dto` bump invalidates the validated state of `ui`/`api`
   **within this one system**. A change to the shared service can invalidate
   the validated state of **every independent app that consumes it**. Change
   control crosses **system and ownership boundaries**, and there is **no
   atomic update** — you cannot re-PQ all consumers in one transaction the way
   a monorepo lets you. This promotes **API versioning, backward
   compatibility, parallel-running of versions, and deprecation windows** to
   *regulatory* controls: they are what keep already-qualified consumers valid
   while the service evolves, not merely engineering hygiene.

5. **Its regulatory tier is set by its *own* data criticality and by the
   *highest* tier among its consumers.** A service that ingests, stores and
   serves files is a **system of record for documents** — ALCOA+, retention,
   tamper-evident audit trail, integrity (hashing) of stored bytes, and
   hard-delete prevention apply to it **regardless of any consumer**. On top of
   that, if any consuming app relies on it for a `gcp-critical` function, it
   must be qualified to **at least** that tier. Practically a file store for
   trial documents is plausibly **`gcp-critical` in its own right** — see
   [[Regulatory-Tier-Questionnaire]].

6. **Shared deployment ⇒ shared validation state and a shared blast radius for
   downtime/change.** If one instance serves several trials/apps, a
   re-validation, migration or outage driven by one consumer touches **all** of
   them, and multi-tenant storage of trial data raises **segregation /
   blinding** obligations. The alternative — an instance per consumer/tenant —
   trades that for per-instance qualification and change-control overhead.
   Which model is used is itself a documented, risk-based decision.

## Three candidate topologies

| | Topology | How it works | Regulatory trade-off |
| --- | --- | --- | --- |
| **A** | **Monorepo** | `ui`+`api`+`dto` in one repo; the existing single-repo process applies directly — one build (in dependency order) producing **one image per deployable component** (the `images` map), one integrated validation, one milestone across all components, one Release that publishes and signs a manifest over the whole image set, deployed atomically. | **Cleanest story**: one change-control unit, atomic cross-component changes, one traceability surface, one PQ. Cost: coarser build isolation / access control. Worth serious consideration if components are tightly coupled and usually released together. |
| **B** | **Independent per-repo releases + integration validation at the top** | Each repo releases its own image on its own cadence; `dto` v1.2 → `api` pins it & releases → `ui` pins `api`/`dto` & releases. PQ/authorisation only at the top of the dependency chain. | Simple to operate, but "what exactly is the validated, released system?" is scattered across three Release pages and three milestones — **weaker inspection story**, and easy to run a *combination* in production that was never PQ'd as a set. |
| **C** | **Orchestrating "release-train" repo** *(matches the "one process" ideal)* | A release/deployment repo declares the **system composition** (which versions of `ui`/`api`/`dto` + dependency order) and runs one pipeline: build each component **once, in dependency order** (build `dto` once, then `api`/`ui` against that one `dto` — not rebuilding `dto` three times); compose & pin the set of image digests (the BOM); **one integrated PQ + `production` release authorisation**; the agent pulls the pinned set by digest; publish **one system Release** pinning every component digest with aggregated evidence. | Delivers "one process builds all dependent parts" **while preserving build-once + pull-by-digest**. More moving parts (cross-repo orchestration), but the integrated PQ + single authorisation + single system Release is the strong inspection story. |

## How topology C maps onto the documented stages

The *shape* of the pipeline is unchanged (CI builds and signs each image once
and pushes to GHCR by digest; one `production` release authorisation; the
on-server agent verifies and pulls; durable Release). Only the *granularity*
changes:

| Single-repo ([[Release-Process]] / [[Release-Build-Contract]]) | Multi-repo (orchestrator) |
| --- | --- |
| one `.github/release-targets.yml` | per-component manifests **+ a system-composition manifest** (components, pinned versions/digests, dependency order, role: service/library) |
| one built image digest pulled | a **set of image digests** (BOM) pulled as a unit |
| milestone within one repo | a **cross-repo milestone / release train**; traceability matrix spans repos |
| Release in the repo | a **system Release** in the orchestrator, referencing component Releases/digests |
| verify one signed release manifest | verify **each** component's signed manifest against `allowed_signers` before composing |
| one `production` release-authorisation gate = the authorisation | one **system-level** `production` release-authorisation gate in the orchestrator (component publishes may be ungated/lighter) |

## What the target spec would need to gain (multi-repo / shared-service)

The current [[Release-Build-Contract]] is single-repo. Supporting the splits
discussed here would require additions it does **not** have today. **This
app's chosen shape exercises only the role notion (3) and the shared-service
external pin (4)** — a monorepo needs no composition BOM; items (1)–(2) apply
to apps that adopt an orchestrator (topology B/C):

1. **A system-composition manifest** — the BOM: component repos + pinned
   versions/image digests + dependency order. The multi-repo analogue of the
   single `release-targets.yml`.
2. **Cross-repo milestone + traceability** convention — a requirement set
   that spans repos, and a matrix that aggregates per-repo evidence.
3. **Repo role in the contract** — deployable-service vs publishable-library,
   so a library is not forced to declare an `image`/agent deploy it does not
   have, and PQ + the production authorisation land at the integrated level.
4. **A shared-service role + external runtime-dependency pinning.** Beyond
   service-vs-library, a **third role** for a **deployable service shared
   across independent systems**, plus a way for a system's composition manifest
   to pin an **external** dependency by **version/API contract + qualified
   endpoint** (not a bundled image digest) and to record that the service
   carries its **own** Release and PQ. With it comes a convention for the
   **interface contract** as a versioned, testable artifact — the validated
   seam between an app and the shared service.

## The decision

**The default — and the simple case — is one repo, many projects, one
release.** Most apps live here: a single repository containing several
projects builds and releases as **one or more component images** (each its own
process — e.g. a UI host and an API) under **one Release**, and the single-repo
[[Release-Process]] applies unchanged. Splitting into multiple repos is the
*exception*, taken only when a boundary genuinely demands it.

For the worked example on this page the split is:

- **`ui` + `api` + `dto` → one monorepo, three projects** (this is
  **topology A**). `dto` is an **internal** project referenced by `ui` and
  `api` via a project reference — *qualified in context*, **not** separately
  released or published. `ui` and `api` are the deployable projects. One build
  in dependency order producing the deployable image(s), one integrated PQ, one
  `production` release authorisation, one system Release whose agent
  deploys the pinned digest(s). **No orchestrator, no cross-repo BOM, no
  standalone `dto` release.** (If a real *external* consumer of `api` ever
  appears, publishing `dto` — or better, an OpenAPI contract — is a
  *distribution* decision taken then; it does not require pulling `dto` back
  into its own repo, because it is already an isolated project.)
- **`files` → its own repo** — the **shared supporting-service** role. It
  runs the single-repo process *for itself* (build + sign the image once in CI
  → push to GHCR by digest → integrated PQ of the file service → `production`
  release authorisation → on-server agent verifies and pulls the digest →
  durable Release) and is consumed at **runtime**. Each consuming app pins it as
  an **external dependency by version + interface contract** and
  integration-qualifies against that pin. Its own `regulatory_tier` is set by
  the data it holds (a document system of record) and floored by the highest
  tier among its consumers — see [[Regulatory-Tier-Questionnaire]].

**Net:** the only genuine cross-repo boundary is **app ↔ `files`**, handled by
the shared-service role plus an external version/contract pin — *not* by a
release-train orchestrator. **Topologies B and C and the system-composition
BOM are therefore not used by this app**; they remain above as discussion for
apps whose components must live in separate repos on independent cadence.

## See also

- [[Release-Process]] — the single-repo process this page builds on
- [[Release-Build-Contract]] — the build-target contract that would gain the
  system-composition manifest + repo-role notion
- [[Regulatory-Tier-Questionnaire]] — classifying a shared library
- [[Project-Board-Enforcement]] — cross-repo traceability would build on the
  lifecycle board
