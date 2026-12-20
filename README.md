# Gravity Courier — Android 1.5.0 release repository

**Repository owner:** `savitrieximpatna-netizen`  
**Repository:** [Gravity-Courier-Releases](https://github.com/savitrieximpatna-netizen/Gravity-Courier-Releases)  
**Default branch:** `main`

## Current publication state

This public repository has been created and currently contains release documentation and preliminary third-party notices only.

- The Android APK is **not** committed to Git history.
- The SHA-256 checksum asset is **not** committed to Git history.
- No release tag has been created.
- No GitHub Release or downloadable binary has been published.

The native Android release is Gravity Courier 1.5.0, package `com.prashant.gravitycourier`, version code 10. The intended release tag is `v1.5.0`.

## Release artifact identity

- APK filename: `GravityCourier-1.5.0-APRXRelease.apk`
- APK size: `690372` bytes
- APK SHA-256: `46D269D91F35645F0B31023590FBC14C1702CDF3D1C9542F134B85DAC039AC11`
- Package: `com.prashant.gravitycourier`
- Minimum Android: Android 6.0 (API 23)
- Target Android API: 35

These values identify the staged candidate. They do not establish malware safety, compatibility on all devices, or redistribution rights.

## Required pre-publication work

Before attaching the APK to a GitHub Release:

1. Reconcile exact resolved runtime dependencies and versions against the original build records.
2. Confirm that artwork, UI graphics, fonts, audio and all other assets are original or cleared for redistribution.
3. Review `THIRD-PARTY-NOTICES.md` and included license texts against those exact dependencies.
4. Complete a Bitdefender scan of the exact staged APK and retain the result.
5. Install and launch this exact APK on a clean compatible Android device and complete a manual gameplay smoke test.
6. Complete owner and parent/guardian review of the public distribution decision and applicable account requirements.
7. Review the final release notes, tag, repository contents and uploaded assets.

See `PUBLISHING-CHECKLIST.md` for the current gate record.

## Third-party notices and limitations

`THIRD-PARTY-NOTICES.md` is a conservative APK-level preliminary notice, not a complete software bill of materials (SBOM). The APK inspection identified Kotlin runtime namespaces and JetBrains annotation namespaces, but did not prove every exact resolved artifact version or every transitive dependency. The notice explicitly records these limitations.

The APK inventory did not identify image/audio/font-style assets, but that does not prove that all visual or other content is original or that all redistribution permissions are cleared. Asset ownership and rights still require owner review.

The static APK inspection is not an antivirus scan or a security certification.

## Repository contents

This repository is intended to contain only:

- `.gitignore`
- `README.md`
- `RELEASE-NOTES-v1.5.0.md`
- `PUBLISHING-CHECKLIST.md`
- `THIRD-PARTY-NOTICES.md`
- `LICENSES/Apache-2.0.txt`
- `LICENSES/BSD-3-Clause-ThreeTenBP.txt`

Do not commit the APK, checksum asset, Android source, signing keystores, passwords, tokens, local build files, private backups, or unrelated APRX/Gravity Rush projects.

## Intended release delivery

Once every required gate is complete, create tag `v1.5.0` and attach these two files to a **draft** GitHub Release:

- `GravityCourier-1.5.0-APRXRelease.apk`
- `SHA256SUMS.txt`

Do not commit the binary APK or checksum into Git history. Review the draft by downloading both assets and independently verifying the APK SHA-256 before publishing the release.

No release should be published while any required checklist gate remains unresolved.
