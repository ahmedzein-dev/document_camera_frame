# 2.6.16

## Changed

- README: the two notes under the UI-mode table now show on separate lines.

# 2.6.15

## Changed

- README: added a few icons back to the feature headings, the UI-mode table, Troubleshooting and Support.

# 2.6.14

## Fixed

- Restored full pub points on Flutter 3.50+: imports that only need the widgets layer now use `package:flutter/widgets.dart`; the remaining `package:flutter/material.dart` imports are kept intentionally (switching to `material_ui` would break apps that still use Flutter's built-in Material) with the new deprecation silenced.
- Formatted two files with `dart format`.
- README: rewrote the feature list and support sections in plain text, without emoji.

# 2.6.13

## Added

- **`frontLabelText` and `backLabelText` parameters on `DocumentCameraFrame`**: Customize the "Front" / "Back" labels shown in the bottom frame container — useful for localization or custom document types. Both are optional and default to the existing `'Front'` / `'Back'` strings.
- **`showDetectionStatusText` now respected in all UI modes**: Previously the flag was not combined with the mode's own effective value, so it had no effect in some modes. Fixed so both conditions must be true for the status text to appear.

---

# 2.6.12

## Changed

- **Google ML Kit constraints now allow the latest releases**: `google_mlkit_object_detection` and
  `google_mlkit_text_recognition` accept `>=0.15.1 <0.18.0`, and `google_mlkit_document_scanner`
  accepts `>=0.4.1 <0.7.0`. The old `^0.15.1` and `^0.4.1` carets excluded every newer release,
  which cost the package its "dependencies supported in the latest version" pub points. These are
  ranges rather than new carets because the newest releases (0.17.x and 0.6.x) require Flutter
  3.44 and Dart 3.12. Apps on Flutter 3.44 or newer resolve them, and apps on older Flutter keep
  resolving 0.16.x and 0.5.x, or the versions they already lock. The Dart APIs this package calls
  are identical across every version in these ranges, and the iOS ML Kit pods stay at
  GoogleMLKit 9.0.0. The example app builds for Android and the iOS simulator against 0.16.0 and
  0.5.0.
- **Removed the unused `cupertino_icons` dependency**: nothing in the package imports it. Raising
  it to `^2.0.0` instead would have required Flutter 3.44 and conflicted with apps that depend on
  `cupertino_icons: ^1.0.x`.

## Documentation

- **Android setup now asks for `compileSdk 36` and `minSdk 24`**: the `camera` plugin's Android
  implementation (`camera_android_camerax` 0.7.2) ships CameraX 1.6, which requires
  `compileSdk 36` and `minSdk 23`, and Flutter 3.41 defaults to `minSdk 24`. Following the old
  `compileSdk 35` advice now fails with *"requires libraries and applications that depend on it to
  compile against version 36 or later of the Android APIs"*.

---

# 2.6.11

## Fixed

- **iOS build failure under Swift Package Manager ([#11](https://github.com/ahmedzein-dev/document_camera_frame/issues/11))**:
  `Package.swift` declared its library product as `document_camera_frame`, but Flutter generates
  its dependency as `plugin.name.replaceAll('_', '-')` and therefore looked for
  `document-camera-frame`, failing with *"product 'document-camera-frame' required by package
  'fluttergeneratedpluginswiftpackage' ... not found"*. The product is now hyphen-separated,
  matching every first-party Flutter plugin. Swift Package Manager uses the library name as the
  `CFBundleIdentifier` when linked dynamically, and that cannot contain underscores. The package
  and target names remain underscore-separated, which is what Flutter expects.
- **The iOS implementation was missing from the Swift Package entirely**: the SwiftPM target held
  only a 4-line placeholder while the real plugin lived under `ios/Classes/` for CocoaPods. Fixing
  the product name alone would have converted the build error into a silent runtime failure, with
  `DocumentCameraFramePlugin` never registering its method channel and `camScanner` mode failing
  on device. CocoaPods and SwiftPM now compile one shared source file, and the podspec's
  `source_files` points into the Swift Package layout.

---

# 2.6.10

## Fixed

- **Demo GIFs in the README now render at equal heights**: The four demo GIFs were exported at four
  different resolutions (653×1338, 424×872, 359×738, and 457×939) and embedded with plain Markdown
  image syntax, which carries no size attributes — so each rendered at its own intrinsic height,
  staggering the comparison table by up to 466 px per row. All four are now normalized to 340×699,
  and the table embeds them with an explicit `<img width="340">`.
- **Demo GIF payload reduced from 26.2 MB to 8.9 MB**: The three largest files (7.1–7.4 MB) sat close
  to pub.dev's 10 MB image-proxy limit and its 8-second fetch timeout, risking intermittently broken
  images on the package page. Re-encoded to a 64-color palette with lossy compression; original
  per-frame timing is preserved. No effect on the published archive — `assets/` is excluded via
  `.pubignore`.

---

# 2.6.9

## Fixed

- **Android `compileSdk` bumped to 35**: The package's own `android/build.gradle` was set to `compileSdk 34`, causing a build failure for any app that pulls in Google ML Kit or CameraX (which require API 35+). Updated to `compileSdk 35` to resolve this without requiring any changes in consumer apps.
- **README & Troubleshooting updated**: Android setup section now clearly documents `compileSdk 35` and `targetSdk 35` as requirements, with an explicit warning and troubleshooting entry for the "compile against version 35" build error.

---

# 2.6.8

## Fixed

- **Improved frame height cap**: Reduced the maximum frame height from 45% to 43% of the screen height, creating better visual spacing between the document frame and action buttons on tall frames (e.g. passport).
- **Internal refactor**: `maxFrameHeight` is now computed once in `DocumentCameraLogic` and reused, eliminating the repeated `MediaQuery` calculation.

---

# 2.6.7

## Fixed

- **Camera preview no longer stretches/distorts on mismatched sensors**: `_CoverFitCameraPreview`
  now computes the cover scale directly from `controller.value.previewSize`, modelling
  `CameraPreview`'s internal `AspectRatio` layout for both portrait and landscape orientations.
  The previous `size.aspectRatio × controller.value.aspectRatio` formula produced an incorrect
  scale factor in landscape, causing visible squashing. ([`document_camera_preview_layer.dart`])

- **Crop rectangle now matches what the user sees**: `ImageProcessingService.cropImageToFrame`
  was using a stretch-fit linear formula (`imgW × frameW / screenW`) that assumed the camera
  texture filled the screen 1:1 — only valid under `BoxFit.fill`. It now uses
  `coverScale = max(screenW / imgW, screenH / imgH)` to back-project the on-screen frame into
  image-pixel space, matching the cover-fit preview exactly. ([`image_processing_service.dart`])

- **Auto-capture alignment fixed after cover-fit preview change**: `DocumentDetectionService`
  was using letterbox-fit geometry (`fittedPreviewHeight`, `verticalOffset`) to map ML Kit
  bounding boxes to screen coordinates and to place the alignment frame in analysis space.
  With cover-fit rendering that geometry produces a negative vertical offset, misaligning
  every detection. Both the frame crop rect (Step 4) and `_mapBoundingBoxToScreenRect` now use
  `coverScale` with symmetric `horizontalClip` / `verticalClip` offsets.
  ([`document_detection_service.dart`])

- **Android EXIF orientation guard in crop math**: On some Android devices `img.decodeImage`
  returns sensor-native (landscape) bytes without applying the EXIF rotation tag. When the
  decoded image dimensions disagree with the screen orientation, `cropImageToFrame` now swaps
  the effective width/height before computing `coverScale`, preventing a crop centred on the
  wrong axis. ([`image_processing_service.dart`])

- **Crop bounds clamping prevents out-of-bounds crash**: Floating-point rounding could cause
  `cropX + cropWidth` to exceed `originalImage.width` by one pixel, throwing inside
  `img.copyCrop`. Crop dimensions and origin are now clamped after rounding.
  ([`image_processing_service.dart`])

- **Review screen no longer distorts captured image**: `CapturedImagePreview` was using
  `BoxFit.fill`, stretching the cropped result to fill its container regardless of aspect ratio.
  Changed to `BoxFit.cover`. ([`captured_image_preview.dart`])

- **`onCameraError` now delivers the actual exception**: The callback was typed as `VoidCallback`
  internally and every call site silently discarded the caught error, always forwarding the
  hardcoded string `'Camera error'`. The type is now `void Function(Object error)?` (aligning
  the implementation with the existing public API docs) and all seven call sites pass the real
  exception through — including errors surfaced by `DocumentDetectionService`.
  ([`document_camera_logic.dart`], [`document_camera_frame.dart`])

## Migration

- **`onCameraError` signature** — if you passed a no-argument lambda, add the error parameter:
  ```dart
  // Before (2.6.x)
  onCameraError: () { /* … */ }

  // After (2.7.0)
  onCameraError: (Object error) { /* … */ }
  ```

---

# 2.6.4 - 2.6.6 

## Fixed
- **Fix GiF Examples

---

# 2.6.3

## Fixed
- **wire bottomFrameContainerChild through overlay to bottom container

---

# 2.6.2

## Documentation
- **Example & README cleanup**: Removed `onDocumentSaved: (_) {}` from all example code and README snippets. Every snippet now includes the canonical hint comment explaining that `onDocumentSaved` is optional and that navigation is handled automatically.

---

# 2.6.1

## Changed
- **`onDocumentSaved` and `onBothSidesSaved` are now fully optional**: Removed the runtime `assert` that required at least one of these callbacks. You can now use the standard `await Navigator.push<DocumentCaptureData>(...)` pattern without supplying any callback at all — the package always pops itself with the result.
- **Fixed visual flicker on save**: `Navigator.pop(resultData)` is now called before `resetCapture()` inside `handleSave()`. This prevents the live camera feed from briefly flashing back on screen during the pop transition animation.

---

# 2.6.0

## Added
- **`showScreenTitle` in `DocumentCameraTitleStyle`**: New property to show or hide the screen title bar. Defaults to `true` (visible). Set to `false` to hide the title entirely without affecting other UI elements.

## Changed
- **Screen Title always enabled in full UI mode**: `frontSideTitle` and `backSideTitle` in `DocumentCameraTitleStyle` now default to a white `"Front Side"` and `"Back Side"` text widgets respectively. The `ScreenTitle` is now always rendered in full UI mode, unless disabled via `showScreenTitle: false`.
- **`showInstructionText` default changed to `false`**: The top instruction banner is now hidden by default in `DocumentCameraInstructionStyle` to reduce UI clutter.
- **`showSideIndicator` default changed to `false`**: The side indicator (front/back dots) is now hidden by default in `DocumentCameraSideIndicatorStyle`.
- **`_DetectionStatusBanner` positioning**: The live detection status text (e.g. "Move closer") is now always anchored directly above the camera frame, regardless of whether the instruction banner or side indicator is visible.

## Fixed
- **Typo fix**: Renamed `innerCornerBroderRadius` → `innerCornerBorderRadius` in `DocumentCameraFrameStyle`. The old name was a typo; this is a breaking rename — update any references in your code.
- **`showSideIndicator` was never respected**: Fixed `_effectiveShowSideIndicator` to actually check `sideIndicatorStyle.showSideIndicator`. Previously the flag was declared but ignored.
- **`showInstructionText` was never respected**: Fixed `_effectiveShowInstruction` to actually check `instructionStyle.showInstructionText`. Previously the flag was declared but ignored.
- **`camScanner` mode returned no data**: `_launchCamScanner` was calling `Navigator.maybePop()` (no argument) on all completion paths, causing `await Navigator.push(...)` to always resolve to `null`. Fixed by calling `Navigator.pop(result)` with the captured `DocumentCaptureData` on every success path. Cancellations (empty scan) still use `maybePop()` correctly.
- **Navigation pattern**: The package now follows the Flutter-standard `await Navigator.push<DocumentCaptureData>(...)` pattern across all modes. `handleSave()` and `_launchCamScanner` both call `Navigator.of(context).pop(resultData)` so callers receive the result as a typed Future — identical to `showDatePicker`, `ImagePicker`, and other Flutter APIs. `onDocumentSaved` remains available as an optional side-channel callback.

## Migration Guide
- Rename any usage of `innerCornerBroderRadius` → `innerCornerBorderRadius` in your `DocumentCameraFrameStyle`.
- If you relied on `showInstructionText` or `showSideIndicator` being `true` by default, pass them explicitly: `showInstructionText: true` / `showSideIndicator: true`.

---

# 2.5.6

- **Bug Fix**: Removed export of `context_extensions.dart` from the package export file to prevent conflicts with other packages like `flutter_screenutil` that provide similar BuildContext and double extensions like `.sw()` and `.sh()`. Explicit internal imports were added where needed.

# 2.5.5
- **Demo Update**: Replaced old example GIFs in README with four new demo recordings added in this version — showcasing the default UI mode, export formats, all built-in UI modes, and the native CamScanner mode.

# 2.5.4
- **Score Fix**: Fixed Swift Package Manager path — moved `Package.swift` to the correct location `ios/document_camera_frame/Package.swift` as required by the `pana` analyzer.

# 2.5.3
- **Score Fix**: Added Swift Package Manager (SPM) support for iOS to achieve full 160/160 pub points.
- **Maintenance**: Synced podspec and package metadata.

# 2.5.2
- **Score Fix**: Restored 160/160 pub points by properly registering the Android platform implementation.
- **Dependency Update**: Bumped `camera` dependency to `^0.12.0` for latest platform supports.
- **Platform support**: Enhanced Android native registration structure for better compatibility with `pana` analyzer.

#  2.5.0 - 2.5.1

## Added
- **`DocumentCameraUIMode.camScanner`**: Integrated a new mode that delegates scanning to platform-native engines for professional-grade results.
    - **Android**: Leverages Google ML Kit for automatic edge detection, perspective correction, and image filters.
    - **iOS**: Leverages Apple's VisionKit (`VNDocumentCameraViewController`) for a high-performance system-native experience.
- **Smart Sequential Flow**: Native mode now supports automated multi-side scanning. It guides the user through "Front Side" and "Back Side" sessions sequentially with built-in loading scaffolds.
- **Last-Capture Selection**: Both Android and iOS native modes now automatically favor the final (best) capture from a scanning session when `requireBothSides` is enabled.
- **`CamScannerService`**: Exposed the underlying platform service, allowing developers to trigger native scans programmatically without the full framing UI.

## Changed
- **Pubspec Update**: Updated dependencies to ensure compatibility with the latest ML Kit and VisionKit APIs.
- **Platform Support**: Explicitly registered Android platform support in `pubspec.yaml` and added minimal native Android project structure to ensure correct platform detection on pub.dev.

# 2.4.0

## Added
- **`DocumentCameraUIMode` enum** — support for five distinct UI modes: `defaultMode`, `minimal`, `overlay`, `kiosk`, and `textExtract`.
- **`uiMode` parameter on `DocumentCameraFrame`** (fully backward compatible).
- **Comprehensive UI Mode Matrix**:
  - `defaultMode`: Standard full-featured experience.
  - `minimal`: Bare-bones UI with four corner indicators and action buttons.
  - `overlay`: Focuses on the document frame and screen title.
  - `kiosk`: Automated flow for unattended environments (auto-capture only).
  - `textExtract`: Optimized layout for OCR-focused workflows.
- Replaced `MinimalCornerIndicators` with standardized **`CornerBox`** component across all modes for better consistency.
- **Smooth Flip Fading**: Implemented opacity-based fading transitions during frame flipping for a more premium feel.
- **Refined Minimal Mode Constraints**: Capture animation, image cropping, and previews are now strictly pixel-perfectly bounded by the corner indicators.
- **Matched Preview Aesthetics**: Synchronized border radius between `CornerBox` indicators and captured image previews for a seamless visual experience.

## Notes
- Default mode behavior is **unchanged** — no existing consumers are affected.
- Instructions are fully supported in minimal mode but hidden by default (minimal mode always suppresses instruction overlays).

---

# 2.3.0
added:
- **Export Format Support:** Choose output format for captured documents.
  - **`outputFormat`** parameter: Select from `DocumentOutputFormat.jpg` (default), `png`, `pdf`, `webp`, or `tiff`.
  - **`pdfPageSize`** parameter: Configure PDF page size (`PdfPageSize.a4` or `letter`) when using PDF format.
  - **`imageQuality`** parameter: Control compression quality (1-100) for JPG and WebP formats.
  - **PDF Generation:** Multi-page PDF support for two-sided documents with configurable page sizes.
  - **`DocumentCaptureData.pdfPath`**: New field containing the path to generated PDF when using PDF format.
  - **`PdfGenerationService`**: New exported service for custom PDF generation from images.
- **TIFF Format Support:** Added automatic JPG preview generation for TIFF files to resolve "Invalid image data" errors in Flutter UI.
- **TIFF OCR Fix:** OCR extraction now uses internal JPG previews to bypass ML Kit's lack of native TIFF support.
- **`DocumentCaptureData` Enhancements:**
  - Added **`frontPreviewPath`** and **`backPreviewPath`**: Access displayable (JPG) versions of documents even when the primary output is TIFF.
  - Added **`hasFrontText`** and **`hasBackText`** getters: Simplified logic for checking if OCR extracted any content.
- **`initialFlashMode` property:** Configure the starting flash mode for the camera (auto, off, on, torch).
- **Library Export:** Re-exported `FlashMode` from the core library to simplify integration for consumers.

changed:
- **Alignment Reset:** The alignment guidance (green frame) now correctly resets when tapping "Retake".
- **PDF Export Optimization:** Automatically deletes temporary JPG files after PDF generation to minimize local storage usage.
- **Example App Enhancement:** Added direct file opening for generated PDFs using `open_file`.
- **Image Processing:** Updated `ImageProcessingService` to support multiple output formats.
- **Dependencies:** Added `pdf` package (^3.11.2) for PDF generation. Downgraded `image` package to ^4.5.4 for compatibility.

notes:
- All new parameters are optional with sensible defaults.
- Existing code continues to work without modifications (JPG is default).
- PDF generation only occurs when `outputFormat` is set to `DocumentOutputFormat.pdf`.
- See `example/lib/export_format_example.dart` for usage examples of all formats.

---

# 2.2.1 - 2.2.3
- Update Readme.md
- Update metadata
- Update example

# 2.2.0
added:
- **Major internal refactoring:** Separated UI and business logic for better maintainability.
- **Improved Architecture:**
  - UI split into `DocumentCameraPreviewLayer` and `DocumentCameraOverlayLayer`.
  - State management and business logic extracted into `DocumentCameraLogic`.
- **New styling parameters:**
  - `showDetectionStatusText` in `DocumentCameraFrame`: Toggle live detection guidance text.
  - `showInstructionText` in `DocumentCameraInstructionStyle`: Toggle top instruction text.
  - `topPosition` and `rightPosition` in `DocumentCameraSideIndicatorStyle`: Precise control over side indicator placement.
- **Enhanced Internal Services:**
  - **`DocumentDetectionService` Optimization**:
    - Added **Letterbox Correction**: Accounts for camera sensor aspect ratio vs display area to ensure precise frame alignment.
    - Added **Best-Candidate Selection**: Intelligently picks the best document candidate based on aspect ratio and area.
    - Added **Live Guidance Engine**: Generates real-time user hints ("Move closer", "Move right", etc.) via `detectionStatusNotifier`.
    - Added **Screen-Space Mapping**: Automatically maps detection coordinates to screen pixels for overlay rendering, including mirroring support for front cameras.
  - **`ImageConverterService` Robustness**:
    - Hardened conversion paths for `BGRA8888` (iOS) and `NV21/YUV420` (Android).
    - Added **Stride (BytesPerRow) Handling** to prevent image skewing/distortion on various hardware.

changed:
- `DocumentCameraFrame` widget is now more efficient and easier to customize.
- Refactored internal components for a cleaner codebase.

# 2.1.0 - 2.1.1
added:
- **On-device OCR (text extraction):** Optional text recognition via `enableExtractText`.
- **`enableExtractText`** parameter: When `true`, runs OCR after capture and sets `DocumentCaptureData.frontOcrText` and `backOcrText` before calling the save callback (no API key or internet required).
- **`OcrService`** class: Reusable on-device OCR using Google ML Kit (Latin script; English and other Latin-based languages). Exported from the package for custom use.
- **`DocumentCaptureData.frontOcrText`** and **`DocumentCaptureData.backOcrText`**: Optional extracted text when `enableExtractText` is true.
- Dependency: `google_mlkit_text_recognition` for OCR.

changed:
- **`onDocumentSaved`**: New preferred callback name (replaces `onBothSidesSaved`). Fits both one-sided documents (e.g. passport) and two-sided (e.g. ID). Callback receives `DocumentCaptureData` with image paths and, when `enableExtractText` is true, `frontOcrText` and `backOcrText`.
- **`onBothSidesSaved`** is deprecated; use `onDocumentSaved`. The deprecated callback still works for backward compatibility.
- **`DocumentCaptureData`** model: Now holds optional `frontOcrText` and `backOcrText`; doc comment updated for one-sided vs two-sided use.

notes:
- OCR supports **Latin script only** (English, etc.). Arabic is not supported by ML Kit's on-device model.
- Android: `minSdk` 21+ required. iOS: platform 15.5+ and armv7 exclusion recommended for ML Kit.

# 2.0.1 - 2.0.4
- Update Readme.md
- Update metadata

# 2.0.0
added:
- Modular styling system with dedicated style classes:
  - `DocumentCameraAnimationStyle`
  - `DocumentCameraFrameStyle`
  - `DocumentCameraButtonStyle`
  - `DocumentCameraTitleStyle`
  - `DocumentCameraSideIndicatorStyle`
  - `DocumentCameraProgressStyle`
  - `DocumentCameraInstructionStyle`
- Auto-capture functionality via `enableAutoCapture` parameter.
- Error handling with `onCameraError` callback.
- Enhanced animation using `FrameCaptureAnimation`.
- Performance boost using `ValueListenableBuilder` with `child`.
- Complete Dart documentation for all style properties.

changed:
- BREAKING: Replaced individual style params with grouped `style` objects.
- BREAKING: Constructor now uses style classes (`buttonStyle`, `animationStyle`, etc.).
- Optimized animation rendering and reduced rebuilds.
- Refactored code for better structure and performance.

migration_guide:
before: |
```dart
DocumentCameraFrame(
  captureButtonStyle: buttonStyle,
  captureButtonAlignment: Alignment.center,
  captureButtonPadding: EdgeInsets.all(16),
  capturingAnimationDuration: Duration(seconds: 1),
)
```
after: |
```dart
  DocumentCameraFrame(
  buttonStyle: DocumentCameraButtonStyle(
  captureButtonStyle: buttonStyle,
  captureButtonAlignment: Alignment.center,
  captureButtonPadding: EdgeInsets.all(16),
  ),
  animationStyle: DocumentCameraAnimationStyle(
  capturingAnimationDuration: Duration(seconds: 1),
  ),
)
```

# 1.0.9 - 1.0.4
- Update `examples.gif`
- Update Readme.md
- Update metadata

# 1.0.3
- Update metadata

# 1.0.2
- Update metadata

# 1.0.0
added:
- Two-sided document capture: front and back.
- Callbacks: `onFrontCaptured`, `onBackCaptured`, `onBothSidesSaved`.
- Custom titles and instructions per side.
- Navigation controls and side indicator UI.
- Animated progress bar and frame flip transitions.
- Camera switching via button.

changed:
- BREAKING: Replaced `onSaved` with `onBothSidesSaved`.
- Refactored to support two-sided logic and flow.
- Enhanced transitions and layout handling.

fixed:
- Better capture reset flow.
- Improved multi-side state handling.
- Camera-related error recovery.

# 0.1.6
- Update metadata.

# 0.1.5
features:
- Added camera switch icon.
  fixes:
- `retakeButtonText` and `saveButtonText` now display correctly.
- Custom camera selection (not hardcoded to ID 0).

# 0.1.4
- Update Readme.md.

# 0.1.3
- Update metadata.

# 0.1.2
- Added `showCloseButton` flag.
- Frame animation duration reduced to `400ms`.

# 0.1.0
- Redesigned `DocumentCameraFrame` UI.
- Added:
  - `captureOuterCircleRadius`
  - `captureInnerCircleRadius`
- Smooth container open animation (bottom to top).
- Documentation updated accordingly.

# 0.0.9
- Add `example.gif`
- Update Readme.md.

# 0.0.8
- Add `example.mp4`
- Update Readme.md.

# 0.0.7 to 0.0.2
- README and metadata updates.

# 0.0.3
- Fixed deprecated usage in `DocumentCameraFramePainter`:
  - Changed `Colors.black.withOpacity(0.5)` to `Colors.black.withAlpha(127)`.

# 0.0.1
- Initial release.
