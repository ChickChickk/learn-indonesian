# Pocket Indonesian

A friendly, interactive pocket guide for travelers and curious beginners learning
Indonesian — with tap-to-hear pronunciation, spaced-repetition flashcards, quizzes,
a grammar primer, and a printable book.

**No build step, no dependencies.** Plain HTML, CSS, and JavaScript — open
`index.html` in a browser and it just works.

## Features

- **Browse** all 600 words across 30 themed chapters, with pronunciation, meanings,
  casual forms, example sentences, and a culture note per chapter.
- **Audio** — tap the ▶ button on any word or sentence to hear it (uses your
  browser's built-in Indonesian voice).
- **Flashcards** with spaced repetition — rate each card *Again* or *Got it* and
  tricky words resurface sooner. Decks: all, due for review, weak words, starred,
  or any chapter.
- **Quiz** in three modes: multiple choice, pick-the-word, and type-it.
- **Grammar** primer, in five tabs: the 8 key affixes (with a word-family explorer,
  spelling-change tables, and a cheat sheet); numbers and counting (teens, tens,
  hundreds, thousands, clock time, dates, ordinals); time words and action markers
  (sudah, belum, sedang, masih, akan, pernah, and more); basic sentence order; and
  negation &amp; question formation.
- **Progress** tracking, daily streak + goal, word of the day, favorites — all saved
  in your browser (localStorage).
- **Light / Sepia / Dark** themes.
- **Print / Save as PDF** produces a clean linear book.

## Project structure

```
index.html        Markup shell
css/styles.css     All styling (theme variables + components)
js/data.js         The 600 words + grammar data
js/app.js          Application logic (vanilla JS)
```

## Deploying to GitHub Pages

1. Push this folder's contents to a GitHub repository (so `index.html` is at the repo root).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, pick your
   branch (e.g. `main`) and the `/ (root)` folder, then **Save**.
4. Your site goes live at `https://<username>.github.io/<repo>/` within a minute or two.

## Notes

- Audio quality depends on the Indonesian voice installed on your device. Most modern
  phones and browsers include one; some desktops fall back to a generic voice.
- All progress is stored locally in the browser — nothing is sent anywhere.

## Credits

Content: originally based on *300 Useful Indonesian Words and Expressions*, expanded
with 280 additional intermediate words for daily life. Pronunciation uses simple
English-style sound spelling.
