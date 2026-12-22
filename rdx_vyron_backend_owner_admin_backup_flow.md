# RDX VYRON — Backend-Only Owner Admin & Backup Approval Architecture

## 1. Frontend Removal Summary (Screen 10 Removed)
**10. Owner Admin Dashboard** has been completely removed from the **RDX VYRON** Android application (`com.rdxsocial.app`) and the Stitch design canvas:
- **Removed Screen & Route**: `Routes.OWNER_ADMIN`, `OwnerAdminScreen`, and `OwnerAdminDashboard.html`.
- **Removed Entry Points**: Removed the `Owner Admin` button from `OwnerHelpCenterScreen` and the `Admin` header link from `OwnerHelpCenter.html`.
- **Removed Admin State & Networking**: Removed `adminRequests`, `loadAdminRequests()`, `decideAdminRequest()`, `OwnerAdminRequestDto`, `OwnerDecisionRequest`, `GET owner/admin/requests/`, and `POST owner/admin/requests/{id}/decision/` from the Android client.
- **No Hidden Routes**: Zero clickable, hidden, or accessible Owner Admin routes remain in the APK or web prototype.

---

## 2. User-Facing Screen 9 (Owner Help Center & Backup)
Screen 9 (`OwnerHelpCenter.html`, `OwnerHelpCenterScreen`, `BackupRecoveryScreen`) remains available to normal users with strict boundaries:
- **Allowed**: Submit support tickets (with attachments), request account recovery or post/media restoration, submit a Backup ZIP request, and view only their own request/ticket statuses.
- **Forbidden**: No access to Owner Admin controls, no self-approval of backup requests, no client-side ZIP generation or fake download activation, and no access to any other user's requests or backups.

---

## 3. Backend-Served Owner Admin Requirements (Django)
The Owner Admin Dashboard must be served exclusively by the Django backend as a separate protected HTML interface:
1. **Separate Protected URL**: Serve at a dedicated backend path (e.g. `https://<backend-domain>/owner-admin/`) outside the Android app bundle.
2. **Server-Side Owner Authentication**: Authenticate against server-side Owner credentials (plus MFA/2FA recommended). Never store Owner passwords, API keys, or secrets in Android code, APK assets, JavaScript, or GitHub.
3. **Server-Side Authorization**: Enforce `is_authenticated` and `user.role == "OWNER"` (or Django staff/superuser + Owner check) on every Owner Admin view and API endpoint. Normal users receive `HTTP 403 Forbidden`.
4. **Secure Session Handling**: Use `HttpOnly`, `Secure`, `SameSite=Strict` session cookies with short idle timeouts.
5. **CSRF Protection**: Enforce Django `CsrfViewMiddleware` and `{% csrf_token %}` on all browser-based state-changing POST/PUT/DELETE actions (approvals, rejections, recovery actions, ZIP generation).
6. **Login Rate Limiting & Audit Logging**: Apply strict rate limiting (e.g. `django-ratelimit` / `axes`) on `/owner-admin/login/` and record an immutable server-side audit log (`actor_id`, `action`, `target_request_id`, `ip_address`, `timestamp`, `outcome`) for every Owner action.

---

## 4. Backup Approval & Time-Limited Delivery Flow
1. **User Submits Request**: Android client calls `POST /api/backups/request/`. Backend stores the request as `PENDING_VERIFICATION` scoped to `request.user`.
2. **Owner Verifies Identity**: Owner reviews the request and verifies account ownership on the protected backend `/owner-admin/` interface.
3. **Owner Approves**: Owner submits a CSRF-protected approval action on the backend; backend logs the decision in the audit log.
4. **Backend Generates Protected ZIP**: Server-side worker builds the user's export archive into private, non-public storage and marks the job `READY` with `download_ready = true`.
5. **Time-Limited Authorized Delivery**: Android client calls `GET /api/backups/{id}/download/`. Backend independently verifies `request.user == backup.owner`, `status == READY`, Owner approval exists, and the download window has not expired before streaming the ZIP.

---

## 5. Backend Owner Dashboard — Structured Request Review & Actions
When a user submits a request in one of the **7 predefined categories** (`Backup ZIP Request`, `Account Recovery`, `Posts and Media Recovery`, `Account Verification`, `Security or Privacy Issue`, `Report a Problem`, `Other Support`), the protected Django `/owner-admin/` dashboard displays:
- **User Name & Username** (`@handle`)
- **User ID (UUID)**
- **Request Category**
- **Submission Date & Timestamp**
- **Structured Request Details** & attached evidence files
- **Identity Verification Status** (`UNVERIFIED`, `VERIFICATION_REQUIRED`, `VERIFIED`)
- **Request Status** (`Pending`, `Approved`, `Rejected`, `Completed`)

