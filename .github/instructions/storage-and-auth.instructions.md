---
applyTo: "index.html"
---

# Storage, API, and authentication changes

- Trace existing state, storage keys, request helpers, and error handling before changing persistence or API behavior.
- `localStorage` contains settings and authentication-related values; IndexedDB stores downloaded media. Preserve existing data formats and keys unless a migration is part of the task.
- Treat Google access tokens and Invidious tokens as secrets: never include them in logs, errors, URLs, screenshots, or test fixtures. A public OAuth client ID is configuration, not a substitute for protecting access tokens.
- Handle unavailable storage, expired/rejected credentials, network failures, CORS errors, and malformed API responses explicitly. Follow existing user-facing feedback patterns.
- Keep configurable Invidious instance URLs and proxy behavior intact. Do not silently substitute an unrelated instance or claim that a request succeeded when it failed.
- Avoid sending user data to additional services or adding telemetry without explicit product requirements.
