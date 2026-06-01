# Release build-target contract

> **Status: target design, being implemented.** This is the specification a
> regulated repo's build is brought into line with so it can plug into the
> [[Release-Process|release pipeline]]. See that page for the process this
> contract serves and the guarantees it delivers.

The release pipeline is written **once** for all repos and must work
regardless of build tool (FAKE, MSBuild, Cake, npm, Make…). It can only do
that if every repo's build exposes the **same set of logical capabilities**
under a known binding. This page defines that contract: *what* every build
must be able to do, not *how*. The canonical, tool-agnostic specification is
owned by the `claude-org` guidance repo; this page is the orientation.

## Why a contract rather than a script

A repo's build tool, target names, and paths are repo-specific. Hardcoding
any of them into the shared workflow would couple it to one repo. Instead:

- The **contract** names a fixed set of *logical* targets, each with a
  defined responsibility and declared outputs.
- A per-repo **manifest** (`.github/release-targets.yml`) declares how to
  invoke each target (the command) and where its outputs land (globs), plus
  the env var the build honours to pin the version.
- The reusable workflow reads the manifest and invokes the declared
  commands — zero hardcoded paths or commands in the shared workflow.

This lets MSBuild/Cake/npm/Make repos all comply, lets the workflow be
written once, and gives inspectors a uniform "every regulated system is
built and released the same way" story.

## The canonical targets

| Target | Responsibility | Required output | Scope |
| --- | --- | --- | --- |
| `clean` | Remove prior build outputs; re-run-safe | — | all |
| `restore` | Restore pinned deps in locked/verified mode; fail on lockfile drift or hash mismatch | — | all |
| `build` | Compile in Release config | compiled assemblies | all |
| `lint` | Static analysis / linters / code-quality gate; fail on violation | analysis report | all |
| `test` | Run automated tests; fail build on failure | test results | all |
| `docs` | Generate API/user documentation | docs site | all |
| `version` | Compute/stamp next version; pin-able via env | version string | all |
| `publish` | Produce deployable artifact(s) | declared artifact path(s) | all |
| `pack` | Package distributable (nupkg/container/zip) | declared package path(s) | all |
| `push` | Publish package to the registry | — | all |
| `deploy:staging` | Deploy to the qualified release-candidate (RC) / PQ environment | — | all |
| `verify:staging` | Automated smoke/health checks on the RC environment | pass/fail | all |
| `functional-tests` | E2E/functional suite (staging or deterministic sidecar) | results | all |
| `tag` | Create a **signed**, annotated version tag on the release commit | `v{ver}` tag | all |
| `deploy:production` | Deploy to production | — | all |
| `verify:production` | Automated smoke/health checks on production | pass/fail | all |
| `migrate` | Apply schema/data migrations for a deploy (forward); declare reversibility | migration log | all (stateful) |
| `rollback` | Back out a failed release: redeploy the prior released digest + reverse migrations | — | all |
| `validation-docs` | Generate validation summary report (URS→V&V→PQ→QA traceability) | declared report path | **regulated** |
| `sbom` | Generate CycloneDX/SPDX SBOM | declared SBOM path | **regulated** |

**Scope:** `all` targets are expected of every software repo. `regulated`
targets (`validation-docs`, `sbom`) are *additionally* mandatory for
`regulatory_tier != none` repos. `migrate` is **conditionally** mandatory —
required only for stateful repos (those with a datastore), declared by a
manifest flag.

### Cross-cutting properties (every target)

Every target must be:

- **individually invocable** — runnable on its own, not only as part of a
  chain;
- **idempotent / re-run-safe** — safe to run twice;
- **externally version-pinnable** — honours the pipeline-supplied version so
  build/pack/push/deploy all stamp the *one* released version;
- **fail-closed** — a non-zero exit aborts the pipeline.

### Pipeline-native gates (not build targets)

Some steps in the release sequence are performed by the *workflow* over a
target's output, so they are **not** in the per-repo manifest and need no
per-repo command:

