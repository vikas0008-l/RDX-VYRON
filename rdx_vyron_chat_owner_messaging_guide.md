# RDX VYRON — Chat, Attachments & Owner Messaging Guide

## 1. Completed Android Frontend Implementation
- **Main Messages Inbox (`MessagesInboxScreen`)**: Searchable conversation list for 1:1, Group, and Official Owner threads, unread counts, New Group creation dialog, and Call History shortcut.
- **Official Owner Chat (`Vikas RDX Owner` / `@VikasRDXOwner`)**: Accessible from both **Messages** and **Settings → Owner Help Center**, never pinned to the Home Feed.
- **1:1, Group & Owner Conversation (`ChatConversationScreen`)**:
  - `reverseLayout = true` message list with cursor pagination (`Load older messages`), empty/loading/failed/offline states, and `imePadding()` + `navigationBarsPadding()` so the composer resizes cleanly above the Android keyboard.
  - **Composer**: `"Type a message..."`, multiline input, `ImeAction.Send`, Send button, searchable categorized Emoji Picker, Attachment Picker sheet (Gallery + Document/PDF/ZIP), and Voice Recording bar (`MediaRecorder` AAC `.m4a`).
  - **Message Features**: Backend-driven `SENDING` / `SENT` / `DELIVERED` / `READ` / `FAILED` status, timestamps, Reply-to quote, Copy text, Delete own message, Full-Screen Media & File Preview, Voice playback, and authenticated attachment download.
  - **Attachment Validation (`ChatAttachmentValidator`)**: Validates file size, blocks dangerous extensions, and checks magic-byte signatures (JPEG, PNG, WEBP, MP4/M4A, PDF, ZIP) before upload; supports upload progress, Cancel, and Retry.

---

## 2. Required Django REST & Channels WebSocket Integration
| Method / Protocol | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `chats/` | List authenticated user's conversations |
| `POST` | `chats/owner-support/open/` | Open or return the user's dedicated `@VikasRDXOwner` support thread |
| `POST` | `chats/group/` | Create a group conversation |
| `GET` | `chats/{id}/messages/?cursor=&limit=30` | Cursor-paginated message history |
| `POST` | `chats/{id}/messages/text/` | Send text message (with optional `reply_to_id`) |
| `POST` | `chats/{id}/messages/attachment/` | Multipart upload for Image, Video, PDF, ZIP, Doc, Voice |
| `POST` | `chats/{id}/read/` | Mark conversation messages read |
| `DELETE` | `chats/{id}/messages/{messageId}/` | Soft-delete sender's own message |
| `GET` | `chats/{id}/attachments/{attachmentId}/download/` | Stream protected attachment after membership check |
| `WSS` | `wss://<domain>/ws/chat/<chat_id>/` | Real-time `message`, `status_update`, `delete`, `mark_read` events |

---

## 3. Server-Side Security & Owner Inbox Isolation
- **Membership Authorization**: Every REST and WebSocket handler must verify `request.user` is a member of `chat_id`.
- **Owner Inbox Isolation**: Messages sent to `@VikasRDXOwner` appear in the separate protected **Backend Owner Inbox** (`/owner-admin/`) where the Owner can reply. The Owner must never be granted automatic access to private conversations between ordinary users.
- **Attachment Security**: Re-validate magic bytes server-side, scan uploads with ClamAV (or equivalent), enforce per-user storage/rate limits, and serve files only through authenticated download endpoints over HTTPS/WSS.

---

## 4. Completed vs. Pending Checklist
- **Completed in Workspace**: Android Compose UI, `ChatViewModel`, `ChatWebSocketClient`, `ChatAttachmentValidator`, `VoiceMessageRecorder`, Retrofit endpoints, and `RdxNavGraph` wiring.
- **Pending Live Backend & Device Testing**: Two-account live messaging, photo/video/ZIP/PDF/voice upload & download, soft-keyboard resize behavior, and Backend Owner Inbox reply testing require a running Django Channels server and compiling the project in Android Studio.
