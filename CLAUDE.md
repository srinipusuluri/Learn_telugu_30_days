# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Telugu Learning Portal — a static, single-file web app for English-speaking kids (ages 5–10) to learn Telugu alphabet, words, and sentences through a structured 30-day plan with quizzes. No build tools, no server required; open `index.html` directly in a browser.

## Running the App

```bash
open index.html          # macOS
# or just double-click index.html in Finder
```

For live reload during development:
```bash
npx serve .              # serves on http://localhost:3000
# or
python3 -m http.server   # serves on http://localhost:8000
```

## Architecture

Single-file app (`index.html`) with three embedded sections:
- **`<style>`** — all CSS, including responsive layout for tablets/phones kids use
- **`<script>`** — all JS: lesson data, quiz engine, progress tracker (localStorage)
- **`<body>`** — tab-based layout: Home → Day Plan → Lessons → Quiz

### Key Data Structures (in `<script>`)

```
DAYS[]          — 30 day objects, each with { day, title, type, content[] }
ALPHABET[]      — 56 Telugu letters with English transliteration + pronunciation hint
WORDS[]         — vocab grouped by category (animals, colors, numbers, body parts)
SENTENCES[]     — simple reading sentences with English translation
```

### State & Persistence

Progress is stored in `localStorage` under key `telugu_progress` as `{ completedDays: [], quizScores: {} }`. No accounts, no backend.

### Quiz Engine

Quiz questions are generated dynamically from the active day's content. Types: multiple-choice (alphabet recognition), fill-in-the-blank (words), and sentence matching. Score shown immediately with encouraging feedback suited for young learners.

## Content Design Principles

- Telugu script always paired with English transliteration (e.g., అ → "A as in Amma")
- Day 1–10: vowels + basic consonants; Day 11–20: compound letters + words; Day 21–30: sentences + review
- Quiz difficulty scales with day number
- All feedback text is simple, warm, and age-appropriate (avoid complex vocabulary)
