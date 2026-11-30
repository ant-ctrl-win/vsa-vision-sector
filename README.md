# VisionSector

**Learn and recognize objects from an Android camera without retraining a neural network on the phone.**

VisionSector is an experimental mobile vision application that combines a pretrained CNN with Vector Symbolic Architectures (VSA). Users name an object and capture several observations; the app aggregates their representations into a class prototype and compares subsequent camera observations against that memory.

The project explores incremental visual learning under mobile constraints: camera processing, on-device inference, representation aggregation, persistence, and integration with a companion knowledge hub.

## Features

- Live camera preview and SSD object localization.
- Multi-shot enrollment of user-defined classes, with eight observations per default session.
- Class archetypes updated without gradient-based CNN training.
- Binary VSA similarity with unknown and ambiguous outcomes.
- Temporal smoothing of bounding boxes and recognition verdicts.
- Local archetype storage and a REST client for downloading VSHub module bundles.

## Architecture

The recognition path on `main` is:

```text
CameraX -> SSD / MediaPipe -> crop and square padding
        -> MobileNetV2 / TensorFlow Lite -> 10,000-dimensional VSA projection
        -> class archetypes -> binary similarity and thresholds
        -> temporal stabilization -> camera overlay
```

Enrollment accumulates observations into continuous archetypes. Recognition uses binary representations for comparison. The CNN weights remain fixed: learning changes the representation memory.

Detection and recognition are separate. The detector proposes a region; the learned memory supplies the user-defined class. VSA is the original design, not a claim that random projection improves CNN feature geometry.

## Implementation status

| Component | Status |
| --- | --- |
| Camera, SSD detection, V2/VSA recognition | Implemented on `main` |
| Multi-shot learning and local storage | Implemented on `main` |
| VSHub module download client | Implemented; requires a configured server |
| MobileNetV4 export and Android wrapper | Experimental [`feat/latent-v4` branch](https://github.com/ant-ctrl-win/vsa-vision-sector/tree/feat/latent-v4) |
| Direct classification in continuous CNN space | Investigated; not the recognition path on `main` |
| Multi-object recognition | Not supported by the current single-result pipeline |
| FastViT | Not integrated in this repository |

The V4 work is not a completed replacement of the V2/VSA classifier. Model export and runtime validation do not establish end-to-end accuracy or camera latency. No cross-backbone performance ranking is claimed here.

## Technology

Java, Android Views, CameraX, MediaPipe Tasks Vision, TensorFlow Lite, Retrofit/Gson, and Gradle Kotlin DSL.

The app declares minimum Android API 24 and compile/target API 34. Java source compatibility is 11; the JDK running Gradle must also support the Android Gradle Plugin version declared in the selected branch.

## Run locally

1. Clone the application:

   ```bash
   git clone https://github.com/ant-ctrl-win/vsa-vision-sector.git
   cd vsa-vision-sector
   ```

2. Open the project in Android Studio, install Android SDK Platform 34, and select a Gradle JDK compatible with `gradle/libs.versions.toml`.
3. Sync dependencies. The baseline models and VSA assets are included in `app/src/main/assets`.
4. Run the `app` configuration on a camera-equipped Android device and grant camera permission.

Build a debug APK from a configured environment:

```powershell
# Windows
.\gradlew.bat :app:assembleDebug
```

```bash
# macOS / Linux
./gradlew :app:assembleDebug
```

The output is under `app/build/outputs/apk/debug/`. A physical device is preferable for camera and inference evaluation. These instructions are not a claim of validation on every device or toolchain.

### Learn an object

Tap **+**, enter a class name, and keep the object visible while acquisition completes. The app aggregates the observations into an archetype for subsequent recognition. The learning dialog also supports adding observations to an existing class.

Use varied views and backgrounds when assessing recognition. A completed enrollment session does not establish accuracy outside those conditions.

### Connect to VSHub

On `main`, the server address is configured in [RetrofitClient.java](app/src/main/java/com/antonio/visionsector/network/RetrofitClient.java). The checked-in address is a development endpoint; configure a reachable server for module downloads. Camera inference and local enrollment execute on the device.

Companion repositories:

- [VisionSector Frontend](https://github.com/ant-ctrl-win/VisionSector-Frontend): web landing page and module dashboard.
- [VisionSector VSHub](https://github.com/ant-ctrl-win/VisionSector-VSHub): Java REST backend and persistent module storage.

The companion repositories currently require repository access. Their source publication is separate from this Android repository.

## Code map

Paths below are relative to `app/src/main/java/com/antonio/visionsector/`.

| Path | Responsibility |
| --- | --- |
| `ui/MainActivity.java` | Camera, enrollment, recognition, and UI coordination |
| `ui/TrackingOverlayView.java` | Detection rendering |
| `ui/DetectionStabilizer.java` | Temporal smoothing |
| `detector/SsdExtractor.java` | Detector configuration and ROI extraction |
| `encoder/FeatureEncoder.java` | CNN feature extraction |
| `engine/learning/LearningSessionManager.java` | Multi-shot acquisition and bundling |
| `engine/vsa/` | Projection, vector operations, and statistics |
| `utils/LocalStorageManager.java` | Local module persistence |
| `network/` | REST interface and transfer objects |

## Limits and research direction

The current detector returns at most one object per frame. Unknown/ambiguous decisions use heuristic thresholds; the UI score is not a calibrated probability. Recognition depends on detector coverage, enrollment diversity, lighting, background, and the pretrained encoder.

The VSA projection adds work after CNN inference. A research direction is direct statistical classification in continuous encoder space, followed by evaluation of shared features for multiple objects. Changing the encoder changes the representation space; existing archetypes cannot be assumed compatible.

Model inference time, camera latency, and recognition accuracy are separate measurements. This README does not present isolated encoder timings as an application frame rate.

## License

No project license is currently included. Public source availability alone does not grant reuse or redistribution rights; model assets may have separate terms.
