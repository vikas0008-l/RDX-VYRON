# RDX VYRON — Voice & Video Calling Backend, TURN & Testing Guide

## 1. Architecture Overview
The **RDX VYRON** Android client (`com.rdxsocial.app`) implements real-time 1:1 Voice and Video calling using **Stream WebRTC Android** (`io.getstream:stream-webrtc-android:1.2.2`), an authenticated **OkHttp WebSocket signaling client** (`CallSignalingClient`), and a **Foreground Service** (`CallNotificationService`) for active and incoming call notifications.

No fake call logs or simulated `CONNECTED` states are used: `CallState.ACTIVE` is reached only when `PeerConnection.IceConnectionState` transitions to `CONNECTED` or `COMPLETED`.

---

## 2. Required Django REST & Channels Endpoints

### REST Endpoints (`/api/calls/`)
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `calls/ice-servers/` | Returns time-limited STUN/TURN server list (`urls`, `username`, `credential`). |
| `POST` | `calls/initiate/` | Creates a call session (`callee_id`, `call_type`: `VOICE` or `VIDEO`), returns `CallSessionDto` with `callId`, `wsUrl`, and `sessionToken`. |
| `POST` | `calls/{id}/accept/` | Marks call accepted by callee and notifies caller over WebSocket. |
| `POST` | `calls/{id}/reject/` | Marks call rejected by callee (`reject` event). |
| `POST` | `calls/{id}/cancel/` | Cancels outgoing ringing call before answer (`cancel` event). |
| `POST` | `calls/{id}/end/` | Ends an active call and records final duration (`end` event). |
| `GET` | `calls/history/` | Returns authenticated user's real call history (`CallHistoryItemDto` list). |
| `DELETE` | `calls/history/` | Clears the authenticated user's call history. |

### WebSocket Signaling (`Django Channels`)
- **URL**: `wss://<your-backend-domain>/ws/calls/<call_id>/`
- **Auth**: Pass JWT / session token via `Authorization: Bearer <token>` header (sent by `CallSignalingClient`).
- **Relayed JSON Payloads (`WsSignalMessage`)**:
  - `offer` (`sdp`)
  - `answer` (`sdp`)
  - `ice_candidate` (`candidate`, `sdpMid`, `sdpMLineIndex`)
  - `busy` (`reason`), `reject`, `cancel`, `end`

---

## 3. TURN / STUN Server Setup (`coturn`)
Mobile devices behind carrier-grade NAT (CGNAT) require a TURN relay when direct peer-to-peer ICE fails:
1. Deploy **coturn** with `use-auth-secret` enabled and a strong `static-auth-secret`.
2. In Django `GET /api/calls/ice-servers/`, generate short-lived HMAC-SHA1 credentials (e.g., 1-hour TTL) instead of embedding static credentials in the Android app.
3. Enable TLS (`turns:<domain>:5349`) for networks that block UDP/3478.

---

## 4. Security & Permission Checklist
- **Participant Authorization**: Verify `request.user` is either `caller` or `callee` on every `calls/{id}/*` endpoint and WebSocket connection.
- **Android Runtime Permissions**: `RECORD_AUDIO`, `CAMERA` (video calls), `POST_NOTIFICATIONS` (Android 13+), `BLUETOOTH_CONNECT` (Android 12+), and `USE_FULL_SCREEN_INTENT` (Android 14+ notification settings).
- **FCM Push for Background Ringing**: When the callee's app is killed or backgrounded, send a high-priority FCM data message containing `callId`, `caller`, `callType`, `wsUrl`, and `sessionToken` so `CallNotificationService` can display the incoming call notification.

---

## 5. Working vs. Pending Checklist

### Implemented in Workspace
- **UI Prototypes on Canvas**: Voice & Video Calling (`CallExperience.html`) and Call History (`CallHistory.html`) covering all call states, movable local preview, minimized PiP bar, audio routing, and permissions.
- **Android WebRTC & Signaling**: `WebRtcCallManager.kt`, `CallSignalingClient.kt`, `CallNotificationService.kt`, `CallModels.kt`, `RdxApiService.kt` endpoints, `CallViewModel.kt`, `CallingScreens.kt`, and `RdxNavGraph.kt` (`Routes.CALL_HISTORY`, `Routes.ACTIVE_CALL`, and floating minimized call bar).

### Pending External Setup & Verification
- **Live Django Channels + `coturn` Backend**: `RDX_Social_Django_Backend.zip` is not in this workspace; signaling consumer, TURN credential generator, and FCM push trigger must be deployed on the Django server.
- **Gradle Build & 2-Device Physical Test**: Android SDK / Gradle are not installed in this VM; compile the APK in Android Studio and verify audio/video routing, background incoming calls, and network handoff across two physical Android devices.
