# MessageAI Product Requirements Document
## React Native (Expo) Implementation

**Project Type**: Tactical Messaging Application with AI Capabilities  
**Target Platform**: Android (Primary), iOS (Secondary)  
**Development Framework**: React Native with Expo  
**Timeline**: MVP in 24 hours, Full deployment in 7 days  
**Deployment**: Expo Go (MVP), Production build (Final)

---

## Executive Summary

MessageAI is a tactical communication system designed for reliable messaging in challenging environments. The MVP focuses on core messaging infrastructure with real-time sync, offline persistence, and group coordination. Post-MVP development will add tactical features including precise geolocation, end-to-end encryption, NATO-standard communication templates, and mesh networking for denied environments.

---

## User Stories

### Core Messaging
- **As a user**, I want to send text messages to another user and see them appear instantly, so I can communicate in real-time
- **As a user**, I want my messages to persist locally, so I can access chat history even when offline
- **As a user**, I want to see when my message is sent, delivered, and read, so I know the status of my communications
- **As a user**, I want to see when the other person is online/offline, so I know if they're available
- **As a user**, I want to see message timestamps, so I can track when communications occurred
- **As a user**, I want my sent messages to appear immediately in the UI, so the app feels responsive even on poor connections

### Authentication
- **As a user**, I want to create an account with email and password, so I can access the app securely
- **As a user**, I want to reset my password if I forget it, so I can regain access to my account
- **As a user**, I want to see my profile with display name and picture, so others can identify me

### Group Communication
- **As a user**, I want to create a group chat with 3+ people, so I can coordinate with my team
- **As a user**, I want to name group chats, so I can organize different conversations
- **As a user**, I want to see who sent each message in a group, so I can track communication sources
- **As a user**, I want to see read receipts for each member, so I know who has seen critical information

### Media
- **As a user**, I want to send images from my gallery, so I can share visual information
- **As a user**, I want to preview images before sending, so I can confirm I'm sharing the right content

### Notifications
- **As a user**, I want to receive notifications when I get new messages, so I don't miss important communications

---

## MVP Feature Requirements

### 1. Authentication System
**Priority**: P0 (Blocker)

**Requirements**:
- Email/password registration with basic validation (email format, password min 8 characters)
- Login flow with error handling
- Forgot password flow using Firebase Auth
- Profile creation (display name, optional profile picture)
- Persistent authentication state

**Technical Implementation**:
- Firebase Authentication
- Expo SecureStore for token persistence
- Form validation with email regex, password strength check

**Acceptance Criteria**:
- [ ] User can register with valid email/password
- [ ] User can log in and stay logged in across app restarts
- [ ] User can reset password via email link
- [ ] Invalid credentials show appropriate error messages
- [ ] User profile displays name and picture (or default avatar)

---

### 2. One-on-One Chat
**Priority**: P0 (Blocker)

**Requirements**:
- Text message sending/receiving between two users
- Real-time message delivery (messages appear within 1 second for online users)
- Message persistence using local SQLite database
- Optimistic UI updates (messages appear instantly before server confirmation)
- Message states: sending → sent → delivered → read
- Per-message timestamps (displayed in chat)
- Online/offline presence indicators
- Typing indicators
- Message history loads from local database on app start

**Technical Implementation**:
- Firestore for real-time message sync
- expo-sqlite for local persistence
- Optimistic updates using local state + Firestore listeners
- Presence tracking via Firestore with onDisconnect handlers

**Acceptance Criteria**:
- [ ] Messages appear instantly for sender (optimistic update)
- [ ] Messages appear within 1 second for online recipient
- [ ] Messages persist across app restarts
- [ ] Message delivery states update correctly (sent/delivered/read)
- [ ] User can see when other person is online/offline
- [ ] User can see when other person is typing
- [ ] Timestamps are accurate and timezone-aware

---

### 3. Group Chat
**Priority**: P0 (Blocker)

**Requirements**:
- Create group chat with 3+ users at creation time
- User-defined group name
- Message attribution (sender name/avatar shown for each message)
- Per-user read receipts (show who has read each message)
- All messages persist locally
- Real-time delivery to all group members

**Technical Implementation**:
- Firestore collection for groups with member array
- Messages subcollection with sender ID
- Read receipts tracked per message per user
- Group list view showing latest message preview

