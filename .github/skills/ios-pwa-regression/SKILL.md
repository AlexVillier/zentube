---
name: ios-pwa-regression
description: Check ZenTube UI and browser integration changes for iOS Safari and installed-PWA regressions.
---

# iOS PWA regression workflow

1. Identify which viewport, safe-area, touch, navigation, video, audio, or Media Session behavior the change affects.
2. Inspect existing metadata, CSS variables, DOM structure, and feature detection in `index.html`. Do not assume a manifest or service worker exists.
3. Check small and large mobile viewports, safe-area edges, touch targets, orientation/resize behavior, and scrolling.
4. For playback-related changes, verify inline video, background audio, lock-screen controls, and return-to-app state.
5. Test in iOS Safari and installed standalone mode when available. Otherwise, separate desktop/browser checks from unverified iOS behavior in the handoff.
6. Keep accessibility intact: controls should remain labeled and operable, with adequate contrast and respect for reduced-motion preferences.
