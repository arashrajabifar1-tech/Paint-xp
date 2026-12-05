# Agent guide — XP Paint

## Project facts
- Lightweight Windows XP Paint-inspired browser app with an Android Capacitor packaging path.
- Main web entry: `index.html`; Android build instructions: `ANDROID-BUILD-FA.md`.
- README documents source package v0.10.2. Verify actual source and workflow before changing versions.
- The Layers panel is a prototype; independent multi-layer compositing is not implemented.

## Required safeguards
- Preserve local-first drawings and existing save/export behavior.
- Test undo/redo, pencil, brush, eraser, fill, color picker, selection, text, shapes, resize, rotate and print.
- Verify touch gestures, viewport scaling and orientation on physical Android.
- Validate each exported image by opening it; distinguish debug APK from production-signed package.
- Do not claim real layers until the data model and compositing engine exist.

## Release gate
1. Run source and browser tests.
2. Build the Capacitor Android wrapper.
3. Verify APK package ID, version, signature and artifact source commit.
4. Test image save locations and supported formats on a physical device.
5. Verify PWA offline launch over HTTPS/localhost.

Do not silently discard user artwork or add network upload of drawings.
