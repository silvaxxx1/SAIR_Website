# SAiR Study Guide

**Workflow:** Watch the video → understand the concept → implement your version below.
Check off each deliverable before moving to the next tutorial.

**Reference repo:** `reference/` — run `git show <hash>:<file>` to see Corey's code at any tutorial.

> **Two differences from Corey's course:**
> 1. Corey builds a blog. SAiR builds a blog **and** a shelf. The blog follows Corey 1:1 and is the practice ground for T1–9. The shelf is built alongside using the same patterns.
> 2. Corey starts with sync SQLAlchemy and converts to async in Part 7. SAiR is **async from day one** — same concepts, better habits. Use Part 7 to study the event loop and verify the async setup is correct.

---

## Part 1 — Getting Started: Web App + REST API
**Video:** *Python FastAPI Tutorial (Part 1): Getting Started - Web App + REST API*
**Reference:** `git show 15ecf6e:main.py`

**Corey builds:** FastAPI app, hardcoded posts list, first GET endpoints, uvicorn, `/docs`

**You build:**
```
Files: main.py
```
- [ ] `GET /` → HTML response (plain for now, templates in Part 2)
- [ ] `GET /health` → `{"status": "ok"}`
- [ ] `GET /api/posts` → hardcoded list of community posts (id, author, title, content, date_posted)
- [ ] `GET /api/books` → hardcoded list of 3 book dicts (title, file_type, category)
- [ ] Server runs: `uv run uvicorn main:app --reload`
- [ ] Open `/docs` — explore Swagger UI, try each endpoint

**Concept:** FastAPI generates `/docs` and `/redoc` automatically from your code. Every type hint is live documentation. The same app serves both HTML pages and JSON API responses — the blog and the shelf share the same FastAPI instance.

---

## Part 2 — HTML Frontend: Jinja2 Templates
**Video:** *Python FastAPI Tutorial (Part 2): HTML Frontend for Your API - Jinja2 Templates*
**Reference:** `git show c44eb65:main.py` `git show c44eb65:templates/home.html` `git show c44eb65:templates/layout.html`

**Corey builds:** Jinja2 templates, static file mounting, CSS homepage, layout base template

**You build:**
```
Files: main.py, templates/layout.html, templates/home.html, static/css/main.css
```

**Install:**
```bash
uv add jinja2 python-multipart
```

- [ ] `app.mount("/static", StaticFiles(directory="static"), name="static")`
- [ ] `templates = Jinja2Templates(directory="templates")`
- [ ] `templates/layout.html` — base template with navbar (Home, Shelf, Login, Register)
- [ ] `templates/home.html` — extends layout, shows hardcoded community posts as article cards
- [ ] `GET /` renders `home.html` with posts context — this is the blog feed, the SAiR landing page
- [ ] `static/css/main.css` — minimal styling (cards, navbar, clean layout)
- [ ] Browser hits `/` → sees HTML post cards with author, title, content, date
- [ ] `/docs` still works — both HTML and JSON from the same app

**Concept:** `Jinja2Templates.TemplateResponse(request, "home.html", {"posts": posts})` — the `request` object is always required as context. `app.mount()` serves static files directly without hitting Python. The landing page is the blog feed — same pattern Corey uses, just with SAiR community posts.

---

## Part 3 — Path Parameters: Validation and Error Handling
**Video:** *Python FastAPI Tutorial (Part 3): Path Parameters - Validation and Error Handling*
**Reference:** `git show d97136e:main.py` `git show d97136e:templates/post.html` `git show d97136e:templates/error.html`

**Corey builds:** Post detail page with path param, 404 handling, error page template

**You build:**
```
Files: main.py, templates/post.html, templates/book.html, templates/error.html
```
- [ ] `GET /posts/{post_id}` — path param, renders `post.html` with matched hardcoded post (follows Corey exactly)
- [ ] `GET /api/posts/{post_id}` — same logic, returns JSON
- [ ] `GET /shelf/{book_id}` — renders `book.html` with matched hardcoded book
- [ ] `GET /api/books/{book_id}` — returns JSON
- [ ] All four raise `HTTPException(404)` if not found
- [ ] `templates/post.html` — post detail page (author, title, content, date)
- [ ] `templates/book.html` — book detail page (title, category, file type, file size)
- [ ] `templates/error.html` — clean error page showing status code + message
- [ ] Custom exception handler: browser requests → render `error.html`, API requests → return JSON
- [ ] Test: `/posts/999` → error page in browser, `/api/posts/999` → JSON 404

