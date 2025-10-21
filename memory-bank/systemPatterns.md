# System Patterns — Architecture & Design

## Layering (per `messageai-architecture.mermaid`)
- UI Components → ViewModels/Contexts → Services → Local Storage/Network.
- Pluggable Modules: AI, Encryption (post-MVP), wired via stable interfaces.

## Data & Sync
- Backend: Firebase Auth, Firestore (users/chats/groups/messages), Realtime DB for presence/typing, Firebase Storage for media, FCM for push.
- Client Persistence: SQLite for messages/chats/queue; FileSystem cache for media; Secure storage for tokens.
- Conflict policy: timestamp-based LWW for MVP; structure allows future CRDT/OT.

## Messaging Flow (MVP)
1. Optimistic insert to SQLite and UI.
2. Enqueue for network send with retry/backoff.
3. Firestore write; listeners update statuses (sending → sent → delivered → read).
4. Presence/typing via RTDB; backfill chat list.

## Notifications
- Foreground handling via Expo Notifications; Cloud Function triggers on new messages; tap routes to chat.

## Modularity Decisions
- AI and Encryption isolated under `/modules/*` with provider interfaces to enable swap-in later without core rewrites.

## Testing Matrix
- Eight core scenarios (real-time, offline replay, background sync, force-quit, throttled bursts, group receipts, image flow, persistence) define acceptance.

Last updated: 2025-10-21



