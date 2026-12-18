<h1 align="center">🇮🇳 Indian Duolingo: Learn Indian Languages</h1>

<p align="center"><b>Short, voice-first lessons. Conversational phrases. No textbook grammar.</b></p>

<p align="center"><img src="assets/readme/hero.png" width="900" alt="The language picker of Indian Duolingo with Hindi, Kannada, Tamil, Telugu, Bengali and Marathi"></p>

<p align="center"><a href="https://github.com/03shraddha/indian-duolingo"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/indian-duolingo?logo=github&label=stars"></a> <a href="https://www.sarvam.ai"><img alt="works with Sarvam AI" src="https://img.shields.io/badge/works_with-Sarvam_AI-1e1b4b"></a></p>

## Features

Indian Duolingo is a free, browser-based language learning app designed for people who want to pick up everyday spoken Indian languages, quickly and practically.

<p align="center">⚡<br><b>Learn in minutes</b><br>No account needed. Works in your browser. Takes 2 to 5 minutes per lesson.</p>

<p align="center">💬<br><b>Say real phrases</b><br>Instead of memorising grammar rules and vocabulary lists, you learn the phrases people actually use: ordering chai, asking for directions, saying yes and no, making plans.</p>

<p align="center">🎙️<br><b>Hear, repeat, improve</b><br>You hear them, repeat them, and get instant feedback.</p>

<p align="center">🔤<br><b>Read without the script</b><br>Each option shows the script alongside its Roman transliteration for beginners unfamiliar with the script.</p>

<p align="center">🔥<br><b>See your progress</b><br>Earn XP, build a daily streak, and watch your completion ring grow on the home screen.</p>

<p align="center">🪔<br><b>Calm to look at</b><br>The interface is warm, minimal, and distinctly Indian, without being loud.</p>

<p align="center">🗣️<br><b>Six languages</b><br>Choose from Hindi, Kannada, Tamil, Telugu, Bengali, or Marathi.</p>

## In action

<p align="center"><img src="assets/readme/hindi-home.png" width="900" alt="The Hindi home screen showing zero of nine lessons complete and Saying Yes and No as the next lesson"></p>

Hindi opens with nine lessons, and the next one waiting is Saying Yes & No. The lessons come from [lessons-hindi.ts](frontend/src/data/lessons-hindi.ts).

## Languages Available

| Language | Script | Greeting |
|----------|--------|---------|
| **Hindi** | हिंदी | नमस्ते |
| **Kannada** | ಕನ್ನಡ | ನಮಸ್ಕಾರ |
| **Tamil** | தமிழ் | வணக்கம் |
| **Telugu** | తెలుగు | నమస్కారం |
| **Bengali** | বাংলা | নমস্কার |
| **Marathi** | मराठी | नमस्कार |

## How a lesson works

**1. Pick your language:** Choose from Hindi, Kannada, Tamil, Telugu, Bengali, or Marathi.

**2. Follow the lesson path:** Lessons are organized into units. Each lesson takes about 2 minutes and contains 5 to 6 exercises.

**3. Three exercise types:**

- **Listen & Identify**: Hear a phrase, pick the correct English meaning from four options.
- **Speak & Repeat**: See a phrase, press and hold the mic, speak it. Get instant pronunciation feedback.
- **Select the Phrase**: Read an English prompt, tap the matching native-script phrase from four options. Each option shows the script alongside its Roman transliteration for beginners unfamiliar with the script.

**4. Track your progress:** Earn XP, build a daily streak, and watch your completion ring grow on the home screen.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 + TypeScript + Vite + Tailwind CSS 4 |
| Backend | Python FastAPI + Sarvam AI SDK (`sarvamai`) |
| Storage | `localStorage`, no database, no auth |
| TTS | Sarvam `bulbul:v3`, all 6 languages |
| STT | Sarvam `saarika:v2.5`, speech-to-text for pronunciation scoring |
| Fonts | Nunito (UI), Noto Sans (Devanagari, Kannada, Tamil, Telugu, Bengali) |

## Fit

Use it when:

- You are a student moving to a new state for college, or a professional relocated for work.
- You are a traveler wanting to connect with locals.
- You grew up speaking one language and want to pick up another, or you are curious about Indian languages beyond your mother tongue.

Look elsewhere when:

- You want grammar rules or vocabulary lists: the lessons teach spoken phrases only.
- You want a language outside Hindi, Kannada, Tamil, Telugu, Bengali and Marathi.
- You want your progress on more than one device: it lives in your browser, so clearing browser data wipes it.

Hearing phrases and scoring your speech need the backend and a Sarvam AI key, so run both parts as [CONTRIBUTING](.github/CONTRIBUTING.md) describes.

## How it compares

| | [03shraddha/indian-duolingo](https://github.com/03shraddha/indian-duolingo) | [harshita-sl/Lexa-The-Indian-languages-learning-app](https://github.com/harshita-sl/Lexa-The-Indian-languages-learning-app) | [Vidhyanandcs/learn-language](https://github.com/Vidhyanandcs/learn-language) |
|---|---|---|---|
| Installation | pip, npm | npm | npm |
| Speech | Sarvam | Gnani, browser | Browser |
| Key | Required | Optional | None |

## Security and limits

The one credential is a Sarvam AI key, set in the backend's environment and sent to Sarvam AI by the backend only, never by the browser. Speak & Repeat sends your recording to Sarvam AI through the backend for transcription.

- ❌ asks for an account
- ❌ stores your progress on a server: it stays in your browser
- ❌ updates itself
- ❌ sends telemetry

By default the backend runs one uvicorn worker, so audio requests queue when many people learn at once.