**Concept:** One exception handler, two response formats — check `request.headers.get("accept")` to decide HTML vs JSON. Path params with type hints give automatic 422 validation for wrong types. The same pattern covers both the blog and the shelf.

---

## Part 4 — Pydantic Schemas: Request and Response Validation
**Video:** *Python FastAPI Tutorial (Part 4): Pydantic Schemas - Request and Response Validation*
**Reference:** `git show b141ab0:schemas.py`

**Corey builds:** `PostBase`, `PostCreate`, `PostResponse`, `response_model` on API endpoints

**You build:**
```
Files: schemas.py, main.py
```
- [ ] `PostCreate(title, content)` and `PostResponse(+ id, author_id, date_posted)`
- [ ] `PostUpdate` — all fields `Optional[...]`
- [ ] `CategoryCreate(name, description)` and `CategoryResponse(+ id, created_at)`
- [ ] `BookCreate(title, file_name, file_path, file_type: Literal["pdf","epub"], file_size_mb, category_id)`
- [ ] `BookResponse(all fields + id, created_at, updated_at)`
- [ ] `BookUpdate` — all fields `Optional[...]`
- [ ] `UserCreate`, `UserResponse`, `Token`
- [ ] Wire `response_model=list[PostResponse]` on `GET /api/posts`
- [ ] Wire `response_model=PostResponse` on `GET /api/posts/{post_id}`
- [ ] Wire `response_model=list[BookResponse]` on `GET /api/books`
- [ ] HTML routes use templates — only `/api/` routes use `response_model`
- [ ] Invalid `file_type` (`"docx"`) rejected automatically — test in `/docs`

**Concept:** `PostCreate` = what comes IN. `PostResponse` = what goes OUT. Same pattern for books. HTML routes return `TemplateResponse`, API routes return Pydantic-validated JSON. Both features share the same schemas.py file.

---

## Part 5 — Database: SQLAlchemy Models and Relationships
**Video:** *Python FastAPI Tutorial (Part 5): Adding a Database - SQLAlchemy Models and Relationships*
**Reference:** `git show 09fc101:database.py` `git show 09fc101:models.py`

**Corey builds:** SQLAlchemy engine + session, `User` + `Post` models, FK relationship, connects DB to app

> Corey uses sync SQLAlchemy + SQLite here. You use **async SQLAlchemy + PostgreSQL from the start**.
> Same models and relationships — only the engine/session setup differs.

**You build:**
```
Files: database.py, models.py, config.py, pyproject.toml, .env
```

**Install:**
```bash
uv add sqlalchemy asyncpg pydantic-settings python-dotenv
```

- [ ] `.env` — `DATABASE_URL`, `SECRET_KEY`, `SHELF_PATH`
- [ ] `config.py` — `Settings` class reads `.env` via `pydantic-settings`
- [ ] `database.py` — async engine, `AsyncSession`, `get_db()` dependency (yields + closes)
- [ ] `User` model: `id`, `email`, `username`, `password_hash`, `is_active`, `created_at`
- [ ] `Post` model: `id`, `title`, `content`, `date_posted`, `author_id` (FK → User)
- [ ] `Category` model: `id`, `name`, `description`, `created_at`
- [ ] `Book` model: `id`, `title`, `file_name`, `file_path`, `file_type`, `file_size_mb`, `category_id` (FK → Category), `added_by_id` (FK → User), `created_at`, `updated_at`
- [ ] `Post → User` and `Book → Category` relationships defined on both sides
- [ ] `Base.metadata.create_all()` on startup (Alembic replaces this in Part 15)
- [ ] `GET /health` now checks real DB connectivity
- [ ] Update `GET /` (blog feed) and `GET /posts/{id}` to use real DB data
- [ ] Update `GET /shelf` and `GET /shelf/{id}` to use real DB data

**Concept:** `get_db()` uses `yield` — gives the session to the route, closes it after the response. The session never leaks. Post and Book both have FK relationships to User — same ORM pattern, two different domains.

---

