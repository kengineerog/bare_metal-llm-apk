# bare_metal-llm-apk

![APK automation](https://github.com/kengineerog/bare_metal-llm-apk/actions/workflows/update-apk.yml/badge.svg)

Unofficial community-built Android APKs for [quanliew28/baremetal.llm](https://github.com/quanliew28/baremetal.llm).

This repository does not fork or modify the upstream application source. GitHub Actions checks the upstream `VERSION` file on the `main` branch every six hours. When that version has not been published here yet, it builds the ARM64 Android app from the exact upstream commit and publishes the APK as a GitHub prerelease/release.

> **Developer preview only.** Upstream currently describes `0.1.0-alpha.2` as unreleased and keeps stable publication on hold. Builds here are unofficial, developer-signed artifacts, not official upstream releases or consumer-ready downloads. Check upstream's compatibility notes before installing.

## Automation

Workflow: [Check upstream and publish Android APK](.github/workflows/update-apk.yml)

- Scheduled check: every six hours.
- Manual run: Actions → Check upstream and publish Android APK → Run workflow.
- Version source: upstream `VERSION` on `main` (not the GitHub Releases API; upstream does not currently publish formal GitHub Releases).
- Duplicate protection: a mirror release tagged `upstream-v<VERSION>` prevents rebuilding that version.
- Build: upstream's `apps/android/build-release.sh --dev` on Ubuntu with Java 17, Android SDK/NDK and Rust.
- Output: ARM64 APK, signed with this repository's persistent developer key, plus a SHA-256 checksum.
- Release notes record the exact upstream commit used for the build.

The workflow intentionally tracks version changes, not every upstream commit. Upstream fixes that do not bump `VERSION` will not create another APK release.

## Required GitHub Actions secrets

Before running the workflow, add these four **repository secrets** under Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | Base64 encoding of the persistent Android keystore |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password |
| `ANDROID_KEY_ALIAS` | Alias inside the keystore (the local developer key created by upstream's script uses `bmllm-dev`) |
| `ANDROID_KEY_PASSWORD` | Password for the signing key |

Use the **same keystore and passwords for every run**. Android uses the signing certificate to determine whether an APK can update an existing installation. Replacing the key will prevent seamless in-place updates.

### Reuse the developer key from your local build

The upstream build you ran created:

`%USERPROFILE%\.bmllm-android\bmllm-dev.keystore`

In PowerShell, copy its Base64 representation to the clipboard:

```powershell
$key = "$env:USERPROFILE\.bmllm-android\bmllm-dev.keystore"

[Convert]::ToBase64String(
    [IO.File]::ReadAllBytes($key)
) | Set-Clipboard

Write-Host "Keystore Base64 copied to clipboard."
```

Paste the clipboard content into `ANDROID_KEYSTORE_BASE64`.

For the other secrets, use the values in your local, git-ignored `apps/android/keystore.properties`:

- `bmllm.release.storePassword` → `ANDROID_KEYSTORE_PASSWORD`
- `bmllm.release.keyAlias` → `ANDROID_KEY_ALIAS`
- `bmllm.release.keyPassword` → `ANDROID_KEY_PASSWORD`

Do not commit `keystore.properties`, the keystore file, or passwords. Do not paste signing passwords into issues or chat.

## Releases

Releases use tags such as:

`upstream-v0.1.0-alpha.2`

Each release includes:

- `baremetal.llm-<VERSION>-android-arm64-dev-signed.apk`
- The APK's `.sha256` checksum file

Verify the checksum before installing. Since the package is developer-signed, Android may require you to allow installation from the app you use to open the APK. Install only builds you trust.

## Compatibility and project status

The upstream Android app declares ARM64 Android 8.0 / API 26 or newer as its baseline and has been tested upstream on a POCO F3. That is not a guarantee that every ARM64 Android device works. Your device's performance, memory headroom, GPU support and model compatibility are separate questions.

Read the upstream [README](https://github.com/quanliew28/baremetal.llm), [Android documentation](https://github.com/quanliew28/baremetal.llm/blob/main/docs/android.md), and [compatibility notes](https://github.com/quanliew28/baremetal.llm/blob/main/docs/COMPATIBILITY.md).

This repository is an independent build mirror and is not affiliated with or endorsed by the upstream maintainer.
