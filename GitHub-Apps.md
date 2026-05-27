# GitHub Apps

The org-automation workflows run under installation tokens from
**org-owned GitHub Apps**, not under `GITHUB_TOKEN`. The `GITHUB_TOKEN`
issued to a workflow can only act on the repo the workflow lives in;
to act across the whole org you need an App installed across the org.

There are **three** Apps in play, each scoped to exactly what its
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

## 2. `CCTC Compliance Drift`

| Property | Value |
| --- | --- |
| Used by | [`.github/workflows/compliance-drift.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/compliance-drift.yml) |
| App ID | `3874883` |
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

## 3. `CCTC Property Sync`

| Property | Value |
| --- | --- |
| Used by | [`.github/workflows/sync-property-topics.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/sync-property-topics.yml) |
| Installation scope | All repositories in `CCTC-team` |
| Webhook | Disabled |

| Permission | Access | Why |
| --- | --- | --- |
| Repository → Administration | Read & Write | `PUT /repos/{owner}/{repo}/topics` requires admin scope |
| Repository → Metadata | Read | Mandatory baseline for any App |
| Organization → Custom properties | Read | Read the `system_category` value for each repo |

Org secrets:

- `ORG_PROPERTY_SYNC_APP_CLIENT_ID` — Client ID, PRIVATE.
- `ORG_PROPERTY_SYNC_APP_PRIVATE_KEY` — `.pem` contents, PRIVATE.

## Why three Apps, not one

Each App holds the narrowest permission set its workflow needs:

- **Label Sync** — `Issues: read & write` only.
- **Compliance Drift** — `Contents` + `Pull requests` at read & write,
  plus `Custom properties` read.
- **Property Sync** — `Administration: read & write` (the only way to
  edit a repo's topics), plus `Custom properties` read.

Splitting them gives three operational benefits:

- The audit log shows which App made which change.
- Any App can be revoked without affecting the others.
- The blast radius of a compromised key is bounded to that App's
  permission set — `Administration: write` in particular is broad
  and we want it isolated.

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

All three workflows use `actions/create-github-app-token@v3`:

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

- The `client-id` input takes the App's `Iv23li…` Client ID from its
  settings page, not the numeric App ID. (Numeric App IDs are
  recorded above for reference; the workflows don't use them.)
- The minted token is an **installation token** that expires in one
  hour. Don't try to cache it across runs.
- The token's permissions are the intersection of the App's grants
  and the installation's repository selection. If the App is
  installed on only some repos, the token can't reach the others.

## Key rotation

Private keys do not expire on GitHub's side, but rotate them anyway.
No formal cadence is mandated in the repo — review annually at
minimum, sooner if a key has ever been on a machine that left your
control.

To rotate:

1. Generate a new private key in App settings (you can have multiple
   simultaneously — generate the new one before deleting the old).
2. Update the `ORG_*_APP_PRIVATE_KEY` org secret with the new `.pem`
   contents.
3. Trigger a dry-run of the workflow and confirm it still succeeds.
4. **Delete the old key** from App settings.

## Runner

All three workflows run on `ubuntu-latest` GitHub-hosted runners.
None needs a signing key on the runner itself — every workflow
commits through its GitHub App + Contents API, and GitHub signs
those commits server-side. See [[ALCOA-and-Signed-Commits]] for the
matrix of when runner-side signing *would* be needed.
