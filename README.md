# PELab

<p align="center">
  <img src="docs/assets/pelab-icon.png" alt="PELab icon" width="128">
</p>

**English** | [简体中文](README.zh-CN.md) | [Français](README.fr.md)

## Overview

PELab (Penguito Effect Lab) is an Android camera and photo editing project built from scratch to explore and demonstrate mobile graphics rendering. You can take photos with real-time filters or import a local image, edit it, preview the result, and save it to the gallery.

## Key Features

### 1. Live Capture

<table>
  <tr><th align="center" nowrap>Feature</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Switch cameras</td><td>Tap the camera switch button to move between the front and rear cameras in the live viewfinder.</td></tr>
  <tr><td align="center" nowrap>1–3× digital zoom</td><td>Spread or pinch two fingers on the preview to zoom in or out.</td></tr>
  <tr><td align="center" nowrap>Tap to focus</td><td>Tap the area you want to focus on to display the focus ring and exposure control.</td></tr>
  <tr><td align="center" nowrap>Exposure compensation</td><td>Drag the sun icon next to the focus ring up or down to brighten or darken the preview. The controls hide after about 3 seconds of inactivity.</td></tr>
  <tr><td align="center" nowrap>Edit after capture</td><td>Press the shutter to turn the current rendered frame into a photo and open it in the editor with the capture filter applied.</td></tr>
</table>

### 2. LUT Filters

<table>
  <tr><th align="center" nowrap>Feature</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Filter selection</td><td>Choose from five built-in LUT filters in the live camera preview or while editing an image imported from the gallery.</td></tr>
  <tr><td align="center" nowrap>Intensity control</td><td>Drag the slider from 0 to 100. At 0, you see the image before the filter. At 100, you see the full filter effect.</td></tr>
  <tr><td align="center" nowrap>Filter comparison</td><td>Press and hold the compare button to see the image before the filter. Release it to restore the selected intensity.</td></tr>
</table>

### 3. Image Adjustments

<table>
  <tr><th align="center" nowrap>Feature</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Light</td><td>Adjust brightness, contrast, and exposure, or fine-tune the light and dark areas separately with the highlights and shadows controls.</td></tr>
  <tr><td align="center" nowrap>Color</td><td>Use warmth and tint to shift the color balance, and saturation and vibrance to adjust color intensity.</td></tr>
  <tr><td align="center" nowrap>Details</td><td>Add grain for texture or apply a vignette to darken the edges.</td></tr>
  <tr><td align="center" nowrap>Live preview and comparison</td><td>Drag a slider to see changes in real time. Press and hold the compare button to preview the current category at its default settings, then release it to restore your adjustments.</td></tr>
</table>

### 4. Fixed-Ratio Cropping

<table>
  <tr><th align="center" nowrap>Feature</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Aspect ratio</td><td>Choose the original aspect ratio, 1:1, 4:3, 3:4, 16:9, or 9:16.</td></tr>
  <tr><td align="center" nowrap>Composition</td><td>Use the rule-of-thirds grid to position your subject. Drag inside the frame to move it, or drag a corner to resize it while keeping the selected ratio.</td></tr>
  <tr><td align="center" nowrap>Crop preview</td><td>The app applies the crop when you open the save preview. Returning to the editor preserves the crop frame’s position and size.</td></tr>
</table>

### 5. Import and Save

<table>
  <tr><th align="center" nowrap>Feature</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Import a local image</td><td>Select one image with the system photo picker to open it directly in the editor.</td></tr>
  <tr><td align="center" nowrap>Preview and save</td><td>Preview the finished edit, then save it as a JPEG to the system gallery.</td></tr>
</table>

## Project Architecture

<p align="center">
  <img src="docs/assets/pelab-architecture.en.svg" alt="PELab project architecture and module dependencies">
</p>

Arrows point to the dependency. The dashed arrow from the camera module to the SDK shows that the camera module reuses the SDK’s preview resolution definitions.

<table>
  <tr><th align="center" nowrap>Module</th><th>Responsibility</th></tr>
  <tr><td align="center" nowrap><a href="app/">app</a></td><td>Provides the home screen and entry points for capture and import, and bundles built-in assets.</td></tr>
  <tr><td align="center" nowrap><a href="render-ui/">render-ui</a></td><td>Implements the capture, editor, and save preview screens in Kotlin and XML, manages the <code>Surface</code> lifecycle, and coordinates the modules.</td></tr>
  <tr><td align="center" nowrap><a href="render-core-permission/">render-core-permission</a></td><td>Checks and requests permissions and handles the results.</td></tr>
  <tr><td align="center" nowrap><a href="render-core-material/">render-core-material</a></td><td>Loads filter assets and adjustment configurations, and handles image imports and gallery saves.</td></tr>
  <tr><td align="center" nowrap><a href="render-core-camera/">render-core-camera</a></td><td>Manages Camera2 devices and preview sessions, including camera switching, zoom, focus, and exposure.</td></tr>
  <tr><td align="center" nowrap><a href="render-sdk/">render-sdk</a></td><td>Exposes the Java <code>RenderEngine</code> API and calls the C++ renderer via JNI on a dedicated render thread. The native layer uses EGL to manage the rendering context and output surface, and OpenGL ES 3.0 to process textures.</td></tr>
