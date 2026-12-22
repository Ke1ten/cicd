# cicd — Reusable GitHub Actions Workflows for Wails Apps

A standalone CI/CD repository containing reusable GitHub Actions workflows (`workflow_call`) for testing, versioning, packaging, and releasing **Go + Wails v2 + React** desktop applications (built for `Ke1ten/ksaewh`).

## Available Workflows

### `.github/workflows/build-wails-release.yml`

Runs on `windows-latest` and performs the full build and release pipeline:

1. **Automatic Semantic Versioning (`vX.Y.Z`)**
   - Reads the latest `v*.*.*` git tag from the caller repository (starts at `v0.1.0` if no tag exists yet).
   - When `bump_type` is `auto` (default), inspects commit messages since the previous tag:
     - `BREAKING CHANGE` or `<type>!:` → bumps **major** (`v1.0.0`)
     - `feat:` or `feat(scope):` → bumps **minor** (`v0.2.0`)
     - everything else (`fix:`, `chore:`, etc.) → bumps **patch** (`v0.1.1`)
   - Can also be overridden explicitly via `bump_type: patch | minor | major`.
2. **Quality Gates**
   - `go vet ./...`
   - `go test -v ./...`
   - `npm ci && npm run build` inside `frontend/` (TypeScript typecheck + Vite production bundle).
3. **Versioned Wails Build**
   - Injects the computed `X.Y.Z` into `wails.json` (`info.productVersion`) so the compiled Windows `.exe` carries embedded File Properties metadata.
   - Injects `vX.Y.Z` into Go via `-ldflags "-s -w -X main.AppVersion=vX.Y.Z"`.
4. **Release Packaging & Artifacts**
   - Packages `<app_name>.exe`, `.env.example`, `README.md`, and `VERSION.txt` into `<app_name>-vX.Y.Z-windows-amd64.zip`.
   - Also outputs standalone `<app_name>-vX.Y.Z-windows-amd64.exe` and `SHA256SUMS.txt`.
   - Uploads all release files as a **GitHub Actions Workflow Artifact** (retained for `artifact_retention_days`, default 30 days).
5. **Tagging & GitHub Release** *(when `create_release: true`)*
   - Pushes annotated git tag `vX.Y.Z` back to the caller repository.
   - Publishes a **GitHub Release** with auto-generated changelog notes and all packaged files attached.

## Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `app_name` | `string` | `ksaewh` | Binary and release package base name |
| `go_version_file` | `string` | `go.mod` | Path to `go.mod` for Go version resolution |
| `node_version` | `string` | `22` | Node.js major version |
| `wails_version` | `string` | `v2.17.4` | Wails CLI v2 version tag |
| `bump_type` | `string` | `auto` | `auto`, `patch`, `minor`, or `major` |
| `initial_version` | `string` | `0.1.0` | Starting version when no tags exist |
| `create_release` | `boolean` | `true` | Push git tag and create GitHub Release |
| `artifact_retention_days` | `number` | `30` | Artifact retention period in days |
| `git_object_format` | `string` | `sha256` | Caller repository Git hash algorithm (`sha256` or `sha1`) |

## Outputs

| Output | Description |
| --- | --- |
| `version` | Computed SemVer version (`X.Y.Z`) |
| `tag` | Computed git tag (`vX.Y.Z`) |
| `artifact_name` | Name of the uploaded workflow artifact |

## Caller Example (`ksaewh/.github/workflows/release.yml`)

```yaml
name: Build & Release

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:
    inputs:
      bump_type:
        description: "Version bump type"
        type: choice
        default: "auto"
        options: [auto, patch, minor, major]

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build-and-release:
    uses: Ke1ten/cicd/.github/workflows/build-wails-release.yml@main
    with:
      app_name: ksaewh
      bump_type: ${{ inputs.bump_type || 'auto' }}
      create_release: ${{ github.event_name != 'pull_request' }}
    permissions:
      contents: write
```

## Setup on GitHub

> **Important (Personal GitHub Accounts):** GitHub Actions only allows cross-repository reusable workflows from a **Public** repository under a personal account (private cross-repo reusable workflows require a GitHub Organization). Because this repository contains no secrets, create `Ke1ten/cicd` as a **Public** repository.

1. Create a new empty **Public** repository named `cicd` under `Ke1ten` on GitHub (`git@github.com:Ke1ten/cicd.git`).
2. Push this local `cicd` repository to GitHub:
   ```powershell
   cd cicd
   git remote add origin git@github.com:Ke1ten/cicd.git
   git push -u origin main
   ```
3. In `Ke1ten/ksaewh`, ensure **Settings → Actions → General → Workflow permissions** has **Read and write permissions** enabled (already requested via `permissions: contents: write` in the workflow).
4. Push a commit to `Ke1ten/ksaewh` `main` (or trigger **Actions → Build & Release → Run workflow**) to produce your first versioned release `v0.1.0`.
