# BlogCraft - API Planning

## 1. Introduction

API (Application Programming Interface) allows
the React frontend to communicate with the
Node.js and Express backend.

BlogCraft uses REST APIs to manage users,
blog posts, sessions, and tags.

## 2. Authentication APIs

| Method | Endpoint | Auth | Purpose | Status Codes |
|--------|----------|------|---------|--------------|
| POST | /api/auth/register | Public | Register a new user (hashes password with `bcrypt` into `password_hash`; default `role = 'user'`) | 201, 400, 409 |
| POST | /api/auth/login | Public | Login an existing user (returns generic `"Invalid email or password"` on failure; sets `httpOnly` cookie) | 200, 400, 401, 429 |
| POST | /api/auth/logout | Public / Auth | Logout the user and invalidate the session/token server-side (clears `httpOnly` cookie) | 200 |
| GET | /api/auth/me | Auth | Restore the currently logged-in user session (`id`, `name`, `email`, `role` — never `password_hash`) | 200, 401 |

### Authentication Security Notes
- Passwords must be hashed with `bcrypt` and stored in `users.password_hash` (never plaintext, never returned by any endpoint).
- Because clearing a browser cookie alone does not revoke a copied stateless JWT, logout must revoke auth server-side — either via an opaque DB-backed **sessions** table (recommended for SQLite) or short-lived access JWTs with a server-side revocation list/refresh token flow.
- Apply rate limiting (`express-rate-limit`) to `/api/auth/*` endpoints.
- Login errors must always use a generic message (`"Invalid email or password"`) to prevent user enumeration.

## 3. Blog Post APIs

| Method | Endpoint | Auth | Purpose | Status Codes |
|--------|----------|------|---------|--------------|
| GET | /api/posts | Public | View **published** posts only (supports `?search=&tag=&page=&limit=`; ignores any client `status` or `userId` filter) | 200, 400 |
| GET | /api/posts/me | Auth | View all posts owned by the authenticated user (`?status=all\|draft\|published`; user ID comes from session only) | 200, 400, 401 |
| GET | /api/posts/:id | Optional Auth | View a single post (published visible to all; draft visible **only** to its author — returns `404` to everyone else) | 200, 400, 404 |
| POST | /api/posts | Auth | Create a new post (**always created as `draft`**; client-supplied `status: "published"` is rejected or ignored; lenient `draftPostSchema`) | 201, 400, 401 |
| PUT | /api/posts/:id | Author only | Update allowed fields on an existing own post (`title`, `summary`, `content`, `imageUrl`, `tagIds`) inside a DB transaction for tags | 200, 400, 401, 403, 404 |
| PATCH | /api/posts/:id/publish | Author only | Publish a draft post (strict `publishPostSchema`; **idempotent** — preserves original `published_at` via `COALESCE`) | 200, 400, 401, 403, 404 |
| DELETE | /api/posts/:id | Author only | Permanently delete (hard delete) an own post and cascade-delete its `post_tags` rows without deleting `tags` | 204, 400, 401, 403, 404 |

> **Express Route Ordering:** Register `GET /api/posts/me` **before** `GET /api/posts/:id` so `"me"` is not captured as a post ID.

## 4. Tag APIs

| Method | Endpoint | Auth | Purpose | Status Codes |
|--------|----------|------|---------|--------------|
| GET | /api/tags | Public | View all tags with **published-only** post counts (`status = 'published'`) | 200 |
| POST | /api/tags | Auth | Create a new tag (normalized URL-safe `slug` + DB `UNIQUE` constraint prevents duplicates and race conditions) | 201, 400, 401, 409 |
| PUT | /api/tags/:id | Admin only | Rename/update a global tag (requires `role = 'admin'`; prevents duplicate names/slugs) | 200, 400, 401, 403, 404, 409 |
| DELETE | /api/tags/:id | Admin only | Delete a global tag (requires `role = 'admin'`; cascades `post_tags` rows without deleting posts) | 204, 400, 401, 403, 404 |

