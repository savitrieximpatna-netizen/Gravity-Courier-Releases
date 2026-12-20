# Gravity Courier 1.5.0 — Public Release Checklist

## Artifact identity (locally checked)

- [x] Uploaded APK size is 690,372 bytes.
- [x] Uploaded APK SHA-256 matches `46D269D91F35645F0B31023590FBC14C1702CDF3D1C9542F134B85DAC039AC11`.
- [x] APK ZIP/CRC integrity test passed.
- [x] APK manifest reports package `com.prashant.gravitycourier`, version `1.5.0`, version code `10`, min SDK 23 and target SDK 35.
- [x] Previous Windows `apksigner` output reported v1 and v2 verification true and the expected signing certificate SHA-256; retain/review its META-INF warnings.

## Required pre-publication gates — leave unchecked until evidence exists

- [ ] Owner approval of this exact APK for public distribution.
- [ ] Resolved runtime dependencies and exact versions reconciled against the original build records.
- [ ] All artwork, UI graphics, fonts, audio and other assets confirmed original or cleared for redistribution.
- [ ] Third-party notices reviewed against the exact resolved dependencies; include every applicable license and notice.
- [ ] Bitdefender scan completed on the exact staged APK with no threats detected.
- [ ] Exact APK installed and launched on a clean compatible Android test device; manual gameplay smoke test passed.
- [ ] Parent/guardian reviewed account eligibility, applicable local rules, and the public distribution decision.

## GitHub repository hygiene

- [ ] Public repository target confirmed as `6108prashant108-boop/Gravity-Courier-Releases`.
- [ ] Repository contains only README, release notes, publishing checklist, third-party notices, license texts and `.gitignore`.
- [ ] Android source code, keystores, passwords, tokens, local build folders and private backups excluded.
- [ ] OMNIA/ReelForge debug APKs and Gravity Rush files excluded.
- [ ] Tag is `v1.5.0`.
- [ ] APK and checksum are attached to the draft release, not committed to Git history.

## Draft review and final publication

- [ ] Review repository contents, release title, notes, tag and both assets on GitHub.
- [ ] Download the draft APK/checksum and verify SHA-256 again.
- [ ] Owner/guardian explicitly approves publishing the draft release.
- [ ] Publish the draft only after every required gate above is complete.
