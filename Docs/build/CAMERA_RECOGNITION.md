# Camera recognition and card identification

[TOC|Camera recognition]

## Motivation

DeckKernel connects physical Magic cards to the existing Scryfall data model.
The camera application demonstrates the distinction between tracking a physical
object, recognizing its artwork and Oracle identity, and identifying an individual
printing. A visual match is evidence, not a guarantee of unique printing identity.

## Prerequisites

Use the C++Builder 13 Developer Command Prompt from the repository root.
Run the [DeckKernel bootstrap](../preparation/BOOTSTRAP.md) to prepare the locked
BuildEngine DLL packages and Ninja. No alternative compiler or static OpenCV build
is required. The camera target requires OpenCV 5.0 (core, imgproc, imgcodecs,
geometry, features, video), SDL2 and Skia. Live capture requires OpenCV videoio.
PostgreSQL artwork matching and Tesseract OCR are enabled by default; OCR requires
the pinned Leptonica package and eng.traineddata. CMake fails explicitly if required
dependencies are missing.

For database-backed recognition, complete [PostgreSQL setup](../preparation/POSTGRESQL_SETUP.md)
and populate Scryfall card, face, printing and image records using the
[first connection test](FIRST_CONNECTION_TEST.md). Reuse the existing scan index;
do not re-import or re-download images merely to test the camera.

## Prepare the offline feature index

The separate scantest creates version-1 dHash64/ORB features from committed image
assets. It skips records already indexed and can run independently of the downloader.

```cmd
cmake -S test/scantest -B test/scantest/build/Release -G Ninja -DCMAKE_BUILD_TYPE=Release
```

```cmd
cmake --build test/scantest/build/Release --parallel 4
```

```cmd
cmake --install test/scantest/build/Release
```

```cmd
apps\Release\deckkernel_card_scantest.exe --all --batch-size=32
```

## Build and install Release

```cmd
git pull --ff-only origin main
```

```cmd
cmake -P bootstrap/Bootstrap.cmake
```

```cmd
cmake -S test/camerarecognition -B test/camerarecognition/build/Release -G Ninja -DCMAKE_BUILD_TYPE=Release
```

```cmd
cmake --build test/camerarecognition/build/Release --parallel 4
```

```cmd
ctest --test-dir test/camerarecognition/build/Release --output-on-failure
```

```cmd
cmake --install test/camerarecognition/build/Release
```

The pinned runtime helper stages the DLL dependencies beside the build executable
and installs them into apps/Release. The OCR model is installed into tessdata.
Debug uses the corresponding Debug build directory, build type and apps/Debug.

## Run the application

### Graphical start and camera selection

The current application is a native Windows GUI with an SDL2/Skia settings
window and recognition dashboard. Start it without arguments to load the
saved JSON settings. On the first launch, or if the settings are invalid,
the graphical settings dialog opens automatically.

```cmd
apps\Release\deckkernel_camera_recognition_test.exe
```

Force the settings dialog to open:

```cmd
apps\Release\deckkernel_camera_recognition_test.exe --settings
```

| Setting | Available values |
|---|---|
| Camera device | Enumerated camera names and indices |
| Resolution | 3840 x 2160, 2560 x 1440, 1920 x 1080, 1280 x 720, 640 x 480 |
| Frame rate | 30, 25, 20, 15 FPS |
| Card top edge | Automatic, Top, Bottom, Left, Right |
| Save event images | Enabled / Disabled |
| Verbose diagnostics | Enabled / Disabled |
| Table autofocus | Enabled / Disabled |

Use the left/right arrows to change values, Up/Down to select a field,
Enter or Start camera to accept, and Escape to cancel. The dialog enumerates
devices without opening them. Resolution and frame rate are requests;
the camera driver determines the actual negotiated mode. Graphical startup
selects DirectShow and enables database-backed artwork matching.

The accepted configuration is persisted in
`.cache/camera-recognition/camera-settings.json`, relative to the working
directory. The running dashboard also exposes Options (keyboard O).
Changes to capture settings are saved for the next start, not applied by
reopening the camera during an active session.

