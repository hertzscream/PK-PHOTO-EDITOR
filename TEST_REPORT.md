# PK PHOTO EDITOR 0.6.0 validation

2026-12-06 Asia/Bangkok. versionCode11; minSdk34/target36; Room3 unchanged; Recipe4.

- assembleDebug / assembleDebugAndroidTest / testDebugUnitTest / lintDebug: PASS.
- JVM30 tests,0 failures. Added codec4/legacy round-trip, scene selection, bounded deterministic output, skin hue ordering, zero-strength identity, field interpolation and bright-blue-sky clipping regression.
- Android14/API34:28 tests,0 failures,0 skipped;161.943s.
- Android16/API36:28 tests,0 failures,0 skipped;182.853s.
- Lint0 errors,20 existing warnings.

AutoProWorkflowTest performs real button presses, slider update, undo/redo, applies to selected images, verifies persisted recipe amounts and tests renderer identity at0 plus dimensions at100%. Existing export, update, trash, project, migration, history and preview tests pass. Update fixtures are code12 and use matching/different owned test signers. No production key is created.

After full validation, only the Auto Pro dock icon was corrected from a tinted brand bitmap/vector to a native star outline. AutoProWorkflowTest and SiteScreensTest were rerun on both API34/API36 to validate that final UI artifact. Their logs are included separately.

An opt-in private evaluation renders all6 reference inputs through the real Android renderer at1400px long edge. Dimensions and original coordinate geometry are retained at the selected evaluation resolution. Inputs and results stay under ignored reference_images/auto-pro-private, excluded from APK, public assets and source ZIP. No public/private face matching claim is made. Pixel math never warps geometry or synthesizes content. This evaluation is a visual check, not a trained model or a blind perceptual-quality benchmark.

Review identified sky clipping from global positive exposure; exposure now fades toward highlights and local contrast is attenuated near white. Regression test added. Very hazy night images still differ substantially from generated targets; missing sky/texture cannot be restored faithfully. See AUTO_PRO.md for algorithm, hue protection limits and behavior with presets/manual edits. Physical-device, TalkBack, foldable and rotation QA remain future release-readiness work. APK is still debug-signed testing distribution.
