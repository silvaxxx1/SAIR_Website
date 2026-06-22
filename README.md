# SAiR — Community Website

The official website for **SAiR**, an AI/ML community. Full-stack web app + REST API with two core features:

1. **Blog** — community members share their thoughts on AI, ML, and engineering
2. **Shelf** — a curated library of 141 technical books, later powered by intelligent search and Q&A

Built by following [Corey Schafer's FastAPI Full Course](https://github.com/CoreyMSchafer/FastAPI-Full-Course) video by video, applying each tutorial to a real community product instead of a toy example. Reference implementation in `reference/`.

---

## Phases

| Phase | Description | Status |
|---|---|---|
| **1** | Full-stack — blog CRUD, shelf display, auth, DB, migrations, Docker | 🔨 In progress |
| **2** | Intelligent Shelf — chunking, embeddings, semantic search (pgvector) | ⏳ Planned |
| **3** | Q&A on books — LLM integration, streaming responses | ⏳ Planned |

---

## Phase 1 — Full-Stack Foundation

### What gets built

A fully working community website with a browser UI and REST API. The blog lets SAiR members publish posts; the shelf indexes and serves all local books. No ML — pure backend + frontend.

### Tech Stack

| Component | Tool | Added in |
|---|---|---|
| Framework | FastAPI | Part 1 |
| ASGI server | Uvicorn | Part 1 |
| Templates | Jinja2 | Part 2 |
| Validation | Pydantic v2 | Part 4 |
| ORM | SQLAlchemy (async) | Part 5 |
| Database | PostgreSQL | Part 5 |
| Config | pydantic-settings | Part 5 |
| Auth | pyjwt + pwdlib[bcrypt] | Part 10 |
| Email | aiosmtplib | Part 14 |
| Migrations | Alembic | Part 15 |
| Testing | pytest + httpx + pytest-asyncio | Part 17 |
| Runtime | Python 3.12 via uv | — |

### Database Schema

```
User
├── id, email, username, password_hash, is_active, created_at
└── reset_token, reset_token_expiry          ← added Part 14

Post
├── id, title, content, date_posted
└── author_id  →  User

Category
├── id, name, description, created_at

Book
├── id, title, file_name, file_path, file_type (pdf|epub)
├── file_size_mb, page_count
├── category_id  →  Category
├── added_by_id  →  User
└── created_at, updated_at

Chunk                                        ← Phase 2
├── id, book_id, text, embedding (vector)
└── chunk_index, page_number
```

### Routes

```
HTML (browser)                    JSON API (JS / external clients)
──────────────────────────────    ────────────────────────────────
GET  /                            GET  /health
GET  /posts/{id}                  GET  /api/posts
GET  /shelf                       GET  /api/posts/{id}
GET  /shelf/{id}                  POST /api/posts          [auth]
GET  /categories                  PUT  /api/posts/{id}     [auth]
GET  /account              [auth] DELETE /api/posts/{id}   [auth]
GET  /login
GET  /register                    GET  /api/books
GET  /forgot-password             GET  /api/books/{id}
GET  /reset-password              POST /api/books          [auth]
                                  PUT  /api/books/{id}     [auth]
                                  DELETE /api/books/{id}   [auth]

                                  GET  /api/categories
                                  POST /api/categories     [auth]
                                  GET  /api/categories/{id}/books

                                  POST /api/auth/register
                                  POST /api/auth/login
                                  POST /api/auth/forgot-password
                                  POST /api/auth/reset-password

                                  GET  /api/users/me       [auth]
                                  PUT  /api/users/me       [auth]

                                  POST /api/library/scan   [auth]
                                  GET  /api/library/stats
```

### Project Structure (target)

```
SilvaShelf/
├── alembic/                        # Part 15
├── routers/
│   ├── auth.py                     # Part 10
│   ├── posts.py                    # Part 8  (blog)
│   ├── books.py                    # Part 8  (shelf)
│   ├── categories.py               # Part 8
│   ├── library.py                  # Part 12
│   └── users.py                    # Part 8
├── templates/                      # Part 2
│   ├── layout.html
│   ├── home.html                   # blog feed (landing page)
│   ├── post.html                   # single post
│   ├── shelf.html                  # book library
│   ├── book.html                   # single book
│   ├── categories.html
│   ├── account.html
│   ├── login.html
│   ├── register.html
│   ├── forgot_password.html
│   ├── reset_password.html
│   ├── error.html
│   └── email/password_reset.html
├── static/
│   ├── css/main.css                # Part 2
│   └── js/utils.js                 # Part 9
├── tests/                          # Part 17
├── reference/                      # Corey's repo — READ ONLY
├── auth.py                         # Part 10
├── config.py                       # Part 5
├── database.py                     # Part 5
├── email_utils.py                  # Part 14
├── main.py                         # Part 1
├── models.py                       # Part 5
├── populate_db.py                  # Part 13
├── schemas.py                      # Part 4
├── .env                            # never commit
├── .env.example
├── .gitignore
├── alembic.ini                     # Part 15
├── Dockerfile                      # Part 19
├── docker-compose.yml              # Part 19
└── pyproject.toml
```

### Shelf

Books live at `/home/silva/SILVA.AI/Shelf/` — 141 books across 9 categories:

```
AI Engineering/    (11)   LLMs & GenAI/       (20)
COMPUTER VISION/   (12)   Low level ML/        (7)
Data & Backend/    (30)   ML & Deep Learning/  (20)
Foundations/       (13)   Programming/         (23)
Robotics/           (5)
```

The scan endpoint (`POST /api/library/scan`) walks this directory and indexes all books into the DB. Files never move — the DB stores the path.

---

## Phase 2 — Intelligent Shelf (Planned)

- `pgvector` PostgreSQL extension for vector storage
- `sentence-transformers` for local CPU embeddings (no API cost)
- `pymupdf` + `ebooklib` for PDF/EPUB parsing
- `POST /api/books/{id}/ingest` — parse → chunk → embed → store (background task)
- `GET /shelf/search?q=...` — embed query → cosine similarity → ranked results page

---

## Phase 3 — Q&A on Books (Planned)

- LLM integration (API TBD) with `StreamingResponse` and async generator
- `POST /shelf/ask` — retrieves relevant chunks, streams an answer
- Query history stored in DB

---

## Setup

```bash
cd SilvaShelf

# install deps
uv sync

# configure
cp .env.example .env
# fill in: DATABASE_URL, SECRET_KEY, SHELF_PATH, mail settings

# run migrations (after Part 15)
uv run alembic upgrade head

# seed database (after Part 13)
uv run python populate_db.py

# start dev server
uv run uvicorn main:app --reload
```

- API docs: `http://localhost:8000/docs`
- Web UI: `http://localhost:8000`
