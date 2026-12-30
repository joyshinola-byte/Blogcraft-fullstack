# BlogCraft — Detailed Implementation Plan

> **Document Purpose:** End-to-end technical and delivery plan for building **BlogCraft** (React + Node.js + Express) based on the Week 2 planning documents, wireframes, ERD, workspace rules, and current repository structure.
>
> **Status:** Planning only — no application code has been created or modified.

---

## 1. Executive Summary

BlogCraft is a full-stack blogging platform focused on **technology, programming, and educational articles** (per `project-brief.md`). Registered users can create, edit, save drafts, publish, and delete their own blog posts, attach tags, and read/search published articles.

This plan bridges the existing Week 2 documentation and starter scaffold into an ordered, testable implementation roadmap with clear **MVP** vs. **Stretch** boundaries, **task dependencies**, **database design**, **REST API contract**, **React UI architecture**, and a **testing & validation strategy**.

---

## 2. Analysis of Existing Project & Documentation

### 2.1 Current Workspace Snapshot

| Path | Current State | Notes |
|---|---|---|
| `project-brief.md` | Complete | Defines topic, writers, readers, core features, and search/filter by category/topic. |
| `.agent/rules.md` | Complete | Enforces small steps, REST conventions, **Zod validation** (body, params, query), `.env` security, separation of frontend/backend, reusable components, and proper error handling. |
| `docs/week2-pages.md` | Complete | Specifies 5 pages: Home, Post Detail, Editor (Write), My Posts, Login/Register. |
| `docs/Wireframes/` | Complete | `home.png`, `editor.png`, `post-detail.png` show purple/lavender header, search bar, 3-column post grid, rich formatting toolbar, image/preview controls, and footer. |
| `docs/blogcraft-erd/erd.png` | Complete | Defines 4 tables: `USER`, `POST`, `TAG`, `POST_TAG` with one-to-many (`USER` -> `POST`) and many-to-many (`POST` <-> `TAG`). |
| `docs/api-plan.md` | Complete | Lists Auth (3), Post (6), and Tag (4) endpoints, permissions matrix, and 8 core business rules. |
| `client/` | Starter only | React `19.3.1`, Vite `8.4.5`, `oxlint`. Only `App.jsx` and `Navbar.jsx` (health check) exist. `vite.config.js` already proxies `/api` -> `http://localhost:5000`. No router installed yet. `index.html` still uses title `"client"`. |
| `server/` | Starter only | Express `5.3.0`, `cors`, `dotenv` (`type: "commonjs"`). Only `src/index.js` with `GET /api/health` exists. No `start`/`dev`/`test` scripts, no DB driver, no `zod`, no auth packages. |
| `.env.example` | Minimal | Contains only `PORT=5000`. |
| `server/.env` | Present | Already exists locally (contents intentionally not inspected). |
| `server/src/.gitignore` | Misplaced | Lists `node_modules/`, `.env`, `*.db`, `dist/` — **too deep in directory tree** to protect `server/.env` and `node_modules/` at root or `server/`. |

### 2.2 Gaps & Inconsistencies Identified

Addressing these before coding prevents rework during implementation:

1. **`.gitignore` Location (Security Rule Violation Risk)**
   - `.gitignore` currently sits at `server/src/.gitignore`. Move/copy it to the **project root `.gitignore`** (so `server/.env`, `client/node_modules/`, `server/node_modules/`, `*.db`, and `client/dist/` are ignored everywhere).
2. **ERD vs. Page Docs / Wireframes**
   - `erd.png` models `POST` with `id`, `user_id`, `title`, `content`, `status`, `created_at`, `updated_at`.
   - `week2-pages.md` and wireframes also require a **short description/excerpt** (Home cards), a **featured image** (Home, Post Detail, Editor), and a **published date** (Post Detail).
   - Recommend adding optional `summary`, `image_url`, and nullable `published_at` columns to `posts`.
   - `erd.png` marks all column types as `string` and labels the `USER`–`POST` relationship `places` (semantically `authors` / `writes`). SQL types and constraints (`UNIQUE`, `FOREIGN KEY`, `CHECK`, `NOT NULL`) must be tightened in the schema.
3. **API Plan vs. Frontend Pages**
   - **My Posts Page** needs an endpoint to list *all* posts belonging to the logged-in user (both `draft` and `published`). Recommend adding `GET /api/posts/me` (protected).
   - **Auth Session Restore** needs `GET /api/auth/me` so React can identify the logged-in user on page reload.
   - **Search & Tag Filtering** (`project-brief.md` + Home wireframe) needs query params on `GET /api/posts` (`?search=&tag=&page=&limit=`).
   - **Tag Edit/Delete Permissions:** `api-plan.md` now clarifies that `"Authorized users"` means **admin-only** (`users.role = 'admin'`, with default `'user'`) so one user cannot rename or delete global tags used by another user's posts; logged-in users can still create tags and attach/detach tags on their own posts.
   - **ERD `password` Column & `POST_TAG` Key:** `erd.png` labels `USER.password` (should be `password_hash`, bcrypt) and omits `USER.role` and the composite `PRIMARY KEY (post_id, tag_id)` constraint on `POST_TAG`.
   - **Forgot Password** appears in `week2-pages.md` (Login page) but has no API endpoint in `api-plan.md` -> classify as **Stretch** (requires email/SMTP or token reset flow).
   - **Duplicate Tag Rule** (`api-plan.md` rule 7): enforce DB-level uniqueness via a normalized URL-safe `slug` (mapping symbols like `C++` -> `c-plus-plus`, `C#` -> `c-sharp`) and/or `LOWER(TRIM(name))` unique index.
4. **Express 5 Compatibility**
   - `server/package.json` uses **Express `5.3.0`**. Async errors automatically pass to the error-handling middleware (no manual `next(err)` boilerplate needed for rejected promises), and route wildcard syntax differs from Express 4 (e.g., use `/{*splat}` or a 404 middleware rather than `app.get("*")`).
5. **Missing Root/Server Scripts**
   - `server/package.json` needs `start`, `dev` (`node --watch src/index.js`), `db:init`, `db:seed`, and `test` scripts.

---

## 3. Target Architecture Overview

