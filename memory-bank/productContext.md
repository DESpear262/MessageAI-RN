# Product Context — Why MessageAI exists

## Problem
Teams operating in degraded or contested networks need reliable, fast messaging with offline resilience and clear coordination signals (presence, read states), without heavyweight dependencies.

## Solution
An RN/Expo app backed by Firebase that provides:
- Real-time 1:1 and group messaging with optimistic UX
- Offline-first history and durable sends
- Visual status (online/typing, sent/delivered/read)
- Lightweight media sharing (images)
- Minimal but dependable notifications

## Users & Scenarios
- Field operators coordinating in time-sensitive contexts.
- Teams experiencing intermittent connectivity; need offline queue and replay.
- Rapid deployment requirements (Expo Go) with path to production build.

## UX Goals
- Immediate feedback on send (optimistic), visible delivery states.
- Simple, low-friction flows: auth → chat list → chat.
- Clear attribution and timestamps; intuitive media preview/send.
- Presence and typing indicators surfaced without clutter.

## Post-MVP Vision
- Tactical features: precise geo-share, pin drops, self-destruct timers, NATO templates.
- Security: E2EE (Signal), hardware-backed keys.
- Mesh preparedness: transport abstraction, offline multi-hop relay.

References: `messageai-rn-prd.md`, `messageai-architecture.mermaid`

Last updated: 2025-10-21



