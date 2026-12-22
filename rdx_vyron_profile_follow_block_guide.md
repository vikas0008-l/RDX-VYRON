# RDX VYRON — User Profile, Follow/Unfollow & Block System (Django Backend & Testing Guide)

## 1. Authenticated API Endpoints
All endpoints require `Authorization: Bearer <access_token>` and enforce `request.user` ownership and mutual block checks:

- `GET /api/users/{id}/profile/` — Returns `user`, `is_self`, `is_following`, `is_followed_by`, `is_blocked`, `has_blocked_me`, `posts`, and `reels`. When either user has blocked the other, `posts` and `reels` are returned empty (`[]`) and interactions are disabled.
- `POST /api/users/{id}/follow/` — Atomic transaction (`transaction.atomic()`). Rejects self-following (`400`), duplicate follows (idempotent or `409`), and blocked pairs (`403`). Returns `{ message, is_following: true, followers_count, following_count }`.
- `POST /api/users/{id}/unfollow/` — Atomic transaction. Removes follow row and updates accurate counts. Returns `{ message, is_following: false, followers_count, following_count }`.
- `GET /api/users/{id}/followers/` & `GET /api/users/{id}/following/` — Excludes blocked users and returns `403` if the target profile is blocked.
- `POST /api/users/{id}/block/` — Atomic transaction:
  1. Rejects self-block (`400`).
  2. Creates `Block(blocker=request.user, blocked=target)`.
  3. Deletes `Follow` relationships in **both directions** (`(request.user, target)` and `(target, request.user)`).
  4. Recomputes/updates `followers_count` and `following_count` atomically.
- `POST /api/users/{id}/unblock/` — Atomic transaction. Deletes `Block(blocker=request.user, blocked=target)`. **Never restores previous follow relationships.**
- `GET /api/users/blocked/` — Lists accounts blocked by `request.user` (`id`, `name`, `username`, `avatar_url`, `blocked_at`).
- `POST /api/users/{id}/report/` — Persists `UserReport(reporter=request.user, target=target, reason, details)` for backend Owner moderation.
- `POST /api/chats/direct/` — Opens or creates a 1:1 thread for `{ target_user_id }`. Returns `403 Forbidden` if either user has blocked the other.

---

## 2. Django Models & Database Constraints
- **`Follow(follower, following, created_at)`**:
  - `UniqueConstraint(fields=["follower", "following"], name="unique_follow")`
  - `CheckConstraint(check=~Q(follower=F("following")), name="prevent_self_follow")`
- **`Block(blocker, blocked, created_at)`**:
  - `UniqueConstraint(fields=["blocker", "blocked"], name="unique_block")`
  - `CheckConstraint(check=~Q(blocker=F("blocked")), name="prevent_self_block")`
- **Cross-Cutting Query Filtering**:
  - Exclude users in `blocked_ids = Block.objects.filter(Q(blocker=user) | Q(blocked=user))` from:
    - Home Feed, Explore, Search, Reels, Comments, Likes, and Direct Message sending/WebSocket delivery.

---

## 3. Two-Account End-to-End Verification Checklist
1. **Follow & Unfollow**: Account A opens Account B's profile → taps **Follow** → verify button switches to **Unfollow** and `followers_count` increments by 1 on backend → tap **Unfollow** → verify count decrements.
2. **Direct Message**: Account A taps **Message** on Account B's profile → verify 1:1 conversation opens and message is delivered.
3. **Block User**: Account A opens three-dot menu → **Block User** → confirm dialog → verify:
   - Mutual follow relationships are removed in both directions.
   - Account A & B cannot message each other (`POST /api/chats/direct/` and message sends return `403`).
   - Posts, Reels, and profile content are hidden from normal access.
4. **Blocked Accounts & Unblock**: Account A opens **Settings → Privacy → Blocked Accounts** → taps **Unblock** on Account B → confirm dialog → verify Account B is removed from blocked list and **follow relationship does NOT automatically return**.
