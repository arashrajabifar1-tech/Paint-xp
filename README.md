# XP Paint | Classic Windows Paint for Web & Android

<p align="center">
  <strong>A lightweight, local-first drawing app inspired by Windows XP Paint</strong><br/>
  <em>نقاشی کلاسیک با ابزارهای کاربردی، نسخه وب و بسته‌بندی اندروید</em>
</p>

<p align="center">
  <a href="https://github.com/arashrajabifar1-tech/Paint-xp/actions/workflows/android-apk.yml"><strong>Android build workflow</strong></a>
  ·
  <a href="ANDROID-BUILD-FA.md"><strong>Android build guide</strong></a>
  ·
  <a href="README-FA.md"><strong>راهنمای فارسی</strong></a>
</p>

<p align="center">
  <img alt="Android APK build" src="https://github.com/arashrajabifar1-tech/Paint-xp/actions/workflows/android-apk.yml/badge.svg?branch=main"/>
  <img alt="HTML5 Canvas" src="https://img.shields.io/badge/HTML5-Canvas-orange?logo=html5&logoColor=white"/>
  <img alt="Capacitor" src="https://img.shields.io/badge/Android-Capacitor-119EFF?logo=capacitor&logoColor=white"/>
  <img alt="App version" src="https://img.shields.io/badge/source-0.10.2-blue"/>
</p>

## Overview

XP Paint recreates the familiar Windows Paint workflow in a browser-friendly application, with a native Android packaging path. The app focuses on practical drawing tools, a compact classic interface and local-first handling of user artwork.

**Source package version:** `0.10.2`  
**Web entry point:** `index.html`  
**Android bridge:** Capacitor + small native Java plugins  
**Data model:** drawings stay on the user's device unless they export or share them.

## Features

- Classic menu, toolbox, palette and drawing canvas.
- Pencil, brush, airbrush, eraser, fill, color picker, selection, text and shape tools.
- Zoom, grid, thumbnail, resize, flip/rotate, stretch/skew, invert and print.
- Browser image import/export and local autosave.
- Installable PWA with an offline shell after the first successful load.
- Android app label and launcher icon: **XP Paint**.
- Native Android image saving: PNG/JPEG/GIF/WebP under `Pictures/XP Paint`; BMP/TIFF under `Downloads/XP Paint`.
- Native Exit action waits for a requested save operation to finish before closing.

## Run locally

1. Clone or download the repository.
2. Open `index.html` in a modern browser.
3. For PWA and service-worker behavior, serve the files from localhost or HTTPS.

## Build Android APK

See [ANDROID-BUILD-FA.md](ANDROID-BUILD-FA.md). The **Build Android APK** GitHub Actions workflow runs source checks, prepares the Capacitor web project, installs the native bridge and builds a debug APK.

A debug-signed APK is intended for testing, not as a Play Store production-signed release. Verify the run, artifact and source commit before installing or sharing a build.

## Quality checklist

- Test drawing tools, selection, text, shapes, undo/redo and image export.
- Test touch gestures, viewport scaling and orientation on a physical Android device.
- Test image saving for each supported format and verify the resulting file.
- Test PWA installation and offline launch over HTTPS or localhost.
- Confirm the APK artifact belongs to the intended source commit.

## Known scope

The Layers panel is currently a UI prototype; true independent multi-layer compositing is not implemented yet. Do not describe multi-layer editing as a completed feature until it has its own data model, compositing engine and regression tests.

## License and attribution

Original source code and documentation covered by this repository's license are released under **Apache License 2.0**. Commercial use, modification and redistribution are permitted under its terms. Preserve the copyright and attribution notices in `NOTICE` as required by the license.

This license does **not** automatically cover third-party libraries, fonts, artwork, icons, music, sound effects, binaries, or trademarks. Their respective rights and licenses remain in force. See [LICENSE-SCOPE.md](LICENSE-SCOPE.md) and [NOTICE](NOTICE). The Tizandish name and logo are not licensed for unrestricted use.
## فارسی

**XP Paint** یک برنامه نقاشی سبک با ظاهر کلاسیک Windows XP Paint است که هم در مرورگر اجرا می‌شود و هم مسیر ساخت APK اندروید دارد.

امکانات شامل قلم، قلم‌مو، اسپری، پاک‌کن، سطل رنگ، انتخاب رنگ، متن، شکل‌ها، برش و تغییر اندازه، چرخش، ذخیره محلی و خروجی گرفتن از تصویر است.

- نسخه ثبت‌شده بسته: **0.10.2**
- راهنمای ساخت APK: [ANDROID-BUILD-FA.md](ANDROID-BUILD-FA.md)
- راهنمای فارسی: [README-FA.md](README-FA.md)

پنل Layers فعلاً نمونه اولیه است و ترکیب واقعی چند لایه مستقل هنوز پیاده‌سازی نشده است. فایل‌های نقاشی نیز به‌صورت پیش‌فرض به سرور ارسال نمی‌شوند.
