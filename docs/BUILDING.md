# Building Voxel

Everything here works from a fresh clone with no extra configuration. Release
signing is the only part that needs secrets, and it degrades safely: without
them the build still runs (it just comes out unsigned).

## Contents

- [Prerequisites](#prerequisites)
- [Repository layout](#repository-layout)
- [Android](#android)
- [Release signing](#release-signing)
  - [Local builds](#local-builds)
  - [CI builds](#ci-builds)
  - [The unsigned-APK trap](#the-unsigned-apk-trap)
- [Web](#web)
- [CI overview](#ci-overview)
- [Troubleshooting](#troubleshooting)

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| JDK | 17 (Eclipse Temurin 17 recommended) | `java -version` to check |
| Android SDK | `compileSdk = 37`, `targetSdk = 36`, `minSdk = 26` | Android Studio installs this for you |
| Android NDK + CMake | CMake 3.22.1+ | Native DSP code under `app/src/main/cpp` |
| Node.js | 22+ | Web player only |
| pnpm | via corepack | Nothing to install globally |

The Android SDK is found through `ANDROID_HOME` or a gitignored
`local.properties` (`sdk.dir=...`) — Android Studio writes the latter
automatically. If you build from the command line on a machine that has never
opened Android Studio, set `ANDROID_HOME` first.

## Repository layout

| Path | What it is |
|---|---|
| `app/` | The Android application (Kotlin, Jetpack Compose) |
| `shared/`, `sharedUi/` | Shared Kotlin multiplatform modules |
| `native/` | C/C++ audio analysis and rendering code |
| `web/` | The web player (`web/app`), browser extension (`web/extension`) and shared TS (`web/shared`) — see [`web/README.md`](../web/README.md) |
| `keystore.properties.example` | Template for local release signing |
| `docs/` | Project documentation (this file, `RELEASE.md`, …) |
| `.github/workflows/` | CI: `check.yml`, `android.yml`, `web.yml` |

## Android

All Gradle commands run from the repository root.

**Debug build** (no configuration needed, installs side by side with release):

```bash
./gradlew assembleDevDebug        # macOS / Linux
.\gradlew.bat assembleDevDebug    # Windows
```

**Tests:**

```bash
./gradlew testDevDebugUnitTest
```

**Release build:**

```bash
./gradlew assembleProdRelease
```

Output lands in `app/build/outputs/apk/prod/release/`. ABI splits are enabled:
one universal APK plus one per ABI (`armeabi-v7a`, `arm64-v8a`, `x86_64`).

## Release signing

A release APK **must** be signed to install. Two ways to provide the key; both
produce the same result.

### Local builds

1. Create the keystore once (keep it and the passwords safe — see the warning
   below):

   ```bash
   keytool -genkey -v -keystore voxel-release.jks \
       -keyalg RSA -keysize 2048 -validity 10000 -alias voxel
   ```

2. Copy `keystore.properties.example` to `keystore.properties` and fill in the
   passwords. Both `keystore.properties` and `*.jks` are gitignored — they can
   never be committed.

3. Build: `./gradlew assembleProdRelease`. Gradle picks the key up
   automatically; the APK comes out signed.

> [!WARNING]
> **Never regenerate the keystore once a build has shipped.** Android only
> accepts an update if it is signed with the same key as the installed app.
> Losing the key (or creating a new one) means every existing install must be
> uninstalled before the next version can be installed — and uninstalling
> removes the local library and downloads. Back the `.jks` and the passwords up
> somewhere safe.

### CI builds

The `Android Release APK` workflow (`.github/workflows/android.yml`) signs with
four repository secrets:

| Secret | Value |
|---|---|
| `KEYSTORE_BASE64` | The `.jks` file, base64-encoded |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias (`voxel`) |
| `KEY_PASSWORD` | Key password |

Setting them (uses the [GitHub CLI](https://cli.github.com/)):

```bash
# base64, one line, no wrapping:
#   Linux:   base64 -w0 voxel-release.jks
#   macOS:   base64 -i voxel-release.jks
#   Windows: [Convert]::ToBase64String([IO.File]::ReadAllBytes("voxel-release.jks"))
gh secret set KEYSTORE_BASE64 --body "<base64 output>"
gh secret set KEYSTORE_PASSWORD --body "<password>"
gh secret set KEY_ALIAS --body "voxel"
gh secret set KEY_PASSWORD --body "<password>"
```

When `KEYSTORE_BASE64` is set the workflow decodes it to `voxel-release.jks`,
writes `keystore.properties`, and the APK comes out signed. When it is absent,
the workflow skips signing entirely rather than failing — the APK is then
**unsigned** (see below).

Optional secrets:

| Secret | Effect when unset |
|---|---|
| `LASTFM_API_KEY` / `LASTFM_SECRET` | Last.fm scrobbling keys are empty strings; everything else works |
| `DEBUG_KEYSTORE_BASE64` | CI dev APKs are signed with a throwaway key instead of one that installs over your local dev build |

### The unsigned-APK trap

**Symptom:** the device refuses to install the APK with a confusing error —
often reported as *"the package name appears to be invalid"* or "App not
installed". The build itself succeeded and CI is green, which makes this hard
to spot.

**Cause:** no signing key was available, so Gradle fell back to
`app-prod-release-unsigned.apk`. Android cannot install an unsigned APK, ever.

**How to check:** look at the CI log for the release build — a *signed* build
runs these tasks:

```
> Task :app:validateSigningProdRelease
> Task :app:writeProdReleaseSigningConfigVersions
```

An unsigned build skips them, and the artifact contains a file with
`-unsigned` in its name.

**Fix:** set the four `KEYSTORE_*` secrets (see above) and re-run the
workflow. For local builds, add `keystore.properties` + the `.jks`.

## Web

```bash
corepack pnpm --dir web install     # once
corepack pnpm --dir web dev         # site on http://localhost:5173
```

The port is pinned (`strictPort`) because the browser extension trusts exactly
`http://localhost:5173` in development.

Other useful commands (run from `web/`):

```bash
pnpm typecheck          # typecheck app + extension + shared
pnpm test               # unit tests for all three
pnpm build:site         # package the extension zips, then build the site
pnpm dev:ext            # run the extension in Chrome (watch mode)
pnpm dev:ext:firefox    # …in Firefox
```

Deployment (Voxel web is hosted on Vercel): project settings are Root Directory
`web`, Build Command `pnpm build:site`, Output Directory `app/dist`, Framework
Preset `other`. The SPA rewrite and cache headers live in
[`web/vercel.json`](../web/vercel.json); build-time site configuration is in
`web/app/.env` (`VITE_*` variables, see `web/app/src/config.ts`).

The extension only answers pages on origins listed in
`web/extension/site.config.ts` (`voxel.va9.me`, the Vercel deployment alias,
and `localhost:5173` outside store builds). Override with
`VOXEL_SITE_ORIGINS` (comma-separated) if you deploy somewhere else.

## CI overview

| Workflow | Trigger | What it does |
|---|---|---|
| `check.yml` (Check) | every push + PR | Unit tests, dev debug APK, test reports on failure |
| `android.yml` (Android Release APK) | every push to `main` | Signed prod release APKs → artifact `voxel-prod-release-signed` |
| `web.yml` (Web) | pushes/PRs touching `web/**` | Typecheck, test, `build:site` |
| `close-issue.yml` | issue comments | `/close` from the maintainer closes the issue |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Install fails: "package name appears to be invalid" / "App not installed" | APK is unsigned | [The unsigned-APK trap](#the-unsigned-apk-trap) |
| Build fails at `validateSigningRelease` with a keystore error | `keystore.properties` names a keystore that is missing or corrupt | Re-create `keystore.properties` from the example; make sure the `.jks` exists and passwords match |
| "SDK location not found" | No Android SDK configured | Open the project in Android Studio once, or set `ANDROID_HOME` |
| Extension not detected on the site | Page origin not trusted, or extension not reloaded | Check `SITE_ORIGINS` in `web/extension/site.config.ts`; reload the extension after a rebuild |
| Extension dev build can't connect | Site not on port 5173 | The dev server pins port 5173 (`strictPort`) |
| Last.fm scrobbling dead in CI builds | `LASTFM_*` secrets not set | Optional — set them if you want scrobbling in release builds |
| Native build fails on CMake | NDK/CMake missing | Install via SDK Manager (`sdkmanager`; CMake 3.22.1+) |
