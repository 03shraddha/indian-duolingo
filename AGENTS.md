# Agent notes

Indian Duolingo teaches everyday spoken phrases in six Indian languages. Frontend: React 19, TypeScript, Vite, Tailwind CSS 4, in `frontend`. Backend: FastAPI with the Sarvam AI SDK, in `backend`.

- Read [CONTRIBUTING](.github/CONTRIBUTING.md) before you change code. It holds the run commands, the project structure and the order of work.
- Read the pages under `docs/` for the routes, the lesson data shape, adding a language, scoring and progress storage.
- Run `npm run lint`, `npm test` and `npm run build` from `frontend` before you finish.
- Never commit `backend/.env`. It holds `SARVAM_API_KEY`.
- A new language touches six places. Follow `docs/adding-a-language.md` in full.
- Progress lives in the browser's `localStorage`. There is no database.
- `bulbul:v3` speaker names are a closed list. Do not use v2 names such as `anushka` or `abhilash`.
- Keep the README for people. Commands, settings and structure go to CONTRIBUTING and docs.