## Part 6 — Completing CRUD: Update and Delete
**Video:** *Python FastAPI Tutorial (Part 6): Completing CRUD - Update and Delete (PUT, PATCH, DELETE)*
**Reference:** `git show b512009:main.py` `git show b512009:models.py`

**Corey builds:** Full CRUD wired to DB — create, read, update, delete for posts and users

**You build:**
```
Files: main.py, templates/home.html, templates/post.html, templates/shelf.html, templates/book.html
```
- [ ] `POST /api/posts` → insert post, return `PostResponse`
- [ ] `GET /api/posts` → reads from DB, replaces hardcoded list
- [ ] `GET /api/posts/{id}` → reads from DB, 404 if missing
- [ ] `PUT /api/posts/{id}` → update only provided fields, return updated post
- [ ] `DELETE /api/posts/{id}` → delete record, return 204
- [ ] `POST /api/books` → insert book, return `BookResponse`
- [ ] `POST /api/categories` → insert category, return `CategoryResponse`
- [ ] `GET /api/books` → reads from DB, replaces hardcoded list
- [ ] `GET /api/books/{id}` → reads from DB, 404 if missing
- [ ] `GET /api/categories` → reads all from DB
- [ ] `GET /api/categories/{id}/books` → books in that category
- [ ] `PUT /api/books/{id}` → update only provided fields, return updated book
- [ ] `DELETE /api/books/{id}` → delete record, return 204
- [ ] `GET /` template now shows real posts from DB
- [ ] `GET /posts/{id}` template now shows real post from DB
- [ ] `GET /shelf` → renders `templates/shelf.html` with real book list from DB
- [ ] `GET /shelf/{id}` template now shows real book from DB
- [ ] `GET /categories` → renders `templates/categories.html` with real category list

**Concept:** After `db.add(obj)` → `await db.commit()` → `await db.refresh(obj)`. Refresh pulls DB-generated fields (id, created_at) back into the object before you return it. The pattern is identical for posts and books — same CRUD skeleton, different models.

---

## Part 7 — Sync vs Async: Converting to Asynchronous ⚡
**Video:** *Python FastAPI Tutorial (Part 7): Sync vs Async - Converting Your App to Asynchronous*
**Reference:** `git show d356b06:database.py`

**Corey builds:** Converts entire app from sync → async SQLAlchemy — engine, session, all route handlers

> You built async from day one — use this video to study WHY it matters.
> Most important conceptual tutorial in the course.

**You build:**
```
Files: No new files — deep study + audit of existing async setup
```
- [ ] Watch the full video — understand the event loop and cooperative multitasking
- [ ] Understand `async def` vs `def` in FastAPI:
  - `async def` → runs on the event loop, must `await` everything, never blocks
  - `def` → runs in a thread pool, safe for CPU-bound or blocking calls
- [ ] Understand what happens when you use sync DB call inside `async def` — blocks the whole server
- [ ] Audit `database.py` — confirm `create_async_engine`, `AsyncSession`, `await` on every query
- [ ] Audit every route — no blocking calls inside `async def`
- [ ] Audit templates — `TemplateResponse` is sync-safe (Starlette handles it)
- [ ] Test concurrency: open `/docs`, fire multiple requests simultaneously — no blocking

**Concept:** FastAPI runs on an async event loop via `anyio`. One blocked coroutine blocks every request. `await` yields control back to the loop so other requests can run. This is what makes FastAPI handle thousands of concurrent requests on a single thread.

---

## Part 8 — Routers: Organizing Routes with APIRouter
**Video:** *Python FastAPI Tutorial (Part 8): Routers - Organizing Routes into Modules with APIRouter*
**Reference:** `git show 273fb76:routers/posts.py` `git show 273fb76:routers/users.py`

**Corey builds:** `routers/posts.py`, `routers/users.py`, `main.py` becomes thin shell

**You build:**
```
Files: routers/__init__.py, routers/posts.py, routers/books.py, routers/categories.py, routers/users.py, main.py
```
- [ ] `routers/posts.py` — all `/posts` (HTML) + `/api/posts` (JSON) routes (follows Corey directly)
- [ ] `routers/books.py` — all `/shelf` (HTML) + `/api/books` (JSON) routes
- [ ] `routers/categories.py` — all `/categories` + `/api/categories` routes
- [ ] `routers/users.py` — all `/users` + `/api/users` routes (empty for now)
- [ ] `main.py` only has `app = FastAPI(...)` + `app.include_router(...)` + mounts
- [ ] Each router has correct `tags` for `/docs` grouping
- [ ] `/docs` still shows all API routes organized by tag
- [ ] All HTML routes still work in browser