```mermaid
flowchart LR
    subgraph Client["React Frontend (client/ — Vite :5173)"]
        UI["Pages & Components\n(Home, Detail, Editor, My Posts, Auth)"]
        Ctx["AuthContext\n(Current User State)"]
        API["API Service Layer\n(fetch wrapper + error handling)"]
        UI --> Ctx
        UI --> API
        Ctx --> API
    end

    subgraph Proxy["Vite Dev Proxy (/api -> :5000)"]
        VP["/api/*"]
    end

    subgraph Server["Express 5 Backend (server/ — :5000)"]
        MW["Middleware\n(CORS, JSON, Cookie Parser, Logger)"]
        Val["Zod Validation\n(body, params, query)"]
        Auth["JWT Auth Middleware\n(requireAuth / optionalAuth)"]
        Routes["REST Routers\n(/auth, /posts, /tags, /health)"]
        Ctrl["Controllers / Services"]
        Repo["DB Access Layer\n(Parameterized SQL)"]
        Err["Central Error Handler"]
    end

    subgraph DB["Database (SQLite *.db)"]
        Tables["users | sessions | posts | tags | post_tags"]
    end

    API --> VP --> MW --> Routes --> Val --> Auth --> Ctrl --> Repo --> Tables
    Ctrl --> Err
```

### Key Architectural Decisions (Recommended Defaults)

| Decision | Recommended Choice | Rationale |
|---|---|---|
| **Database** | **SQLite** (e.g., `better-sqlite3` or built-in Node `node:sqlite` depending on Node version) | Zero external DB server needed; matches `*.db` already in `server/src/.gitignore`; easy to seed, reset, and test locally. Can migrate to PostgreSQL later via the DB access layer. |
| **Auth Mechanism** | **Opaque server-side sessions in DB (`sessions` table) via `httpOnly` cookie** (`SameSite=Lax`, `Secure` in production) + `bcryptjs` password hashing *(Alternative: short-lived JWT + revocable refresh token / `jti` denylist)* | Protects credentials from XSS and guarantees **true server-side logout** (`DELETE FROM sessions WHERE id = ?`) — unlike stateless JWTs that remain valid until expiry if copied. Works seamlessly with Vite's same-origin `/api` proxy. |
| **Validation** | **Zod** | Explicitly required by `.agent/rules.md` for body, params, and query validation. |
| **Routing (Frontend)** | **`react-router-dom`** | Clean URLs for `/`, `/posts/:id`, `/write`, `/edit/:id`, `/my-posts`, `/login`, `/register`. |
| **Content Format** | **Markdown** (or sanitized plain/formatted text) with toolbar buttons | Matches wireframe toolbar (`B`, `I`, `U`, Image, Preview) safely without storing arbitrary unsanitized HTML. If HTML rich-text is added later, sanitize with DOMPurify. |
| **IDs** | **UUID strings** (`crypto.randomUUID()`) | Matches `string id` in `erd.png` and avoids sequential ID enumeration. |

---

## 4. Required Features: MVP vs. Stretch

### 4.1 MVP Features (Must Have — Core Week 3–4 Delivery)

| Category | Feature | Source |
|---|---|---|
| **Infrastructure** | Root `.gitignore`, updated `.env.example`, Express 5 modular structure, centralized error handler, Zod validation middleware, health check kept working. | `.agent/rules.md`, existing code |
| **Database** | SQLite tables (`users`, `posts`, `tags`, `post_tags`) with foreign keys, unique constraints, indexes, initialization script, and seed data. | `erd.png` |
| **Authentication** | Register (`POST /api/auth/register`), Login (`POST /api/auth/login` with generic error), Logout (`POST /api/auth/logout` with server-side session revocation), Session restore (`GET /api/auth/me`), `bcrypt` `password_hash`, rate limiting on `/api/auth/*`, auth middleware. | `api-plan.md`, `week2-pages.md` |
| **Blog Post CRUD** | View published posts (`GET /api/posts`, safe author `{ id, name }`), View single post (`GET /api/posts/:id` — drafts return `404` to non-authors), Create post (`POST /api/posts` as `draft` only), Update own post (`PUT /api/posts/:id` with allow-listed fields + tag transaction), Hard delete own post (`DELETE /api/posts/:id` -> `204` / `404`), View own posts incl. drafts (`GET /api/posts/me`). | `api-plan.md`, `week2-pages.md` |
| **Draft & Publish** | Lenient `draftPostSchema` for saving drafts; strict `publishPostSchema` for `PATCH /api/posts/:id/publish`; idempotent publish (`COALESCE(published_at, ?)`); enforce draft privacy everywhere (`404` for other's draft, `403` for other's published post); show status badges on My Posts. | `api-plan.md`, `week2-pages.md` |
| **Tag Management** | List tags (`GET /api/tags` with **published-only** counts), Create tag (`POST /api/tags`, logged-in users, DB-level unique URL-safe slug), Attach/detach tags inside a SQLite transaction (`400` on invalid `tagIds`), Admin-only `PUT`/`DELETE /api/tags/:id` (`users.role = 'admin'`), Filter posts by tag. | `api-plan.md`, `project-brief.md` |
| **Search & Filter** | Keyword search across title/summary/content + tag filter on Home page (`GET /api/posts?search=&tag=`). | `project-brief.md`, `home.png` |
| **React Pages** | All 5 pages matching wireframes: Home, Post Detail, Editor (Write/Edit with Save Draft, Publish, Preview, Image URL input, formatting toolbar), My Posts (Edit, Delete, Publish, View), Login/Register (with Confirm Password check). | `week2-pages.md`, `Wireframes/` |
| **Integration & Polish** | Shared `Navbar` (navigation links + auth state + optional API status indicator in dev), `Footer`, loading/error/empty states, responsive layout, clean validation error display. | `week2-pages.md`, `.agent/rules.md` |
| **Testing** | Automated backend API integration tests (happy paths + auth/ownership/validation failures), frontend lint (`npm run lint`) and build (`npm run build`), manual QA checklist. | Testing requirement |

### 4.2 Stretch Features (Nice to Have — After MVP Is Verified)

