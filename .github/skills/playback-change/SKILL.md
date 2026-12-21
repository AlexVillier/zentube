---
name: playback-change
description: Safely investigate and implement ZenTube playback, synchronization, adaptive-quality, or Media Session changes.
---

# Playback change workflow

1. Read the applicable playback instructions and inspect the relevant code in `index.html`.
2. Trace how the change interacts with the master audio element, active/staged video elements, playback session state, and asynchronous cancellation.
3. Make the smallest targeted change. Preserve inline-handler globals, existing element IDs, and the active/staged handoff contract.
4. Review behavior for readiness and buffering, seek and pause/resume, rapid video changes, stale callbacks, and cleanup.
5. Validate relevant scenarios: initial playback, a quality handoff, seek, background/foreground transition, and a failed or cancelled stream. Use iOS Safari/standalone testing where available and clearly note if it was not possible.
6. If documentation describes a different audio-routing path than the code, verify actual behavior and update directly related documentation.

Do not refactor the whole playback engine or add dependencies unless requested.