**Concept:** `APIRouter` is FastAPI's equivalent of Flask Blueprints. Each router owns a domain — posts, books, categories, users. `main.py` should be thin — just wiring and app-level config. Having posts and books as separate routers makes it clear which is the blog and which is the shelf.

---

## Part 9 — Frontend Forms: Connecting JavaScript to Your API
**Video:** *Python FastAPI Tutorial (Part 9): Frontend Forms - Connecting JavaScript to Your API*
**Reference:** `git show fdfcc2f:routers/posts.py` `git show fdfcc2f:static/js/utils.js`

**Corey builds:** JS that POSTs to the API, dynamic frontend updates, pagination with load-more

**You build:**
```
Files: static/js/utils.js, templates/home.html, templates/shelf.html, routers/posts.py, routers/books.py
```
- [ ] Blog home page: "Load more" button → fetches next page of posts → appends to feed (follows Corey)
- [ ] Blog home page: search input → debounced fetch to `/api/posts?q=...` → updates post cards
- [ ] Shelf page: category filter buttons (click → JS fetches filtered books → updates DOM)
- [ ] Shelf page: file type toggle (PDF / EPUB / All)
- [ ] Shelf page: search input → debounced fetch to `/api/books?q=...` → updates book cards
- [ ] Shelf page: "Load more" button → fetches next page → appends to list
- [ ] No page reload on any of these — pure JS + fetch API
- [ ] Backend: `GET /api/posts?q=transformers&page=1&limit=10` supports search + pagination
- [ ] Backend: `GET /api/books?category=X&type=pdf&q=python&page=1&limit=20` supports all combinations
- [ ] `GET /api/library/stats` → `{"total": 141, "by_category": {...}, "by_type": {...}}`
- [ ] Stats shown on shelf sidebar — updated dynamically

**Concept:** The JS calls your REST API the same way any external client would. Your own frontend is your first API consumer — both the blog and the shelf prove the API design is clean. Debounce search inputs so you don't fire a request on every keystroke.

---

## Part 10 — Authentication: Registration and Login with JWT
**Video:** *Python FastAPI Tutorial (Part 10): Authentication - Registration and Login with JWT*
**Reference:** `git show bb1c2ec:auth.py` `git show bb1c2ec:config.py` `git show bb1c2ec:templates/login.html`

**Corey builds:** `auth.py`, JWT, bcrypt, login + register endpoints, `OAuth2PasswordBearer`, login/register templates

**You build:**
```
Files: auth.py, config.py, routers/auth.py, schemas.py, templates/login.html, templates/register.html
```

**Install:**
```bash
uv add pyjwt pwdlib[bcrypt]
```

- [ ] `hash_password(password) → str` and `verify_password(plain, hashed) → bool`
- [ ] `create_access_token(data) → str` — signed JWT with `exp` claim
- [ ] `verify_access_token(token) → str | None` — returns user_id or None
- [ ] `POST /api/auth/register` → create user, hash password, return `UserResponse`
- [ ] `POST /api/auth/login` → verify credentials, return `{"access_token": "...", "token_type": "bearer"}`
- [ ] `GET /login` → renders `templates/login.html`
- [ ] `GET /register` → renders `templates/register.html`
- [ ] `POST /login` (form submit) → validates credentials, sets JWT in cookie, redirects to `/`
- [ ] `POST /register` (form submit) → creates account, redirects to `/login`
- [ ] Duplicate email → `400`, wrong password → `401`

**Concept:** Two auth flows in one app — the API uses Bearer tokens (for JS/external clients), the HTML forms use cookies (for browser sessions). Both use the same JWT under the hood.

---

## Part 11 — Authorization: Protecting Routes and Current User
**Video:** *Python FastAPI Tutorial (Part 11): Authorization - Protecting Routes and Verifying Current User*
**Reference:** `git show 39526c5:routers/users.py` `git show 39526c5:templates/account.html`

**Corey builds:** `get_current_user` dependency, account page, route guards, full auth flow

