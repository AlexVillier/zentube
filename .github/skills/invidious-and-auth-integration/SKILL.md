---
name: invidious-and-auth-integration
description: Implement ZenTube Invidious API, proxy, Google sign-in, subscription, and account-history changes safely.
---

# API and authentication workflow

1. Trace the existing request flow and relevant settings/state in `index.html`, including proxy selection, Google sign-in, and Invidious authentication where applicable.
2. Confirm the expected endpoint, response shape, authorization requirements, and CORS behavior before changing request logic.
3. Preserve user-configured instance URLs and existing auth/storage formats unless the task includes a migration.
4. Handle non-success responses, expired credentials, malformed data, unavailable instances, and network failures explicitly using existing UI feedback.
5. Never log or expose access tokens, Invidious tokens, or other credentials. Do not add services that receive user data without explicit approval.
6. Validate successful and failed request paths, including unauthorized responses and a missing/unreachable instance. Do not report untested API behavior as verified.
