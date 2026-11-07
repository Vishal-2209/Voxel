# Cutting a Voxel Release

This document describes the exact steps to cut a production release of Voxel.

## Version Bump

Voxel uses two version fields in `build.gradle.kts` (root):

```kotlin
extra["voxelVersionCode"] = 1          // integer, monotonic
extra["voxelVersionName"] = "1.0.0"    // semantic "major.minor.patch"
extra["voxelBetaSuffix"] = ""          // blank for releases; "betaN" for test builds
```

**Release checklist:**
- [ ] `voxelBetaSuffix = ""` (blank)
- [ ] `voxelVersionName` set to the version you are releasing (e.g., `1.0.0`)
- [ ] `voxelVersionCode` incremented by 1 from the previous release
- [ ] Commit: `chore: release v1.0.0`

## CI Artifact Contract

The `Android Release APK` workflow (`.github/workflows/android.yml`) runs on every push to `main`. It:
1. Decodes `KEYSTORE_BASE64` → `voxel-release.jks`
2. Writes `keystore.properties` from the four `KEYSTORE_*` secrets
3. Runs `./gradlew assembleProdRelease`
4. Uploads **all** `app/build/outputs/apk/prod/release/*.apk` as artifact `voxel-prod-release-signed`

The artifact contains both the universal APK and per-ABI splits (4 ABIs × 2 = 8 files). The APKs use **APK Signature Scheme v2/v3** — no `META-INF/*.RSA` entries appear, the signature block lives in the APK container itself.

**Asset naming on GitHub Releases must follow:**
```
Voxel-v<version>.apk                      (universal)
Voxel-v<version>_<abi>.apk                (splits, e.g. arm64-v8a)
```

This exact pattern is hard-coded in `app/build.gradle.kts` (`UPDATE_APK_PREFIX = "Voxel-"`) and matched by `AppUpdateChecker.apkAssetUrl()`. Changing it breaks in-app updates.

## Tag → Release Flow

1. **Push the version bump commit to `main`**  
   CI builds the signed APKs and uploads the artifact.

2. **Download the artifact** (from the workflow run on that commit):
   ```bash
   gh run download <run-id> --repo Vishal-2209/Voxel --name voxel-prod-release-signed --dir ./dist
   ```

3. **Rename files to the release pattern** (CI outputs `app-prod-*-release.apk`):
   ```bash
   cd dist
   for f in *.apk; do
     # app-prod-universal-release.apk       -> Voxel-v1.0.0.apk
     # app-prod-arm64-v8a-release.apk       -> Voxel-v1.0.0_arm64-v8a.apk
     mv "$f" "$(echo "$f" | sed 's/^app-prod-/Voxel-v1.0.0_/; s/-release$//; s/^Voxel-v1.0.0_universal$/Voxel-v1.0.0/')"
   done
   ```

4. **Create the annotated tag and push:**
   ```bash
   git tag -a v1.0.0 -m "Voxel v1.0.0"
   git push origin v1.0.0
   ```

5. **Create the GitHub Release with all APKs:**
   ```bash
   gh release create v1.0.0 dist/*.apk \
       --title "Voxel v1.0.0" \
       --notes-file RELEASE_NOTES.md \
       --repo Vishal-2209/Voxel
   ```

   `RELEASE_NOTES.md` should include:
   - User-facing changes
   - APK list with architecture guide (universal first, then per-ABI)
   - Link to `docs/BUILDING.md` for verification steps

6. **Verify the release works:**
   - Install the universal APK on a test device
   - Open the app → Settings → About → "Check for updates" finds the new version
   - Web player download button (`androidAppUrl`) resolves to the release page

## Extension Release (optional, separate)

The browser extension is built and published from the `web/` workspace:
```bash
cd web
pnpm package         # produces zips in web/app/public/downloads/
# zips are then uploaded to the site via the publish script
```

Extension updates are independent of Android releases.

## Secrets Required for CI Release Builds

| Secret | Description |
|---|---|
| `KEYSTORE_BASE64` | `base64 -w0 voxel-release.jks` (Linux) / `base64 -i voxel-release.jks` (macOS) |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | `voxel` |
| `KEY_PASSWORD` | Key password |
| `LASTFM_API_KEY` / `LASTFM_SECRET` | Optional — scrobbling only |

Without `KEYSTORE_BASE64` the workflow skips signing and produces **unsigned** APKs (named `*-unsigned.apk`). Android will refuse to install them with *"package name appears to be invalid"*. Check the CI log for `validateSigningProdRelease` — if it's missing, the build was unsigned.

## Post-Release

- Update `voxelVersionCode` / `voxelVersionName` for the next cycle
- If a hotfix is needed: bump patch, tag `v1.0.1`, same flow