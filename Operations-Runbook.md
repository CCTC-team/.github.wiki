# Operations runbook

Common day-to-day tasks for maintainers of `CCTC-team/.github`.

## Labels

### Add or change a label

1. Edit [`labels.json`](https://github.com/CCTC-team/.github/blob/main/labels.json).
2. Open a PR; merge.
3. The `push` trigger on `main` propagates the change within minutes.
   The nightly run at `17 3 * * *` UTC catches any drift.

### Sync labels manually

```bash
gh workflow run sync-labels.yml                            # all repos
gh workflow run sync-labels.yml -f repos="repo-a repo-b"   # subset
```

Or locally (requires `gh` auth + `jq`):

```bash
./scripts/sync-labels.sh                  # all repos in $ORG
./scripts/sync-labels.sh repo-a repo-b    # specific repos
ORG=other-org ./scripts/sync-labels.sh    # different org
```

### Delete an org-wide label

Not scripted on purpose — destructive. Do it by hand once per affected
repo, then remove the entry from `labels.json` so it doesn't get
re-added:

```bash
gh label delete <label-name> --repo CCTC-team/the-repo --yes
```

## Compliance drift

### Manual drift run

Dry-run, all repos:

```bash
gh workflow run compliance-drift.yml -f dry_run=true
```

Specific repos:

```bash
gh workflow run compliance-drift.yml -f repos="repo-a repo-b"
```

Combine both inputs as needed.

### Reading the drift PR

The PR title is **"Restore compliance scaffolding (automated)"** on
branch `compliance-drift/auto`. The body lists each drift reason —
e.g. `schema drift`, `CONTRIBUTING-regulated.md drift`. Reviewers
should confirm:

- The change matches the canonical template (no surprises).
- If a `.compliance.yml` was newly stubbed, walk through every
  `TODO` before merging.

The PR force-pushes every nightly run, so **don't rebase it** — your
work would be overwritten the next morning.

### A regulated repo is being silently skipped

Most likely the `CCTC Compliance Drift` App isn't installed on that
repo. Check:

```bash
# Replace <app-slug> with the App's slug from the URL
gh api /orgs/CCTC-team/installations \
  --jq '.installations[] | select(.app_slug == "cctc-compliance-drift") | .id'
```

Then list repositories for that installation and confirm the missing
repo. Re-install or extend the installation to include it.

## Rulesets

### Check current ruleset state

```bash
gh api /orgs/CCTC-team/rulesets \
  --jq '.[] | {id, name, enforcement}'
```

### Inspect one ruleset

```bash
gh api /orgs/CCTC-team/rulesets/16892559   # cctc-critical-trial
gh api /orgs/CCTC-team/rulesets/16889857   # cctc-regulated-non-critical
```

### Flip a ruleset from `evaluate` to `active`

1. Edit `rulesets/<name>.json`: change `"enforcement": "evaluate"` →
   `"enforcement": "active"`.
2. Apply:
   ```bash
   gh api -X PUT /orgs/CCTC-team/rulesets/<id> \
     --input rulesets/<name>.json
   ```
3. Commit the JSON change so the in-repo file matches the live state.

For Ruleset A, **don't flip without** a non-developer approver
configured on every `critical-trial` repo — zero bypass means a solo
developer cannot merge anything once it's active. See
[[Branch-Protection-Rulesets]].

### Apply a new ruleset

```bash
gh api -X POST /orgs/CCTC-team/rulesets \
  --input rulesets/<name>.json
```

Note the `id` returned and add it to the ruleset section of
[[Branch-Protection-Rulesets]] for future reference.

### Check the Insights panel

Evaluate-mode violations show up at
**Organization → Settings → Rules → Insights**. A clean window for
each ruleset is the precondition for flipping it to `active`.

## GitHub Apps

### Rotate a private key

1. App settings → **Private keys** → **Generate a private key** (you
   can keep multiple at once).
2. Update the org secret with the new `.pem` contents:
   ```bash
   gh secret set ORG_<APP>_APP_PRIVATE_KEY \
     --org CCTC-team --visibility private \
     --body "$(cat /path/to/new-key.pem)"
   ```
3. Trigger a workflow run (dry-run if available) and confirm
   success.
4. Delete the old key in App settings.
5. **Delete the local `.pem` files** — the secrets are canonical.

### Confirm all Apps are installed across the org

```bash
gh api /orgs/CCTC-team/installations \
  --jq '.installations[] | {app_slug, repository_selection, target_type}'
```

`repository_selection: "all"` is what you want for the three
org-automation Apps (`CCTC Label Sync`, `CCTC Compliance Drift`,
`CCTC Property Sync`).

## System category property

### Mirror property values to repo topics

The `system_category` value also appears as a topic pill on each
repo's home page, kept in sync by
[`sync-property-topics.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/sync-property-topics.yml).
Manual run:

```bash
gh workflow run sync-property-topics.yml                            # all repos
gh workflow run sync-property-topics.yml -f repos="repo-a repo-b"   # subset
```

If a repo's topic pill is wrong, re-run the workflow and check the
job log — it prints each repo's before/after topic list.

### List every repo and its category

```bash
gh api --paginate /orgs/CCTC-team/properties/values \
  | jq -r '
      .[]
      | .repository_name as $r
      | (.properties[]? | select(.property_name == "system_category") | "\($r)\t\(.value // "(unset)")")
    '
```

### Set or change a category

```bash
gh api -X PATCH /orgs/CCTC-team/properties/values --input - <<'JSON'
{
  "repository_names": ["repo-a", "repo-b"],
  "properties": [
    { "property_name": "system_category", "value": "critical-trial" }
  ]
}
JSON
```

See [[System-Category-Property]] for the full workflow including
de-regulation.

## Commit signing

### Verify everyone's recent commits are signed

```bash
gh repo list CCTC-team --no-archived --json name --jq '.[].name' \
  | while read -r repo; do
      status=$(gh api "/repos/CCTC-team/$repo/commits/main" \
        --jq '.commit.verification.verified' 2>/dev/null)
      printf '%-40s %s\n' "$repo" "${status:-no main}"
    done
```

`false` = the latest commit on `main` is unsigned. The committer
hasn't set up signing yet — point them at
[`docs/commit-signing-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/commit-signing-setup.md).

## Troubleshooting

### `Bad credentials` in a workflow log

The App's Client ID and private key don't match. Re-check the Client
ID against the App's settings page; re-feed the `.pem` into the
secret.

### `Resource not accessible by integration`

A permission is missing on the App. Cross-check against the
[[GitHub-Apps]] permission table. If you added permissions
post-install, GitHub requires an org admin to re-accept them in the
App's installation settings.

### `compliance-drift.yml` log shows zero regulated repos

`system_category` isn't set on any repo, or the Compliance Drift
App is missing **Organization → Custom properties: read**. Check both.

### `compliance-check.yml` fails on an opted-in repo with "Required compliance file missing"

The drift workflow hasn't yet copied the file in. Trigger it
manually:

```bash
gh workflow run compliance-drift.yml -f repos="the-repo"
```

Merge the resulting PR and re-run the failing PR.

### `actor_type: User` rejected when applying a ruleset

This is a GitHub API restriction — `User` is only valid for repo-
scoped rulesets, not org-level ones. Use `OrganizationAdmin` (broad)
or `Team` (narrow). See [[Branch-Protection-Rulesets]].

## Reference: workflow schedules

| Workflow | Cron (UTC) | Notes |
| --- | --- | --- |
| `sync-labels.yml` | `17 3 * * *` | Also runs on push to `main` when `labels.json` / `sync-labels.sh` / itself changes |
| `sync-property-topics.yml` | `23 3 * * *` | Also runs on push to `main` when the script or workflow changes |
| `compliance-drift.yml` | `37 4 * * *` | Only schedule + manual; never on `push` |
| `compliance-check.yml` | (caller-driven) | Reusable. Runs on every PR and push to `main` in repos that opt in |
| `gxp-traceability.yml` | (caller-driven) | Reusable. Runs on every PR in repos that opt in. Per-repo `enforcement: evaluate \| active` controls whether it blocks. See [[GxP-Traceability-Gate]]. |

The cron offsets (`:17`, `:23`, `:37`) deliberately avoid the
top-of-the-hour and on-the-quarter slots where GitHub-hosted runner
demand spikes.

All workflows run on `ubuntu-latest` GitHub-hosted runners.

## GxP traceability gate

### Flip a repo from `evaluate` to `active`

In the regulated repo (not in `CCTC-team/.github`):

1. Edit `.github/workflows/gxp-traceability.yml`:
   `enforcement: evaluate` → `enforcement: active`.
2. Open a PR through the normal flow and merge it.
3. Add `gate / gate` to the repo's branch-protection required-status
   checks so the gate result actually blocks merges (the `enforcement`
   flag controls the workflow's own exit code; required checks
   control whether merge is blocked).

This is per-repo because workflow-defined required checks vary by
repo. See [[GxP-Traceability-Gate]] for the rollout sequence.

### Adjust which paths the gate cares about

Edit `validated_paths` (and `exempt_paths` if needed) in the regulated
repo's `.compliance.yml`. PRs touching `/.compliance.yml` should route
through CODEOWNERS to a QA reviewer — narrowing the validated set
weakens the gate, so the change needs deliberate approval.

### Investigate a gate failure

The "Traceability gate" step summary on the PR lists every closing
issue and the Risk ID / Requirement ID it parsed. Common cases:

- Issue created before `feature.yml` / `validation.yml` existed →
  hand-edit the issue body to add `Risk ID:` / `Requirement ID:`
  lines.
- PR closes no issue → add `Closes #N` to the PR body or sidebar.
- Linked issue lacks the `regulated` label → either it's not really
  regulated work (re-think the PR scope), or apply the label.