**Acceptance Criteria**:
- [ ] User can create a group with 3+ members
- [ ] User can set/edit group name
- [ ] Each message shows sender's name and avatar
- [ ] Read receipts show which members have read each message
- [ ] Group messages sync in real-time for all online members
- [ ] Group chat history persists locally

**🏗️ Architecture Note**: Design group member storage to support dynamic add/remove operations post-MVP. Use array of user IDs with metadata structure that can accommodate role information later.

---

### 4. Media Sharing
**Priority**: P0 (Blocker)

**Requirements**:
- Send images from device gallery
- Image preview before sending
- Images display inline in chat
- Images persist locally with messages

**Technical Implementation**:
- expo-image-picker for gallery access
- Expo FileSystem for local image caching
- Firebase Storage for image hosting
- Thumbnail generation for chat list

**Acceptance Criteria**:
- [ ] User can select image from gallery
- [ ] User sees preview before sending
- [ ] Image uploads and appears in chat for both users
- [ ] Images are cached locally for offline viewing
- [ ] Image loading shows progress indicator

**🏗️ Architecture Note**: Design media storage with metadata structure that can support file types beyond images (documents, voice, video) and geolocation pins post-MVP.

---

### 5. Push Notifications
**Priority**: P0 (Blocker)

**Requirements**:
- Receive notifications for new messages (foreground minimum)
- Notifications show sender name and message preview
- Tapping notification opens relevant chat

**Technical Implementation**:
- Firebase Cloud Messaging (FCM)
- Expo Notifications for notification handling
- Cloud Functions to trigger notifications on new messages

**Acceptance Criteria**:
- [ ] Foreground notifications work reliably
- [ ] Notification shows sender and message preview
- [ ] Tapping notification navigates to correct chat
- [ ] Notifications don't duplicate

---

### 6. Offline Support & Sync
**Priority**: P0 (Blocker)

**Requirements**:
- App functions fully offline (can read message history)
- Messages sent while offline queue and send when connection returns
- Incoming messages received when app comes back online
- No message loss on app crash or force-quit
- Graceful handling of poor network conditions

**Technical Implementation**:
- expo-sqlite for local message storage
- Message send queue with retry logic
- Firestore offline persistence
- Network state detection using expo-network

**Acceptance Criteria**:
- [ ] User can view chat history with no internet
- [ ] Messages sent offline queue and send on reconnect
- [ ] App receives queued messages when coming online
- [ ] Force-quit during send doesn't lose message
- [ ] App handles airplane mode → reconnect gracefully

**🏗️ Architecture Note**: Implement message queue with conflict resolution strategy (timestamp-based last-write-wins for MVP). Structure allows upgrade to operational transforms or CRDTs for mesh networking post-MVP.

---

## Technical Stack

### Frontend
- **Framework**: React Native (Expo SDK 51+)
- **Navigation**: Expo Router
- **State Management**: React Context API + hooks (Redux if complexity grows)
- **Local Storage**: expo-sqlite + AsyncStorage
- **UI Components**: React Native Paper or NativeBase
- **Media**: expo-image-picker, expo-file-system
- **Notifications**: expo-notifications

### Backend
- **Database**: Firebase Firestore
- **Authentication**: Firebase Auth
- **Storage**: Firebase Storage
- **Push Notifications**: Firebase Cloud Messaging (FCM)
- **Functions**: Firebase Cloud Functions (for AI features post-MVP)

### Development & Deployment
- **Development**: Expo Go
- **Testing**: Jest + React Native Testing Library
- **Deployment**: EAS Build for production APK

---

## Data Schema

### User Document
```javascript
{
  uid: string,
  email: string,
  displayName: string,
  photoURL: string | null,
  createdAt: timestamp,
  lastSeen: timestamp,
  isOnline: boolean,
  fcmToken: string
}
```

### Chat Document (One-on-One)
```javascript
{
  id: string,
  participants: [uid1, uid2],
  participantDetails: { uid: { name, photo } },
  lastMessage: {
    text: string,
    senderId: string,
    timestamp: timestamp
  },
  createdAt: timestamp,
  updatedAt: timestamp
}
```