**You build:**
```
Files: auth.py, routers/books.py, routers/categories.py, routers/users.py, templates/account.html
```
- [ ] `get_current_user(token)` — decodes JWT from Bearer header or cookie, fetches User, raises 401 if invalid
- [ ] `CurrentUser = Annotated[User, Depends(get_current_user)]`
- [ ] `GET /account` → renders `templates/account.html` with current user (requires auth)
- [ ] `GET /api/users/me` → returns current user JSON (requires auth)
- [ ] `POST /api/posts`, `PUT /api/posts/{id}`, `DELETE /api/posts/{id}` → require auth (only SAiR members can post)
- [ ] `POST /api/books`, `PUT /api/books/{id}`, `DELETE /api/books/{id}` → require auth
- [ ] `POST /api/categories` → requires auth
- [ ] Navbar shows "Account / Logout" when logged in, "Login / Register" when not
- [ ] Unauthenticated browser request to protected HTML route → redirect to `/login`
- [ ] Unauthenticated API request → `401 Unauthorized` JSON

**Concept:** `Depends()` is dependency injection — runs before your handler, injects the result. One `get_current_user` dependency covers both cookie-based (HTML) and token-based (API) auth by checking both sources.

---

## Part 12 — File Uploads: Image Processing, Validation, and Storage
**Video:** *Python FastAPI Tutorial (Part 12): File Uploads - Image Processing, Validation, and Storage*
**Reference:** `git show 2e29f86:image_utils.py` `git show 2e29f86:routers/users.py`

**Corey builds:** Profile image upload, PIL processing (resize, crop, EXIF), save to local disk

> Corey uploads profile images. You scan a directory.
> Same skill — filesystem I/O — different application.

**You build:**
```
Files: routers/library.py, main.py, templates/account.html
```
- [ ] `POST /api/library/scan` (auth required):
  - Walk `SHELF_PATH` with `pathlib.Path.rglob("*.pdf")` + `.rglob("*.epub")`
  - For each file: folder → category (auto-create if missing), filename → title, `stat().st_size` → `file_size_mb`
  - Check `file_path` already in DB → skip if exists
  - Return `{"scanned": N, "added": N, "skipped": N}`
- [ ] Endpoint is idempotent — running twice gives `{"added": 0, "skipped": 141}`
- [ ] `SHELF_PATH` comes from `config.py` — not hardcoded
- [ ] Account page has a "Scan Library" button that POSTs to this endpoint via JS
- [ ] Scan result shown on page without reload

**Concept:** `pathlib` is the modern filesystem API. `Path.rglob("*.pdf")` walks the full tree recursively. Idempotency — always check before inserting. The client never waits for 141 file operations — the response returns immediately.

---

## Part 13 — Pagination: Loading More Data with Query Parameters
**Video:** *Python FastAPI Tutorial (Part 13): Pagination - Loading More Data with Query Parameters*
**Reference:** `git show 1e00257:routers/posts.py` `git show 1e00257:populate_db.py`

**Corey builds:** Paginated posts feed, load-more button, `populate_db.py` seed script

**You build:**
```
Files: populate_db.py, routers/posts.py, routers/books.py, templates/home.html, templates/shelf.html
```
- [ ] `populate_db.py` — CLI seed script:
  - Creates all 9 book categories
  - Walks Shelf, inserts all 141 books
  - Seeds sample community posts (10 posts with real SAiR members as authors)
  - Prints: `[1/141] Added: Fluent Python → Programming`
  - Idempotent — safe to run twice
  - Run: `uv run python populate_db.py`
- [ ] `GET /api/posts` returns `{"items": [...], "total": N, "page": 1, "pages": N}`
- [ ] `GET /api/books` returns `{"items": [...], "total": 141, "page": 1, "pages": 8}`
- [ ] Blog home "Load more" button fetches next page and appends post cards
- [ ] Shelf "Load more" button fetches next page and appends book cards
- [ ] Verify real data in browser — posts feed live, all 141 books visible, filters work

**Concept:** Server-side pagination with `offset` + `limit`. The client tells you which page it wants; you calculate `offset = (page - 1) * limit`. Never return all 141 books in one response — always paginate. Same pattern for posts.

---

