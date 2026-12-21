---
applyTo: "index.html"
---

# Playback changes

- Before editing, trace the relevant state and event flow through `openPlayer`, `initFrameLockedPlayback`, `autoUpgradeQuality`, and the playback/session helpers. The exact responsibilities may evolve; inspect the current code rather than relying on these names alone.
- The `<audio id="master-audio-element">` is the playback clock. The two `<video>` elements are muted visual renderers, with active/staged roles used for quality handoffs. Preserve synchronization and avoid exposing a staged frame before it is ready.
- Account for buffering, metadata/decode readiness, stalls, seeking, end-of-video tolerance, rapid video changes, and cancellation of stale async work.
- Keep Media Session state and action handlers, custom controls, wake-lock handling, and visibility behavior consistent with actual playback state.
- Preserve existing DOM IDs and globally callable functions referenced by inline HTML handlers.
- Do not assume audio is routed through Web Audio: verify the current implementation and update documentation if the implementation and README disagree.
- When validating, cover initial play, pause/resume, seeking, quality upgrade, switching videos during loading, background/foreground transitions, and failed streams. Use real iOS Safari or standalone-PWA testing for device-specific behavior when available.
