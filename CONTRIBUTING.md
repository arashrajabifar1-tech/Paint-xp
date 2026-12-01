# Contributing to XP Paint

Thank you for helping improve XP Paint.

## Bug reports
Include the app version, browser or Android version, device model, viewport size, affected drawing tool and exact steps to reproduce the issue. Never attach private artwork without permission.

## Local checks

```bash
npm install
npm test
npm run build:web
```

For Android-specific changes, use the **Build Android APK** workflow and test the resulting debug APK on a physical device.

## Compatibility checklist
- Check pointer and touch input.
- Check canvas scaling, selection, text, shapes and undo/redo.
- Verify export format and the resulting file, not just the download button.
- Check PWA installation and offline launch over HTTPS or localhost.
- Keep the browser and native Android behavior documented separately.

## Scope and assets
The Layers panel is a prototype; independent multi-layer compositing is not yet implemented. Do not describe it as a completed feature. Contribute only assets that may legally be redistributed.
