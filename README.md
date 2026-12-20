# Medical Study Bank — Standalone Static Version

Standalone, self-contained static copy of the Medical Study Bank, built for hosting on Render as a static site.

## Files

- `index.html` — the whole app in one file: inline CSS and JavaScript, no external requests, no Google Fonts, system Arabic font stack, RTL Arabic UI.

## What it does

- Username is `@232011750`. Display name and study year are editable in Settings.
- The bank starts empty: no sample subjects, notes, questions, or flashcards.
- Password lock on open. First open asks the user to set a password and confirm it. Only a SHA-256 hash is stored in `localStorage` (key `msb-standalone-v1`). Unlock lasts 8 hours. Lock-now, change, and remove password are in Settings. No preset password is stored anywhere.
- Subjects, notes (with search), MCQ questions, and flashcards, all add/edit/delete in the browser.
- Quiz mode with instant feedback and a score.
- Flashcard review with Leitner-style intervals (again / good / easy) and due counts.
- Export the whole bank as Markdown (download or copy), plus JSON backup export/import.
- Stats dashboard, dark mode toggle, mobile responsive, floating bottom navigation.

## What it does not do

- No AI generation and no Ask-AI features. A static site has no server and no API key. AI features live in the Muse bank. The Markdown export is made to be pasted to another AI.

## Deploy on Render

Create a static site from this repository on Render:

- Publish directory: the repo root (this folder contains `index.html` at the root)
- Build command: none needed (or leave empty)
- The site is fully static and stores data in the visitor's browser `localStorage`.

## Run locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.