### Message Document
```javascript
{
  id: string,
  chatId: string,
  senderId: string,
  text: string,
  imageUrl: string | null,
  timestamp: timestamp,
  status: 'sending' | 'sent' | 'delivered' | 'read',
  readBy: [uid], // For group chats
  localOnly: boolean // For optimistic updates
}
```

### Group Document
```javascript
{
  id: string,
  name: string,
  members: [uid],
  memberDetails: { uid: { name, photo } },
  createdBy: string,
  createdAt: timestamp,
  lastMessage: {
    text: string,
    senderId: string,
    timestamp: timestamp
  }
}
```

**🏗️ Architecture Note**: Include `metadata` field in all documents for extensibility (roles, permissions, encryption keys, geolocation data, etc.).

---

## Local Database Schema (SQLite)

### messages Table
```sql
CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  chat_id TEXT NOT NULL,
  sender_id TEXT NOT NULL,
  text TEXT,
  image_url TEXT,
  timestamp INTEGER NOT NULL,
  status TEXT NOT NULL,
  read_by TEXT, -- JSON array
  synced INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL
);
```

### chats Table
```sql
CREATE TABLE chats (
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL, -- 'direct' | 'group'
  name TEXT,
  participants TEXT NOT NULL, -- JSON array
  last_message TEXT,
  last_message_time INTEGER,
  unread_count INTEGER DEFAULT 0,
  updated_at INTEGER NOT NULL
);
```

### send_queue Table
```sql
CREATE TABLE send_queue (
  id TEXT PRIMARY KEY,
  message_id TEXT NOT NULL,
  chat_id TEXT NOT NULL,
  retry_count INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL
);
```

**🏗️ Architecture Note**: Design schema to support message expiration timestamps (for self-destruct), geolocation metadata, and mesh routing information post-MVP.

---

## Key Architectural Decisions

### 1. Modular AI Integration
**Decision**: Create `/modules/ai` directory with clean interface for swapping providers

**Structure**:
```
/modules
  /ai
    /providers
      openai.ts      // OpenAI implementation
      local.ts       // Placeholder for local LLM
    aiService.ts     // Interface
    types.ts
```

**Rationale**: Allows clean swap from OpenAI API → local/HQ-hosted LLM post-prototype

---

### 2. Modular Encryption
**Decision**: Abstract encryption into swappable module with consistent interface

**Structure**:
```
/modules
  /encryption
    /providers
      aes32.ts       // 32-bit AES (prototype)
      signal.ts      // Signal Protocol (production)
    encryptionService.ts
    types.ts
```

**Rationale**: Prototype with basic encryption, swap to Signal Protocol or military-grade later

---

### 3. Message Queue Architecture
**Decision**: Implement persistent queue with retry logic for offline scenarios

**Implementation**:
- Messages save to local SQLite immediately
- Queue worker attempts Firestore sync
- Exponential backoff on failure
- Queue processes on app foreground/network change

**Rationale**: Ensures no message loss and prepares for mesh networking where queuing is critical

---

### 4. Media Storage Strategy
**Decision**: Store media metadata alongside messages, with local caching

**Implementation**:
- Upload to Firebase Storage
- Store URL in message document
- Cache locally using FileSystem
- Metadata supports future geolocation pins

**Rationale**: Extensible to other media types (voice, video, geolocation pins)

---

## Testing Requirements

### MVP Test Scenarios
1. **Real-time messaging**: Two devices (or emulator + Expo Go) send messages back and forth
2. **Offline scenario**: Device A goes offline, Device B sends messages, Device A comes online and receives them
3. **Background/Foreground**: Send message while app backgrounded, verify notification and sync
4. **Force-quit**: Force-quit app mid-send, reopen, verify message sends
5. **Poor network**: Throttle connection, send 20+ rapid messages, verify all deliver
6. **Group chat**: 3 participants send messages, verify all receive and read receipts work
7. **Image sending**: Send image from gallery, verify appears for recipient
8. **Persistence**: Send messages, force-quit app, reopen, verify history loads

---

## Development Stages

### Stage 1: Foundation (Hours 0-6)
**Goal**: Basic app shell with authentication

**Tasks**:
- [ ] Initialize Expo project with TypeScript
- [ ] Set up Firebase project (Firestore, Auth, Storage, FCM)
- [ ] Implement authentication flow (register, login, forgot password)
- [ ] Set up navigation structure (auth stack, main stack)
- [ ] Create user profile screen
- [ ] Set up SQLite database with schema

