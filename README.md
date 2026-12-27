# Quiet Sudoku

An ad-free, offline-first Sudoku Progressive Web App (PWA) built with zero external dependencies.

## Features
- **3-color pencil marks** (`Grey` for possible numbers, `Green` for what-if branching, `Brown` for secondary notes) with one-tap per-color clearing
- **Smart logical hints** (mistake detection, naked singles, hidden singles, pointing pairs/triples, and direct cell fallback)
- **5 difficulty levels** (Easy, Medium, Hard, Expert, Master) with guaranteed unique solutions
- **Auto-hides solved numbers** on the number pad once all 9 of a digit are correctly placed
- **Auto-checking** for mistakes, optional 3-mistake limit, undo history, pause/resume timer, dark/light theme, and `localStorage` autosave
- **Fully offline PWA** with service worker caching and installable home screen icons

## Install on Your Phone
Host this folder on any HTTPS static host (for example, GitHub Pages, Cloudflare Pages, or Netlify), then:
1. Open the HTTPS URL once while online.
2. **iPhone / iPad (Safari):** Tap **Share → Add to Home Screen**.
3. **Android (Chrome):** Tap **⋮ → Install app** (or open Settings inside the app → **Install App to Home Screen**).

After the first load, everything is cached locally and plays completely offline.
