# PK PHOTO EDITOR 0.7.0 validation

Main application `com.kee.proshotlocal`, versionCode15, minSDK34/target36. Universal APK retains the existing debug signing identity for in-place updates. AI is an explicitly labeled experimental tool within the main editor; no automatic AI runs on existing photos.

- Gradle main debug/test APK,38 JVM tests and lint pass. Unit failures/errors/skips0; lint errors0. Models and inference are unchanged from AI Lab preview2, including its strength/manual-protection checks.
- Full main-package instrumentation suite:35 tests pass, no failures/skips on API34 (97.743s) and API36 (91.228s). Includes updater transport/redirect/cancellation, real signed candidate download, package/version/hash/signature rejection, updater navigation/reset, actual ONNX inference, manual protection, zero-strength reference, AI derived-image workflow, all existing project/tone/trash/editor workflows and owned screenshot capture.
- Separate in-place upgrade test on both emulators: installed actual0.6.1/code12, seeded an owned project/photo/source bytes/recipe/custom tone/order/favorite/hidden/preference, installed0.7.0/code15 with `install -r`, then verified every seeded value and source file unchanged. Seed+verify tests pass on each OS; no app-data clear/uninstall used. Test cleans only its own named fixture data.
- Update fixtures are owned code16 APKs with matching and disposable alternate test signers. Files are streamed rather than loaded wholesale. These fixture APKs/keys are excluded from distribution.
- No private reference photographs, SDK, local configuration or signing keys are included in public release materials. Bundled model licenses are available in-app. Package checks and SHA256 are recorded in dist/validation/main-0.7.0.

Physical X200 Pro inference, performance, heat and peak memory remain unmeasured. AI working edge≤640/output≤1280; foreground CPU, no durable background queue. Detection can miss faces; users must review boxes. Manual boxes are temporary. This is a testing APK, not a production Google Play release.

Distribution uses GitHub Releases with PK-PHOTO-EDITOR.apk, update.json and SHA256SUMS.txt. The update manifest targets versionCode15 in the main app package; AI Lab has a separate package and cannot be installed over the main app.


Live publication verification: latest/download/update.json returns0.7.0/code15; the official website shows0.7.0. Installed0.6.1/code12 on API34 downloaded the full190,887,227-byte published APK through its real UpdateClient, verified SHA256 fdc2f7d888a09035b599852b57e8caa440017eb7bf7c32b5c18739d368179ec8 and passed package/version/signing-certificate validation. One explicit opt-in live test passed in26.466s. No installation was performed by this live test. Release: https://github.com/hertzscream/PK-PHOTO-EDITOR/releases/tag/v0.7.0

