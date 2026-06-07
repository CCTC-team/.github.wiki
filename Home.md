# CCTC-team `.github` — Wiki

This wiki documents the **public** [`.github`](https://github.com/CCTC-team/.github)
repository for the **CCTC-team** GitHub organisation. The repo holds **only the
org-wide community-health defaults** — issue/PR templates, `SECURITY.md`, and the
organisation profile README.

A repository named exactly `.github` is the only mechanism GitHub uses to
propagate community-health defaults to every repo in the org (public **and**
private) that does not define its own. A private `.github` would not propagate to
public repos, so this repo is deliberately **public** and deliberately minimal.

See [[Community-Health-Files]] for the inheritance rules in detail.

## Where the regulated machinery lives

The regulatory compliance framework, the regulated-lifecycle board enforcement
engine, the branch-protection rulesets, the release governance, the label sync,
and the rationale docs were **split out** into the **private**
[`CCTC-team/compliance-engine`](https://github.com/CCTC-team/compliance-engine)
repository (org members only). Its documentation lives in the
[`compliance-engine` wiki](https://github.com/CCTC-team/compliance-engine/wiki).
None of that is in this public repo or wiki.
