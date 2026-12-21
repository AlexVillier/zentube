---
applyTo: "index.html"
---

# iOS PWA and browser behavior

- Preserve the viewport configuration, `viewport-fit=cover`, Apple PWA metadata, and safe-area-aware layout unless the task explicitly changes them.
- Check both touch and pointer interactions, scrolling, orientation changes, standalone display, fullscreen behavior, and browser chrome/viewport changes.
- Keep `playsinline` behavior and the app's background-audio and Media Session integration in mind when changing video or navigation behavior.
- Feature-detect optional browser APIs and provide a graceful fallback. Do not assume that desktop Safari/Chrome behavior matches iOS Safari.
- Respect reduced motion, keyboard accessibility, readable contrast, and appropriately labeled controls when modifying UI.
- Do not add a service worker, web app manifest, or offline-caching behavior on assumption alone; inspect the repository and make such additions only when the task requires them.
- Validate on iOS Safari and, where relevant, installed standalone mode. If those environments are unavailable, report that limitation rather than claiming device compatibility.
