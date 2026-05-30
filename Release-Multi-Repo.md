# Releasing a system that spans multiple repos — open design question

> **Status: OPEN DESIGN QUESTION — not yet decided.** Unlike
> [[Release-Process]] and [[Release-Build-Contract]] (which describe the
> agreed *target*), this page records a problem we have **not** resolved yet
> and the options on the table. It exists so the analysis is not lost; it is
> **not** a specification. Nothing here is binding until a decision is taken
> and folded into the target pages.

## The question

The [[Release-Process|target release process]] and the
[[Release-Build-Contract|build-target contract]] both assume **one repo →
one build → one artifact → one Release**. Real systems often span several
repos. The motivating example:

- **`ui`** — the front end (deployable)
- **`api`** — the back end (deployable)
- **`dto`** — a shared package of data-transfer types, a **build-time
  dependency** of both `ui` and `api` (publishable library, not deployed)

The ideal expressed: **one process that builds all dependent parts** and
releases the system as a coherent, validated whole. How should the regulated
release process work when the code is split like this?

## What multi-repo breaks in the current single-repo assumptions

1. **"Build once, promote the same digest" survives per component — but the
   *unit of release* changes.** Each component is still built once and
   attested. What is no longer single is *the release*: it becomes a **set**
   — `ui@digest` + `api@digest` + `dto@version/digest` — versioned,
   validated, authorised, and published **together**. The "released digest"
   becomes a **release manifest / bill-of-materials pinning every
   component's exact digest**.
2. **PQ is inherently integrated-system level, not per-repo.** Performance
   Qualification qualifies the *system performing as intended* — `ui`+`api`+
   `dto` running together. Unit/contract tests per repo are necessary but
   qualify nothing on their own; the PQ gate and the e-signature must be
   against the **assembled deployment of a specific combination of
   versions**.
3. **Change control and traceability must cross repo boundaries.** One
   requirement (e.g. REQ-024) may be implemented across all three repos, so
   the traceability matrix can no longer be milestone-within-one-repo. And
   critically: **a change to the shared `dto` is a change to the validated
   state of every consumer** — bump `dto` and you may have invalidated `ui`
   and `api`.
4. **The diamond / pinning problem.** Build-once means the bytes validated
   are the bytes shipped, so `api` and `ui` must be built against an *exact*
   `dto` digest, and the system release pins all three. Changing `dto` ⇒
   rebuild + re-validate the affected consumers ⇒ a new system release. The
   pinned manifest is what makes change-impact analysis tractable.

## The core reframe

> The heavyweight regulatory steps — **integrated PQ, the electronic
> authorisation, and the durable system Release** — move *up* to an
> integrated/orchestrating level. Each component repo still does build-once
> + lint/test + SBOM + provenance attestation, but a **library/component
> release is lighter** than a **deployable-system release**.

`dto` is consumed, not deployed: it produces an attested, SBOM'd, versioned
package and is *qualified in context* when the system that uses it is PQ'd —
it does not need its own PQ + e-signature + production deploy. This exposes a
notion the current contract lacks: **repo role — deployable service vs
publishable library** (a library has `push` to a registry, not
`deploy:production`).

## Three candidate topologies

| | Topology | How it works | Regulatory trade-off |
|---|---|---|---|
| **A** | **Monorepo** | `ui`+`api`+`dto` in one repo; the existing single-repo process applies directly — one build (in dependency order), one integrated validation, one milestone across all components, one Release. | **Cleanest story**: one change-control unit, atomic cross-component changes, one traceability surface, one PQ. Cost: coarser build isolation / access control. Worth serious consideration if components are tightly coupled and usually released together. |
| **B** | **Independent per-repo releases + integration validation at the top** | Each repo releases on its own cadence; `dto` v1.2 → `api` pins it & releases → `ui` pins `api`/`dto` & releases. PQ/authorisation only at the top of the dependency chain. | Simple to operate, but "what exactly is the validated, released system?" is scattered across three Release pages and three milestones — **weaker inspection story**, and easy to run a *combination* in production that was never PQ'd as a set. |
| **C** | **Orchestrating "release-train" repo** *(matches the "one process" ideal)* | A release/deployment repo declares the **system composition** (which versions of `ui`/`api`/`dto` + dependency order) and runs one pipeline: build each component **once, in dependency order** (build `dto` once, then `api`/`ui` against that one `dto` — not rebuilding `dto` three times); compose & pin the set (the BOM); deploy the set to one RC/PQ env; **one integrated PQ + e-signature gate**; promote the same set to prod; publish **one system Release** pinning every component digest with aggregated evidence. | Delivers "one process builds all dependent parts" **while preserving build-once**. More moving parts (cross-repo orchestration), but the integrated PQ + single authorisation + single system Release is the strong inspection story. |

