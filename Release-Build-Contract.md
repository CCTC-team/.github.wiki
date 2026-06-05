# Release build-target contract

> This page mirrors the canonical, tool-agnostic specification owned by the
> `claude-org` guidance repo:
> [`rules/guides/build-and-release.md`](https://github.com/CCTC-team/claude-org/blob/main/rules/guides/build-and-release.md).
> That guide is authoritative; this page is the wiki orientation and tracks it.
> See [[Release-Process]] for the process this contract serves.

The release pipeline is written **once** for all repos and must work regardless
of build tool (FAKE, MSBuild, Cake, npm, Make…). It can only do that if every
repo's build exposes the **same set of logical build targets** under a known
binding. The targets are an *obligation*, not an implementation: each one names a
responsibility and a required output. **How** a repo satisfies them is entirely
free.

Fixing the *logical* targets while leaving the *tooling* free is threefold:

- The org's release automation can be written **once** against the target names
  and drive any repo, regardless of build tool.
- A repo that changes build tool keeps the same contract — only its invocation
  changes.
- An inspector gets a uniform story: *every regulated system is built,
  validated, and released the same way*, whatever language it is written in.

The binding between these logical targets and a specific repo's commands lives
in that repo's **`.github/release-targets.yml` manifest** (schema:
[`release-targets.schema.json`](https://github.com/CCTC-team/.github/blob/main/release-targets.schema.json)
in `CCTC-team/.github`). The manifest declares, per target, the command to run
and where its outputs land. Nothing about a repo's paths or tools is hardcoded
into the org automation.

## The canonical targets

| Target | Responsibility | Required output | Scope |
| --- | --- | --- | --- |
| `clean` | Remove prior outputs; safe to re-run | — | all |
| `restore` | Restore pinned dependencies from the lockfile | — | all |
| `build` | Compile in **Release** configuration | compiled assemblies | all |
| `test` | Run the automated test suite; fail on any failure | test results | all |
| `docs` | Generate API / user documentation | docs site | all |
| `version` | Compute and stamp the version; **pin-able via an env var** | version string | all |
| `package` | Produce the distributable — **all** of the repo's container images for hosted apps (one per deployable component), or a nupkg/zip otherwise | image ref(s) **or** package path | all |
| `publish:registry` | Push the package / **each** image to its registry (GHCR / NuGet) | pushed ref(s) including **digest** | all |
| `deploy:staging` | Make the staging environment run the new version | — | all |
| `verify:staging` | Automated smoke / health checks on staging | pass/fail | all |
| `functional-tests` | E2E / functional suite (staging or sidecar) | results | all |
| `tag` | Create a **signed** annotated version tag on the release commit | `v{ver}` tag | all |
| `deploy:production` | Make the production environment run the new version | — | all |
| `verify:production` | Automated smoke / health checks on production | pass/fail | all |
| `validation-docs` | Generate the validation summary report (CtQ → URS → V&V → acceptance → QA) | declared report path | **regulated** |
| `sbom` | Generate a CycloneDX / SPDX software bill of materials | declared SBOM path | **regulated** |

`validation-docs` and `sbom` are **regulated-only** — a non-regulated repo is
not expected to declare them. Every other target applies to all repos.

### `version` must be pin-able

The `version` target must accept an externally supplied version (via an env var
the build honours) rather than always computing its own. This lets the release
pipeline build the *exact* version a tag names, instead of whatever the build
would otherwise pick. The manifest records the env var name (`version_pin_env`).

### `tag` must be signed ⭐

The `tag` target must create a **signed** annotated tag (`git tag -s`, not `-a`
or a bare `git tag`). A released version then carries the same cryptographic
attribution the branch-protection ruleset already requires of commits — and the
release automation **refuses to publish an unsigned tag**. Provision a signing
key on whatever runner executes the build.

## Who runs which target

The targets split across two actors. This split is the heart of the
**pull-based deploy model**: the trustworthy image is built **once, in CI**, and
the production server only **pulls** it.

**CI (a hardened runner with an OIDC identity)** runs the targets that produce
the released artifact and the signed manifest over it:

- `build`, `package`, `publish:registry` — build and push **each component
  image** by digest; the workflow then signs a manifest over the images that
  actually run.
- `validation-docs`, `sbom` — produce the regulated evidence attached to the
  Release.

**The on-server agent** runs the targets that change a running environment:

- `deploy:staging` / `deploy:production`, `verify:staging` / `verify:production`.

The server never builds the artifact it runs. Building on the server would put
the signature over a build bundle rather than the running image, and re-introduces
non-determinism. **CI builds and signs the manifest; the server verifies and pulls
by digest.**

> The `publish:registry` target **must export each image's pushed `sha256`
> digest** to `$GITHUB_ENV` under that image's `images.<name>.digest_env`, so the
> workflow can reference each exact digest. The workflow reads each back,
> validates it is a real `sha256:…` digest, records all of them in the
> `release-manifest.json`, and SSH-signs that manifest.

### Multi-component repos

A repo may ship **more than one image** — a UI host and an API, an app and its
docs, a service and a worker. Each genuinely separate component is its own image
(one process per container); do **not** merge components into one image to keep
"one image per repo". The cohesion boundary is the **Release**, not the image:
**one repo → one version → one Release → N digest-pinned images in one signed
manifest, deployed atomically.** Keep co-versioned, co-deployed, jointly-validated
components in one repo; split into separate repos only when a component has its
own consumers and release cadence.

## Per-repo binding — the manifest

Each repo declares `.github/release-targets.yml`
(template:
[`templates/compliance/release-targets.yml.example`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/release-targets.yml.example)):

- a `targets` map keyed by the **canonical target names only** (an unknown key is
  rejected by the schema), each with a `run` command and optional `outputs`
  globs;
- a `version_pin_env` — the env var the build honours to pin the version;
- an `images` map (keyed by component name; each entry `registry`, `repository`,
  `digest_env`, and an optional `sbom` glob) for hosted apps that package one or
  more container images; omitted for repos whose distributable is a package
  (nupkg/zip);
- an informational `build_tool`.

The reusable workflow resolves the manifest and runs a **contract check** that
fails fast if a mandatory target for the repo's `regulatory_tier` is missing or
unknown — at release time, before anything is built.

## Worked example (example, not normative)

> ⚠️ **The following maps one repo's FAKE build to the contract purely to
> illustrate.** The target *names*, tools, and paths below are specific to that
> repo. **Do not treat them as the contract** — the contract is the logical
> target table above; each repo expresses it however its build works.

`CCTC_Components` drives its release with a FAKE target chain. Mapping its
targets onto the canonical set:

| Canonical target | FAKE target in that repo |
| --- | --- |
| `build` | `Build CCTC_Components`, `Build CCTC_Components_UI` |
| `test` | `Test CCTC_Components` |
| `docs` | `Run metadata docfx`, `Run build docfx` |
| `version` | `Update CCTC_Components package version references` |
| `package` | `Pack CCTC_Components` |
| `publish:registry` | `Push CCTC_Components package` |
| `deploy:staging` / `:production` | `Deploy to Staging` / `Deploy to Production` |
| `verify:staging` / `:production` | `Verify staging boot` / `Verify production boot` |
| `functional-tests` | the `Functional tests — …` targets |
| `tag` | `Tag version in git` |
| `validation-docs` | `Build validation docs` (getval) |

Two gaps that example would need to close to be contract-compliant illustrate
why the contract is useful:

- Its `Tag version in git` runs `git tag v{ver}` — **unsigned**. The contract
  requires `git tag -s`.
- It has no `sbom` target. A regulated repo must add one.

Both are repo-local fixes; the contract is what tells you they are needed. Each
product repo lands these changes as its own PR; the `.github` repo only
*documents and enforces* the contract.

## See also

- [[Release-Process]] — the release process this contract serves.
- [[Release-Multi-Repo]] — how the contract applies when a system spans repos.
- [[Branch-Protection-Rulesets]] — the signed-commit and tag-immutability
  rulesets the signed `tag` requirement aligns with.
