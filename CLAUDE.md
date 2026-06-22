# SAiR — Claude Instructions

## What this project is

The official website for **SAiR**, an AI/ML community. Full-stack web app + REST API built to **master FastAPI, async SQLAlchemy, and Alembic**.

Two core features:
1. **Community Blog** — SAiR members share their thoughts on AI, ML, and engineering
2. **The Shelf** — a curated library of 141 technical books (PDF + EPUB), later powered by intelligent search and Q&A

Books are stored locally at: `/home/silva/SILVA.AI/Shelf/`

This is a **learning project** — the goal is deep understanding, not just working code.
Always explain the concept behind what you're building, not just the code.

---

## Who is building this

AI/ML/DL engineer with FastAPI experience but learning backend engineering deeply for the first time.
Knows Python well. Wants to understand the WHY behind every pattern, not just copy-paste code.

---

## Learning method

We follow **Corey Schafer's FastAPI course** (19 tutorials) video by video.
The reference implementation lives in `reference/` — Corey's exact code per commit.

For each tutorial:
1. User watches the video
2. We implement the SAiR website equivalent together
3. The `STUDY_GUIDE.md` defines exactly what to build per tutorial

**The blog is the practice ground for Tutorials 1–9. The Shelf is the real product that gets the AI treatment in Phase 2–3.**

**Do not skip ahead.** If the user is on Tutorial 5, don't introduce Tutorial 10 concepts.
Teach at the level of the current tutorial.

---

## Current Progress

| Part | Video Title | Status |
|---|---|---|
| 1 | Getting Started: Web App + REST API | ⬜ Not started |
| 2 | HTML Frontend: Jinja2 Templates | ⬜ Not started |
| 3 | Path Parameters: Validation and Error Handling | ⬜ Not started |
| 4 | Pydantic Schemas: Request and Response Validation | ⬜ Not started |
| 5 | Database: SQLAlchemy Models and Relationships | ⬜ Not started |
| 6 | Completing CRUD: Update and Delete | ⬜ Not started |
| 7 | Sync vs Async: Converting to Asynchronous | ⬜ Not started |
| 8 | Routers: Organizing Routes with APIRouter | ⬜ Not started |
| 9 | Frontend Forms: Connecting JavaScript to Your API | ⬜ Not started |
| 10 | Authentication: Registration and Login with JWT | ⬜ Not started |
| 11 | Authorization: Protecting Routes and Current User | ⬜ Not started |
| 12 | File Uploads: Image Processing, Validation, and Storage | ⬜ Not started |
| 13 | Pagination: Loading More Data with Query Parameters | ⬜ Not started |
| 14 | Password Reset: Email, Tokens, and Background Tasks | ⬜ Not started |
| 15 | PostgreSQL and Alembic: Database Migrations for Production | ⬜ Not started |
| 16 | AWS S3 and Boto3: Moving File Uploads to the Cloud (optional) | ⬜ Not started |
| 17 | Testing the API: Pytest, Fixtures, and Mocking | ⬜ Not started |
| 18 | Deploy to a VPS: Security, Nginx, SSL, and Custom Domain | ⬜ Not started |
| 19 | Deploy with Docker: Serverless Containers and Custom Domain | ⬜ Not started |

**Update this table as tutorials are completed.**

---

## Project Structure (building toward this)

```
SilvaShelf/
├── alembic/                        # migrations (added Part 15)
├── routers/
│   ├── __init__.py
│   ├── auth.py                     # added Part 10
│   ├── posts.py                    # blog posts (added Part 8)
│   ├── books.py                    # shelf books (added Part 8)
│   ├── categories.py               # book categories (added Part 8)
│   ├── library.py                  # file uploads (added Part 12)
│   └── users.py                    # added Part 8
├── templates/                      # Jinja2 HTML (added Part 2)
│   ├── layout.html                 # base template with navbar
│   ├── home.html                   # blog post list (landing page)
│   ├── post.html                   # single post detail
│   ├── shelf.html                  # book library with filters
│   ├── book.html                   # single book detail
│   ├── categories.html             # book category list
│   ├── account.html                # user profile
│   ├── login.html                  # login form
│   ├── register.html               # register form
│   ├── forgot_password.html        # password reset request
│   ├── reset_password.html         # new password form
│   ├── error.html                  # 404/500 error page
│   └── email/
│       └── password_reset.html     # email template
├── static/
│   ├── css/
│   │   └── main.css                # added Part 2
│   └── js/
│       └── utils.js                # added Part 9 (fetch, filters, pagination)
├── tests/                          # added Part 17
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_posts.py
│   ├── test_books.py
│   ├── test_categories.py
│   └── test_library.py
├── reference/                      # Corey's repo — READ ONLY, do not modify
├── .env                            # never commit
├── .env.example                    # commit this
├── .gitignore
├── alembic.ini                     # added Part 15
├── auth.py                         # added Part 10
├── config.py                       # added Part 5
├── database.py                     # added Part 5
├── email_utils.py                  # added Part 14
├── main.py                         # exists from Part 1
├── models.py                       # added Part 5
├── populate_db.py                  # added Part 13
├── schemas.py                      # added Part 4
├── CLAUDE.md
├── README.md
├── STUDY_GUIDE.md
└── pyproject.toml
```

