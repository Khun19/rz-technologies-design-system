# Project status and handoff

Updated: 2027-01-01 (UTC)
Repository: `Khun19/rz-technologies-design-system`
Master brand: `RZ Technologies`
Product strategy umbrella: `RZ Digital Ecosystem`
Repository role: shared Design System foundation for RZ products
Default branch: `main`
Baseline main SHA (historical): `e259cbf53054c06bdc774c4e2f4a41697ca066e7`
Working branch: verify the exact name from live PR metadata.
PR: [#2 — remove retired platform integration and establish workflow](https://github.com/Khun19/rz-technologies-design-system/pull/2)

> This document is a handoff snapshot, not a live status dashboard. Recorded SHAs and run IDs below are historical evidence. Always use the current PR metadata and linked GitHub Actions runs to establish the current head and exact-head CI result.

## Current objective

Stabilize the shared RZ Technologies Design System repository and establish a repository-owned development workflow. The scope is shared across RZ products; the Universal ZIP-to-APK Builder is an intended first consumer, not the exclusive product scope.

## Changes represented by this branch

- Removed root connector SDK dependency and Vite plugins from workspace manifests.
- Removed conditional platform plugin loading from both Vite configs.
- Removed platform metadata files from repository root and artifact workspaces.
- Removed platform package entries from `pnpm-lock.yaml`.
- Removed related package catalogs and exceptions from `pnpm-workspace.yaml`.
- Replaced the generated npm/webpack workflow with pnpm frozen-lockfile install, token contrast, typecheck, and workspace build checks.
- Added the root README and `docs/DEVELOPMENT-WORKFLOW.md`.
- Updated repository and preview metadata to identify RZ Technologies as the master brand and this repository as a shared Design System.
- Preserved RZ Builder as a distinct product identity and intended first consumer; the existing artifact directory and internal workspace package names remain unchanged.

## Validation evidence — historical snapshots

- **PASS — previously verified PR head**: [run 53060796490](https://github.com/Khun19/rz-technologies-design-system/actions/runs/53060796490), event `pull_request`, attempt 1, tested SHA `2efc8ff8daa3c458e4418709995e0dc53ef1dbc0`. The run completed successfully; retired-platform scan, pnpm setup, Node.js setup, frozen-lockfile install, token contrast, workspace typecheck, workspace build, and cleanup passed.
- Earlier successful runs 53060659449 (SHA `f683e11ea762887d5d267fe21161243e7bf4f25f`) and 40464895986 (SHA `5d5ca327c7955735789e43478a92f36e58673678`) are **historical only** and are not evidence for any later PR head.
- Runs 53059969634, 53060075801, 53060154838, 53060208583, and 53060440233 failed at the retired-platform-reference scan. **Root cause CONFIRMED** from run 53060440233 / job 164303874001 logs: the scan matched the retired platform term embedded in this handoff's literal working-branch name at the former lines 10 and 34. This was a documentation false positive, not an application dependency or runtime reference. The literal branch name was removed from tracked documentation.
- **Current-head CI**: determine from live PR #2 head SHA and the associated Actions run; do not infer from the historical run IDs above.

## External settings and review state (snapshot; recheck live)

- GitHub repository Website field: API metadata returned an empty string at the last check; no preview URL is claimed as configured.
- Account-level OAuth/app authorization: **PENDING / NOT VERIFIED**. Repository file commits cannot establish or revoke account-level authorization; the account owner must inspect GitHub Settings → Applications → Authorized OAuth Apps, Authorized GitHub Apps, and Installed GitHub Apps.
- Independent human review: **PENDING**. An AI-authored technical review and automated CodeRabbit review are not substitutes for an independent human reviewer.
- PR #2 must remain **OPEN / DRAFT** until the external authorization review, independent review, and exact-head CI requirements are satisfied.
- Merge: **NOT RUN**.

## License and publishing gate

- **CONFIRMED** — repository owner approved MIT as the repository license and approved the copyright notice `Copyright (c) 2027 RZ Technologies`.
- **ADDED / VERIFIED** — root `LICENSE` contains the standard MIT License text and the approved copyright notice. Root `package.json` continues to declare `MIT`.
- Package publishing is still gated on successful exact-head CI, independent review, and completion of the remaining repository/release checks.

## Remaining gates

1. **PENDING — account security review:** owner to inspect GitHub account app/OAuth authorizations; no revocation should be performed without identifying an app as unnecessary.
2. **PENDING — independent human review:** request and receive a review from an appropriate independent maintainer.
3. **PENDING — exact-head CI:** verify successful required checks against the live PR head SHA after the latest changes.
4. **NOT RUN — consumer integration/release:** define and validate the package/export contract in the Builder repository; package publication, APK provenance, emulator, and physical-device acceptance remain separate future gates.

## Integration boundary

Design System CI success does not establish consuming-product integration success. Each later integration must pin the exact Design System version/commit and independently validate the consumer's CI, package use, and product-specific acceptance gates.
