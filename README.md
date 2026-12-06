# Scan

An Android computer vision prototype exploring real-time face detection and camera-frame processing.

![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF) ![Status](https://img.shields.io/badge/Status-Historical%20prototype-64748b)

## Features

- Live camera preview using CameraView.
- Face detection using Google ML Kit.
- Bounding-box overlay with orientation and front-camera coordinate correction.
- Background frame processing with busy-frame dropping.
- Device sensor and rotation experiments.

## Tech stack

Kotlin · Android SDK · Google ML Kit · CameraView · AndroidX

## Getting started

```bash
git clone https://github.com/alroy214/Scan.git
```

Open the project in Android Studio, sync Gradle, and run the app on a camera-equipped Android device. Camera access and compatible dependencies are required.

## Project status

A historical 2021 computer vision experiment. It detects face geometry; it is not an identity recognition system. The original build has not been verified against current Android tooling.