</table>

The capture screen passes the input `Surface` created by `RenderEngine` to Camera2. The renderer processes the camera frames and draws them to the screen’s `SurfaceView`. Capture gestures update the Camera2 preview request, while the filter slider sends intensity updates to `RenderEngine`. The editor uses a still image as input and sends image adjustment and filter updates through the same API.

### Rendering Pipeline

<p align="center">
  <img src="docs/assets/pelab-render-flow.en.svg" alt="PELab rendering pipeline, filter bypass, and output paths">
</p>

<table>
  <tr><th align="center" nowrap>Stage</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Input normalization</td><td>Camera frames enter the <code>OES Input Pass</code> through a <code>SurfaceTexture</code>. Still images enter the <code>Bitmap Input Pass</code> as 2D textures. Both paths produce RGBA textures.</td></tr>
  <tr><td align="center" nowrap>Image adjustments</td><td>The <code>Image Pass</code> applies light, color, and detail adjustments in real time.</td></tr>
  <tr><td align="center" nowrap>LUT filtering</td><td>When a filter is selected and its intensity is above 0, the <code>Filter Pass</code> blends the adjusted image with the LUT-mapped result at the selected intensity. Otherwise, the adjusted image goes directly to output.</td></tr>
  <tr><td align="center" nowrap>Screen preview</td><td>The <code>Output Pass</code> draws the final texture to the <code>SurfaceView</code>.</td></tr>
  <tr><td align="center" nowrap>Capture and export</td><td>The SDK reads back the final texture on demand and encodes it as JPEG. The editor applies the crop when opening the save preview.</td></tr>
</table>

## Build Locally

Use JDK 17 and install Android SDK 36.1, NDK 29.0.14206865, and CMake 3.22.1 through Android Studio’s SDK Manager. Run the following command from the repository root.

```bash
./gradlew :app:assembleDebug
```

The debug APK is generated at `app/build/outputs/apk/debug/app-debug.apk`. The minimum Android version is Android 8.0 (API 26). The APK includes native libraries for `arm64-v8a`, `armeabi-v7a`, and `x86_64`.

### Toolchain Versions

<table>
  <tr><th align="center" nowrap>Component</th><th>Version</th></tr>
  <tr><td align="center" nowrap>JDK / JVM target</td><td>17</td></tr>
  <tr><td align="center" nowrap>Android Gradle Plugin</td><td>9.2.1</td></tr>
  <tr><td align="center" nowrap>Gradle Wrapper</td><td>9.4.1</td></tr>
  <tr><td align="center" nowrap>Kotlin</td><td>Kotlin 2.3.10 bundled with AGP</td></tr>
  <tr><td align="center" nowrap>compileSdk</td><td>Android 36.1</td></tr>
  <tr><td align="center" nowrap>targetSdk / minSdk</td><td>36 / 26</td></tr>
  <tr><td align="center" nowrap>NDK</td><td>29.0.14206865</td></tr>
  <tr><td align="center" nowrap>CMake</td><td>3.22.1</td></tr>
</table>

## Current Development Progress

### 1.0

- First official release of PELab, covering the full workflow from live capture or local image import through editing, cropping, preview, and saving.

### 0.8

- Fix issues and expand the app's capabilities.

#### 0.8.1

- Expanded capture-page gesture interactions in `render-ui` and `render-core-camera`.
- Implemented 1–3× pinch zoom and tap-to-focus, including their UI components.

#### 0.8.2

- Added six fixed crop ratios to `render-ui`: original, 1:1, 4:3, 3:4, 16:9, and 9:16.
- Added a crop mask, rule-of-thirds grid, and a movable, proportionally resizable crop frame.

#### 0.8.3

- Added 0–100 filter intensity controls to the capture and editor pages.

### 0.7

- Complete image editing capabilities including lighting, color, and detail adjustments.

#### 0.7.1

- Completed the transfer of all image parameters from the Java SDK through JNI to the Native Renderer and Image Pass.

#### 0.7.2

- Implemented brightness, contrast, exposure, highlights, and shadows adjustments in `render-sdk`.

#### 0.7.3

- Implemented warmth, tint, saturation, and vibrance adjustments in `render-sdk`.

#### 0.7.4

- Implemented grain and vignette adjustments in `render-sdk`.

#### 0.7.5

