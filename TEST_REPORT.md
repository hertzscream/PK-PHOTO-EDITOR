# PK PHOTO EDITOR0.6.1 validation

2026-12-06 Asia/Bangkok. versionCode12, minSdk34/target36, Room3 unchanged, Recipe5. Same debug certificate.

- assembleDebug / assembleDebugAndroidTest / testDebugUnitTest / lintDebug: PASS.
- JVM33 tests,0 failures. Detail tests cover identity, flat regions, isolated outliers, bounded gains, lower warm-hue gain, chroma differences and Recipe1–5 compatibility.
- Android14/API34:28 tests,0 failures,0 skipped;201.74s.
- Android16/API36:28 tests,0 failures,0 skipped;183.652s.
- Lint0 errors,21 non-blocking warnings (dependency version/KTX/vector suggestions).

AutoProWorkflowTest now taps Natural Detail45%, checks undo/redo and applies settings to selected images; decoded photo recipes retain both Auto Pro and detail amounts. SiteScreensTest captures the new control with an owned illustration. Existing project, migration, export, queue, updater and history tests pass. Owned updater fixtures use versionCode13 and matching/different signers.

Private evaluation processes six reference inputs through the Android renderer, comparing Auto Pro alone to Auto Pro plus45% detail at the same dimensions. Evaluation files stay in ignored reference_images; no personal photos enter APK, public site, source archive or release. Renderer changes luminance at existing coordinates with no warp or synthesis. This is not an identity-matching/face-recognition test and not a trained restoration model. There is no claim of faithful recovery of missing detail.

Visual evaluation found contouring risk on compressed night imagery with a hard threshold. Final code uses a soft detail knee plus the existing outlier, shadow/highlight and hue gates. Both complete Android suites were rerun after that change. See DETAIL_ENHANCEMENT.md for limitations, numerical caps and behavior replacing the older sharpening stage when enabled. Severe blur and absent facial detail remain unresolved source limitations.

Evidence: dist/validation/0.6.1/. Physical-device/accessibility QA and production signing remain outstanding release-readiness work. APK is a testing build.
