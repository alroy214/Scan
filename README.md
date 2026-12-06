# Scan

An Android computer vision prototype exploring the path from camera frames to on-screen face geometry, with asynchronous processing and explicit coordinate transformations.

![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF) ![Status](https://img.shields.io/badge/Status-Historical%20prototype-64748b)

## Engineering approach

- **Frame processing:** CameraView frames are converted to ML Kit input images and submitted through a dedicated background executor.
- **Backpressure:** synchronized processing state drops incoming frames while detection is busy rather than building a frame queue.
- **Coordinate mapping:** rotation-dependent dimensions, independent axis scaling and front-camera mirroring transform detection bounds into overlay coordinates.
- **Rendering:** results are dispatched to the UI thread and drawn by a custom Canvas view. ML Kit tracking IDs are used internally, not for identity recognition.

## Tech stack

Kotlin · Android SDK · Google ML Kit · CameraView · AndroidX

## Getting started

```bash
git clone https://github.com/alroy214/Scan.git
```

Open the project in Android Studio, sync Gradle, and run the app on a camera-equipped Android device. Camera access and compatible dependencies are required.

## Project status

A historical 2021 computer vision experiment. It detects face geometry; it is not an identity recognition system. The original build has not been verified against current Android tooling.
