# XP Paint

A classic Windows XP-style drawing application by Tizandish Studio.

[![Repository](https://img.shields.io/badge/GitHub-Source-181717?logo=github)](https://github.com/arashrajabifar1-tech/Paint-xp)

## Overview

XP Paint recreates the familiar Windows XP Paint workflow in a browser-friendly application, with an Android packaging path. The project focuses on practical drawing and image-editing tools, a compact classic interface, and local-first handling of user drawings.

## Features

- Classic Paint menus, toolbox, palette and drawing canvas
- Pencil, brush, airbrush, eraser, fill, picker, selection, text and shape tools
- Zoom, grid, thumbnail, resize, flip/rotate, stretch/skew, invert and print
- Import and export common image formats from the browser
- Browser autosave and installable offline PWA
- Android app label and launcher icon: **XP Paint**
- Android PNG/JPEG/GIF/WebP saving to `Pictures/XP Paint`; BMP/TIFF to `Downloads/XP Paint`
- Android native Exit command that waits for any requested save to finish before closing

## Run locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. For PWA and service-worker testing, serve the project from localhost or HTTPS.

## Android APK

See [ANDROID-BUILD-FA.md](ANDROID-BUILD-FA.md). GitHub Actions builds the debug APK from **Actions → Build Android APK → Run workflow**.

A debug APK is intended for testing, not as a Play Store production-signed release. Verify the workflow run and artifact version before installing or distributing a build.

## Testing and release checklist

- Check drawing tools, selection, text, shapes, undo/redo and image export in a current desktop browser.
- Check touch input, canvas scaling and file saving on a real Android device.
- Test PWA installation and offline behavior over HTTPS or localhost.
- Verify the APK workflow completed successfully and that the artifact matches the source commit.

## Honest scope notes

The current UI exposes a prototype Layers panel, but true independent multi-layer compositing is not implemented yet. Drawings stay on the device unless the user explicitly exports or shares them.

## Feedback

Issues and constructive suggestions are welcome through the repository's GitHub Issues page.
