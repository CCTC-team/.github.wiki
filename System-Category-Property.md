# `system_category` org custom property

`system_category` is a **GitHub org-level custom property**. It is the
source of truth for whether a repo is regulated and what inspection
bucket it sits in. The compliance-drift workflow and both org-level
rulesets all key off this property — no other classification mechanism
participates.

## Why a custom property rather than a topic or a file

| Mechanism | Problem |
| --- | --- |
| **Topic** (e.g. `topic: critical-trial`) | Anyone with push access can add or remove topics. Drift-prone. |
| **File in the repo** (e.g. `.compliance.yml` only) | Same: anyone with push can change or delete it. The file is part of the audit evidence, not the gate. |
| **Custom property** | Schema-defined, only org admins can change values. Visible in the org-level UI. Queryable by API. |

The property is the gate. The file (`.compliance.yml`) is the detail.
Drift detection compares the property against the file; the rulesets
compare the property against the branch being pushed to.

## Allowed values

| Value | Meaning |
| --- | --- |
| `critical-trial` | Captures, transforms, or validates trial data |
| `trial-governance` | Trial metadata, no patient data |
| `personal-data` | Personal data, no trial nexus |
| `none` | Pure infrastructure (default, no `.compliance.yml` expected) |

`none` is the schema default — any repo that hasn't been explicitly
tagged is treated as out-of-scope for the framework.

## One-time setup (org admin)

The property schema must be declared once. Pass the JSON via stdin
because `gh api -f` mangles nested objects and the API rejects the
result:

```bash
gh api -X PATCH /orgs/CCTC-team/properties/schema --input - <<'JSON'
{
  "properties": [
    {
      "property_name": "system_category",
      "value_type": "single_select",
      "required": false,
      "default_value": "none",
      "description": "Inspection bucket and validation rigour for this repo. Specific regulations live in .compliance.yml.",
      "allowed_values": ["none", "critical-trial", "trial-governance", "personal-data"]
    }
  ]
}
JSON
```

Verify the schema is in place:

```bash
gh api /orgs/CCTC-team/properties/schema \
  --jq '.[] | select(.property_name == "system_category")'
```

This step is already done for CCTC-team — re-run it only if you are
mirroring the setup into another org (or restoring it after deletion).

## Setting the property on a repo

> **Don't set the property until the categorisation proforma is
> signed off.** The org property is the *consequence* of the
> categorisation decision, not the decision itself. The technical
> lead drafts and the QA lead signs the proforma at
> `docs/compliance/system-category-assessment.md`
> (template at [`templates/compliance/system-category-assessment.md`](https://github.com/CCTC-team/.github/blob/main/templates/compliance/system-category-assessment.md))
> before any `gh api PATCH` against `/properties/values`. See
> [[System-Category-Questionnaire]].

Single repo:

```bash
gh api -X PATCH /orgs/CCTC-team/properties/values --input - <<'JSON'
{
  "repository_names": ["some-regulated-repo"],
  "properties": [
    { "property_name": "system_category", "value": "critical-trial" }
  ]
}
JSON
```

Batch — every named repo gets the same value:

```bash
gh api -X PATCH /orgs/CCTC-team/properties/values --input - <<'JSON'
{
  "repository_names": ["repo-a", "repo-b", "repo-c"],
  "properties": [
    { "property_name": "system_category", "value": "critical-trial" }
  ]
}
JSON
```

After setting the property, the next nightly drift run will
auto-stub `.compliance.yml` and the other scaffolding into the repo —
you don't have to commit the files by hand. See
[[Onboarding-a-Regulated-Repo]].

## Mirroring the property as a repo topic

Custom properties don't render on the repo home page; topics do. The
[`sync-property-topics.yml`](https://github.com/CCTC-team/.github/blob/main/.github/workflows/sync-property-topics.yml)
workflow mirrors `system_category` onto each repo as a topic pill so
the bucket is visible at a glance from the repo page itself.

Behaviour per repo:

- Property is `none` or unset → the workflow removes any managed
  topic (`critical-trial`, `trial-governance`, `personal-data`)
  left over from a previous value, and adds nothing.
- Property is set to any other value → the matching topic is added
  to the repo's topic list and any other managed topic is removed.

The set of "managed topics" is discovered at runtime from the property
schema's `allowed_values`, so editing the schema is the only place
the list needs to change.

Triggers:

1. **`push` on `main`** when the script or workflow itself changes.
2. **`schedule: cron "23 3 * * *"`** — daily drift correction, in
   case someone hand-edits a topic.
3. **`workflow_dispatch`** with an optional `repos` input — manual
   run against a subset.

The workflow runs under the `CCTC Property Sync` App, which holds
`Administration: read & write` (the only scope that permits
`PUT /repos/{owner}/{repo}/topics`) plus
`Custom properties: read`. See [[GitHub-Apps]].

Manual run:

```bash
gh workflow run sync-property-topics.yml                            # all repos
gh workflow run sync-property-topics.yml -f repos="repo-a repo-b"   # subset
```

Or locally (requires `gh` authenticated with the same permissions):

```bash
./scripts/sync-property-topics.sh                # all repos in $ORG
./scripts/sync-property-topics.sh repo-a repo-b  # specific repos
```

The script only touches managed topics — any other topics on the
repo (e.g. language tags, REDCap module markers) are preserved
exactly as set.

## Querying the current state

List every repo's property value:

```bash
gh api --paginate /orgs/CCTC-team/properties/values
```

Just the regulated ones (anything not `none`):

```bash
gh api --paginate /orgs/CCTC-team/properties/values \
  | jq -r '
      .[]
      | select(
          any(.properties[]?;
              .property_name == "system_category"
              and .value != null
              and .value != "none")
        )
      | .repository_name
    '
```

This is the same query the drift workflow uses internally — see
[`scripts/compliance-drift.sh`](https://github.com/CCTC-team/.github/blob/main/scripts/compliance-drift.sh).

## Permissions

Only **org admins** can change property values, by design. A non-admin
attempting `PATCH /orgs/.../properties/values` will get
`403 Resource not accessible by integration` (or `404` if the property
schema itself isn't visible to them).

The service Apps that read this property (Compliance Drift, Property
Sync) only need **read** on Custom Properties — they list values,
they don't mutate them. See [[GitHub-Apps]] for the per-App
permission grant.

## Changing or removing a value

To **change** a value, run the same `PATCH .../properties/values` call
with the new value. Setting it back to `none` effectively de-regulates
the repo:

- The nightly drift run will stop processing it (the filter excludes
  `none`).
- Both rulesets stop targeting it (the `repository_property` condition
  in each ruleset only matches the listed non-`none` values).
- The next `sync-property-topics.yml` run removes the managed topic
  pill from the repo home page.
- The `.compliance.yml` file is **not** deleted from the repo — the
  drift workflow does not remove files it once added. Clean it up by
  hand on a regular PR if you want.

There is no formal "un-regulate a repo" procedure. The expectation is
that this is a vanishingly rare action that always has a reason
written down somewhere out-of-band (an incident, a system retirement,
a re-scoping).
