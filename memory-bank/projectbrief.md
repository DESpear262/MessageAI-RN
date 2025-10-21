# Project Brief — MessageAI (React Native / Expo)

MessageAI is a tactical messaging MVP optimized for reliability in constrained environments. The MVP delivers core messaging with real-time sync, offline persistence, and minimal polish to validate end-to-end flow quickly.

## Goals
- Deliver P0 features rapidly: authentication, 1:1 chat, group chat, media (images), push notifications, and offline queue/sync.
- Prioritize resilience and correctness over deep UI polish.
- Establish modular architecture that supports post-MVP upgrades (E2EE, AI, mesh networking).

## Scope (MVP)
- Authentication via Firebase Auth (email/password, reset, persistent session).
- One-on-one chat with optimistic send, delivery/read states, timestamps, presence, typing.
- Group chat creation (3+ members), named groups, attribution, per-user read receipts.
- Media: image pick/preview, upload to Firebase Storage, inline display, local cache.
- Push notifications (foreground minimum) via FCM; tap routes to chat.
- Offline support: SQLite history, durable send queue with retry/backoff, Firestore offline.

## Out of Scope (MVP)
- E2E encryption, advanced security hardening.
- Background notifications on all OEMs (may require EAS build and device-specific work).
- Voice/video calls, message edit/delete/search.
- Geolocation/pin-drop, NATO templates, mesh networking.

## Success Criteria
- All 8 MVP test scenarios pass with 0% message loss in testing.
- Message send latency <500ms (online); delivery <1s.
- App launch <2s; history load <1s for 100 messages.

## Constraints
- Timeline: MVP in ~24 hours; Android primary, iOS secondary.
- Runtime: Expo Go for MVP; production build later via EAS.
- Conflict policy: timestamp-based last-write-wins for MVP.

## Risks/Assumptions
- Foreground-only notifications acceptable for MVP; OEM/background variance expected.
- Image upload latency may vary; basic caching, no heavy compression.
- Modular hooks for future E2EE/AI/mesh must be preserved by design.

## References
- PRD: `messageai-rn-prd.md`
- Architecture: `messageai-architecture.mermaid`
- Execution plan: `messageai-mvp-task-plan.md`

Last updated: 2025-10-21