- Connected the image adjustment interface in `render-ui` and completed the full parameter adjustment pipeline.

### 0.6

- Complete the basic UI for the home, capture, editor, and save preview pages.

#### 0.6.1

- Unified the image source and path data contract between pages in `render-ui`.

#### 0.6.2

- Added a reusable panel UI to `render-ui` as a foundational panel component for the application.

#### 0.6.3

- Refactored the home page UI in `app`.

#### 0.6.4

- Refactored the Capture page UI in `render-ui`.

#### 0.6.5

- Refactored the editor page UI in `render-ui`.
- Added unified material configuration parsing to `render-core-material`.
- Refactored the reusable panel structure to support new feature requirements.

#### 0.6.6

- Refactored the save preview page UI in `render-ui`.

#### 0.6.7

- Unified the deep blue theme colors across `app` and `render-ui`, and added English, Simplified Chinese, and French strings.

### 0.5

- Add support for capturing, importing, and saving images to the gallery.

#### 0.5.1

- Added support for reading the current render result and encoding it as JPEG in `render-sdk`.

#### 0.5.2

- Added photo capture support in `render-ui` and enabled preview by navigating to the editor page.

#### 0.5.3

- Added system single-image selection support in `render-ui`.

#### 0.5.4

- Added local image importing with orientation and size processing in `render-core-material`.

#### 0.5.5

- Completed the rendering pipeline for image input textures in `render-sdk`.
- Refactored `render-sdk` around camera and image rendering modes with a shared post-processing pipeline.

#### 0.5.6

- Added image saving support in `render-core-material`.

### 0.4

- Add support for setting LUT filters.

#### 0.4.1

- Added the filter material model and material loading and copying methods to `render-core-material`.

#### 0.4.2

- Added the `setFilter()` method to `render-sdk`.

#### 0.4.3

- Completed LUT Bitmap decoding and GLES 2D Texture upload in `render-sdk`.

#### 0.4.4

- Implemented the Filter Pass rendering pipeline in `render-sdk`.

#### 0.4.5

- Refactored the Native Renderer by splitting image adjustment and filter features into independent passes.
- Completed testing of the LUT filter feature pipeline in the recorder UI.

### 0.3

- Add basic image adjustment support and implement a 3-pass rendering pipeline.

#### 0.3.1

- Added `ImageParams` to `render-sdk`.

#### 0.3.2

- Enabled the business layer to configure and update image params through `render-sdk`.

#### 0.3.3

- Completed the 3-pass rendering pipeline in `render-sdk`: OES -> normalized buffer -> image adjustment buffer -> `SurfaceView`.

#### 0.3.4

- Implemented brightness adjustment in the `render-sdk` Adjustment Shader.

#### 0.3.5

- Implemented basic warmth adjustment in the `render-sdk` Adjustment Shader.

#### 0.3.6

- Added live brightness and warmth adjustment controls to the Capture page.

### 0.2

- Establish the basic camera rendering path.

#### 0.2.1

- Centralized camera permission checks, requests, and result parsing in `render-core-permission`;
- Added `CaptureActivity` to verify the camera permission gate and basic page lifecycle.

#### 0.2.2

- Added Camera2 device detection before camera creation in `render-core-camera`;
- ~~Added `CameraErrorListener` to report camera access, permission, device detection, and configuration errors to the business layer.~~

#### 0.2.3

- Added `Camera2Manager` to `render-core-camera` to create and manage the lifecycle of `CameraDevice` and `CaptureSession`.

#### 0.2.4

- Added an initialization method to `RenderEngine` in `render-sdk` to create and release the GL environment.

#### 0.2.5

- Added GL rendering in `render-sdk` to complete the preview path from `Camera2` to `SurfaceView`.

#### 0.2.6

- Added front and rear camera switching with frame-time and current FPS display to the Capture page.

#### 0.2.7

- Fixed the selectable preview resolutions to 1280×720 and 1920×1080.

#### 0.2.8

- Added RGBA textures and framebuffers for the fixed portrait specifications in `render-sdk`.

#### 0.2.9

- Completed the OES -> RGBA framebuffer -> `SurfaceView` two-pass rendering path in `render-sdk`.

### 0.1

- Establish the project's foundational architecture and module structure.

#### 0.1.1

- Set up the Android project and define the toolchain versions;
- applicationId: `com.penguito.effectlab`;
- Minimum supported version: Android 8.0 (API 26).

#### 0.1.2

- Completed the Android project's module structure;
- Added the `render-ui`, `render-core-camera`, `render-core-permission`, `render-core-material`, and `render-sdk` Android Library modules.

#### 0.1.3

- Verified the minimal Java → JNI → C++ call path.
- Added the `RenderEngine` Java SDK entry point in `render-sdk` and loaded `libpelab_sdk.so`;
