# cicd — Reusable GitHub Actions Workflows for Wails Apps

A standalone CI/CD repository containing reusable GitHub Actions workflows (`workflow_call`) for testing, versioning, packaging, and releasing **Go + Wails** desktop and Android applications.

## Available Workflows

### `.github/workflows/build-wails-release.yml`

Runs on `windows-latest` and performs the full build and release pipeline for **Go + Wails v2 + React** desktop applications (built for `Ke1ten/ksaewh`):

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

#### Inputs (`build-wails-release.yml`)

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

#### Outputs (`build-wails-release.yml`)

| Output | Description |
| --- | --- |
| `version` | Computed SemVer version (`X.Y.Z`) |
| `tag` | Computed git tag (`vX.Y.Z`) |
| `artifact_name` | Name of the uploaded workflow artifact |

---

### `.github/workflows/wails3-android-build.yml`

Runs on `ubuntu-latest` and builds Android APKs for **Go + Wails v3** mobile applications (built for `Ke1ten/skiapp`):

1. Sets up Go, Node.js, JDK 21, Android SDK (`platforms;android-36`, `build-tools;36.0.0`), Android NDK (`26.3.11579264`), and `wails3`.
2. Runs Go unit tests (`go test -v ./...`), generates Wails v3 TypeScript bindings, and builds the frontend bundle.
3. Generates the Android Go build overlay and cross-compiles `libwails.so` (`arm64-v8a`, or both `arm64-v8a` + `x86_64` when `arch: fat`).
4. Assembles a `debug` or `release` APK via Gradle (with optional keystore signing secrets) and uploads `<app_name>-android-<build_type>-apk` as a workflow artifact.

#### Inputs (`wails3-android-build.yml`)

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `app_name` | `string` | `app` | Application name for the output APK artifact |
| `go_version` | `string` | `1.26` | Go version |
| `node_version` | `string` | `22` | Node.js major version |
| `java_version` | `string` | `21` | JDK version for Gradle / AGP |
| `wails_version` | `string` | `v3.1.0` | Wails v3 CLI version |
| `android_api` | `string` | `36` | Android SDK compile platform API level |
| `build_tools_version` | `string` | `36.0.0` | Android SDK build-tools version |
| `ndk_version` | `string` | `26.3.11579264` | Android NDK version |
| `min_sdk` | `string` | `21` | Android minSdk for NDK clang target |
| `arch` | `string` | `arm64` | `arm64` (real devices) or `fat` (`arm64` + `x86_64`) |
| `build_type` | `string` | `debug` | Gradle build variant (`debug` or `release`) |
| `frontend_dir` | `string` | `frontend` | Relative path to frontend directory |
| `run_go_tests` | `boolean` | `true` | Run `go test -v ./...` before building |
| `retention_days` | `number` | `14` | Artifact retention period in days |

#### Caller Example (`skiapp/.github/workflows/android.yml`)

```yaml
name: Build Android APK

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:
    inputs:
      build_type:
        description: 'APK build variant'
        type: choice
        options: [debug, release]
        default: debug
      arch:
        description: 'Target architecture'
        type: choice
        options: [arm64, fat]
        default: arm64

jobs:
  android:
    uses: Ke1ten/cicd/.github/workflows/wails3-android-build.yml@main
    with:
      app_name: skiapp
      arch: ${{ inputs.arch || 'arm64' }}
      build_type: ${{ inputs.build_type || 'debug' }}
    secrets: inherit
```

## Setup on GitHub

> **Important (Personal GitHub Accounts):** GitHub Actions only allows cross-repository reusable workflows from a **Public** repository under a personal account (private cross-repo reusable workflows require a GitHub Organization). Because this repository contains no secrets, keep `Ke1ten/cicd` as a **Public** repository.
