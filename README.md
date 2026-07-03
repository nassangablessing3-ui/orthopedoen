# Orth_pedeon

> AI-powered accessibility & wellbeing platform for people with disabilities.

---

## Project Structure

```
orthpedeon/
├── backend/                  FastAPI Python backend
│   ├── app/
│   │   ├── main.py           App entry point
│   │   ├── core/             Config & security
│   │   ├── db/               SQLAlchemy async engine
│   │   ├── models/           Database models (User, Wellness, Social)
│   │   ├── schemas/          Pydantic request/response schemas
│   │   ├── services/         Business logic layer
│   │   ├── ai/               OpenAI integration (voice, mood, OCR)
│   │   └── api/routes/       REST API endpoints
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── frontend/                 Flutter mobile app (Android + iOS)
│   ├── lib/
│   │   ├── main.dart         App entry + routing
│   │   ├── core/             Theme & constants
│   │   ├── screens/          All app screens
│   │   ├── widgets/          Reusable UI components
│   │   └── services/         API service (Dio)
│   └── pubspec.yaml
├── scripts/
│   ├── setup_local.sh        One-command local setup
│   └── seed_db.py            Populate starter community groups
├── docker-compose.yml        Local Docker (Postgres + backend)
├── render.yaml               One-click Render.com deploy
└── README.md
```

---

## Quick Start (Local — No Docker)

### Prerequisites
- Python 3.11+
- PostgreSQL 14+ running locally
- Flutter 3.19+ (for mobile)

### 1 — Backend

```bash
# Clone and enter project
cd backend

# Create and activate virtualenv
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env
# Edit .env → set DATABASE_URL, SECRET_KEY, OPENAI_API_KEY

# Create the database (PostgreSQL must be running)
createdb orthpedeon              # or create via psql / pgAdmin

# Start the API
uvicorn app.main:app --reload
```

API is live at **http://localhost:8000**
Interactive docs at **http://localhost:8000/docs**

Seed community groups:
```bash
python ../scripts/seed_db.py
```

---

### 2 — Flutter Frontend

```bash
cd frontend

# Get packages
flutter pub get

# Run on connected device or emulator
flutter run
```

> **Android emulator**: The base URL in `lib/services/api_service.dart` is already set to `http://10.0.2.2:8000/api/v1` which maps to your machine's localhost.
> **Physical device**: Change the URL to `http://<your-machine-local-ip>:8000/api/v1`

---

## Quick Start (Docker — One Command)

```bash
# Copy env first
cp backend/.env.example backend/.env
# Edit backend/.env (set SECRET_KEY + OPENAI_API_KEY at minimum)

docker-compose up --build
```

API at **http://localhost:8000** · Postgres on port 5432.

---

## Deploy to Render.com

1. Push this repo to GitHub.
2. Go to [render.com](https://render.com) → **New Blueprint**.
3. Connect the repo — Render reads `render.yaml` automatically.
4. It will create:
   - A **PostgreSQL** managed database
   - A **Web Service** running the FastAPI Docker container
5. Add your `OPENAI_API_KEY` in the Render dashboard → Environment.
6. Click **Deploy**.

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/auth/register` | Register a new user |
| POST | `/api/v1/auth/login` | Login → returns JWT |
| GET | `/api/v1/users/me` | Get current user profile |
| PATCH | `/api/v1/users/me/accessibility` | Update accessibility settings |
| POST | `/api/v1/wellness/mood` | Log a mood entry |
| GET | `/api/v1/wellness/mood` | Mood history |
| POST | `/api/v1/wellness/journal` | Save gratitude journal entry |
| GET | `/api/v1/wellness/journal` | Journal history |
| POST | `/api/v1/wellness/reminders` | Create a reminder |
| GET | `/api/v1/social/groups` | List community groups |
| POST | `/api/v1/social/groups/{id}/join` | Join a group |
| GET | `/api/v1/social/groups/{id}/messages` | Get group messages |
| POST | `/api/v1/social/groups/{id}/messages` | Send a message |
| POST | `/api/v1/ai/voice` | Process a voice command (text in → AI response out) |
| POST | `/api/v1/ai/ocr` | Extract text from an image (base64) |

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | ✅ | PostgreSQL async URL (`postgresql+asyncpg://...`) |
| `SECRET_KEY` | ✅ | JWT signing secret (any long random string) |
| `OPENAI_API_KEY` | Optional | Enables AI mood feedback, voice commands, OCR |
| `APP_ENV` | Optional | `development` or `production` |
| `CORS_ORIGINS` | Optional | JSON array of allowed origins |

---

## Features Implemented

### Backend (FastAPI)
- JWT authentication (register / login)
- User profiles with disability type preferences
- Accessibility settings (font size, contrast, motion, voice speed)
- Mood logging with AI-generated feedback
- Gratitude journal with sentiment analysis
- Reminders with recurrence support
- Community groups (list, join)
- Group messaging
- AI voice command processing (OpenAI GPT-4o-mini)
- OCR via GPT-4o vision
- Full async PostgreSQL with SQLAlchemy 2.0

### Flutter App
- Onboarding flow with disability type selection
- Splash screen with auth token check
- Register / Login with error handling
- Dashboard with mood selector, feature cards, voice CTA
- Voice screen with real STT (speech_to_text) + TTS (flutter_tts)
- Wellness screen: breathing exercise, goal bars, gratitude journal
- Social hub: community groups with join
- Joy center: games, audiobooks, achievements
- Dark mode support
- go_router navigation
- Secure token storage

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile | Flutter 3 (Dart) |
| Backend | FastAPI + Python 3.11 |
| Database | PostgreSQL 16 (async via asyncpg) |
| ORM | SQLAlchemy 2.0 async |
| AI | OpenAI GPT-4o / GPT-4o-mini |
| Auth | JWT (python-jose + passlib bcrypt) |
| Containers | Docker + docker-compose |
| Deploy | Render.com (render.yaml blueprint) |

