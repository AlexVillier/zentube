---
name: offline-downloads
description: Safely change ZenTube's download queue, IndexedDB persistence, progress, or offline playback behavior.
---

# Offline downloads workflow

1. Inspect the download UI, sequential queue, cancellation/progress handling, IndexedDB helpers, and offline playback flow in `index.html`.
2. Preserve the existing database name, version, store, and record shape. Any schema change needs an explicit IndexedDB version upgrade and compatibility handling.
3. Handle quota errors, interrupted downloads, failed fetches, cancellation, and missing/corrupt records explicitly.
4. Ensure queue/UI state remains consistent after completion, removal, reload, or failure; avoid deleting unrelated user data.
5. Validate a successful download and playback, plus failure/cancellation and removal paths. Be clear about any browser storage or offline conditions that were not tested.