### Explicit diagnostic and replay modes

For explicit input modes, select exactly one input source. Camera indices
depend on the backend and host. To bypass the graphical settings and choose
camera 0 directly:

```cmd
apps\Release\deckkernel_camera_recognition_test.exe --camera=0 --verbose
```

For geometry and tracking without database matching:

```cmd
apps\Release\deckkernel_camera_recognition_test.exe --camera=0 --no-artwork --verbose
```

For a saved original photograph (replace the example path with an existing file):

```cmd
apps\Release\deckkernel_camera_recognition_test.exe --image=card.png --ocr --save-events --verbose
```

For an already rectified frozen input, bypass camera detection and replay the
database matcher directly:

```cmd
apps\Release\deckkernel_camera_recognition_test.exe --frozen-image=card-frozen.png --verbose
```

Verbose logs are written to .cache/camera-recognition/verbose.log. Evidence
image writing is opt-in through --save-events. Do not commit private photographs.

## Recognition pipeline

```mermaid
flowchart TD
  A[Camera frame] --> B[Outer card contour and layout]
  B --> C[Physical card tracking]
  C --> D[Perspective correction and quality selection]
  D --> E[Immutable frozen capture]
  E --> F[Artwork dHash and ORB search]
  F --> G[Oracle identity and printing candidates]
  G --> H[Whole-card and local region comparison]
  H --> I{Ambiguous printing?}
  I -->|Yes| J[Lower-margin OCR and candidate comparison]
  I -->|No| K[Display reference and evidence]
  J --> K
  K --> L[Manual selection or unresolved result]
  L --> M[Card removal resets session]
```

The physical card tracker uses Shi-Tomasi features, Lucas-Kanade optical flow
and a RANSAC homography. The planar mapping relates homogeneous image coordinates
by a projective transformation:

$$\lambda \mathbf{x}'=H\mathbf{x}.$$

A dHash encodes neighboring grayscale intensity comparisons; Hamming distance
counts differing bits between two hashes. ORB provides local binary descriptors
for candidate retrieval. Full-card and local-region comparisons distinguish
printings that share artwork. OCR corroborates candidate set codes and collector
numbers; it does not invent an identity.

The left frozen image remains unchanged during printing selection. Left/Right
changes the selected reference, Enter confirms the manual choice. Card removal
resets the physical session. The matching thresholds are provisional, not calibrated
probabilities. Nonstandard layouts, glare, occlusion and nearly identical prints
remain difficult.

## Source structure

| Source | Responsibility |
|---|---|
| main.cpp | Input modes, camera orchestration and self-test |
| CameraCardSession.h | Physical card session |
| CameraPhysicalTracker.h | Tracking and geometric lock |
| CameraCardLayout.h | Card structure and orientation |
| CameraImageQuality.h | Image quality selection |
| CardImageMatcher.h | Asynchronous PostgreSQL candidate matching |
| CameraOcrZones.h | OCR regions |
| CameraDashboard.h | SDL2/Skia visualization |
| CameraDeviceEnumeration.cpp | Camera enumeration |
| native_camera.cpp | Independent DirectShow hardware probe |

## Camera diagnostics

Check available DirectShow devices independently of OpenCV:

```cmd
apps\Release\deckkernel_native_camera_probe.exe --list
```

```cmd
apps\Release\deckkernel_native_camera_probe.exe --device=0 --seconds=8
```

```cmd
apps\Release\deckkernel_camera_recognition_test.exe --probe-camera=0 --verbose
```

A successful device open does not prove that valid pixels arrive. Check nonblack
frames and physical camera activation before tuning recognition. DirectShow probe
indices need not correspond to OpenCV camera indices.

## Verification

The registered CameraRecognitionStateMachine CTest exercises synthetic state
transitions without a physical camera. Live verification should cover stable
presentation, rotation, perspective, removal and reinsertion, shared artwork
across printings, weak OCR and missing reference images. Check that uncertain
results are not reported as uniquely identified printings.

Native BCC64X execution and recognition accuracy of the current revision are
not verified by this documentation update. The implementation and options are
documented from the current source, not from newly executed hardware tests.