**Owner Review Actions on `/owner-admin/`**:
- **Approve** or **Reject** the request (with mandatory audit log entry).
- **Request Additional Verification** (moves status to `VERIFICATION_REQUIRED` with a structured prompt visible to the user).
- **Add Internal Notes** (server-side only; never exposed to normal users).
- **Send Structured Response** (displayed in the user's Help Center request status card).
- **Approve Backup ZIP** only after identity verification is `VERIFIED`.

---

## 6. Security, Validation & Duplicate Prevention
- **Authenticated Ownership**: Every request is tied to `request.user.id` on the backend; users can never read or modify another user's requests.
- **Duplicate Prevention**: Client sends an `idempotencyKey` and checks for an active `PENDING` / `VERIFICATION_REQUIRED` request in the same category; backend enforces a unique active constraint per `(user_id, category)`.
- **Input Validation**: Category-specific required fields are validated on both Android (`OwnerHelpCenterScreen`) and Django serializers before persistence.
- **No Owner Chat Bypass**: `@VikasRDXOwner` never exposes a free-text message composer or keyboard trigger on the Android client.

---

## 7. Two-Way Owner Support Messaging & Media Sharing (Owner → User)
While **User → Owner** remains strictly limited to the 7 structured request categories (with attachments permitted only where a category requires evidence, such as identity photos for Account Verification), **Owner → User** supports full two-way support messaging and file delivery from the protected Django backend dashboard (`/owner-admin/`):
- **Owner Compose & Send**: From `/owner-admin/`, `@VikasRDXOwner` can search any registered user by username, display name, email, or User ID (UUID) and open their official Owner Support conversation—even if the user has not yet submitted a request.
- **Supported Owner → User Payloads**:
  - Text messages & status updates
  - Photos / images (`IMAGE`)
  - Videos (`VIDEO`)
  - ZIP archives (`ZIP`), PDFs (`PDF`), and approved documents (`DOCUMENT`)
  - Voice messages (`VOICE`, with duration metadata)
- **Android Client Delivery & Playback**:
  - `GET /api/support/messages/` returns Owner-sent messages scoped strictly to `request.user`.
  - `POST /api/support/messages/{id}/read/` marks an Owner message as `READ`.
  - `GET /api/support/messages/{id}/attachment/download/` verifies `message.recipient == request.user` and streams the file with expiring signed authorization.
- **Backend Attachment Security**:
  - Private non-public object/file storage (never exposed on unauthenticated static URLs).
  - Server-side MIME + magic-byte validation, file size caps, and malware scanning before delivery.
  - Upload progress, cancel/retry, and delivery/read status tracking on `/owner-admin/`.

---

## 8. Privacy Isolation & Security Boundaries
- **No Private Chat Snooping**: `@VikasRDXOwner` on `/owner-admin/` can ONLY view Owner-directed support requests, backup requests, and Owner-to-User support threads. The Owner dashboard has **zero access** to private user-to-user chats or non-support group conversations.
- **Recipient Verification**: Backup ZIP approvals and Owner-to-User file deliveries verify the exact recipient `user_id` before issuing expiring download tokens.
- **Immutable Audit Log**: Every Owner login, message sent, file shared, request approval/rejection, and backup download is recorded with `actor_id`, `target_user_id`, `action`, `ip_address`, and `timestamp`.

---

## 9. Four Official Owner Badges (`@VikasRDXOwner` Only)
Four distinct official badges are reserved exclusively for the authorized `@VikasRDXOwner` account (`user.role == "OWNER"`):
1. **Gold Crown Badge** — Official Owner
2. **Blue Verified Badge** — Verified Identity
3. **Official Authority Badge** — Authorized Platform Owner
4. **Achievement Medal Badge** — Owner Achievement Status

Ordinary users can never display these four badges (backend enforces `role == "USER"` and strips/rejects any client attempt to spoof owner badges). Displayed consistently across `PinnedOwnerCard`, `OwnerHelpCenterScreen`, `MessagesInboxScreen`, `ChatConversationScreen` (when Owner), and `UserProfileScreen` (when Owner).

---

## 10. Two-Account + Owner End-to-End Verification Checklist
1. **Structured User → Owner**: Verify normal users see only the 7 structured categories (no free-text typing box) and attachments are only enabled for categories requiring evidence.
2. **Owner → User Messaging & Media**: From `/owner-admin/`, search User A, open their thread, and send text, image, video, ZIP, PDF, and voice note; verify User A receives and downloads them in `OwnerHelpCenterScreen` and marks them `READ`.
3. **Privacy Isolation**: Verify User B cannot access User A's Owner messages or attachment download URLs (`HTTP 403`), and `/owner-admin/` cannot read private User A ↔ User B chats.
4. **Four Official Badges**: Verify all 4 badges render on `@VikasRDXOwner` across Home/Pinned card, Messages, Help Center, and Owner Profile, and never appear on User A or User B.