| Category | Feature | Notes |
|---|---|---|
| **Auth** | Forgot Password / Reset Password flow | Shown in `week2-pages.md` Login section; requires token generation, expiry, and email delivery (or dev console link). |
| **Auth / RBAC** | Admin dashboard UI for managing global tags (backend `role` + `requireRole('admin')` enforced in MVP) | Keeps `PUT`/`DELETE /api/tags/:id` safe from day one; UI management screen can ship in Stretch. |
| **Posts** | Unpublish post (`PATCH /api/posts/:id/unpublish`) | Move a published post back to draft. |
| **Posts** | File upload for featured/inline images | MVP uses validated image URL (`http://` or `https://`). Stretch adds Multer / cloud storage upload. |
| **Posts** | Full WYSIWYG rich-text editor (e.g., TipTap / Quill) with XSS sanitization | MVP uses Markdown/formatted textarea toolbar + live preview. |
| **Discovery** | Pagination / "Load More" controls, sort options (`newest`, `oldest`, `title`) | API can accept `page`/`limit` in MVP; UI pagination controls are Stretch if post count is small. |
| **Engagement** | Comments, likes/bookmarks, reading time estimate, author profile page | Outside current Week 2 docs. |
| **UX** | Dark mode toggle, unsaved-changes warning in Editor, auto-save drafts | Nice quality-of-life upgrades. |

---

## 5. Database Design & Implementation

