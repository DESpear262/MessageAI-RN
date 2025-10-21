# Tech Context — Stack & Setup

## Frontend
- React Native (Expo SDK 51+), TypeScript, Expo Router.
- State: React Context + hooks (consider Redux if complexity grows).
- Local storage: `expo-sqlite` + AsyncStorage; SecureStore for tokens.
- Media: `expo-image-picker`, `expo-file-system`.
- Notifications: `expo-notifications`.

## Backend
- Firebase: Auth, Firestore, Storage, FCM, Cloud Functions (notifications + helpers).

## Development & Delivery
- Dev: Expo Go (MVP). Build: EAS for production APK.
- Testing: Jest + React Native Testing Library (lightweight for MVP).

## Environment & Secrets
- Firebase configs per environment (dev/prod). Avoid committing secrets.
- Store tokens in SecureStore; ignore service credentials in VCS.

## Constraints & Notes
- Android primary target; iOS secondary.
- Background notifications vary by OEM; MVP targets foreground reliability.

References: `messageai-rn-prd.md`

Last updated: 2025-10-21



