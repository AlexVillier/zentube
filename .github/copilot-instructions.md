# ZenTube Copilot Instructions

## Project shape

- The application currently lives in `index.html`: semantic markup, a large inline stylesheet, and a classic inline JavaScript script.
- JavaScript is not organized as modules. HTML uses inline event handlers, so functions referenced by markup must remain available in the global scope.
- Keep changes focused in the existing structure. Do not introduce a framework, build system, dependencies, or a multi-file refactor unless the task specifically calls for it.
- Treat the current implementation as the source of truth. The README may describe intended behavior; verify details in `index.html` before changing or documenting them. In particular, verify the current audio-routing implementation rather than assuming an AudioContext graph is active.

## Product and architecture

- ZenTube is a client-side mobile PWA that consumes Invidious APIs, supports Google sign-in for subscriptions, and offers saved downloads.
- Playback coordinates one master `<audio>` element with two ping-pong `<video>` elements. Preserve their timing, switching, buffering, and session-cleanup behavior when modifying playback.
- The app integrates with iOS browser behavior, including inline video, safe-area insets, fullscreen presentation, background audio, and `navigator.mediaSession`. Check feature support and handle unsupported APIs gracefully.
- Persistent data uses browser storage, including `localStorage` and IndexedDB. Preserve existing keys and database compatibility; treat access tokens as sensitive data.

## Change expectations

- Follow existing naming, formatting, DOM IDs, and interaction patterns. Keep inline-handler entry points intact unless their markup is updated consistently.
- Handle network, API, storage, and browser failures explicitly with the app's existing user-facing feedback patterns. Never log tokens or other credentials.
- Avoid unrelated cleanup and speculative architecture changes. Update directly related README guidance when behavior or setup instructions change.
- No test or build harness is currently present. Do not invent one for a small change; validate syntax and behavior with available project checks, and state clearly when device/browser validation is needed.
