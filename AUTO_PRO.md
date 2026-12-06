# PK Auto Pro v1 — 0.6.0

Goal: improve light, shadows, highlight transitions, color separation and perceived depth while preserving source geometry and content. The six user-supplied before/after pairs are private visual references, not model training data. Target images include changes in sky, text and geometry that cannot be recreated by faithful pixel enhancement.

The implementation is deterministic and offline. A bounded 256px illumination sample supplies scene histogram statistics and a bilinear local mean field. Automatic mode distinguishes dark/neon scenes, daylight and high-key/snow heuristically; manual scene overrides are available. Enhancement uses bounded exposure, shadow lift, highlight compression, local luminance contrast, restrained vibrance, conservative warm-hue protection and coupled chroma compression. It does not detect identity, perform semantic face masking, denoise, reconstruct clipped highlights, replace skies, synthesize texture or train a neural network. Hue protection is a heuristic and can affect warm objects too.

Processing changes color at existing pixel coordinates; no crop, warp, face replacement, clothing edit or generated pixels. Existing export resizing still applies according to user settings. Source files remain untouched. The same renderer handles preview, thumbnails and export. Fine details lost in the source remain lost. Similar lighting style is a goal; exact matching to generated references is not claimed.

UI: Auto Pro icon → one-click apply; adaptive/day/night/snow selector; independent0–100% slider. Enable replaces the existing preset/LUT and legacy auto exposure, retaining manual edits. Choosing a normal preset disables Auto Pro. Zero strength bypasses this stage, preserving other adjustments. Undo/redo and selected/all scope work through existing history. Batch settings are copied but each source is analyzed independently at render time. Custom tone snapshots retain mode and amount.

Recipe4 appends proAmount and proMode; schemas1–3 remain readable and byte stable, defaulting to disabled. New recipes require this version or later. No Room migration or user media upload is required. Changing implementation of v1 later must preserve rendering or increment recipe/preset version to avoid silently changing saved work.

Private reference images and evaluation output stay under ignored reference_images/auto-pro-private. They must not enter APK assets, public website, release assets, or source archives. Public examples use existing owned illustration/sample only.
