# Active Context — Current Focus & Next Steps

## Current Focus (MVP)
- Establish memory bank and baseline project documentation.
- Prepare groundwork for auth → 1:1 chat → groups → media → notifications → offline queue.

## Recent Changes
- Created Memory Bank core files: `projectbrief.md`, `productContext.md`, `systemPatterns.md`, `techContext.md`, and this `activeContext.md`.
- Reviewed PRD, execution plan, and architecture diagram; aligned scope and acceptance criteria.

## Next Steps
1. Implement authentication flow (Firebase Auth with persistent state, reset password).
2. Set up SQLite schema for messages, chats, send_queue.
3. Wire Firestore listeners and optimistic send pipeline for 1:1 chat.
4. Add presence/typing via RTDB; message status transitions.
5. Implement group chat with read receipts.
6. Add image picker/upload/caching.
7. Configure FCM foreground notifications and routing.
8. Implement durable send queue and reconnection behavior.

## Decisions
- Use timestamp LWW for conflicts in MVP.
- Foreground notifications are sufficient for MVP acceptance.
- Keep AI and E2EE modular; do not implement now.

Last updated: 2025-10-21



