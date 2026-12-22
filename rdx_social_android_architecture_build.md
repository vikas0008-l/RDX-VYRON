# RDX SOCIAL — Android Studio Project & Build Guide

## 1. Project Location & Architecture
The native Android Kotlin + Jetpack Compose project is saved under `/workspace/android-rdx-social/`.

- **UI**: Jetpack Compose + Material 3 (`LightColors` & `DarkColors`)
- **Architecture**: MVVM (`AuthViewModel`, `SocialFeedViewModel`, `SupportBackupViewModel`)
- **Networking**: Retrofit 2 + OkHttp 4 + Gson + Coroutines
- **Media**: Coil + Android Photo Picker (`PickVisualMedia`, `PickMultipleVisualMedia`, `OpenMultipleDocuments`) with `multipart/form-data` upload progress
- **Security**: `EncryptedSharedPreferences` (`TokenManager.kt`) for JWT access/refresh tokens and server-verified role (`USER` vs `OWNER`)
- **Google Sign-In**: Official Android Credential Manager (`GetGoogleIdOption`), sending only the verified ID token to `POST /auth/google/`

## 2. Central Backend URL Configuration
Edit `gradle.properties` in one place before building (or update at runtime in **Settings → Backend**):

```properties
RDX_API_BASE_URL=https://YOUR-BACKEND-DOMAIN/api/
RDX_GOOGLE_WEB_CLIENT_ID=YOUR_GOOGLE_WEB_CLIENT_ID.apps.googleusercontent.com
```

Supported URLs:
- **HTTPS production**: `https://api.yourdomain.com/api/`
- **Temporary ngrok**: `https://xxxx.ngrok-free.app/api/`
- **Local Django emulator**: `http://10.0.2.2:8000/api/`

## 3. Connected Django REST Endpoints
- **Auth**: `POST auth/register/`, `POST auth/verify-email/`, `POST auth/resend-code/`, `POST auth/set-password/`, `POST auth/login/`, `POST auth/google/`, `POST auth/password/forgot/`, `GET auth/me/`, `POST auth/token/refresh/`
- **Social**: `GET feed/`, `POST posts/`, `POST posts/{id}/like/`, `POST posts/{id}/save/`, `GET stories/`, `GET reels/`, `GET explore/?q=`
- **Messaging & Notifications**: `GET chats/`, `GET chats/{id}/messages/`, `POST chats/{id}/messages/`, `GET notifications/`
- **Owner Support & Backup ZIP**: `GET/POST support/tickets/`, `POST support/tickets/{id}/attachments/`, `GET backups/`, `POST backups/request/`, `GET backups/{id}/download/` (user-facing only; Owner Admin is served exclusively on the backend)

## 4. Pinned Official Owner Identity
- **Display Name**: `Vikas RDX Owner Help Center`
- **Username**: `@VikasRDXOwner`
- **Account Type**: `Official App Owner`
- **Photo**: Uses the Owner's real uploaded photo URI (`VR` monogram fallback; no generated face).
- **Access Control**: Owner Admin dashboard, approval controls, and audit logs live exclusively on the protected Django backend, never inside the Android APK.

## 5. Build Instructions (Android Studio)
> **Note**: This workspace VM does not include the Android SDK, JDK, or Gradle, so a compiled Debug APK cannot be generated here, and live backend calls require your running Django REST server.

1. Download/copy `/workspace/android-rdx-social/` to your machine.
2. Open the folder in **Android Studio (Ladybug or newer)** with JDK 17.
3. Set `RDX_API_BASE_URL` and `RDX_GOOGLE_WEB_CLIENT_ID` in `gradle.properties`.
4. Run **Sync Project with Gradle Files**.
5. Build the Debug APK via **Build → Build Bundle(s) / APK(s) → Build APK(s)** or run `./gradlew assembleDebug`.
