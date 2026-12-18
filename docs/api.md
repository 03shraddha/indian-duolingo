# API

The backend routes. Back to the [README](../README.md).

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/tts` | Text → speech (base64 WAV). Params: `text`, `language_code`, `speaker`, `pace` |
| POST | `/api/stt` | Audio blob → transcript. Params: `audio_file` (webm), `language_code` |
| POST | `/api/translate` | Translate text. Params: `text`, `source_language_code`, `target_language_code` |

## Supported language codes

| Language | Code | TTS Speaker |
|----------|------|-------------|
| Hindi | `hi-IN` | `priya` |
| Kannada | `kn-IN` | `priya` |
| Tamil | `ta-IN` | `ritu` |
| Telugu | `te-IN` | `neha` |
| Bengali | `bn-IN` | `kavitha` |
| Marathi | `mr-IN` | `priya` |

> **Note:** Uses `bulbul:v3`. Valid v3 speakers include: `priya`, `ritu`, `neha`, `kavitha`, `aditya`, `shubh`, `rahul`, `rohan`, `manisha`, `vidya`, `arya`, `karun`, `hitesh`, `pooja`, `simran`, `kavya`, `amit`, `dev`, `ishita`, `shreya`, `varun`, `manan`, `sumit`, `roopa`, `kabir`, `aayan`, `advait`, `tarun`, `sunny`, `mani`, `vijay`, `shruti`, `suhani`, `mohit`, `soham` and others. `anushka` and `abhilash` are **v2-only** and will fail with v3.

The route file `backend/routes/translate.py` defines `/api/translate`. `backend/main.py` registers the `tts` and `stt` routers only. The backend also serves `GET /api/health`, a wake-up call the app makes on load, and `POST /api/tts/stream`, which streams audio in chunks.
