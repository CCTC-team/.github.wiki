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
gh api /orgs/CCTC-team/rulesets/16892559   # cctc-gcp-critical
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
configured on every `gcp-critical` repo — zero bypass means a solo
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

`repository_selection: "all"` is what you want for every org-automation
App: `CCTC Label Sync`, `CCTC Compliance Drift`, `CCTC Property Sync`,
and (if you chose Option B) `CCTC Project Enforcement` — see
[[GitHub-Apps]].

## Regulatory tier property

### Mirror property values to repo topics

The `regulatory_tier` value also appears as a topic pill on each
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
      | (.properties[]? | select(.property_name == "regulatory_tier") | "\($r)\t\(.value // "(unset)")")
    '
```

### Set or change a category

```bash
gh api -X PATCH /orgs/CCTC-team/properties/values --input - <<'JSON'
{
  "repository_names": ["repo-a", "repo-b"],
  "properties": [
    { "property_name": "regulatory_tier", "value": "gcp-critical" }
  ]
}
JSON
```

See [[Regulatory-Tier-Property]] for the full workflow including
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

## Project board enforcement

See [[Project-Board-Enforcement]] for the architecture; the operational
tasks below are what comes up in day-to-day maintenance.

### Add a new lifecycle board to the config

1. Edit
   [`.github/project-enforcement.yml`](https://github.com/CCTC-team/.github/blob/main/.github/project-enforcement.yml)
   and add an entry under `projects:`:

   ```yaml
   projects:
     - owner: CCTC-team
       number: 42
       name: "ACME Trial — Validation"
   ```

2. Open a PR and merge. The next 5-minute poll picks up the new board.
3. On each regulated repo whose cards live on that board, set the
   repo variable so the PR promoter can target it:

   ```bash
   gh variable set LIFECYCLE_PROJECT_NUMBER -R CCTC-team/<repo> --body 42
   ```

   Without the variable the promoter no-ops on its guard step.

### Flip a project-enforcement check from `evaluate` to `active`

1. Wait until the rolling drift issue has been clean for a full week
   (`Project enforcement drift — <board>` in `CCTC-team/.github`).
2. Edit
   [`.github/project-enforcement.yml`](https://github.com/CCTC-team/.github/blob/main/.github/project-enforcement.yml)
   and change the named entry's mode. For per-status preconditions
   the key is the status name; for the four named checks
   (`transition`, `drift_*`) the key is the check name.
3. Update the rollout log table in
   [`README.md`](https://github.com/CCTC-team/.github/blob/main/README.md)
   with the date and the audit-issue number that proves the
   evaluate week was clean.
4. Merge. The next poll honours the new mode within 5 minutes.

The recommended graduation order is in
[[Project-Board-Enforcement#evaluate--active-rollout]].

### Issue a one-shot bypass

A developer needs to skip a step on a card (e.g. a tooling-only
change with no regulatory impact lands on a regulated repo and the
state-machine flags it):

```bash
gh issue edit <issue-number> -R CCTC-team/<repo> --add-label process-override:approved
```

The next poll honours the label for **one** transition and removes
it. The bypass is recorded in the rolling audit issue. Do not apply
the label by hand on a recurring basis — that's a sign the rule
needs revisiting, not bypassing.

### Inspect the snapshot history

```bash
# Latest snapshot for project 30 in this repo's _project-state branch
gh api /repos/CCTC-team/.github/contents/CCTC-team-30.json?ref=_project-state \
  --jq '.content' | base64 -d | jq '.items | length'

