# `compliance-drift.yml` — nightly drift correction

[`.github/workflows/compliance-drift.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/compliance-drift.yml)
is the eventual-consistency arm of the compliance framework. Once a
night it audits every regulated repo (anything with `regulatory_tier !=
none`) for the seven-piece scaffolding listed below, and opens a PR
against any repo that has drifted.

**The PR history is the audit evidence.** Drift-fix PRs should not be
squashed out of existence on merge — keep the merge commit, or use a
squash strategy that preserves an inspectable record.

## The scaffold every regulated repo must carry

1. `.github/compliance.schema.json` — byte-identical to the canonical
   `compliance.schema.json` at the root of this repo
2. `.github/workflows/compliance.yml` — caller pointing at
   `compliance-check.yml@main`
3. `.compliance.yml` — repo-specific metadata at repo root
4. `README.md` containing `<!-- compliance:banner -->` somewhere
5. `CONTRIBUTING-regulated.md` — byte-identical to the canonical copy
   in `templates/compliance/`
6. `.github/workflows/gxp-traceability.yml` — caller pointing at
   `gxp-traceability.yml@main` (see [[GxP-Traceability-Gate]])
7. `.github/workflows/project-card-promote.yml` — caller pointing at
   `project-card-promote.yml@main` (see [[Project-Board-Enforcement]])
8. `.github/release.yml` — release-notes auto-categorisation config
9. `.github/workflows/release.yml` — release caller pointing at
   `release.yml@main` (see [[Release-Process]])
10. `.github/workflows/release-authorize.yml` — release-authorisation caller
    pointing at `release-authorize.yml@main`; publishes a gated draft release
    on a `/approve` from a non-author `qa-approvers` member, and needs the
    `QA_ORG_READ_TOKEN` secret (see [[Release-Process]])
11. `.github/release-targets.yml` — build-target manifest, stubbed from
    the worked example and TODO-flagged (see [[Release-Build-Contract]])

How drift treats each:

| # | File | Drift behaviour |
| --- | --- | --- |
| 1 | `compliance.schema.json` | **Canonical** — overwritten on every run to match the source of truth |
| 2 | `compliance.yml` caller | **Stubbed when missing**, never overwritten (repos own their callers) |
| 3 | `.compliance.yml` | **Stubbed when missing**, never overwritten (humans curate) |
| 4 | README banner | **Patched** — prepended if `compliance:banner` marker absent; rest of README untouched |
| 5 | `CONTRIBUTING-regulated.md` | **Canonical** — overwritten on every run |
| 6 | `gxp-traceability.yml` caller | **Stubbed when missing**, never overwritten — preserves a repo's flip to `active` |
| 7 | `project-card-promote.yml` caller | **Stubbed when missing**, never overwritten — repo may customise inputs. Reads `vars.LIFECYCLE_PROJECT_NUMBER` and no-ops if unset (which is the safe default for repos not yet mapped to a board). |
| 8 | `.github/release.yml` notes config | **Stubbed when missing**, never overwritten — repos tune their changelog categories |
| 9 | `release.yml` caller | **Stubbed when missing**, never overwritten — repos tune `enforcement`/`approvers_team` locally |
| 10 | `release-authorize.yml` caller | **Stubbed when missing**, never overwritten — publishes a gated draft release on a non-author `/approve`; needs the `QA_ORG_READ_TOKEN` secret |
| 11 | `release-targets.yml` manifest | **Stubbed when missing** from the worked example, never overwritten — TODO-flagged for the owner to fill in their build commands and image refs |

## Triggers

```yaml
on:
  schedule:
    - cron: "37 4 * * *"     # 04:37 UTC daily
  workflow_dispatch:
    inputs:
      repos:                 # space-separated list, optional
      dry_run:               # boolean, default false
```

The cron offset (`:37`) is intentional — it stays clear of the
top-of-the-hour and on-the-quarter slots where GitHub-hosted runner
demand spikes.

## Manual triggers

Dry-run (no PRs opened, just log what would change):

```bash
gh workflow run compliance-drift.yml -f dry_run=true
```

Targeted run against specific repos (useful while debugging or after
tagging a new repo):

```bash
gh workflow run compliance-drift.yml -f repos="repo-a repo-b"
```

Both inputs can combine:

```bash
gh workflow run compliance-drift.yml -f dry_run=true -f repos="repo-a"
```

## The script

[`scripts/compliance-drift.sh`](https://github.com/CCTC-team/.github/blob/main/scripts/compliance-drift.sh)
runs inside the workflow under the `CCTC Compliance Drift` App token.
Logical flow:

### 1. Sanity check the source-of-truth files

Before touching anything else, the script verifies the canonical
files exist in the workflow's checkout of this repo:

- `compliance.schema.json`
- `templates/compliance/.compliance.yml.example`
- `templates/compliance/caller-workflow.yml`
- `templates/compliance/gxp-traceability-caller.yml`
- `templates/compliance/project-card-promote-caller.yml`
- `templates/compliance/release.yml`
- `templates/compliance/release-caller.yml`
- `templates/compliance/release-authorize-caller.yml`
- `templates/compliance/release-targets.yml.example`
- `templates/compliance/README-banner.md`
- `templates/compliance/CONTRIBUTING-regulated.md`

A missing file here would propagate to every regulated repo, so the
script bails with `::error::Canonical file missing in .github
checkout` rather than continuing.

### 2. Enumerate regulated repos

```bash
gh api --paginate "/orgs/$ORG/properties/values" \
  | jq -r '
      .[]
      | select(
          any(.properties[]?;
              .property_name == "regulatory_tier"
              and .value != null
              and .value != "none")
        )
      | .repository_name
    '
```

Or, if the workflow-dispatch `repos` input was passed, use that list
verbatim (skipping the property query).

### 3. For each regulated repo

```
mktemp -d → shallow clone → diff each of the 7 things → push branch + open PR
```

#### File 1 — schema in sync

`ensure_file_matches` does a `cmp -s` between the canonical source
and the destination. Mismatch (or missing destination file) → copy
the canonical version in and flag as `schema drift`.

#### File 2 — caller workflow present

Existence check only on `.github/workflows/compliance.yml`. If
missing, copy `templates/compliance/caller-workflow.yml` in. Flag:
`caller workflow missing`.

#### File 3 — `.compliance.yml` present (curated)

Existence check only. If missing, `sed`-template `last_reviewed:
"$(date -u +%Y-%m-%d)"` into the example and write the result.
**Existing files are never overwritten** — humans curate the
contents. Flag: `compliance metadata missing (stubbed)`.

#### File 4 — README banner

If `README.md` exists and does not contain the literal
`compliance:banner`, prepend the banner block followed by a blank
line, then the existing README contents. Flag: `README banner
missing`. If `README.md` does not exist at all, the script silently
skips — adding one is outside the scope of drift.

#### File 5 — `CONTRIBUTING-regulated.md` in sync

`ensure_file_matches` — the canonical contributing doc is pushed
byte-identical. Hand-edits in the target repo get reverted on the
next drift run. (Org-wide rule changes happen by editing the
template in this repo.) Flag: `CONTRIBUTING-regulated.md drift`.

#### File 6 — GxP traceability caller present (stubbed)

Existence check only on `.github/workflows/gxp-traceability.yml`. If
missing, copy `templates/compliance/gxp-traceability-caller.yml` in.
The template ships with `enforcement: evaluate` so the freshly stubbed
gate runs log-only until a human reviews `validated_paths` and is
ready to flip it. Flag: `gxp-traceability caller workflow missing
(stubbed)`. **Existing files are never overwritten** — the repo owns
the enforcement value.

#### File 7 — Project-card promote caller present (stubbed)

Existence check only on `.github/workflows/project-card-promote.yml`.
If missing, copy `templates/compliance/project-card-promote-caller.yml`
in. The template reads `vars.LIFECYCLE_PROJECT_NUMBER`, so the
freshly stubbed caller is safe to ship before the variable is
configured — it no-ops on its guard step rather than failing. Flag:
`project-card-promote caller workflow missing (stubbed)`. **Existing
files are never overwritten** — the repo may have customised the
caller's inputs (e.g. pointing at a different lifecycle board) and
drift must not clobber that. See [[Project-Board-Enforcement]].

### 4. Opening (or refreshing) the PR

If no files changed, log `✓ no drift` and move on.

If `DRY_RUN=true`, log `(dry-run — would open PR)` and move on.

Otherwise:

```bash
git checkout -b compliance-drift/auto      # stable branch name
git add -A
git commit -m "Restore compliance scaffolding" -m "<details>"
git push -f origin compliance-drift/auto   # force-push every run
```

The branch name is **stable** — `compliance-drift/auto`. The
force-push is deliberate: every nightly run refreshes the PR with
the current drift state, so there is never a backlog of stale
drift PRs and the open PR always reflects what would land if you
merged today.

Then:

- If an open PR already exists on `compliance-drift/auto`, log
  `open PR exists on <branch> — refreshed via force-push` and
  move on.
- Otherwise, `gh pr create` with title `Restore compliance
  scaffolding (automated)` and label `compliance`. The PR body
  enumerates the drift reasons and reminds reviewers that the PR
  updates in place — **do not rebase it**.

## Skipped-repo handling

If `gh repo clone` fails (App not installed on a repo, repo
archived, repo recently deleted), the script logs a warning and
continues to the next repo:

```
::warning::Cannot clone <repo> (App not installed, or repo archived). Skipping.
```

This means the *real* failure mode for "drift not applied to repo X"
is a missing App installation, not a script bug. Check the App's
"Installed repositories" page if a regulated repo seems to be
ignored.

## Permissions and secrets

The workflow uses `actions/create-github-app-token@v3` with:

- `client-id: ${{ secrets.ORG_COMPLIANCE_DRIFT_APP_CLIENT_ID }}`
- `private-key: ${{ secrets.ORG_COMPLIANCE_DRIFT_APP_PRIVATE_KEY }}`

The App itself needs:

| Permission | Access | Why |
| --- | --- | --- |
| Repository → Contents | Read & Write | Commit drift-fix patches |
| Repository → Pull requests | Read & Write | Open / refresh the drift PR |
| Repository → Metadata | Read | Mandatory baseline |
| Organization → Custom properties | Read | List repos where `regulatory_tier != none` |

Step-by-step App provisioning is in
[`docs/compliance-drift-app-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/compliance-drift-app-setup.md).

## Why not just commit straight to `main`?

A workflow with `Contents: write` *could* commit straight to a
regulated repo's `main` and skip the PR. We don't because:

1. **`main` is rule-protected.** Both org-level rulesets require PRs
   on `main` for regulated repos. The drift App is not in any
   bypass list. Committing direct would fail.
2. **The PR is the audit trail.** A merge-commit on `main` shows
   "Restore compliance scaffolding" with the bot as author and
   whoever merged as approver. That's a record an inspector can
   read.
3. **Reviewable diff.** Some drift fixes — particularly an initial
   `.compliance.yml` stub — need human eyes on them before they
   land.
