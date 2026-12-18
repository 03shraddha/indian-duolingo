# Contributing

For developers who want to run, extend, or contribute to this project. Back to the [README](../README.md).

## Tech stack

The [README](../README.md#tech-stack) lists the tech stack.

## Running locally

### 1. Backend (FastAPI)

```bash
cd backend

# Set up environment
cp .env.example .env
# Edit .env → set SARVAM_API_KEY=your_key_here

pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8000
```

API available at `http://localhost:8000`

### 2. Frontend (React + Vite)

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api/*` → `localhost:8000` automatically.

## How the pieces fit

The frontend is a React app that holds all lesson content and all progress. The backend is a FastAPI app that turns text into audio and audio into text by calling Sarvam AI. The frontend reaches the backend through `/api`, which Vite proxies to `localhost:8000` in development.

| Piece | Where | Job |
|-------|-------|-----|
| Pages | `frontend/src/pages` | Language picker, home, lesson list, exercise |
| Exercises | `frontend/src/components/exercises` | Listen & Identify, Speak & Repeat, Select the Phrase |
| Lesson data | `frontend/src/data` | One file per language, indexed by `lessons.ts` |
| Hooks | `frontend/src/hooks` | Selected language, progress, audio playback, microphone, font size |
| API client | `frontend/src/api/sarvam.ts` | Fetch wrappers for the backend routes |
| Routes | `backend/routes` | `tts.py`, `stt.py` and `translate.py` |
| App | `backend/main.py` | FastAPI app and CORS |

See [the API page](../docs/api.md) for the routes and [the lessons page](../docs/lessons.md) for the notes that apply to every lesson.

## Project structure

```
india-duolingo/
├── frontend/
│   └── src/
│       ├── api/sarvam.ts          # TTS, STT, translate fetch wrappers
│       ├── components/
│       │   ├── exercises/
│       │   │   ├── ListenIdentify.tsx
│       │   │   ├── SelectPhrase.tsx
│       │   │   └── SpeakRepeat.tsx
│       │   ├── FeedbackOverlay.tsx
│       │   ├── Header.tsx
│       │   └── ProgressBar.tsx
│       ├── data/
│       │   ├── lessons.ts          # Language index + getLessonById()
│       │   ├── lessons-hindi.ts    # 9 lessons, 3 units
│       │   ├── lessons-kannada.ts  # 3 lessons, 1 unit
│       │   ├── lessons-tamil.ts    # 3 lessons, 1 unit
│       │   ├── lessons-telugu.ts   # 3 lessons, 1 unit
│       │   ├── lessons-bengali.ts  # 3 lessons, 1 unit
│       │   └── lessons-marathi.ts  # 3 lessons, 1 unit
│       ├── hooks/
│       │   ├── useLanguage.ts      # Selected language (localStorage)
│       │   ├── useProgress.ts      # Per-language progress (localStorage)
│       │   └── useAudio.ts         # base64 audio playback
│       ├── pages/
│       │   ├── LanguageSelect.tsx  # / — pick a language
│       │   ├── Home.tsx            # /home — dashboard
│       │   ├── LessonPath.tsx      # /learn — lesson list
│       │   └── Exercise.tsx        # /exercise/:lessonId
│       └── types/index.ts          # Language, LanguageConfig, Exercise types
│
└── backend/
    ├── main.py                     # FastAPI app + CORS
    └── routes/
        ├── tts.py
        ├── stt.py
        └── translate.py
```

## Order of work

1. Change the code in `frontend` or `backend`.
2. From `frontend`, run `npm run lint`, `npm test` and `npm run build`.
3. To add a language, follow [adding a language](../docs/adding-a-language.md).

```bash
cd frontend
npm run lint
npm test
npm run build
```
