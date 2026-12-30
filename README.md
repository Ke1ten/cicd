# cicd — Reusable GitHub Actions Workflows for Desktop & Android Apps

A standalone CI/CD repository containing reusable GitHub Actions workflows (`workflow_call`) for testing, versioning, packaging, and releasing **Go + Wails** and **native Kotlin / Gradle Android** applications.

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

Runs on `ubuntu-latest` and performs the full build, packaging, and release pipeline for **Go + Wails v3** Android applications (built for `Ke1ten/skiapp`):

1. **Automatic Semantic Versioning (`vX.Y.Z`) & Android `versionCode`**
   - Reads the latest `v*.*.*` git tag from the caller repository (starts at `v0.1.0` if no tag exists yet).
   - Auto-bumps `major` / `minor` / `patch` from conventional commits (or explicit `bump_type`).
   - Computes monotonic Android `versionCode` (`major*10000 + minor*100 + patch`) and injects both `versionCode` and `versionName` into `build/android/app/build.gradle` and `build/config.yml`.
2. **Quality Gates & Wails v3 Build**
   - Installs `wails3` (`purego`, no GTK4 headers required), generates TypeScript bindings, builds frontend (`npm ci && npm run build`), and runs `go test -v ./internal/...`.
   - Generates the Android Go overlay, cross-compiles `libwails.so` (`arm64-v8a`, or `arm64-v8a` + `x86_64` when `arch: fat`), and assembles the APK via Gradle.
3. **Release Packaging & Artifacts**
   - Packages `<app_name>-vX.Y.Z-android-<arch>.apk`, `<app_name>-vX.Y.Z-android-<arch>.zip` (with `README.md` and `VERSION.txt`), and `SHA256SUMS.txt`.
   - Uploads all release files as a **GitHub Actions Workflow Artifact** (retained for `artifact_retention_days`, default 30 days).
4. **Tagging & GitHub Release** *(when `create_release: true`)*
   - Pushes annotated git tag `vX.Y.Z` to the caller repository and publishes a **GitHub Release** with auto-generated release notes and attached `.apk`, `.zip`, and `SHA256SUMS.txt`.

#### Inputs (`wails3-android-build.yml`)

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `app_name` | `string` | `app` | Application name for the output APK and release package |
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
| `run_go_tests` | `boolean` | `true` | Run Go unit tests before building |
| `go_test_packages` | `string` | `./internal/...` | Go package pattern for unit tests |
| `bump_type` | `string` | `auto` | `auto`, `patch`, `minor`, or `major` |
| `initial_version` | `string` | `0.1.0` | Starting version when no tags exist |
| `create_release` | `boolean` | `true` | Push git tag and create GitHub Release |
| `artifact_retention_days` | `number` | `30` | Artifact retention period in days |

#### Outputs (`wails3-android-build.yml`)

| Output | Description |
| --- | --- |
| `version` | Computed SemVer version (`X.Y.Z`) |
| `tag` | Computed git tag (`vX.Y.Z`) |
| `artifact_name` | Name of the uploaded workflow artifact |

#### Caller Example (`skiapp/.github/workflows/android.yml`)

```yaml
name: Build & Release Android APK

on:
  push:
    branches: [main]
    paths-ignore: ["README.md", "docs/**"]
  pull_request:
    branches: [main]
  workflow_dispatch:
    inputs:
      bump_type:
        description: "Semantic version bump type"
        type: choice
        default: "auto"
        options: [auto, patch, minor, major]
      create_release:
        description: "Push git tag and publish GitHub Release"
        type: boolean
        default: true

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build-and-release:
    uses: Ke1ten/cicd/.github/workflows/wails3-android-build.yml@main
    with:
      app_name: skiapp
      bump_type: ${{ inputs.bump_type || 'auto' }}
      initial_version: "0.1.0"
      create_release: ${{ github.event_name == 'workflow_dispatch' && inputs.create_release || github.event_name == 'push' }}
    permissions:
      contents: write
    secrets: inherit
```

---

### `.github/workflows/android-gradle-build.yml`

Runs on `ubuntu-latest` and performs the full build, quality-gate, signing, packaging, and release pipeline for **native Kotlin / Jetpack Compose / Gradle** Android applications (built for `Ke1ten/LevelUp`):

1. **Automatic Semantic Versioning (`vX.Y.Z`) & Android `versionCode`**
   - Reads the latest `v*.*.*` git tag from the caller repository (starts at `v0.1.0` if no tag exists yet).
   - Auto-bumps `major` / `minor` / `patch` from conventional commits (or explicit `bump_type`).
   - Computes monotonic Android `versionCode` (`major*10000 + minor*100 + patch`) and passes `ANDROID_VERSION_CODE` and `ANDROID_VERSION_NAME` into Gradle.
