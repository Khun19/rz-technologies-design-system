# RZ Technologies Design System

The **RZ Technologies Design System** is the shared design foundation for products across the RZ Technologies ecosystem. It centralizes design tokens, visual foundations, reusable UI components, styles, and implementation guidance so RZ products can maintain a consistent and accessible experience.

The **Universal ZIP-to-APK Builder** is an intended first consumer/integration. This repository is not Builder-only: shared foundations belong here, while Builder-specific workflows, application logic, and product-only components remain in the Builder repository.

## Project status

This repository is being stabilized before product integrations. Do not treat a successful Design System CI run as evidence that a consuming product integration or Android APK acceptance has passed.

- Source of truth for design tokens: `artifacts/rz-builder-design-system/tokens.json`
- Token generation and contrast checks: `artifacts/rz-builder-design-system/scripts/`
- Shared component source: `artifacts/rz-builder-design-system/src/components/ui/`
- Design System guidance: `artifacts/rz-builder-design-system/docs/`
- Workspace package manager: pnpm, with `pnpm-lock.yaml` committed
- CI: GitHub Actions, using the same frozen-lockfile install and repository scripts developers should use

> The existing `rz-builder-design-system` artifact directory and internal workspace package names are retained during this stabilization phase. They are implementation identifiers, not the scope or master-brand name of this repository. A later, separately reviewed migration may rename them.

## Repository map

| Path | Purpose |
| --- | --- |
| `artifacts/rz-builder-design-system/` | Current Design System app, tokens, shared components, styles, and docs |
| `artifacts/mockup-sandbox/` | Separate component/mockup preview workspace |
| `artifacts/api-server/` | Workspace API service; retain only while it remains required by the project |
| `lib/` | Shared workspace libraries and API/schema packages |
| `scripts/` | Workspace tooling |
| `.github/workflows/` | CI checks and build validation |
| `.agents/memory/` | Durable project identity and handoff notes for continuing work |

## Prerequisites

- Linux x64 with glibc (the currently supported local build environment)
- Node.js 22
- pnpm 10
- Git

The workspace dependency overrides intentionally omit several native optional packages for other operating systems and architectures. On macOS, Windows, Linux ARM64, or musl-based Linux, use a supported `linux/amd64` container or WSL2 on an x64 Windows host rather than assuming native installation/build support.

Use pnpm rather than npm or Yarn. Install from the committed lockfile:

```sh
pnpm install --frozen-lockfile
```

## Validate locally

The current workspace CI runs these checks from the repository root:

```sh
pnpm --filter @workspace/rz-builder-design-system run test:tokens
PORT=20455 BASE_PATH=/rz-builder-design-system/ pnpm run typecheck
PORT=20455 BASE_PATH=/rz-builder-design-system/ pnpm run build
```

The current Design System Vite configuration requires `PORT` and `BASE_PATH`. For a local development session, set both explicitly, for example:

```sh
PORT=20455 BASE_PATH=/rz-builder-design-system/ pnpm --filter @workspace/rz-builder-design-system run dev
```

## Design principles

1. **Tokens first.** Update `tokens.json`; generated CSS and TypeScript token outputs are derived artifacts.
2. **Reusable foundations.** Shared components should consume tokens and avoid product-specific build logic.
3. **Accessibility is a release gate.** Check contrast and keyboard/focus behavior; do not rely on visual appearance alone.
4. **Evidence over assumptions.** Record exact CI results and commit SHA. A local edit or queued workflow is not a passing check.
5. **Separate integration gates.** Design System CI, each consuming product's integration tests, APK build/provenance validation, emulator testing, and physical-device acceptance are distinct outcomes.

## Product integration boundary

RZ products may consume a versioned Design System package or a deliberately documented export contract after this repository is stable. Keep product-specific build logic and application behavior in their respective product repositories. Do not couple repositories through copied generated files, implicit branch references, or shared secrets. Each integration must specify the version/commit, exported tokens/components, compatibility expectations, and a test proving that the consuming product revision uses the intended Design System revision.

## Development workflow

Follow [the project workflow and handoff policy](docs/DEVELOPMENT-WORKFLOW.md). Work on a focused branch, open a pull request, inspect the changed-file diff and required checks, and merge only after the evidence gate passes. Do not push directly to `main` for ordinary implementation work.

## License and package publishing

The repository uses the MIT License. The root `LICENSE` file contains the standard MIT grant and the approved `Copyright (c) 2027 RZ Technologies` notice; the root package metadata declares `MIT`. Package publishing remains gated on exact-head CI, independent review, and the remaining release checks.