- `vuln-scan` and `license-scan` — run over the `sbom` output.
- `attest` (SLSA build provenance + SBOM attestation), `checksums`
  (`SHA256SUMS`), and release-notes generation — run over the recorded
  digest / release metadata.

## Mandatory ordering and build-once / digest promotion

The contract fixes not only the target *set* but the *sequence* — the
pipeline encodes it as a fixed step order:

```
build → lint → test → sbom → vuln-scan → license-scan → attest →
validation-docs → deploy:staging (+ migrate) → verify:staging →
functional-tests → (e-signature gate) → push → deploy:production
(+ migrate) → verify:production → tag → publish Release
```

with a defined backout — `rollback` (redeploy the prior released digest;
reverse migrations) — on any post-gate verification failure.

Two non-negotiable rules:

1. **No distribution step may precede validation, scanning, or
   authorisation.** `push`, `deploy:production`, tag creation, and Release
   publish are all post-gate.
2. **One built artifact (by digest) is promoted to every environment.**
   `deploy:staging`, `deploy:production`, and `push` all act on that one
   artifact; the provenance attestation is over its digest. The build must
   *not* recompile in `pack`/`publish` — they repackage the once-built
   output.

Distribution targets (`push`, `deploy:production`, `tag`) are
**pipeline-owned and post-gate** — never run by a standalone local build
chain. A repo may keep a local convenience chain for dev/test environments,
but it is **not** a release path.

## The environment model

Three roles, **not** three always-on servers:

| Role | Who writes to it | Purpose |
| --- | --- | --- |
| **dev / integration** | developers, nightly CI (out-of-band) | day-to-day dev feedback; *never* a release path |
| **RC / PQ** | the release pipeline only | the single qualified, production-equivalent release-candidate the PQ assessor reviews; frozen during the gate |
| **production** | the release pipeline only (post-gate) | live system |

`deploy:staging` / `verify:staging` target the **RC / PQ** environment, not
a shared dev box. Isolation is enforced **by capability**: the RC and
production deploy credentials exist only on the pipeline runner (scoped to
the release Environments), so a developer or nightly build cannot reach them
even by mistake — there is no manual freeze step to forget.

## Per-repo binding — the manifest

Each repo declares `.github/release-targets.yml`:

- a `targets` map keyed by the canonical target names, each with a `run`
  command and optional `outputs` globs;
- a `version_pin_env` (the env var the build honours to pin the version);
- a `stateful` flag (drives whether `migrate` is required);
- ownership markers so distribution targets are flagged `owner: pipeline`;
- informational `build_tool`.

A checker validates the manifest against the contract for the repo's
`regulatory_tier`: a regulated repo missing `validation-docs`/`sbom`/`tag`/
`lint`/`rollback`, a stateful repo missing `migrate`, an unknown target
name, a missing `version_pin_env`, or a distribution target marked
`owner: build` (self-distribution) is flagged — on every PR via
[[Compliance-Check-Workflow|compliance-check]], not only at release time.

## Worked example: CCTC_Components (FAKE)

CCTC_Components' FAKE build is **one implementation, not the contract**. Its
current chain packs, pushes, tags (unsigned), and deploys to production
*before* it validates and with *no* authorisation gate — the exact inversion
the release process removes. Bringing it into line means:

- removing `Pack` / `Push` / `Tag version in git` / `Deploy to Production`
  from the end-to-end chain (they become pipeline-owned, post-gate);
- making each target individually invocable, idempotent, and version-pinnable
  via an external env var;
- exposing `lint`, `migrate` (SQL Server / EF Core + Neo4j, with declared
  reversibility), and `rollback`;
- signing the tag (`git tag -s`) on the pipeline runner;
- authoring `.github/release-targets.yml` mapping every FAKE target to the
  canonical set.

Each product repo lands these changes as its own PR; the `.github` repo only
*documents and enforces* the contract.