### 5.1 Proposed Schema (Refining `docs/blogcraft-erd/erd.png`)

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : holds
    USERS ||--o{ POSTS : authors
    POSTS ||--o{ POST_TAGS : has
    TAGS ||--o{ POST_TAGS : categorizes

    USERS {
        TEXT id PK "UUID"
        TEXT name "NOT NULL"
        TEXT email UK "NOT NULL, lowercase"
        TEXT password_hash "NOT NULL (bcrypt)"
        TEXT role "NOT NULL DEFAULT 'user' (user|admin)"
        TEXT created_at "NOT NULL ISO-8601"
    }

    SESSIONS {
        TEXT id PK "Cryptographically random token hash"
        TEXT user_id FK "NOT NULL -> users.id ON DELETE CASCADE"
        TEXT expires_at "NOT NULL ISO-8601"
        TEXT created_at "NOT NULL ISO-8601"
    }

    POSTS {
        TEXT id PK "UUID"
        TEXT user_id FK "NOT NULL -> users.id ON DELETE CASCADE"
        TEXT title "NOT NULL"
        TEXT summary "NULL (short excerpt for Home cards)"
        TEXT content "NOT NULL DEFAULT ''"
        TEXT image_url "NULL (validated http/https URL)"
        TEXT status "NOT NULL DEFAULT 'draft' CHECK (draft|published)"
        TEXT published_at "NULL ISO-8601 (set once, preserved on republish)"
        TEXT created_at "NOT NULL ISO-8601"
        TEXT updated_at "NOT NULL ISO-8601"
    }

    TAGS {
        TEXT id PK "UUID"
        TEXT name "NOT NULL"
        TEXT slug UK "NOT NULL URL-safe unique (prevents duplicates)"
        TEXT created_at "NOT NULL ISO-8601"
    }

    POST_TAGS {
        TEXT post_id PK,FK "-> posts.id ON DELETE CASCADE"
        TEXT tag_id PK,FK "-> tags.id ON DELETE CASCADE"
    }
```

### 5.2 Database Rules & Constraints

1. **Enable SQLite foreign keys on every new connection:** `PRAGMA foreign_keys = ON;` (SQLite disables foreign keys by default).
2. **Never store plaintext passwords:** Store `bcrypt` hashes in `password_hash` only, and never include `password_hash` (or `email`/`role` in public post responses) in SELECT projections returned to clients.
3. **Composite primary key on `post_tags`:** `PRIMARY KEY (post_id, tag_id)` prevents attaching the same tag to a post twice.
4. **Prevent duplicate tags & race conditions (`api-plan.md` Rule 7):**
   - Generate a **URL-safe normalized `slug`** that preserves tech-tag meaning (e.g., `+` -> `-plus`, `#` -> `-sharp`, `.` -> `-`, then lowercase & collapse hyphens — so `C++` -> `c-plus-plus`, `C#` -> `c-sharp`, `C` -> `c`, `Node.js` -> `node-js`).
   - Enforce a **`UNIQUE` index** on `tags.slug` and `LOWER(TRIM(name))` — never rely on `SELECT`-then-`INSERT`. Catch `SQLITE_CONSTRAINT_UNIQUE` and return `409 Conflict`.
5. **Atomic tag updates with transactions:** Updating a post's tags in `PUT /api/posts/:id` must run inside a SQLite **transaction**: verify all supplied `tagIds` exist first (returning `400 Bad Request` if any ID is invalid), then delete old `post_tags` rows and insert the new set so failures roll back cleanly without wiping existing tags.
6. **Hard delete & cascade rules:**
   - MVP uses **hard delete** (`DELETE FROM posts WHERE id = ? AND user_id = ?`).
   - Deleting a post cascades to `post_tags` only — **never** auto-delete shared or unused rows in `tags`.
   - Deleting a tag (admin-only) cascades to `post_tags` without deleting posts.
   - Deleting a user cascades to `sessions` and `posts`.
7. **Indexes for query performance:**
   - `idx_users_email` (UNIQUE on `LOWER(email)`)
   - `idx_sessions_user_id` on `sessions(user_id)` and `idx_sessions_expires_at` on `sessions(expires_at)`
   - `idx_posts_user_id` on `posts(user_id)`
   - `idx_posts_status_published` on `posts(status, published_at DESC)`
   - `idx_tags_slug` (UNIQUE on `tags.slug`)
   - `idx_tags_name_lower` (UNIQUE on `LOWER(TRIM(name))`)
8. **Safe SQL & projections:**
   - Parameterized queries only — zero string interpolation.
   - Never use `SELECT posts.*, users.*` (leaks `email`/`password_hash`/`role` AND causes `users.id` to overwrite `posts.id`). Explicitly select `p.*, u.id AS author_id, u.name AS author_name`.
   - Wrap `OR` clauses in parentheses whenever combining with `status = 'published'` (e.g., `WHERE p.status = 'published' AND (p.title LIKE ? OR p.summary LIKE ? OR p.content LIKE ?)`).
   - Tag post counts in `GET /api/tags` must `LEFT JOIN` filtered on `p.status = 'published'` so hidden drafts never inflate public tag counts.
9. **Seed script (`server/src/db/seed.js`):** idempotent seed creating 1 demo admin (`role: 'admin'`), 1 demo author (`role: 'user'`), 6 tags (including `JavaScript`, `React`, `Node.js`, `C++`, `Web Dev`, `Databases`), 4–5 published posts, and 2 draft posts (to verify draft privacy and My Posts).

---

## 6. Backend Development Plan (Node.js + Express 5)

### 6.1 Proposed Server Folder Structure

```text
server/
  .env                  # Local secrets (gitignored)
  package.json          # Add scripts: start, dev, db:init, db:seed, test
  src/
    index.js            # Entry point: loads env, initializes DB, starts app.listen
    app.js              # Express app factory (exported separately for supertest!)
    config/
      env.js            # Zod-validated environment variables (fail fast on missing secrets)
    db/
      connection.js     # SQLite connection helper + PRAGMA foreign_keys = ON
      schema.sql        # CREATE TABLE / CREATE INDEX DDL
      init.js           # Runs schema.sql safely (CREATE IF NOT EXISTS)
      seed.js           # Idempotent sample data script
    middleware/
      auth.js           # requireAuth, optionalAuth, requireRole('admin')
      validate.js       # Reusable Zod validator for body, params, query
      errorHandler.js   # 404 handler + centralized Express 5 JSON error handler
    validators/
      auth.schema.js    # registerSchema, loginSchema
      post.schema.js    # draftPostSchema, updatePostSchema, publishPostSchema, postIdSchema, listPostsQuerySchema
      tag.schema.js     # createTagSchema, updateTagSchema, tagIdSchema
    repositories/
      user.repo.js      # SQL queries for users (never returns password_hash)
      session.repo.js   # Create / lookup / delete opaque hashed session tokens
      post.repo.js      # Parameterized queries + explicit author projection + tag transaction
      tag.repo.js       # SQL queries for tags + published-only post counts
    utils/
      slug.js           # URL-safe tech-tag slug generator (C++ -> c-plus-plus, C# -> c-sharp)
    controllers/
      auth.controller.js
      post.controller.js
      tag.controller.js
    routes/
      auth.routes.js
      post.routes.js
      tag.routes.js
  tests/
    auth.test.js
    posts.test.js
    tags.test.js
```

> Exporting `app` from `src/app.js` separately from `src/index.js` allows automated tests to run cleanly against a temporary/in-memory SQLite DB without port conflicts.

### 6.2 Dependencies to Install (`server/`)

- **Runtime:** `zod`, `bcryptjs`, `cookie-parser`, `better-sqlite3` *(add `jsonwebtoken` only if choosing short-lived JWT + revocation instead of opaque DB `sessions`)* (check Node version first — Node 22+ also has experimental `node:sqlite`, whereas `better-sqlite3` is battle-tested and widely documented).
- **Security hardening (recommended):** `helmet`, `express-rate-limit` (on `/api/auth/*`).
- **Testing (dev):** `supertest` (paired with Node's built-in `node:test` + `node:assert`, zero extra test-runner bloat).

### 6.3 Environment Variables (`.env.example` Update)

```env
PORT=5000
NODE_ENV=development
DB_PATH=./data/blogcraft.db
SESSION_SECRET=replace-with-a-long-random-secret
SESSION_TTL_DAYS=7
CLIENT_ORIGIN=http://localhost:5173
```

*(If opting for short-lived JWT + refresh revocation instead of opaque DB sessions, include `JWT_SECRET` and short `JWT_EXPIRES_IN=15m`.)*

### 6.4 Complete REST API Specification

#### Health & Auth APIs

| Method | Endpoint | Auth | Request Body / Query | Success | Key Error Cases |
|---|---|---|---|---|---|
| `GET` | `/api/health` | Public | — | `200 { ok: true }` | — |
| `POST` | `/api/auth/register` | Public | `{ name, email, password, confirmPassword }` | `201 { user }` + sets `httpOnly` cookie | `400` validation error, `409` email already exists, `429` rate limit |
| `POST` | `/api/auth/login` | Public | `{ email, password }` | `200 { user }` + sets `httpOnly` cookie | `400` validation error, `401` generic `"Invalid email or password"`, `429` rate limit |
| `POST` | `/api/auth/logout` | Public/Auth | — | `200 { ok: true }` + **deletes session in DB** & clears cookie | — |
| `GET` | `/api/auth/me` *(new)* | Auth | — | `200 { user }` (no `password_hash`) | `401` unauthenticated / expired / revoked session |

#### Blog Post APIs

| Method | Endpoint | Auth | Request Body / Query | Success | Key Error Cases |
|---|---|---|---|---|---|
| `GET` | `/api/posts` | Public | `?search=&tag=&page=1&limit=12` *(ignores `status`/`userId`)* | `200 { posts, pagination }` (published only, author `{ id, name }`) | `400` invalid query params |
| `GET` | `/api/posts/me` *(new)* | Auth | `?status=all\|draft\|published` (`user_id` from session only) | `200 { posts }` (caller's own posts) | `400` invalid status, `401` unauthenticated |
| `GET` | `/api/posts/:id` | Optional Auth | Param `:id` (UUID) | `200 { post }` (author `{ id, name }` + tags) | `400` bad ID format, `404` missing **or draft viewed by non-author** |
| `POST` | `/api/posts` | Auth | `{ title, summary?, content?, imageUrl?, tagIds? }` *(always saved as `'draft'`; ignores/rejects `status`)* | `201 { post }` | `400` validation / invalid `tagIds`, `401` unauthenticated |
| `PUT` | `/api/posts/:id` | Author only | `{ title?, summary?, content?, imageUrl?, tagIds? }` *(never `user_id` or `status`)* | `200 { post }` (tag sync in SQLite transaction) | `400` validation / invalid `tagIds`, `401`, `403` other's published post, `404` missing or other's draft |
| `PATCH` | `/api/posts/:id/publish` | Author only | — *(validates stored post against strict `publishPostSchema`)* | `200 { post }` (**idempotent**: `published_at = COALESCE(published_at, ?)`) | `400` incomplete post, `401`, `403` other's published post, `404` missing or other's draft |
| `DELETE` | `/api/posts/:id` | Author only | — *(hard delete; cascades `post_tags`, keeps `tags`)* | `204 No Content` | `400`, `401`, `403` other's published post, `404` missing / already deleted / other's draft |

> **Route Order Note:** In Express, register `GET /api/posts/me` **before** `GET /api/posts/:id`, otherwise `"me"` is captured as `:id` and fails UUID validation.
>
> **Draft Privacy & Ownership Status Codes:** Returning **`404 Not Found`** when a non-author calls `GET`, `PUT`, `PATCH /publish`, or `DELETE` on someone else's **draft** prevents confirming the draft ID exists. Returning **`403 Forbidden`** applies to non-authors attempting to mutate another user's **published** post.
>
> **Author Projection Rule:** Public post responses expose only `author: { id, name }` — never `email`, `password_hash`, or `role`.

#### Tag APIs

| Method | Endpoint | Auth | Request Body | Success | Key Error Cases |
|---|---|---|---|---|---|
| `GET` | `/api/tags` | Public | — | `200 { tags }` (**published-only** post count) | — |
| `POST` | `/api/tags` | Auth | `{ name }` | `201 { tag }` (with URL-safe `slug`) | `400` validation error, `401`, `409` duplicate tag (`SQLITE_CONSTRAINT_UNIQUE`) |
| `PUT` | `/api/tags/:id` | **Admin only** (`role = 'admin'`) | `{ name }` | `200 { tag }` | `400`, `401`, `403` non-admin, `404`, `409` duplicate name/slug |
| `DELETE` | `/api/tags/:id` | **Admin only** (`role = 'admin'`) | — | `204 No Content` (cascades `post_tags`) | `400`, `401`, `403` non-admin, `404` |

### 6.5 Standard Response & Error Format

Consistent error payloads make frontend error handling predictable:

```json
{
  "error": "Validation failed",
  "details": [
    { "field": "email", "message": "Please enter a valid email address" }
  ]
}
```

### 6.6 Zod Validation Rules & Mass-Assignment Prevention

- **Allow-listing:** Use explicit Zod object schemas (rejecting unexpected keys with `.strict()` on write endpoints, or stripping + explicitly destructuring columns in controllers) so clients can **never** inject `user_id`, `status`, `role`, or `published_at` into SQL updates.
- **Register:** `name` (trimmed, 2–80 chars), `email` (valid email, lowercased), `password` (min 8 chars, max 128), `confirmPassword` (must match `password` via `.refine()`).
- **Login:** `email` (valid email), `password` (non-empty string). Always return generic `"Invalid email or password"` on mismatch.
- **Save Draft (`draftPostSchema` — lenient, for `POST /api/posts` & `PUT /api/posts/:id`):** `title` (trimmed, 1–150 chars), `summary` (optional, max 300 chars), `content` (optional string, defaults to `""`), `imageUrl` (optional valid `http://`/`https://` URL or empty string), `tagIds` (optional array of UUIDs, max 10, deduplicated). **No `status` or `user_id` field allowed** — new posts always start as `'draft'`.
- **Publish (`publishPostSchema` — strict, run inside `PATCH /api/posts/:id/publish`):** validates the saved post has `title` (3–150 chars), non-empty `summary` (10–300 chars), `content` (trimmed, min 10 chars), and valid `imageUrl` if present.
- **List Posts Query (`listPostsQuerySchema`):** `search` (optional, max 100 chars), `tag` (optional slug/name, max 50 chars), `page` (coerced int >= 1, default 1), `limit` (coerced int 1–50, default 12). **No `status` or `userId` accepted** on public `GET /api/posts`.
- **Tags:** `name` (trimmed, 1–30 chars, allows tech characters like `C`, `C++`, `C#`, `Node.js`).
- **Route Params (`:id`):** valid UUID format.

---

## 7. Frontend Development Plan (React 19 + Vite 8)

### 7.1 Proposed Client Folder Structure

```text
client/
  index.html                # Update title to "BlogCraft"
  vite.config.js            # Existing /api proxy to http://localhost:5000
  src/
    main.jsx                # Wrap App in BrowserRouter & AuthProvider
    App.jsx                 # Route definitions + Layout shell
    index.css               # Design tokens (wireframe lavender/purple palette), reset, utilities
    context/
      AuthContext.jsx       # user, loading, login(), register(), logout(), refreshUser()
    api/
      client.js             # Reusable fetch wrapper (JSON, credentials: 'include', typed errors)
      auth.api.js           # register, login, logout, getMe
      posts.api.js          # listPosts, listMyPosts, getPost, createPost, updatePost, publishPost, deletePost
      tags.api.js           # listTags, createTag, updateTag, deleteTag
    components/
      Layout.jsx            # Navbar + main container + Footer
      Navbar.jsx            # BlogCraft logo + Home | My Posts | Create Post | Login/Logout + dev API status
      Footer.jsx            # © 2026 BlogCraft. All rights reserved.
      PostCard.jsx          # Featured image (with fallback), title, author, summary, tags, Read More button
      SearchBar.jsx         # Search input + search button + optional clear button
      TagFilter.jsx         # Clickable tag pills/chips for filtering Home feed
      TagSelector.jsx       # Select existing tags + inline "Create Tag" input inside Editor
      ProtectedRoute.jsx    # Redirects unauthenticated users to /login (preserving return path)
      StatusBadge.jsx       # Visual badge for Published vs Draft
      ConfirmDialog.jsx     # Simple reusable delete confirmation modal/inline prompt
      LoadingState.jsx      # Spinner / skeleton placeholder
      ErrorBanner.jsx       # Displays API errors and field-level Zod messages clearly
    pages/
      HomePage.jsx          # /
      PostDetailPage.jsx    # /posts/:id
      EditorPage.jsx        # /write and /edit/:id
      MyPostsPage.jsx       # /my-posts
      AuthPage.jsx          # /login and /register (tabbed or separate routes)
      NotFoundPage.jsx      # *
    utils/
      formatDate.js         # Formats ISO date -> "29 December 2026"
      renderContent.js      # Safe formatting/markdown rendering helper + excerpt generator
```

### 7.2 Dependencies to Install (`client/`)

- **Required:** `react-router-dom`
- **Optional (if using Markdown preview in Editor):** `react-markdown` (safe by default — does not execute raw HTML)

### 7.3 Page-by-Page Plan (Aligned to `week2-pages.md` & Wireframes)

1. **Home Page (`/`)** — mirrors `docs/Wireframes/home.png`
   - Top `Navbar` (`Home | My Posts | Create Post | Login` or user name + `Logout` when signed in).
   - `SearchBar` (debounced or submit button) + `TagFilter` chips sourced from `GET /api/tags`.
   - Responsive 3-column grid of `PostCard` items showing featured image (or clean placeholder), title, `"Posted by: <Author>"`, short description/excerpt, tags, and `"Read More"` button linking to `/posts/:id`.
   - Handles loading, empty search results, and API error states cleanly.
2. **Post Detail Page (`/posts/:id`)** — mirrors `docs/Wireframes/post-detail.png`
   - Displays title, author name, formatted published date (`29 December 2026` style; shows Draft badge if author views own draft), tags, featured image, and full formatted content.
   - Author-only action bar (Edit / Publish if draft / Delete) when `user.id === post.userId`.
   - `"← Back to Home"` button.
   - Handles `404` gracefully (missing post or private draft).
3. **Editor Page (`/write` and `/edit/:id`, Protected)** — mirrors `docs/Wireframes/editor.png`
   - Reused for both creating and editing posts (when `:id` is present, loads post via `GET /api/posts/:id` and verifies ownership).
   - Title input, optional short Summary input, Featured Image URL input (with inline preview).
   - Formatting toolbar (`B`, `I`, `U`/code, Image insert, Preview toggle).
   - `TagSelector` to toggle existing tags or create a new tag inline (`POST /api/tags` with duplicate error handling).
   - Action buttons: **Save Draft** (`POST /api/posts` or `PUT /api/posts/:id`) and **Publish** (always chains `POST`/`PUT` -> `PATCH /api/posts/:id/publish`). If saving a new post succeeds but publishing fails strict validation, update the browser URL to `/edit/:id` so clicking Publish again doesn't create a duplicate draft.
   - Inline validation errors synced with backend Zod field errors.
4. **My Posts Page (`/my-posts`, Protected)**
   - Calls `GET /api/posts/me`.
   - Filter tabs: `All` | `Published` | `Drafts`.
   - Displays post list/cards with `StatusBadge`, updated/published date, and action buttons: **View**, **Edit**, **Publish** (drafts only), **Delete** (with confirmation dialog and disabled in-flight state to prevent double-click `404` flashes).
   - Empty state with CTA button to `/write`.
5. **Login / Register Page (`/login`, `/register`)**
   - Toggle between Login and Register forms (or dedicated routes sharing `AuthPage.jsx`).
   - **Register:** Name, Email, Password, Confirm Password (client + server validation).
   - **Login:** Email, Password, `"Forgot Password?"` link (labeled as coming soon in MVP or implemented in Stretch).
   - On success, updates `AuthContext` and navigates to `/` or original requested route.

---

## 8. Frontend & Backend API Integration Strategy

| Frontend Action / Page | Endpoint Called | Auth Sent | State Update |
|---|---|---|---|
| App boot (`AuthProvider`) | `GET /api/auth/me` | Cookie (`credentials: 'include'`) | Sets `user` or `null`; finishes auth loading |
| Navbar status pill (dev/optional) | `GET /api/health` | None | Sets `apiConnected` badge |
| Home load / Search / Tag click | `GET /api/posts?search=&tag=` | None | Renders published cards |
| Home tag bar / Editor tag picker | `GET /api/tags` | None | Populates tags list |
| Register form submit | `POST /api/auth/register` | Sets cookie | Saves `user` in context, redirects |
| Login form submit | `POST /api/auth/login` | Sets cookie | Saves `user` in context, redirects |
| Logout button | `POST /api/auth/logout` | Clears cookie | Clears `user`, redirects to `/` |
| Post Detail load | `GET /api/posts/:id` | Cookie (optional) | Displays post or 404 state |
| My Posts load | `GET /api/posts/me` | Cookie (required) | Renders own drafts & published |
| Editor Save Draft (new) | `POST /api/posts` (always saved as `'draft'`) | Cookie (required) | Navigates to `/edit/:id` |
| Editor Save Draft (existing) | `PUT /api/posts/:id` | Cookie (required) | Shows saved feedback |
| Editor Publish (new) | `POST /api/posts` -> `PATCH /api/posts/:id/publish` | Cookie (required) | Redirects to `/posts/:id` (or `/edit/:id` if publish validation fails) |
| Editor / My Posts Publish button | `PATCH /api/posts/:id/publish` | Cookie (required) | Updates badge; keeps original `published_at` if already published |
| Post Detail / My Posts Delete | `DELETE /api/posts/:id` (`204 No Content`) | Cookie (required) | Removes post from UI / redirects to `/my-posts` |
| Editor inline New Tag | `POST /api/tags` | Cookie (required) | Adds tag to list & selects it |

### Integration Guardrails

- Centralize all `fetch` calls in `client/src/api/client.js` with `credentials: "include"`, `encodeURIComponent()` for query params (important for tags like `C++` / `C#`), `if (res.status === 204) return null;` **before** calling `res.json()`, and standardized error objects carrying `{ status, message, details }`.
- Disable mutation buttons (Delete, Publish, Save) while requests are in flight to prevent double-submission races.
- Handle `401` globally in `AuthContext` (clear stale user state and prompt re-login).
- Keep Vite's existing `/api` proxy (`http://localhost:5000`) for local development so cookies are treated as **same-origin**. Configure `cors({ origin: process.env.CLIENT_ORIGIN, credentials: true })` on the Express server for non-proxied environments.

---

## 9. Testing & Validation Plan

### 9.1 Automated Backend Tests (`server/tests/` using `node:test` + `supertest`)

Use an isolated test SQLite database (reset before tests):

1. **Health Check:** `GET /api/health` -> `200 { ok: true }`.
2. **Auth Flow:**
   - Register valid user -> `201`, cookie set, no `password_hash` in response, `role` defaults to `'user'`.
   - Register duplicate email -> `409`.
   - Register invalid email / mismatched `confirmPassword` / short password -> `400` with Zod `details`.
   - Login valid credentials -> `200`, cookie set.
   - Login wrong password **and** unknown email -> both return `401` with identical generic message `"Invalid email or password"`.
   - `GET /api/auth/me` with/without cookie -> `200` / `401`.
   - Logout -> session deleted from DB + cookie cleared; **replaying the copied old cookie fails with `401`**.
3. **Posts, Draft Privacy, Mass Assignment & Publishing:**
   - Unauthenticated `POST /api/posts` -> `401`.
   - Authenticated `POST /api/posts` with incomplete content saves draft -> `201`.
   - Sending `status: "published"` or `user_id` on `POST /api/posts` / `PUT /api/posts/:id` is rejected/ignored (cannot bypass publish endpoint or change owner).
   - `GET /api/posts` returns **only published** posts and ignores `?status=draft` / `?userId=` overrides; author object contains only `{ id, name }` (never `email`, `password_hash`, or `role`).
   - `GET /api/posts/:id` for draft: author gets `200`; another user or guest gets `404`.
   - `PUT /api/posts/:id`, `PATCH /api/posts/:id/publish`, `DELETE /api/posts/:id` by non-author: `403` on another user's **published** post, `404` on another user's **draft**.
   - `GET /api/posts/me` returns both draft & published posts of caller only (and is not shadowed by `GET /api/posts/:id`).
   - `PATCH /api/posts/:id/publish` fails `400` on incomplete draft (missing summary or short content); succeeds on complete draft; **calling it a second time preserves the original `published_at`**.
   - Search (`?search=`) matching draft **content** does not leak drafts (SQL `OR` parentheses check).
   - Hard delete returns `204` on 1st call, `404` on 2nd call, removes `post_tags` rows via cascade, and preserves `tags` rows.
   - Invalid UUID param -> `400`.
4. **Tags, Transactions & RBAC:**
   - `GET /api/tags` returns tags publicly with **published-only** post counts (drafts excluded).
   - `POST /api/tags` unauthenticated -> `401`; valid -> `201`; duplicate (casing/spacing/concurrent requests) -> `409`.
   - Tech-symbol tags `C++`, `C#`, and `C` produce distinct URL-safe slugs and filter cleanly via `GET /api/posts?tag=`.
   - `PUT /api/posts/:id` with one valid `tagId` and one invalid `tagId` -> `400` and **rolls back** (existing tags remain intact).
   - `PUT /api/tags/:id` and `DELETE /api/tags/:id` return `403` for normal `'user'` role and succeed for `'admin'` role (`204` on delete).

### 9.2 Frontend Checks

- `cd client && npm run lint` (`oxlint`) passes with zero errors.
- `cd client && npm run build` (`vite build`) completes cleanly.
- Smoke-test key UI flows across desktop and mobile viewport widths.

### 9.3 Manual End-to-End QA Checklist

- [ ] Register User A, verify logged-in navbar state persists across browser refresh.
- [ ] Create Draft post with tags and image URL -> verify it appears in **My Posts** as Draft and does **not** appear on **Home**.
- [ ] Log in as User B (or incognito) -> open User A's draft URL -> verify access is blocked (not visible).
- [ ] Switch back to User A -> edit draft -> toggle Preview -> publish post -> verify it now appears on **Home** with image, author, summary, and published date on **Post Detail**.
- [ ] Test Home search bar (match & no-match) and tag filter chips (single tag + reset to All).
- [ ] Try creating a duplicate tag (e.g. `javascript` when `JavaScript` exists) -> verify clear validation error.
- [ ] Delete post from **My Posts** with confirmation -> verify it disappears from Home & My Posts.
- [ ] Verify invalid form inputs show readable inline errors (not raw alerts or crashes).
- [ ] Verify `server/.env` and `*.db` are ignored by Git (`git status`).

---

## 10. Ordered Implementation Roadmap & Task Dependencies

### 10.1 Phase Breakdown

| Task ID | Phase | Task Description | Depends On | Priority |
|---|---|---|---|---|
| **T1** | Setup & Hygiene | Move `.gitignore` to repo root; update `.env.example` with placeholder keys; confirm Node version & verify `server/.env` is ignored. | — | MVP |
| **T2** | Backend Foundation | Install server dependencies (`zod`, `bcryptjs`, `cookie-parser`, `better-sqlite3`, `helmet`, `express-rate-limit`, `supertest`; `jsonwebtoken` only if not using opaque DB sessions); add npm scripts; split `src/app.js` and `src/index.js`; add `config/env.js`, `validate.js`, `errorHandler.js`. | T1 | MVP |
| **T3** | Database Layer | Write `schema.sql` (`PRAGMA foreign_keys = ON`, `sessions`, `password_hash`, `role`, composite PK on `post_tags`, unique `tags` indexes, `ON DELETE CASCADE`), `connection.js`, `init.js`, `utils/slug.js`, and idempotent `seed.js`; create repositories (`user.repo.js`, `session.repo.js`, `post.repo.js`, `tag.repo.js`). | T2 | MVP |
| **T4** | Auth API | Implement `auth.schema.js`, `auth.js` middleware (`requireAuth`, `optionalAuth`, `requireRole('admin')`), `auth.controller.js`, `auth.routes.js` (`register`, `login` with generic error, `logout` revoking DB session, `me`) + rate limiting on `/api/auth/*`. | T3 | MVP |
| **T5** | Tag API | Implement `tag.schema.js`, `tag.controller.js`, `tag.routes.js` (`GET` with published-only counts, `POST` catching `SQLITE_CONSTRAINT_UNIQUE` -> `409`, admin-only `PUT`/`DELETE`) with URL-safe tech-tag slugs. | T4 | MVP |
| **T6** | Blog Post API | Implement `post.schema.js` (`draftPostSchema` vs strict `publishPostSchema`), `post.controller.js`, `post.routes.js` (`GET /`, `GET /me` registered first, `GET /:id`, `POST` always as `draft`, `PUT` allow-listed + tag transaction, idempotent `PATCH /:id/publish`, hard `DELETE` -> `204`) with draft `404` / published `403` and `{ id, name }` author projection. | T4, T5 | MVP |
| **T7** | Backend Testing | Write `node:test` + `supertest` suites covering auth/session revocation, draft privacy (`404` vs `403`), mass-assignment attempts, lenient draft vs strict publish, idempotent `published_at`, tag uniqueness (`C++`/`C#`/`C`), tag transaction rollback, admin RBAC, and `204`/`404` deletes. | T4, T5, T6 | MVP |
| **T8** | Frontend Foundation | Install `react-router-dom` (and optional `react-markdown`); update `index.html` title; add wireframe design tokens in `index.css`; build `api/client.js` & API modules; build `AuthContext.jsx`; build `Layout`, `Navbar`, `Footer`, `ProtectedRoute`, `LoadingState`, `ErrorBanner`. | T1 (can start in parallel with T2–T6) | MVP |
| **T9** | Auth UI | Build `AuthPage.jsx` (`/login`, `/register`) with Confirm Password & error handling; wire to `AuthContext`. | T4, T8 | MVP |
| **T10** | Public Reading UI | Build `PostCard`, `SearchBar`, `TagFilter`, `HomePage.jsx`, and `PostDetailPage.jsx`; integrate with `GET /api/posts`, `GET /api/tags`, `GET /api/posts/:id`. | T5, T6, T8 | MVP |
| **T11** | Authoring & Mgmt UI | Build `TagSelector`, `StatusBadge`, `ConfirmDialog`, `EditorPage.jsx` (`/write`, `/edit/:id` with Save Draft, Publish, Preview, toolbar, image URL), and `MyPostsPage.jsx` (`/my-posts`). | T5, T6, T9, T10 | MVP |
| **T12** | End-to-End QA & Polish | Run full backend test suite, `npm run lint`, `npm run build`; execute manual E2E QA checklist; fix bugs; review security & responsive styling. | T7, T11 | MVP |
| **T13** | Stretch Enhancements | Forgot password reset flow, admin role tag management UI, unpublish endpoint, image file upload, pagination UI, dark mode. | T12 | Stretch |

### 10.2 Dependency Graph

```mermaid
flowchart TD
    T1["T1: Setup, .gitignore & .env.example"] --> T2["T2: Express 5 Foundation & Middleware"]
    T1 --> T8["T8: React Foundation, Router, API Client & AuthContext"]
    T2 --> T3["T3: SQLite Schema, Init & Seed"]
    T3 --> T4["T4: Auth API + Middleware"]
    T4 --> T5["T5: Tag API"]
    T5 --> T6["T6: Post CRUD, Draft/Publish & Search API"]
    T4 --> T7["T7: Backend Integration Tests"]
    T5 --> T7
    T6 --> T7

    T4 --> T9["T9: Login / Register Page"]
    T8 --> T9
    T5 --> T10["T10: Home & Post Detail Pages"]
    T6 --> T10
    T8 --> T10
    T9 --> T11["T11: Editor & My Posts Pages"]
    T10 --> T11

    T7 --> T12["T12: E2E QA, Lint, Build & Polish"]
    T11 --> T12
    T12 --> T13["T13: Stretch Features"]
```

### 10.3 Recommended Execution Order (Small Steps, per `.agent/rules.md`)

1. **Step 1 (Hygiene):** T1 — root `.gitignore` and `.env.example`.
2. **Step 2 (Database & Core API):** T2 -> T3 -> T4 -> T5 -> T6. Verify each slice with a quick request or test before moving to the next.
3. **Step 3 (Lock In Backend):** T7 — automated API tests green before wiring UI.
4. **Step 4 (Frontend Shell & Auth):** T8 -> T9. Confirm register/login/logout/refresh work end to end.
5. **Step 5 (Core Blogging UX):** T10 -> T11. Build public feed/detail first, then authoring & My Posts.
6. **Step 6 (Release Check):** T12 — full QA pass, lint, production build.
7. **Step 7 (Optional):** T13 — pick Stretch items one at a time.

---

## 11. Decisions Locked In (from `/grill-me` Review)

All core architectural and security choices have been resolved:

| Topic | Decision |
|---|---|
| **Database & Integrity** | **SQLite** with `PRAGMA foreign_keys = ON;` on every connection, `ON DELETE CASCADE` on `post_tags`, composite `PRIMARY KEY (post_id, tag_id)`, and hard delete (`204` -> `404`). |
| **Auth & Logout** | `bcrypt` hashed `password_hash`, generic login errors, rate limiting on `/api/auth/*`, and **server-side revocable auth** (opaque DB `sessions` table in `httpOnly` cookie recommended; or short-lived JWT + revocation). |
| **Draft & Ownership Security** | `404` for another user's draft (anti-enumeration), `403` for another user's published post, `optionalAuth` on `GET /api/posts/:id`, hardcoded `status = 'published'` on public `GET /api/posts`, and author projection limited to `{ id, name }`. |
| **Validation & Mass Assignment** | Strict Zod allow-lists; lenient `draftPostSchema` vs. strict `publishPostSchema`; `POST /api/posts` always creates `'draft'`; idempotent `PATCH /api/posts/:id/publish` using `COALESCE(published_at, ?)`. |
| **Tags & RBAC** | DB `UNIQUE` indexes on URL-safe slugs (e.g., `C++` -> `c-plus-plus`, `C#` -> `c-sharp`) + `LOWER(TRIM(name))`; transactional `post_tags` updates; logged-in users create tags & manage tags on own posts; **admin-only** `PUT`/`DELETE /api/tags/:id`. |
| **Editor Formatting (Still Open)** | Confirm whether to use **Markdown + safe toolbar + live preview** (recommended MVP) or a full rich-text WYSIWYG library before starting Task `T11`. |

---

## 12. Definition of Done (MVP)

- All 5 pages from `docs/week2-pages.md` match the layout intent of `docs/Wireframes/` and work seamlessly with live backend APIs.
- All endpoints from `docs/api-plan.md` (plus `GET /api/auth/me` and `GET /api/posts/me`) validate inputs with Zod, prevent mass assignment, enforce auth/ownership/draft privacy/admin tag rules, expose only `{ id, name }` for public authors, and return clean JSON (`204` on deletes).
- All 9 business & security rules in `docs/api-plan.md` are enforced at both API and database levels (`PRAGMA foreign_keys = ON;`, `UNIQUE` tag slugs, transactions, server-side logout revocation).
- `server/` automated tests pass, `client/` `npm run lint` and `npm run build` succeed, and no secrets or `.env` files are tracked by Git.
