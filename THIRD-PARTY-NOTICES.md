# Third-Party Notices — Gravity Courier Android 1.5.0

This notice accompanies the binary release APK. It is a **conservative, APK-level preliminary notice**, not a substitute for the original resolved Gradle dependency report and source-asset inventory. The exact transitive artifact versions were not recoverable from the APK alone, so versions are explicitly marked unknown where appropriate.

## 1. Kotlin Standard Library runtime

- **Observed in APK:** extensive `kotlin.*` bytecode namespaces in `classes.dex`, including `kotlin.collections.*` and `kotlin.time.*`.
- **Build metadata:** Gradle 8.9; Kotlin Android Gradle plugin 2.0.21; Java source/target compatibility 17. The plugin version is not, by itself, proof of the exact resolved `kotlin-stdlib` artifact version.
- **License:** Apache License 2.0. A copy is provided in `LICENSES/Apache-2.0.txt`.
- **Project/source:** https://github.com/JetBrains/kotlin

### Kotlin standard-library third-party attributions

The Kotlin project's license inventory documents the following third-party-derived source paths in the Kotlin standard library. The APK contains matching package namespaces, but a namespace match alone does not prove that every source file listed below is present in this exact compiled artifact. Treat these as provisional attribution leads to reconcile against the exact resolved standard-library artifact and source tag:

- **Kotlin collections / Google Web Toolkit-derived portions:** the Kotlin project identifies `libraries/stdlib/src/kotlin/collections` as containing code derived from Google Web Toolkit, copyright Google Inc. 2007–2008, under Apache License 2.0. See the Kotlin project's `license/README.md` and `license/third_party/gwt_license.txt`. The Apache 2.0 text is included above.
- **Kotlin time / ThreeTen Backport-derived portions:** the Kotlin project identifies `libraries/stdlib/src/kotlin/time` as derived from ThreeTen Backport, copyright Stephen Colebourne and Michael Nascimento Santos, under the BSD 3-Clause license. A copy is included in `LICENSES/BSD-3-Clause-ThreeTenBP.txt`.

Confirm whether the relevant source files are included in the exact resolved standard-library artifact and source tag before treating these attributions as applicable or this notice as a complete SBOM.

## 2. JetBrains Java Annotations

- **Observed in APK:** classes in `org.jetbrains.annotations.*` and `org.intellij.lang.annotations.*` namespaces.
- **Artifact/version:** likely JetBrains Java Annotations (`org.jetbrains:annotations`); exact artifact version is not encoded in the APK and remains unverified.
- **License:** Apache License 2.0, as published for JetBrains Java Annotations. A copy is provided in `LICENSES/Apache-2.0.txt`.
- **Project/source:** https://github.com/JetBrains/java-annotations

## 3. APRX application code and assets

The APK contains application classes under `com.prashant.gravitycourier.*`. This notice does not grant a license to APRX application code, game design, trademarks, visual identity, or other original assets. The release owner must confirm that all artwork, UI graphics, fonts, audio, and other included material is original or separately cleared for redistribution.

## 4. What this notice does not claim

- It does not claim that every Gradle dependency or every asset has been identified.
- It does not claim exact runtime versions for Kotlin Standard Library or JetBrains Annotations.
- It does not establish the ownership of APRX artwork or confirm third-party asset permissions.
- It does not grant an open-source license to Gravity Courier itself.

Before public distribution, reconcile this notice against the original build's resolved runtime dependency report and resource/source asset inventory. Add any missing artifacts and their exact license texts/notices.