## How topology C maps onto the documented stages

The *shape* of the pipeline is unchanged (`validate → authorise →
distribute`, one RC/PQ environment, one Environment-gated e-signature,
durable Release). Only the *granularity* changes:

| Single-repo ([[Release-Process]] / [[Release-Build-Contract]]) | Multi-repo (orchestrator) |
|---|---|
| one `.github/release-targets.yml` | per-component manifests **+ a system-composition manifest** (components, pinned versions, dependency order, role: service/library) |
| one built digest promoted | a **set of digests** (BOM) promoted as a unit |
| milestone within one repo | a **cross-repo milestone / release train**; traceability matrix spans repos |
| Release in the repo | a **system Release** in the orchestrator, referencing component Releases/digests |
| `gh attestation verify` one artifact | verify **each** component's attestation before composing |
| one Environment gate = the e-signature | one **system-level** Environment gate in the orchestrator (component pushes may be ungated/lighter) |

## What the target spec would need to gain (if we adopt B or C)

The current [[Release-Build-Contract]] is single-repo. Supporting multi-repo
would require three additions it does **not** have today:

1. **A system-composition manifest** — the BOM: component repos + pinned
   versions/digests + dependency order. The multi-repo analogue of the
   single `release-targets.yml`.
2. **Cross-repo milestone + traceability** convention — a requirement set
   that spans repos, and a matrix that aggregates per-repo evidence.
3. **Repo role in the contract** — deployable-service vs publishable-library,
   so a library is not forced to declare `deploy:production`/PQ it does not
   have, and PQ + the e-signature land at the integrated level.

## Current leaning (not a decision)

- If components are tightly coupled and almost always shipped together,
  **weigh monorepo (A)** first — it makes the regulatory story dramatically
  simpler and "one process builds everything" becomes the default.
- Given existing separate repos and the "one process" goal, **topology C**
  is the natural fit: treat `dto` (and likely `api`) as **components**
  (build-once + attest + SBOM + version, published to the registry) and make
  the **deployable system the PQ/authorisation/Release unit**, owned by an
  orchestrating release repo that pins the exact set.

## Questions to resolve before deciding

- [ ] Are `ui`/`api`/`dto` released together often enough to justify a
  monorepo, or is independent cadence a hard requirement?
- [ ] What is `dto`'s own `system_category`? A shared library that encodes
  trial-data structures is plausibly `critical-trial`/`trial-governance` in
  its own right — see the "shared library" worked example in
  [[System-Category-Questionnaire]].
- [ ] Where does the orchestrating release + the system-level e-signature
  live — a dedicated release repo, or the top-level deployable repo?
- [ ] How much re-validation does a shared-`dto` change trigger in
  consumers? (Risk-based per GAMP 5: additive change → limited regression;
  breaking change → fuller re-PQ. The pinned manifest enables the impact
  analysis.)
- [ ] Do component (library) releases need their own durable Release, or is
  an attested registry package + the system Release sufficient?

## See also

- [[Release-Process]] — the single-repo target this question extends
- [[Release-Build-Contract]] — the build-target contract that would gain the
  system-composition manifest + repo-role notion
- [[System-Category-Questionnaire]] — classifying a shared library
- [[Project-Board-Enforcement]] — cross-repo traceability would build on the
  lifecycle board
