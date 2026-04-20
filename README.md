# TaskFlow — Task Manager

A full-stack task management web application built with **FastAPI** (backend) and **vanilla HTML/CSS/JS** (frontend).

## Live Demo

> **[https://your-deployment-url.onrender.com](https://your-deployment-url.onrender.com)**  
> **API Docs:** [https://your-deployment-url.onrender.com/docs](https://your-deployment-url.onrender.com/docs)

---

## Features

- **JWT Authentication** — register, login, secure token-based sessions
- **Password hashing** via bcrypt
- **Full CRUD** for tasks (create, read, update, delete)
- **Task filtering** by completion status (`?completed=true/false`)
- **Pagination** for task lists
- **User isolation** — users can only access their own tasks
- **Single-file frontend** served directly by FastAPI
- **Interactive API docs** at `/docs`
- **pytest test suite** with 10+ test cases

---

## Project Structure

```
taskmanager/
├── backend/
│   ├── app/
│   │   ├── core/
│   │   │   ├── config.py       # Settings via pydantic-settings
│   │   │   └── security.py     # JWT, bcrypt, auth dependency
│   │   ├── db/
│   │   │   └── database.py     # SQLAlchemy engine & session
│   │   ├── models/
│   │   │   ├── user.py         # User ORM model
│   │   │   └── task.py         # Task ORM model
│   │   ├── routers/
│   │   │   ├── auth.py         # POST /register, POST /login
│   │   │   └── tasks.py        # CRUD /tasks endpoints
│   │   ├── schemas/
│   │   │   ├── user.py         # Pydantic request/response schemas
│   │   │   └── task.py         # Pydantic request/response schemas
│   │   └── main.py             # FastAPI app entry point
│   ├── tests/
│   │   └── test_api.py         # pytest test suite
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── frontend/
│   └── index.html              # Single-page app (served by FastAPI)
├── Dockerfile                  # Combined build for deployment
├── render.yaml                 # Render deployment config
└── README.md
```

---

## API Endpoints

### Authentication
| Method | Endpoint    | Description         | Auth |
|--------|-------------|---------------------|------|
| POST   | /register   | Register new user   | ❌   |
| POST   | /login      | Login, get JWT      | ❌   |

### Tasks
| Method | Endpoint        | Description              | Auth |
|--------|-----------------|--------------------------|------|
| POST   | /tasks          | Create a task            | ✅   |
| GET    | /tasks          | List tasks (paginated)   | ✅   |
| GET    | /tasks/{id}     | Get a specific task      | ✅   |
| PUT    | /tasks/{id}     | Update / mark complete   | ✅   |
| DELETE | /tasks/{id}     | Delete a task            | ✅   |

**Query parameters for GET /tasks:**
- `page` (int, default: 1)
- `page_size` (int, default: 10, max: 100)
- `completed` (bool, optional) — filter by status

---

## Setup — Run Locally

### Prerequisites
- Python 3.11+

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/taskflow.git
cd taskflow
```

### 2. Set up the backend
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure environment variables
```bash
cp .env.example .env
# Edit .env and set your SECRET_KEY
```

### 4. Run the server
```bash
uvicorn app.main:app --reload
```

The app will be available at:
- **Frontend:** http://localhost:8000
- **API docs:** http://localhost:8000/docs

---

## Environment Variables

| Variable                    | Required | Default               | Description                      |
|-----------------------------|----------|-----------------------|----------------------------------|
| `SECRET_KEY`                | ✅       | —                     | JWT signing secret (keep secret!)|
| `ALGORITHM`                 | ❌       | `HS256`               | JWT algorithm                    |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | ❌     | `30`                  | Token validity in minutes        |
| `DATABASE_URL`              | ❌       | `sqlite:///./taskmanager.db` | SQLAlchemy database URL   |

> ⚠️ Never commit `.env` to version control.

---

## Running Tests

```bash
cd backend
pytest tests/ -v
```

Test coverage includes:
- User registration & duplicate checks
- Login & invalid credentials
- Create / read / update / delete tasks
- Task filtering by completion status
- Pagination
- User isolation (cannot access another user's tasks)

---

## Docker

```bash
# Build
docker build -t taskflow .

# Run
docker run -p 8000:8000 -e SECRET_KEY=your-secret-key taskflow
```

---

## Deployment (Render)

1. Push this repo to GitHub
2. Go to [render.com](https://render.com) → **New Web Service**
3. Connect your GitHub repo
4. Render will detect `render.yaml` automatically
5. Set `SECRET_KEY` in the Environment tab
6. Deploy!

Alternatively, use the **Deploy to Render** button or manually configure:
- **Root directory:** `backend`
- **Build command:** `pip install -r requirements.txt`
- **Start command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

---

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Backend    | FastAPI, Python 3.11                |
| Database   | SQLite (dev) / PostgreSQL (prod)    |
| ORM        | SQLAlchemy 2.0                      |
| Auth       | JWT (python-jose) + bcrypt          |
| Validation | Pydantic v2                         |
| Testing    | pytest + FastAPI TestClient         |
| Frontend   | HTML5, CSS3, Vanilla JS             |
| Deployment | Render / Railway / Docker           |
