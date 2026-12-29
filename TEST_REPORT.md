# PK PHOTO EDITOR 0.8.0 validation

Android14+, main package com.kee.proshotlocal, versionCode17, existing debug signing identity. New Room schema4 adds nullable exports.replaceUri using migration3→4; all previous migrations remain registered. No photo/source/recipe deletion during upgrade.

- 38 JVM tests pass; lint0errors/29advisories. Auto Pro recipe decoding/rendering retained only for old-work compatibility; no Auto Pro/AI tools exposed for creating new edits. ONNX Runtime dependency and bundled models removed from APK.
- Full suite34 tests passes on API34 (154.526s) and API36 (132.514s), excluding explicit opt-in network publication test. Includes real replacement worker, JPEG dimensions/EXIF/lens/comment/GPS, original private bytes retained, wrong target MIME rejected without mutation, interrupted-write rollback and completed-commit detection, alpha preservation, system write-request workflow, cancel-before-replacement, share multiple/single, duplicateURI elimination, recreation without reimport, project isolation and old DB migration.
- Final changed-path checks additionally verify bit-identical JPEG passthrough when no edits/resize and metadata/GPS retained, GPS opt-out skips XMP coordinates, and final maximum-quality defaults. Final logs are in dist/validation/main-0.8.0.
- Replacement has a durable original backup, staged after-file and atomic journal. Public file is touched only after encoding. A partial write must match a prefix of staged bytes before rollback; unrelated external edits stop recovery and retain backup. A completed target hash is recognized on retry. Permission revocation/provider failure can require user to restore access and retry; no universal atomic-write guarantee across Android providers is claimed.
- UI requests Android write consent for MediaStore when needed; SAF target supports read/write grants. Read-only Photo Picker/cloud providers may require explicitly choosing the target file or saving a copy. No all-files permission requested.

Output: editedJPEG quality100/full dimensions by default; PNG/WebP lossless compression with alpha. No-edit/full-size/keep-metadata+GPS passthrough keeps exact file bytes where supported. Edited output is SDR sRGB8-bit. EXIF/XMP supported fields copied; orientation/dimensions/colorspace normalized; maker-specific offsets/MakerNote not copied after reencode. Metadata redacted by provider/Android cannot be recovered. Overwrite rejects HEIF, wide-gamut, UltraHDR,16-bitPNG and recognized animated formats, directing to a new SDR copy instead. Memory limits fail clearly without silent resizing. Large real X200 Pro files and third-party gallery/provider coverage remain physical-device checks.

Only owned generated fixtures/screenshots used in tests. Private photos, SDK, keys and archived model material excluded from distributable source ZIP/public repository.

Final exact-APK verification:9 changed-path/UI/migration tests pass on API34 (31.956s) and API36 (14.751s);38 JVM tests pass; lint0errors. APK package/model/ABI alignment checks recorded in dist/validation/main-0.8.0/package-checks.json.