## Part 14 — Password Reset: Email, Tokens, and Background Tasks
**Video:** *Python FastAPI Tutorial (Part 14): Password Reset - Email, Tokens, and Background Tasks*
**Reference:** `git show 6f38841:email_utils.py` `git show 6f38841:templates/forgot_password.html`

**Corey builds:** `email_utils.py`, forgot/reset password flow with HTML forms, `BackgroundTasks`

**You build:**
```
Files: email_utils.py, routers/auth.py, models.py, templates/forgot_password.html, templates/reset_password.html, templates/email/password_reset.html
```

**Install:**
```bash
uv add aiosmtplib
```

- [ ] `email_utils.py` — `send_email(to, subject, plain, html)` using `aiosmtplib`
- [ ] `User` model — add `reset_token: str | None`, `reset_token_expiry: datetime | None`
- [ ] `GET /forgot-password` → renders `templates/forgot_password.html`
- [ ] `POST /api/auth/forgot-password` → generates reset token, sends email **in background**
- [ ] `GET /reset-password?token=...` → renders `templates/reset_password.html`
- [ ] `POST /api/auth/reset-password` → verifies token + expiry, updates password hash
- [ ] Welcome email fires on register — in background, doesn't slow down response
- [ ] `templates/email/password_reset.html` — clean HTML email template

**Concept:** `BackgroundTasks` runs after the response is sent — client gets `200 OK` immediately while email sends in the background. For short async tasks (email). For heavy tasks (chunking a 500-page PDF in Phase 2) you'll use Celery + Redis.

---

## Part 15 — PostgreSQL and Alembic: Database Migrations for Production
**Video:** *Python FastAPI Tutorial (Part 15): PostgreSQL and Alembic - Database Migrations for Production*
**Reference:** `git show 891ad80:alembic/env.py`

**Corey builds:** Migrates SQLite → PostgreSQL, full Alembic setup, initial migration, second migration adding `likes`

> You're already on PostgreSQL. Focus entirely on Alembic — this is the core skill of this tutorial.

**You build:**
```
Files: alembic/, alembic.ini, database.py, main.py
```

**Install:**
```bash
uv add alembic
```

- [ ] `alembic init alembic`
- [ ] `alembic/env.py` — async engine, import `Base` + all models, read `DATABASE_URL` from `config.py`
- [ ] Remove `Base.metadata.create_all()` from app startup — Alembic owns schema now
- [ ] `alembic revision --autogenerate -m "initial schema"` — inspect the generated SQL
- [ ] `alembic upgrade head` → tables created
- [ ] `alembic downgrade -1` → rolls back cleanly
- [ ] Second migration: add `page_count: int | None` to `books`
- [ ] Third migration: add `reset_token` + `reset_token_expiry` to `users`
- [ ] Practice: inspect each generated migration file — understand the `upgrade()` and `downgrade()` SQL

**Concept:** Alembic owns the schema in production — you never run SQL by hand. `--autogenerate` diffs your SQLAlchemy models vs the live DB and writes the migration file. Every schema change = one migration file committed to git alongside the code that uses it.

---

## Part 16 — AWS S3 and Boto3: Moving File Uploads to the Cloud
**Video:** *Python FastAPI Tutorial (Part 16): AWS S3 and Boto3 - Moving File Uploads to the Cloud*
**Reference:** `git show e79a99b:image_utils.py`

**Corey builds:** Replaces local disk image storage with S3, IAM policies, boto3

> Phase 1: books stay on local disk. **Skip the implementation.**
> Watch the video to understand the pattern — relevant when deploying SilvaShelf
> to a remote server in Phase 2.

**Concept:** S3 stores objects at a key (path). Your DB stores the key, not the file. Same pattern you already use with `file_path` — the storage backend changes, the DB schema stays the same.

---

## Part 17 — Testing the API: Pytest, Fixtures, and Mocking
**Video:** *Python FastAPI Tutorial (Part 17): Testing the API - Pytest, Fixtures, and Mocking External Services*
**Reference:** `git show f8e78e6:tests/conftest.py` `git show f8e78e6:tests/test_posts.py`

**Corey builds:** `conftest.py`, `test_posts.py`, `test_users.py`, httpx async client, DB override, mock email

**You build:**
```
Files: tests/conftest.py, tests/test_posts.py, tests/test_books.py, tests/test_categories.py, tests/test_auth.py, tests/test_library.py
```

