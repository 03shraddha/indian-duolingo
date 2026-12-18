# Adding a language

Steps to add a language, and the shape of the lesson data. Back to the [README](../README.md).

## Steps

1. Add a `Language` union variant in `frontend/src/types/index.ts`
2. Add a `LanguageConfig` entry in `LANGUAGE_CONFIG` (same file)
3. Create `frontend/src/data/lessons-<lang>.ts` with `Unit[]` content
4. Import and add to `lessonsByLanguage` in `frontend/src/data/lessons.ts`
5. Add the Google Font for the script in `frontend/index.html`
6. Add the CSS class in `frontend/src/index.css`

## Exercise data shape

```typescript
interface Exercise {
  id: string
  type: 'listen-identify' | 'speak-repeat' | 'select-phrase'
  englishText: string          // "Hello"
  targetText: string           // "నమస్కారం" — phrase in target script
  romanized: string            // "Namaskaram" — pronunciation hint
  options?: string[]           // listen-identify: 4 English choices
                               // select-phrase: 4 native-script choices
  optionsRomanized?: string[]  // select-phrase: Roman transliteration for
                               // each option (parallel to options[])
}
```