### Tag Design Notes
- Post authors manage **which tags are attached to their own posts** via `POST /api/posts` and `PUT /api/posts/:id`.
- Global tag edits and deletions (`PUT`/`DELETE /api/tags/:id`) are restricted to `admin` users (`requireRole('admin')`) so one user cannot rename or delete tags used by another user's published posts.
- Prevent duplicate tags at the **database level** using a `UNIQUE` index on normalized `slug` (and/or `LOWER(TRIM(name))`), catching `SQLITE_CONSTRAINT_UNIQUE` to return `409 Conflict` (handles case differences and concurrent requests).
- Preserve meaningful symbols in tech tag names (e.g., `C++` -> `c-plus-plus`, `C#` -> `c-sharp`, `Node.js` -> `node-js`) instead of stripping symbols naively; always URL-encode tag query params (`encodeURIComponent`).
- Replacing a post's tags in `PUT /api/posts/:id` must run inside a **SQLite transaction** and validate that all supplied `tagIds` exist (`400 Bad Request` on invalid IDs).

## 5. API Permissions

| Action | Permission | Non-Owner / Unauth Response |
|--------|------------|-----------------------------|
| View published posts (`GET /api/posts`, `GET /api/posts/:id`) | Everyone | — |
| View draft post (`GET /api/posts/:id`) | Post author only | `404 Not Found` (anti-enumeration) |
| View own drafts & published (`GET /api/posts/me`) | Logged-in user (own posts only) | `401 Unauthorized` |
| Create posts (`POST /api/posts`, always as `draft`) | Logged-in users | `401 Unauthorized` |
| Edit posts (`PUT /api/posts/:id`) | Post author only | `401` unauth, `403` other's published post, `404` other's draft |
| Delete posts (`DELETE /api/posts/:id`) | Post author only | `401` unauth, `403` other's published post, `404` other's draft |
| Publish posts (`PATCH /api/posts/:id/publish`) | Post author only | `401` unauth, `403` other's published post, `404` other's draft |
| View tags (`GET /api/tags`, published counts only) | Everyone | — |
| Create tags (`POST /api/tags`) | Logged-in users | `401 Unauthorized` |
| Attach/detach tags on a post | Post author only | `401` / `403` / `404` |
| Edit or delete global tags (`PUT` / `DELETE /api/tags/:id`) | Admin only (`users.role = 'admin'`) | `401` unauth, `403` non-admin |

## 6. Important Rules

1. **Authentication & ownership:** Only registered users can create blog posts, and ownership checks must always run on the backend (`AND user_id = ?`), deriving `user_id` strictly from the authenticated session — never from client input.
2. **Author-only mutations:** Users can edit, publish, and delete only their own posts. Return `403 Forbidden` for another user's published post and `404 Not Found` for another user's draft (never leak draft existence).
3. **Draft privacy everywhere:** Public `GET /api/posts` must hardcode `WHERE status = 'published'` (ignoring any client `status` or `userId` query param), parenthesize SQL `OR` clauses in search queries, and filter `GET /api/tags` post counts by `status = 'published'`.
4. **No mass assignment:** Validate all request bodies, params, and query strings with **Zod** (`draftPostSchema` lenient for drafts; `publishPostSchema` strict for publishing). Explicitly allow-list update columns and never spread raw `req.body` into SQL.
5. **Safe publishing lifecycle:** `POST /api/posts` always creates posts with `status = 'draft'`. Publishing happens exclusively through `PATCH /api/posts/:id/publish`, which must be **idempotent** (`published_at = COALESCE(published_at, ?)`).
6. **Hard delete & foreign keys:** Enable `PRAGMA foreign_keys = ON;` on every SQLite connection with `ON DELETE CASCADE` on `post_tags` (composite `PRIMARY KEY (post_id, tag_id)`). Deleting a post must never delete shared or unused `tags`. Return `204 No Content` on first delete and `404 Not Found` on repeat deletes.
7. **Duplicate-free tags & transactions:** Enforce unique normalized tag slugs/names at the DB level (`409 Conflict` on violation) with URL-safe tech-tag slugs. Perform `post_tags` updates inside a SQLite transaction after verifying all `tagIds` exist (`400` if invalid).
8. **Safe public author projection:** Never run `SELECT posts.*, users.*`. Public post responses must expose only `{ id, name }` for authors — never `email`, `password_hash`, or `role`.
9. **Password & session security:** Store `bcrypt` hashes in `users.password_hash`, return generic login errors, rate-limit `/api/auth/*`, and revoke sessions/tokens server-side on logout.

## 7. Technology Used

- Frontend: React.js (Vite)
- Backend: Node.js
- Framework: Express.js 5
- Validation: Zod
- Database: SQLite (`PRAGMA foreign_keys = ON;`)
- API Style: REST API
- Data Format: JSON
