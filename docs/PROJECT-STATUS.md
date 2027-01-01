# Project status and handoff

Updated: 2027-01-01 (UTC)
Repository: `Khun19/rz-technologies-design-system`
Master brand: `RZ Technologies`
Product strategy umbrella: `RZ Digital Ecosystem`
Repository role: shared Design System foundation for RZ products
Default branch: `main`
Baseline main SHA: `e259cbf53054c06bdc774c4e2f4a41697ca066e7`
Working branch: `chore/remove-replit-and-document-workflow-20261027`
PR: [#2 — remove retired platform integration and establish workflow](https://github.com/Khun19/rz-technologies-design-system/pull/2)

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
- Updated the root README to identify RZ Technologies as the master brand and describe this repository as a shared Design System.
- Kept existing `artifacts/rz-builder-design-system/` paths and internal workspace package names unchanged to avoid mixing a broad internal rename into stabilization.

## Current evidence

- Latest verified CI run available at this handoff: [run 40464895986](https://github.com/Khun19/rz-technologies-design-system/actions/runs/40464895986).
- Run event: `pull_request`; branch: `chore/remove-replit-and-document-workflow-20261027`.
- Exact tested head SHA: `5d5ca327c7955735789e43478a92f36e58673678`.
- Run conclusion: **SUCCESS**; the single `build` job completed successfully.
- Steps passed: retired-platform reference scan, pnpm setup, Node setup, frozen-lockfile install, token contrast, workspace typecheck, workspace build.
- This CI evidence predates the documentation-only commits now being added. It does **not** validate the new documentation head; a fresh exact-head CI result is required.
- Product integration, package publication, APK provenance, emulator testing, and physical-device acceptance: **NOT RUN**.

## External settings and review state (last checked 2027-01-01)

- GitHub repository Website field: API metadata currently returns an empty string. The earlier PR description claiming that an external preview URL remains configured is stale and should not be relied on.
- Account-level OAuth/app authorization: **NOT VERIFIED**. Repository file commits cannot establish or revoke account-level authorization; review this in the relevant GitHub account settings.
- PR #2: **OPEN / DRAFT**. No review submissions were returned by the GitHub reviews endpoint at the time of this check.
- Merge: **NOT RUN**. Keep the PR in draft until the remaining external authorization review, independent review, and exact-head CI requirements are satisfied.

## License and publishing gate

The root `package.json` declares `MIT`, but there is no root `LICENSE` file and GitHub repository metadata reports `license: null`. This is an unresolved metadata/legal-documentation mismatch. Confirm the intended license with the repository owner before adding license text. Do not publish reusable packages until the intended license and corresponding root license file are resolved.

## Next actions

1. Confirm whether MIT is the intended repository license; only then add the matching root `LICENSE` file and reconcile package/repository metadata.
2. Complete the account-level OAuth/app authorization review outside repository commits.
3. Obtain an independent PR review and retain draft status until review and CI gates are satisfied.
4. Run and verify Design System CI against the latest PR head SHA.
5. Reconcile PR #3's dependency update against the stabilized workflow only after PR #2's branch and CI state are settled.

## Integration boundary

Design System CI success does not establish consuming-product integration success. Each later integration must pin the exact Design System version/commit and independently validate the consumer's CI, package use, and product-specific acceptance gates.