**Install:**
```bash
uv add pytest httpx pytest-asyncio
```

- [ ] `conftest.py` — async test client, override `get_db` with test DB, create/drop tables per session
- [ ] `test_auth.py` — register, login, bad password, duplicate email, expired token
- [ ] `test_posts.py` — create, read, update, delete, 404, auth required on writes (follows Corey directly)
- [ ] `test_books.py` — create, read, update, delete, 404, auth required on writes
- [ ] `test_categories.py` — create, list, books in category
- [ ] `test_library.py` — scan endpoint, stats, idempotency (run scan twice → same result)
- [ ] Mock `send_email` — tests never need an SMTP server
- [ ] All pass: `uv run pytest -v`

**Concept:** Override `get_db` to point at a test DB — never touch real data. `httpx.AsyncClient` drives the API exactly like a real HTTP client. Mock external services (email, S3) so tests are deterministic and fast.

---

## Part 18 — Deploy to a VPS: Security, Nginx, SSL, and Custom Domain
**Video:** *Python FastAPI Tutorial (Part 18): Deploy to a VPS - Security, Nginx, SSL, and Custom Domain*
**Reference:** `reference/vps_setup.txt`

**Corey builds:** nginx reverse proxy, systemd service, Certbot SSL, firewall rules

**You build:**
```
Files: vps_setup.txt (your own notes)
```
- [ ] Read `reference/vps_setup.txt` fully
- [ ] Understand nginx as reverse proxy — uvicorn is never exposed directly
- [ ] Understand systemd for auto-restart on crash / server reboot
- [ ] Understand Certbot for free SSL certificates
- [ ] Write `vps_setup.txt` adapted for SAiR (app name, port, DB name, paths)

**Concept:** nginx handles SSL termination, compression, rate limiting, and static files. uvicorn handles only Python. Never expose uvicorn directly to the internet.

---

## Part 19 — Deploy with Docker: Serverless Containers and Custom Domain
**Video:** *Python FastAPI Tutorial (Part 19): Deploy with Docker - Serverless Containers and Custom Domain*
**Reference:** `git show 75e404d:Dockerfile`

**Corey builds:** Multi-stage `Dockerfile` with uv, `.dockerignore`, deploys to Google Cloud Run

**You build:**
```
Files: Dockerfile, docker-compose.yml, .env.example, .dockerignore
```
- [ ] `Dockerfile` — multi-stage, non-root user, uv for deps, uvicorn entrypoint
- [ ] `docker-compose.yml` — `app` + `db` (PostgreSQL) on same Docker network
- [ ] Migrations run on container start (`alembic upgrade head` in entrypoint)
- [ ] `.env.example` committed, `.env` in `.gitignore`
- [ ] `docker-compose up` → app at `http://localhost:8000`, full UI works in browser
- [ ] `docker-compose down -v` → clean teardown

**Concept:** App and DB are separate containers. Inside Docker, DB is at hostname `db` — not `localhost`. Pass all secrets via environment variables — never bake them into the image.

---

## Phase 1 Complete ✓

19 tutorials done. You now have a full-stack production-grade community website:
- FastAPI REST API (`/api/...`) consumed by your own frontend and external clients
- Jinja2 HTML frontend browsable in the browser
- **Blog** — SAiR members can write and publish posts, feed is searchable and paginated
- **Shelf** — 141 books indexed, browsable, filterable by category and file type
- JavaScript search, filter, and pagination on both blog and shelf
- Async SQLAlchemy + Alembic migrations
- JWT auth — only authenticated SAiR members can create posts or manage books
- Email + password reset
- Full test suite, Docker, deployment-ready

---

## Phase 2 — Intelligent Shelf (next)

- `pgvector` PostgreSQL extension for vector storage
- `sentence-transformers` for local CPU embeddings (no API cost)
- `pymupdf` + `ebooklib` for PDF/EPUB parsing
- New model: `Chunk(id, book_id, text, embedding vector, chunk_index, page_number)`
- `POST /api/books/{id}/ingest` — parse PDF/EPUB → chunk → embed → store (background task)
- `GET /shelf/search?q=...` → embed query → cosine similarity → ranked results page
- Alembic migration for the `chunks` table