**Deliverable**: User can register, login, and see their profile

---

### Stage 2: Core Messaging (Hours 6-14)
**Goal**: Working one-on-one chat

**Tasks**:
- [ ] Create chat list screen
- [ ] Implement chat screen UI
- [ ] Build message sending logic (optimistic updates)
- [ ] Set up Firestore listeners for real-time sync
- [ ] Implement local message persistence (SQLite)
- [ ] Add message states (sending/sent/delivered/read)
- [ ] Add online/offline presence
- [ ] Add typing indicators
- [ ] Implement message queue for offline sends

**Deliverable**: Two users can chat in real-time with persistence

---

### Stage 3: Group Chat (Hours 14-18)
**Goal**: Working group chat with 3+ users

**Tasks**:
- [ ] Create group creation flow
- [ ] Implement group chat screen (with sender attribution)
- [ ] Add per-user read receipts
- [ ] Update message schema for groups
- [ ] Test with 3 participants

**Deliverable**: Three users can chat in a named group with read receipts

---

### Stage 4: Media & Polish (Hours 18-22)
**Goal**: Image sharing and notifications working

**Tasks**:
- [ ] Implement image picker and preview
- [ ] Upload images to Firebase Storage
- [ ] Display images inline in chat
- [ ] Set up FCM for push notifications
- [ ] Test foreground notifications
- [ ] Add timestamps to messages
- [ ] Polish UI (loading states, error handling)

**Deliverable**: Users can send images and receive notifications

---

### Stage 5: Testing & Deployment (Hours 22-24)
**Goal**: All MVP test scenarios pass

**Tasks**:
- [ ] Run through all 8 test scenarios
- [ ] Fix critical bugs
- [ ] Test on physical device via Expo Go
- [ ] Prepare for EAS Build (if time allows)
- [ ] Document any known issues

**Deliverable**: Functional MVP deployed on Expo Go

---

## Post-MVP Development Path

### Week 2: Tactical Features (P1)
- Precise geolocation sharing (lat/long)
- Pin-dropping in messages with map preview
- Self-destruct messages (time-from-read)
- NATO communication templates (basic forms)

### Week 3: Advanced Security (P1)
- End-to-end encryption (Signal Protocol)
- Secure key exchange
- Message encryption at rest
- Security audit

### Week 4: AI Integration (P2)
- AI chat interface for conversation analysis
- NATO template generation with AI assistance
- Message summarization
- Action item extraction

### Future: Mesh Networking (P3)
- Bluetooth/WiFi-Direct peer discovery
- Mesh routing protocol
- Offline multi-hop message relay
- Requires significant architectural changes

**Note**: All advanced features require modular architecture established in MVP. Do not implement these in first 24 hours.

---

## Success Metrics

### MVP Success Criteria
- [ ] All 8 test scenarios pass
- [ ] Messages sync reliably (0% message loss in testing)
- [ ] App doesn't crash during normal use
- [ ] Offline → online transition works seamlessly
- [ ] Group chat supports 3+ users
- [ ] Push notifications work in foreground

### Performance Targets
- Message send latency: <500ms (online)
- Message delivery: <1s (online recipients)
- App launch time: <2s
- Message history load: <1s for 100 messages

---

## Known Limitations (MVP)

- Background notifications may require EAS Build (not Expo Go)
- Image compression not optimized (large files slow to upload)
- No message editing or deletion
- No message search
- No voice/video calls
- Group member management not included
- E2E encryption not included
- Geolocation features not included

---

## Questions for Development

- [ ] Should we use React Native Paper or NativeBase for UI components?
- [ ] Do we need Redux or is Context API sufficient for MVP state management?
- [ ] Should we implement image compression before upload?
- [ ] What's the max group size we should support in data schema?

---

## Resources

- [Expo Documentation](https://docs.expo.dev/)
- [Firebase React Native Setup](https://rnfirebase.io/)
- [React Native SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/)
- [Expo Notifications](https://docs.expo.dev/versions/latest/sdk/notifications/)

---

**Document Version**: 1.0  
**Last Updated**: October 20, 2025  
**Owner**: Development Team