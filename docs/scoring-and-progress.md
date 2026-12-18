# Pronunciation scoring and progress

How Speak & Repeat is scored, and where progress is kept. Back to the [README](../README.md).

## Pronunciation scoring

Uses bigram similarity between STT transcript and expected `targetText`:
- `≥ 0.85` → Excellent
- `≥ 0.65` → Good try
- `≥ 0.50` → Almost there (passes)
- `< 0.50` → Keep practising (fails)

## Progress storage

Progress is stored per language in localStorage:
- Key: `idl-progress-{language}` (e.g. `idl-progress-hindi`)
- Selected language: `idl-language`
- Structure: `{ completedLessons: string[], currentStreak: number, lastPlayedDate: string, totalXP: number }`