2. **Quality Gates & Signed APK Build**
   - Sets up Temurin JDK (`21` by default), Gradle (`8.11.1` by default via `gradle/actions/setup-gradle@v4`), and Android SDK platform/build-tools (`API 36` by default).
   - Runs JVM unit tests (`:<app_module>:testDebugUnitTest`) and Android Lint (`:<app_module>:lintDebug`).
   - Decodes optional `ANDROID_KEYSTORE_*` secrets for persistent APK signing across updates and assembles the APK (`assembleRelease` or `assembleDebug`).
3. **Release Packaging & Artifacts**
   - Packages `<app_name>-vX.Y.Z-android.apk`, `<app_name>-vX.Y.Z-android.zip` (with `README.md` and `VERSION.txt`), and `SHA256SUMS.txt`.
   - Uploads all release files as a **GitHub Actions Workflow Artifact** (retained for `artifact_retention_days`, default 30 days).
4. **Tagging & GitHub Release** *(when `create_release: true`)*
   - Pushes annotated git tag `vX.Y.Z` to the caller repository and publishes a **GitHub Release** with categorized changelog notes and attached `.apk`, `.zip`, and `SHA256SUMS.txt`.

#### Inputs (`android-gradle-build.yml`)

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `app_name` | `string` | `app` | Application name for the output APK and release package |
| `app_module` | `string` | `app` | Gradle Android application module name |
| `java_version` | `string` | `21` | JDK version for Gradle / AGP |
| `gradle_version` | `string` | `8.11.1` | Gradle version provisioned via `setup-gradle` |
| `android_api` | `string` | `36` | Android SDK compile platform API level |
| `build_tools_version` | `string` | `36.0.0` | Android SDK build-tools version |
| `build_type` | `string` | `release` | Gradle build variant (`debug` or `release`) |
| `run_unit_tests` | `boolean` | `true` | Run `:<app_module>:testDebugUnitTest` |
| `run_lint` | `boolean` | `true` | Run `:<app_module>:lintDebug` |
| `bump_type` | `string` | `auto` | `auto`, `patch`, `minor`, or `major` |
| `initial_version` | `string` | `0.1.0` | Starting version when no tags exist |
| `create_release` | `boolean` | `true` | Push git tag and create GitHub Release |
| `artifact_retention_days` | `number` | `30` | Artifact retention period in days |

#### Secrets (`android-gradle-build.yml`)

| Secret | Required | Description |
| --- | --- | --- |
| `ANDROID_KEYSTORE_BASE64` | Optional | Base64-encoded PKCS#12 / JKS release keystore |
| `ANDROID_KEYSTORE_PASSWORD` | Optional | Keystore password |
| `ANDROID_KEY_ALIAS` | Optional | Signing key alias |
| `ANDROID_KEY_PASSWORD` | Optional | Signing key password |

#### Outputs (`android-gradle-build.yml`)

| Output | Description |
| --- | --- |
| `version` | Computed SemVer version (`X.Y.Z`) |
| `version_code` | Computed monotonic Android `versionCode` |
| `tag` | Computed git tag (`vX.Y.Z`) |
| `artifact_name` | Name of the uploaded workflow artifact |

#### Caller Example (`LevelUp/.github/workflows/android.yml`)

```yaml
name: Build & Release Android APK

on:
  push:
    branches: [main]
    paths-ignore: ["README.md", "docs/**"]
  pull_request:
    branches: [main]
  workflow_dispatch:
    inputs:
      bump_type:
        description: "Semantic version bump type"
        type: choice
        default: "auto"
        options: [auto, patch, minor, major]
      create_release:
        description: "Push git tag and publish GitHub Release"
        type: boolean
        default: true

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build-and-release:
    uses: Ke1ten/cicd/.github/workflows/android-gradle-build.yml@main
    with:
      app_name: LevelUp
      app_module: app
      build_type: release
      bump_type: ${{ inputs.bump_type || 'auto' }}
      initial_version: "0.1.0"
      create_release: ${{ (github.event_name == 'workflow_dispatch' && inputs.create_release) || github.event_name == 'push' }}
    permissions:
      contents: write
    secrets: inherit
```

## Setup on GitHub

> **Important (Personal GitHub Accounts):** GitHub Actions only allows cross-repository reusable workflows from a **Public** repository under a personal account (private cross-repo reusable workflows require a GitHub Organization). Because this repository contains no secrets, keep `Ke1ten/cicd` as a **Public** repository.