# Or pull the branch locally
git fetch origin _project-state
git log origin/_project-state --oneline -20
```

The snapshot history is force-pushed every run; it's a chain of
small JSON deltas, not a branch anyone merges into.

### Force a poll right now

```bash
gh workflow run project-enforcement.yml -R CCTC-team/.github
```

The 5-minute cron is the normal driver; manual dispatch is for after
a config change or to verify a fix.

### Manual nightly audit

```bash
gh workflow run project-audit.yml -R CCTC-team/.github
```

Useful after fixing a card to clear it from the rolling issue same
day rather than waiting for the 02:00 UTC sweep.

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

`regulatory_tier` isn't set on any repo, or the Compliance Drift
App is missing **Organization → Custom properties: read**. Check both.

### `compliance-check.yml` fails on an opted-in repo with "Required compliance file missing"

The drift workflow hasn't yet copied the file in. Trigger it
manually:

```bash
gh workflow run compliance-drift.yml -f repos="the-repo"
```

Merge the resulting PR and re-run the failing PR.

### `project-enforcement.yml` exits early on every run

The all-checks-off guard fired. Either
[`.github/project-enforcement.yml`](https://github.com/CCTC-team/.github/blob/main/.github/project-enforcement.yml)
is missing, or every entry under `checks:` and `preconditions:` is
`off`. Edit the config to flip the relevant check(s) to `evaluate`.

### `project-card-promote.yml` no-ops on every PR in a regulated repo

`vars.LIFECYCLE_PROJECT_NUMBER` is not set on that repo. Run:

```bash
gh variable set LIFECYCLE_PROJECT_NUMBER -R CCTC-team/<repo> --body <project-number>
```

If the variable *is* set but the workflow still no-ops, the project
number is not in `.github/project-enforcement.yml` — add it there
first, then re-run.

### `Project enforcement drift` issue keeps reappearing on the same card

The audit is reporting an invariant that the per-event checks didn't
catch. Inspect the card directly: the most common cases are (1) a
prior-to-rollout `Released` card with missing approver fields, (2)
two of {issue author, Acceptance Approver, QA Approver} being the same
person, or (3) a card archived and restored past `Triage`. The
audit pinpoints the exact field; fix it on the board and the next
sweep closes the issue.

### `actor_type: User` rejected when applying a ruleset

This is a GitHub API restriction — `User` is only valid for repo-
scoped rulesets, not org-level ones. Use `OrganizationAdmin` (broad)
or `Team` (narrow). See [[Branch-Protection-Rulesets]].

## Reference: workflow schedules

| Workflow | Cron (UTC) | Notes |
| --- | --- | --- |
| `sync-labels.yml` | `17 3 * * *` | Also runs on push to `main` when `labels.json` / `sync-labels.sh` / itself changes |
| `sync-property-topics.yml` | `23 3 * * *` | Also runs on push to `main` when the script or workflow changes |
| `project-audit.yml` | `0 2 * * *` | Daily nightly sweep of every monitored lifecycle board; maintains a rolling drift issue. See [[Project-Board-Enforcement]]. |
| `project-enforcement.yml` | `*/5 * * * *` | 5-minute polling cycle; concurrency-group `project-enforcement` so runs never overlap. Guard step short-circuits if the config is all `off`. |
| `compliance-drift.yml` | `37 4 * * *` | Only schedule + manual; never on `push` |
| `compliance-check.yml` | (caller-driven) | Reusable. Runs on every PR and push to `main` in repos that opt in |
| `gxp-traceability.yml` | (caller-driven) | Reusable. Runs on every PR in repos that opt in. Per-repo `enforcement: evaluate \| active` controls whether it blocks. See [[GxP-Traceability-Gate]]. |
| `project-card-promote.yml` | (caller-driven) | Reusable. Forward-only PR-driven promotion of cards through `Code review` / `V&V tests pass`. See [[Project-Board-Enforcement]]. |

The cron offsets (`:00`, `:17`, `:23`, `:37`) for the nightly group
deliberately spread across the bottom and top of the early-UTC hours,
avoiding the on-the-quarter slots where GitHub-hosted runner demand
spikes. The project-enforcement poller is the only cron running on a
short interval — every 5 minutes is acceptable for evaluate-mode
rollout; an upgrade to webhook-driven is deferred until v2.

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

- Issue created before `regulated_feature.yml` existed →
  hand-edit the issue body to add `Risk ID:` / `Requirement ID:`
  lines.
- PR closes no issue → add `Closes #N` to the PR body or sidebar.
- Linked issue lacks the `regulated` label → either it's not really
  regulated work (re-think the PR scope), or apply the label.
