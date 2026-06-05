# Labels

GitHub does not propagate labels from `.github` repos automatically.
CCTC works around that with a JSON manifest plus a nightly workflow
that pushes the manifest into every non-archived repo in the org.

## The canonical label set

[`labels.json`](https://github.com/CCTC-team/.github/blob/main/labels.json)
defines every label. The schema is GitHub's standard `{name, color,
description}`:

| Label | Colour | Purpose |
| --- | --- | --- |
| `bug` | `d73a4a` | Defect in existing functionality |
| `enhancement` | `a2eeef` | New feature or improvement request |
| `severity: critical` | `b60205` | System unusable / patient safety |
| `severity: high` | `d93f0b` | Major function broken |
| `severity: medium` | `fbca04` | Workaround available |
| `severity: low` | `0e8a16` | Cosmetic or minor |
| `triage` | `ededed` | Needs initial review |
| `blocked` | `000000` | Cannot proceed |
| `security` | `b60205` | Security-related |
| `compliance` | `5319e7` | GDPR / regulatory |
| `good first issue` | `7057ff` | Suitable for newcomers |
| `deferred` | `c5def5` | Logged for future consideration (feature freeze) |
| `build` | `5afc83` | Build, packaging, or deployment |
| `validation` | `216d15` | Validation / verification per GCP |
| `regulated` | `006b75` | Regulated-feature issue — gated by the GxP traceability and release controls. Auto-applied by the [`regulated_feature.yml`](https://github.com/CCTC-team/.github/blob/main/.github/ISSUE_TEMPLATE/regulated_feature.yml) template. See [[GxP-Traceability-Gate]] and [[Release-Process]]. |
| `breaking-change` | `b60205` | Backwards-incompatible change |
| `documentation` | `0075ca` | Documentation improvement |
| `process-violation` | `b60205` | Skipped a required step in the regulated-feature lifecycle. Applied by the project-board enforcement subsystem. See [[Project-Board-Enforcement]]. |
| `process-override:approved` | `fbca04` | Applied by an org admin to authorise a **single** bypass of the lifecycle gate. The handler removes the label after honouring it. See [[Project-Board-Enforcement]]. |
| `release-authorisation` | `1d76db` | Marks the machine-generated release-authorisation control issue the release workflow opens for a gated active release. A non-author `qa-approvers` member comments `/approve` or `/deny` on it to gate publication. See [[Release-Process]]. |

The colour palette is deliberate: severity scale uses traffic-light
colours; `compliance` (purple) is visually distinct from `security`
(red) so the two can co-occur on the same issue without blending.

### The `regulated` label is sync-managed

The `regulated` label is auto-applied per-issue by the
[`regulated_feature.yml`](https://github.com/CCTC-team/.github/blob/main/.github/ISSUE_TEMPLATE/regulated_feature.yml)
issue template (`labels: ["regulated", "validation"]` in its
frontmatter), and is read by [[GxP-Traceability-Gate]] to decide
whether a PR has to clear the gate and by the release-notes generator
to decide which milestone issues appear in the traceability matrix.
Because GitHub issue templates apply a label only if it **already
exists** in the repo (they do not create it), `regulated` is in
`labels.json` so the nightly sync provisions it on every repo — two
controls depend on it being present.

## The sync script

[`scripts/sync-labels.sh`](https://github.com/CCTC-team/.github/blob/main/scripts/sync-labels.sh)
is the imperative side. It is **idempotent** — every run uses
`gh label create --force`, which updates an existing label (colour
or description drift) rather than failing.

Requirements on the host running it:

- `gh` CLI, authenticated with permissions to manage labels on the
  target repos
- `jq`

Usage:

```bash
# Sync every non-archived repo in $ORG (default: CCTC-team)
./scripts/sync-labels.sh

# Sync only the named repos
./scripts/sync-labels.sh repo1 repo2

# Sync against a different org (e.g. for testing)
ORG=other-org ./scripts/sync-labels.sh
```

When no positional arguments are passed, the script enumerates repos
via:

```bash
gh repo list "$ORG" --limit 1000 --no-archived --json name --jq '.[].name'
```

Archived repos are deliberately excluded — there is no value in
mutating a frozen repo's labels.

The script is **only additive / corrective**: it does not delete
labels that aren't in `labels.json`. If you remove a label from the
manifest, you need to delete it from each repo by hand. This is
deliberate — automatic deletion would risk losing repo-specific
labels that other workflows or projects depend on.

## The workflow

[`.github/workflows/sync-labels.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/sync-labels.yml)
runs the script under an installation token from the `CCTC Label Sync`
GitHub App (see [[GitHub-Apps]]).

Triggers:

1. **`push` on `main`** when any of `labels.json`,
   `scripts/sync-labels.sh`, or `.github/workflows/sync-labels.yml`
   changes — applies the new manifest immediately.
2. **`schedule: cron "17 3 * * *"`** — nightly drift correction
   (anyone who hand-edited a label gets reverted).
3. **`workflow_dispatch`** with an optional `repos` input — manual
   run against a subset.

Runner: `ubuntu-latest` (GitHub-hosted).

The job:

1. Checks out the repo with `actions/checkout@v6`
2. Verifies `gh` and `jq` exist on the runner image
3. Mints an installation token via `actions/create-github-app-token@v3`
   using:
   - `client-id: ${{ secrets.ORG_LABEL_SYNC_APP_CLIENT_ID }}`
   - `private-key: ${{ secrets.ORG_LABEL_SYNC_APP_PRIVATE_KEY }}`
4. Runs `./scripts/sync-labels.sh`, optionally passing the
   workflow-dispatch `repos` input

`actions/create-github-app-token@v3` takes a `client-id` (the
`Iv23li…` value from the App's settings page), not a numeric App ID.

## Adding or changing labels

1. Edit `labels.json` on a branch.
2. Open a PR — the standard reviewers (this repo's CODEOWNERS) will
   pick it up.
3. On merge to `main`, the `push` trigger above fires and propagates
   the change within minutes. The nightly schedule serves as a
   belt-and-braces second pass.

To remove a label org-wide:

1. Remove it from `labels.json` and merge.
2. Run a one-off cleanup with `gh label delete --yes` across the
   relevant repos. There is no script for this on purpose — it is
   destructive and should be done deliberately.

## Verifying the workflow worked

```bash
# Latest run
gh run list --workflow=sync-labels.yml -L 1

# Logs of that run
gh run view --log --job="$(gh run list --workflow=sync-labels.yml -L 1 \
  --json databaseId --jq '.[0].databaseId')"

# Sanity check a single repo's labels
gh label list --repo CCTC-team/some-repo
```
