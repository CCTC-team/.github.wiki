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

The two service Apps (Label Sync, Compliance Drift) only need **read**
on Custom Properties — they list values, they don't mutate them. The
Compliance Drift App's permission grant is `Organization → Custom
properties: read` and nothing broader.

## Changing or removing a value

To **change** a value, run the same `PATCH .../properties/values` call
with the new value. Setting it back to `none` effectively de-regulates
the repo:

- The nightly drift run will stop processing it (the filter excludes
  `none`).
- Both rulesets stop targeting it (the `repository_property` condition
  in each ruleset only matches the listed non-`none` values).
- The `.compliance.yml` file is **not** deleted from the repo — the
  drift workflow does not remove files it once added. Clean it up by
  hand on a regular PR if you want.

There is no formal "un-regulate a repo" procedure. The expectation is
that this is a vanishingly rare action that always has a reason
written down somewhere out-of-band (an incident, a system retirement,
a re-scoping).
