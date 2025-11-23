# Real-Time Edge Detection Viewer

This project demonstrates an Android application that captures camera frames, processes them using OpenCV (C++) via JNI, and renders the result using OpenGL ES. It also includes a minimal TypeScript web viewer.

## Prerequisites

1.  **Android Studio** with NDK and CMake installed.
2.  **OpenCV for Android SDK**.
    *   Download from [OpenCV Releases](https://opencv.org/releases/).
    *   Extract the SDK.
3.  **Node.js & npm** (for the web viewer).

## Setup & Build

### 1. Android Application

**OpenCV Configuration:**
You need to tell CMake where to find the OpenCV Android SDK.
1.  Open `app/src/main/cpp/CMakeLists.txt`.
2.  Uncomment and adjust the `set(OpenCV_DIR ...)` line to point to your unpacked OpenCV SDK `sdk/native/jni` directory.
    *   Example: `set(OpenCV_DIR "C:/path/to/opencv-android-sdk/sdk/native/jni")`
3.  Uncomment `find_package(OpenCV REQUIRED)` and `${OpenCV_LIBS}` in `target_link_libraries`.

**Build:**
*   Open the project in Android Studio.
*   Sync Gradle.
*   Run on an Android device (Physical device recommended for Camera performance).

### 2. Web Viewer

The web viewer is located in the `web/` directory.

1.  Navigate to the web directory:
    ```sh
    cd web
    ```
2.  Install dependencies (if any) and build:
    *   Since this is a minimal setup without `package.json` dependencies for simplicity, ensure you have `typescript` installed globally or configure a local environment.
    *   Compile the TypeScript code:
        ```sh
        tsc
        ```
3.  Open `index.html` in a browser.

## Architecture

*   **app/src/main/java**: Contains `MainActivity` (CameraX setup) and `MyGLRenderer` (OpenGL rendering).
*   **app/src/main/cpp**: Contains `native-lib.cpp` (JNI interface, OpenCV `Canny` edge detection) and `CMakeLists.txt`.
*   **web/**: Contains the TypeScript project for the web viewer.

## Tech Stack

*   **Android**: CameraX, Java
*   **Native**: C++, OpenCV, JNI
*   **Rendering**: OpenGL ES 2.0
*   **Web**: TypeScript, HTML5 Canvas
