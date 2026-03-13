# CLAUDE.md — Repository Guide

## Overview

This repository contains a **GitHub Actions CI/CD workflow** (`build.yml`) that
builds and packages a cross-platform desktop application called **"PDF a Excel"**
(PDF to Excel converter) for Windows, macOS, and Linux.

The application itself lives in a separate source repository. This repo holds
only the workflow definition that automates building distributable binaries on
GitHub's hosted runners.

---

## Repository Structure

```
.
└── build.yml          # GitHub Actions workflow — the only tracked file
```

| File | Purpose |
|------|---------|
| `build.yml` | CI workflow: installs Node 20 deps and runs electron-builder for each platform |

---

## Workflow: `build.yml`

### Trigger conditions

| Event | Detail |
|-------|--------|
| `push` | Any push to the `main` branch |
| `workflow_dispatch` | Manual trigger from the GitHub Actions UI |

### Jobs

All three jobs are independent and run in parallel.

#### `build-windows`
- Runner: `windows-latest`
- Build command: `npm run dist:win`
- Artifact: `dist/*.exe` → uploaded as `PDF-a-Excel-Windows`

#### `build-mac`
- Runner: `macos-latest`
- Build command: `npm run dist:mac`
- Artifact: `dist/*.dmg` → uploaded as `PDF-a-Excel-Mac`

#### `build-linux`
- Runner: `ubuntu-latest`
- Build command: `npm run dist:linux`
- Artifact: `dist/*.AppImage` → uploaded as `PDF-a-Excel-Linux`

### Common steps (all jobs)

1. `actions/checkout@v4` — checks out the source code
2. `actions/setup-node@v4` with **Node.js 20** — sets up the runtime
3. `npm install` — installs dependencies (including electron-builder)
4. Platform-specific `npm run dist:*` — packages the app via electron-builder
5. `actions/upload-artifact@v4` — stores the distributable as a workflow artifact

---

## Development Conventions

### Node.js version
Always use **Node.js 20** (LTS). Do not change the `node-version` field without
verifying compatibility with the project's `package.json` engines field.

### Action versions
Use pinned major versions (`@v4`) for all actions. Upgrade only intentionally
and test in a branch first.

### Branch strategy
- `main` — production branch; pushes here trigger builds automatically
- Feature or fix branches should target `main` via pull request
- Claude branches follow the pattern `claude/<short-description>-<session-id>`

### Artifact naming
Artifact names follow the convention `PDF-a-Excel-<Platform>`. Keep these
consistent — downstream scripts or release pipelines may depend on the exact
names.

### Language
Workflow step names are written in **Spanish** (matching the original author's
convention). Maintain this convention when adding new steps.

---

## Making Changes

### Adding a new build target or step

1. Add the new job or step to `build.yml` following the existing pattern.
2. Keep step names in Spanish.
3. Pin any new action to a `@v4` (or latest stable) major version tag.
4. Test the workflow by pushing to a feature branch and using
   `workflow_dispatch` (temporarily change `branches: [main]` to your branch,
   or use a separate test workflow).

### Changing the Node.js version

Update `node-version` in **all three jobs** at the same time to keep builds
consistent across platforms.

### Updating action versions

When bumping `actions/checkout`, `actions/setup-node`, or
`actions/upload-artifact`, update all occurrences in the file together.

---

## Key Constraints

- **Do not push directly to `main`** — changes should go through a PR.
- **Do not remove the `workflow_dispatch` trigger** — it is required for
  manual re-runs and debugging.
- **Artifact paths are platform-specific** — `.exe` (Windows), `.dmg` (macOS),
  `.AppImage` (Linux). Do not mix or generalize these globs without verifying
  electron-builder output.
- **No secrets are currently used** in this workflow. If signing keys or API
  tokens are added in the future, use GitHub Actions secrets and never hard-code
  credentials.

---

## Useful Commands (local development)

These commands assume the application source is checked out alongside this
workflow (or in the same repo in the future):

```bash
# Install dependencies
npm install

# Build for current platform only (faster for local testing)
npm run dist:win    # Windows
npm run dist:mac    # macOS
npm run dist:linux  # Linux

# Trigger a manual workflow run via GitHub CLI
gh workflow run build.yml
```

---

## Contact

Original author: jabrego1390 (`jabrego1390@gmail.com`)
