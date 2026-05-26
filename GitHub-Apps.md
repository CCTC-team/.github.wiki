# GitHub Apps

Both org-automation workflows run under installation tokens from
**org-owned GitHub Apps**, not under `GITHUB_TOKEN`. The `GITHUB_TOKEN`
issued to a workflow can only act on the repo the workflow lives in;
to act across the whole org you need an App installed across the org.

There are **two** Apps in play, each scoped to exactly what its
workflow needs.

## 1. `CCTC Label Sync`

| Property | Value |
| --- | --- |
| Used by | [`.github/workflows/sync-labels.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/sync-labels.yml) |
| App ID | `3868995` |
| Permissions | `Issues: read & write` |
| Installation scope | All repositories in `CCTC-team` |
| Webhook | Disabled (the workflow is poll-driven, not event-driven) |

Org secrets:

- `ORG_LABEL_SYNC_APP_CLIENT_ID` — the App's Client ID (`Iv23li…`).
  Visibility: PRIVATE.
- `ORG_LABEL_SYNC_APP_PRIVATE_KEY` — the App's `.pem` private-key file
  contents (whole file including header/footer lines). Visibility:
  PRIVATE.

The legacy `ORG_LABEL_SYNC_APP_ID` secret (numeric App ID, used with
the deprecated `app-id` input on `actions/create-github-app-token@v2`
and earlier) was **removed** when the workflow moved to
`create-github-app-token@v3` with `client-id`.

## 2. `CCTC Compliance Drift`

| Property | Value |
| --- | --- |
| Used by | [`.github/workflows/compliance-drift.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/compliance-drift.yml) |
| App ID | `3874883` |
| Permissions | See below — strictly narrower than label-sync, but covering different scopes |
| Installation scope | All repositories in `CCTC-team` |
| Webhook | Disabled |

| Permission | Access | Why |
| --- | --- | --- |
| Repository → Contents | Read & Write | Commit drift-fix patches to regulated repos |
| Repository → Pull requests | Read & Write | Open / refresh the drift PR |
| Repository → Metadata | Read | Mandatory baseline for any App |
| Organization → Custom properties | Read | List repos where `system_category != none` |

Org secrets:

- `ORG_COMPLIANCE_DRIFT_APP_CLIENT_ID` — Client ID, PRIVATE.
- `ORG_COMPLIANCE_DRIFT_APP_PRIVATE_KEY` — `.pem` contents, PRIVATE.

## Why two Apps, not one

Label Sync has `Issues: write` only. Compliance Drift needs Contents
and Pull Requests at read & write, plus Custom Properties at read.
Two Apps means:

- The audit log shows which App made which change.
- Either App can be revoked without affecting the other.
- The blast radius of a compromised key is bounded to the App's
  permission set.

Combining them into one App would broaden the label-sync workflow's
effective permissions for no operational benefit.

## App provisioning

The Compliance Drift App's full provisioning walkthrough is in
[`docs/compliance-drift-app-setup.md`](https://github.com/CCTC-team/.github/blob/main/docs/compliance-drift-app-setup.md).
The shape of the work is the same for any future Apps:

1. Settings → Developer settings → GitHub Apps → **New GitHub App**
2. Fill name, description, homepage; disable webhook.
3. Set exactly the permissions the workflow needs — nothing broader.
4. Lock installation to the CCTC-team org only.
5. Generate a private key (downloads as a `.pem`).
6. Install across the org with **All repositories**.
7. Add the Client ID and `.pem` contents as **org secrets** with
   PRIVATE visibility (`gh secret set --org CCTC-team --visibility
   private`).
8. **Delete the local `.pem` file.** The org secret is the canonical
   copy now; the file is a stale credential.
9. Smoke-test the workflow (use dry-run if it supports one).

## Token minting in workflows

Both workflows use `actions/create-github-app-token@v3`:

```yaml
- name: Generate app token
  id: app-token
  uses: actions/create-github-app-token@v3
  with:
    client-id:   ${{ secrets.ORG_<APP>_APP_CLIENT_ID }}
    private-key: ${{ secrets.ORG_<APP>_APP_PRIVATE_KEY }}
    owner: CCTC-team

- name: Use token
  env:
    GH_TOKEN: ${{ steps.app-token.outputs.token }}
  run: gh ...
```

Notes:

- **`client-id`, not `app-id`.** `app-id` is deprecated in v3 of the
  action. Provide the `Iv23li…` Client ID from the App's settings
  page, not the numeric App ID. (The numeric App ID is recorded in
  this wiki for reference only; the workflows don't use it.)
- The minted token is an **installation token** that expires in one
  hour. Don't try to cache it across runs.
- The token's permissions are the intersection of the App's grants
  and the installation's repository selection. If the App is
  installed on only some repos, the token can't reach the others.

## Key rotation

Private keys do not expire on GitHub's side, but rotate them anyway.
No formal cadence is mandated in the repo — review annually at
minimum, sooner if a key has ever been on a machine that left your
control. (`docs/compliance-drift-app-setup.md` notes "12 months is
typical" as a rule of thumb.)

To rotate:

1. Generate a new private key in App settings (you can have multiple
   simultaneously — generate the new one before deleting the old).
2. Update the `ORG_*_APP_PRIVATE_KEY` org secret with the new `.pem`
   contents.
3. Trigger a dry-run of the workflow and confirm it still succeeds.
4. **Delete the old key** from App settings.

## Self-hosted runners

Both workflows run on `[self-hosted, linux, cctc]` — the CCTC
self-hosted runner pool. The choice is operational, not security-
related:

- Org-hosted-runner credits are exhausted.
- The `.github` repo is private, so the self-hosted runner is not
  exposed to untrusted PR code from outside the org.

Neither workflow needs a signing key on the runner itself — both
commit through the GitHub App + Contents API, which GitHub signs
server-side. See [[ALCOA-and-Signed-Commits]] for the matrix of when
runner-side signing *would* be needed.
