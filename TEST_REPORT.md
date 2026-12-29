# PK PHOTO EDITOR 0.7.1 validation

Main package com.kee.proshotlocal, code16, Android14+. Model and inference limits unchanged from0.7.0.

- 38 JVM tests pass; lint0errors. Full Android suite (explicitly excluding opt-in live-network publication test):37 tests pass on API34 (100.001s) and API36 (109.333s), no failures/skips.
- Actual AI workflow verifies saved pre-inference PNG against rendering of the captured input recipe at output dimensions, confirms before/after pixels differ, and checks UI comparison uses that reference. Reference stays unchanged after editing the AI result, deleting/purging the source photo and reopening the derived image. Trash/restore retains reference; permanent derived-photo purge removes it.
- Legacy AI rows with no reference remain usable, explicitly label comparison as editing the AI image, and show missing-reference information. Auto Pro shortcut opens the light/color controls. Ordinary image comparison and existing updater/project/tone/trash workflows pass.
- AI references live beside generated source PNGs in app-private storage. No database migration or reprocessing of existing photos. Cancellation/failure cleans uncommitted result and reference files. Existing0.7.0 references cannot be reconstructed because that version did not save a snapshot of the source recipe at inference time.

This release fixes comparison and explains the tool accurately; it does not improve model quality. AI works at≤640px input/≤1280px output and may lose detail compared with a high-resolution camera file. Protected faces keep reference pixels. Model is detail/denoise, not /proshot-style relighting or scene generation. Physical X200 Pro quality/speed remains unverified.
