# FIXDEV Mobile Release Playbook

This file is the canonical release checklist. Update it whenever the release process or signing setup changes.

## Current verified release
- App: FIXDEV Mobile
- Latest release recorded: 1.0.9 (versionCode 10)
- Android application ID: `id.fixdev.fixyn_mobile`
- Mobile source repository: `asrarannur/fixyn-mobile`
- Backend repository: `asrarannur/fixyn-server`
- Updater repository: `asrarannur/fixdev-mobile-updates`
- Manifest: `https://asrarannur.github.io/fixdev-mobile-updates/latest.json`
- Release tag: `mobile-1.0.9`
- APK asset: `fixdev-mobile-1.0.9.apk`
- APK SHA-256: `197ba36a127b9241f5fd31aca1bcb386dfb603fc8e29ff4b4ac3cafe0f167c38`
- Signing certificate SHA-256: `36d7da535a044b145ecba746ca67d5bfda574752df7c6a960e802fd9309f4110`

## Required release procedure
1. Inspect the existing mobile source and current release state before changing anything.
2. Use the existing FIXDEV release signing key. Never generate a replacement key for an update release.
3. Build directly in the Box environment with Flutter and Gradle. Do not use GitHub Actions/workflows for APK builds.
4. Increment both `version` and Android versionCode in `pubspec.yaml`.
5. Run `flutter pub get`, then `flutter build apk --release`.
6. Verify the APK package ID, version name/code, APK signature, and signing certificate fingerprint.
7. Confirm the signing certificate fingerprint matches the installed app's release certificate before publishing; otherwise Android may reject the update.
8. Calculate the APK SHA-256 and create its `.sha256` file.
9. Publish the APK and checksum as assets in the versioned GitHub Release.
10. Update `latest.json` with the new version, tag, notes, APK URL, and checksum URL.
11. Verify both the raw GitHub manifest and GitHub Pages manifest return identical current JSON. Also verify the APK asset URL returns HTTP 200.
12. Report the exact release URL and APK download URL. Do not claim the in-app updater works until the Pages manifest and app download/install flow have been verified.

## Signing-key security
- The existing release keystore is retained in the private Box secrets area and was verified to match the certificate fingerprint above.
- The keystore file, passwords, alias credentials, and `key.properties` must NEVER be committed to a public or private source repository, uploaded as a GitHub Release asset, or sent by ordinary email.
- Keep at least one encrypted offline backup of the keystore and its credentials in a separate secure location. Verify the backup can be restored before relying on it.
- If the keystore is lost, do not silently create a new one: existing installations may no longer accept in-place updates.

## Working preferences / constraints
- Do not run CI or build an APK for every code fix. Build only when explicitly requested.
- Build APK directly in Box; no GitHub Actions build workflow.
- Do not deploy backend changes, merge PRs, or publish a release unless explicitly requested.
- Preserve the existing signing key and verify its fingerprint on every release.
- Prioritize core app quality and end-to-end verification; avoid adding features before the main flows are stable.
- Receipt/invoice printing from the APK is a key product requirement.
