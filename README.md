# Gravity Courier — GitHub Release Kit 1.0.4

Prepared for the selected Primary GitHub account `6108prashant108-boop` and the `Gravity-Courier-Releases` repository.

## What changed in 1.0.3

- Added `THIRD-PARTY-NOTICES.md` and license texts for the preliminary APK-level findings.
- Added a static APK inspection report.
- Added an all-in-one PowerShell orchestrator for source/build discovery, dependency and asset inventory, Bitdefender UI handoff, ADB test, evidence logging and guarded GitHub draft creation.
- Added a clean-device ADB install/launch test script that refuses to uninstall an existing game or overwrite its data.
- Updated the public-draft script to carry notices/license texts into the repository and block public repository creation until the required release gates are checked in the checklist.

## One-command PowerShell workflow (1.0.4)

Run `Invoke-GravityCourier-ReleaseWorkflow.ps1` from ordinary PowerShell to orchestrate the local APK verification, source dependency report, source asset inventory, Bitdefender UI handoff, optional clean-device ADB test, evidence capture, and guarded GitHub draft creation. See `POWERSHELL-ONLY-WORKFLOW.md`. Android Studio is not required. Administrator rights are not normally required.

## Two-stage workflow

1. Extract this kit.
2. Run `Prepare-GravityCourier-GitHub-Release.ps1` without switches to verify the APK and synchronize local staging only.
3. Complete the remaining pre-publication checklist using actual Bitdefender and clean-device test results; have a parent/guardian review the public release decision.
4. After those checks are genuinely complete, run `Prepare-GravityCourier-GitHub-Release.ps1 -CreatePublicDraftRelease`. It checks the active CLI account, verifies the checklist gates, creates the public binary-only repository, pushes text metadata and tag `v1.5.0`, then attaches the APK and checksum to a draft release.
5. Review the public repository and draft. The script does not publish the release.

## Important limitations

- The static audit is not an antivirus scan or security certification.
- The third-party notices are conservative APK-level findings. Exact artifact versions and the original build's resolved dependency graph still need confirmation from the build records. Artwork/audio/font ownership also remains the release owner's responsibility.
- The clean-device script requires Android Debug Bridge (`adb.exe`) and one clean compatible Android device or emulator. It never uninstalls an existing copy of Gravity Courier.
- The GitHub connector does not create repositories or upload release assets. The local script uses Git for Windows and GitHub CLI (`git`, `gh`) on the user's PC.
- Do not use this kit to bypass a missing security, asset-rights, clean-install, or parent/guardian review gate.

## Files

- `THIRD-PARTY-NOTICES.md` — preliminary notices for embedded third-party runtime code.
- `LICENSES/Apache-2.0.txt` — Apache License 2.0 text.
- `LICENSES/BSD-3-Clause-ThreeTenBP.txt` — BSD 3-Clause text for the Kotlin time-package attribution.
- `APK-STATIC-AUDIT-2026-12-20.md` — internal inspection record; do not add this internal report to the public repository by default.
- `RELEASE-GATE-STATUS-2026-12-20.md` — what is completed versus still requiring local-device or account action.
- `Start-Bitdefender-Scan.ps1` — verifies the exact APK hash and opens Explorer with that APK selected for manual Bitdefender scanning. It does not launch or certify the scan.
- `Run-CleanDevice-InstallTest.ps1` — optional non-destructive ADB installation/launch test.
- `PUBLISHING-CHECKLIST.md` — release gate record.
