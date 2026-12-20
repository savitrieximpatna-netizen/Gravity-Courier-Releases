# Gravity Courier 1.5.0 — Public Release Checklist

## Artifact identity (locally checked)

- [x] Staged APK size is 690,372 bytes.
- [x] Staged APK SHA-256 matches `46D269D91F35645F0B31023590FBC14C1702CDF3D1C9542F134B85DAC039AC11`.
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
- [ ] Parent/guardian review of account eligibility, applicable local rules, and the public distribution decision completed and recorded.

## GitHub repository hygiene

- [x] Public repository created under `savitrieximpatna-netizen/Gravity-Courier-Releases`.
- [x] Metadata-only repository setup pushed to the `main` branch; APK, checksum, source code and signing keys were excluded from Git history by the publisher workflow.
- [ ] Repository contents independently reviewed on GitHub against the exact seven-file allowlist in README.
- [ ] Android source code, keystores, passwords, tokens, local build folders and private backups confirmed excluded from remote history.
- [ ] OMNIA/ReelForge debug APKs and Gravity Rush files confirmed excluded.
- [ ] Tag `v1.5.0` created after all required gates pass.
- [ ] APK and checksum attached to the draft release, not committed to Git history.

## Draft review and final publication

- [ ] Review repository contents, release title, notes, tag and both assets on GitHub.
- [ ] Download the draft APK/checksum and verify SHA-256 again.
- [ ] Owner/guardian explicitly approves publishing the draft release.
- [ ] Publish the draft only after every required gate above is complete.