---

## Tech Stack

| Component | Tool | Added |
|---|---|---|
| Framework | FastAPI | Part 1 |
| ASGI server | Uvicorn | Part 1 |
| Templates | Jinja2 | Part 2 |
| ORM | SQLAlchemy async | Part 5 |
| Migrations | Alembic | Part 15 |
| Validation | Pydantic v2 | Part 4 |
| Auth | pyjwt + pwdlib[bcrypt] | Part 10 |
| Email | aiosmtplib | Part 14 |
| Database | PostgreSQL (local) | Part 5 |
| Config | pydantic-settings | Part 5 |
| Testing | pytest + httpx + pytest-asyncio | Part 17 |
| Runtime | Python 3.12 via uv | — |

---

## Key Design Decisions

- **Async from day one** — Corey starts sync, we start async. Same concepts, better habits.
- **PostgreSQL only** — no SQLite. We target production DB from the start.
- **Full-stack** — Jinja2 templates + JS frontend alongside the REST API. Same app serves both.
- **Dual response pattern** — HTML routes (`/posts`, `/shelf`) for browser, JSON routes (`/api/posts`, `/api/books`) for JS/clients.
- **`reference/`** — Corey's code is there to understand, not to copy. Always implement independently.
- **Blog = practice ground** — posts/CRUD/auth patterns learned via the blog; the shelf is the destination for AI features.
- **Phase 1 = no ML** — no embeddings, no vector search, no LLM calls. Pure backend.
- **Community membership model TBD** — open registration vs invite-only for SAiR members. Decide before Tutorial 10.

---

## Commands

```bash
# run dev server
uv run uvicorn main:app --reload

# run tests
uv run pytest -v

# add a dependency
uv add <package>

# alembic (available after T15)
uv run alembic upgrade head
uv run alembic revision --autogenerate -m "description"
uv run alembic downgrade -1

# seed database (available after T13)
uv run python populate_db.py
```

---

## Shelf Directory

```
/home/silva/SILVA.AI/Shelf/
├── AI Engineering/       (11 books)
├── COMPUTER VISION/      (12 books)
├── Data & Backend/       (30 books)
├── Foundations/          (13 books)
├── LLMs & GenAI/         (20 books)
├── Low level ML/         (7 books)
├── ML & Deep Learning/   (20 books)
├── Programming/          (23 books)
└── Robotics/             (5 books)
```

Total: **141 books** — mix of PDF and EPUB.
Original source: `/home/silva/SILVA.AI/Resources/SOURCES-20250215T231707Z-001/SOURCES/` (do not use — pre-cleanup copy)

---

## Reference Commit Map

Each tutorial = one commit in `reference/`. Use `git show <hash>:<file>` to inspect.

| Tutorial | Commit hash |
|---|---|
| 1 | `15ecf6e` |
| 2 | `c44eb65` |
| 3 | `d97136e` |
| 4 | `b141ab0` |
| 5 | `09fc101` |
| 6 | `b512009` |
| 7 | `d356b06` |
| 8 | `273fb76` |
| 9 | `fdfcc2f` |
| 10 | `bb1c2ec` |
| 11 | `39526c5` |
| 12 | `2e29f86` |
| 13 | `1e00257` |
| 14 | `6f38841` |
| 15 | `891ad80` |
| 16 | `e79a99b` |
| 17 | `f8e78e6` |
| 18 | `4af7f79` |
| 19 | `75e404d` |

---

## Phase Roadmap

| Phase | What | Key addition |
|---|---|---|
| 1 | Backend foundation (current) | Blog CRUD, Shelf display, Auth, DB, migrations, Docker |
| 2 | Intelligent Shelf | pgvector, embeddings, Chunk model, `/shelf/search` endpoint |
| 3 | Q&A on books | LLM integration (API TBD), StreamingResponse, `/shelf/ask` endpoint |
