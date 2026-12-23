# GARIB AI — Intelligence for Everyone

Phase 1 MVP: a single-file (`index.html`), zero-API, zero-cost AI platform shell —
built to run entirely on GitHub Pages with no backend and no paid keys.

## 1. Project folder structure

```
garib-ai/
├── index.html     ← the entire app (HTML + CSS + JS, no external dependencies)
└── README.md       ← this file
```

Everything — styling, logic, the sample knowledge database, and the chat engine —
lives inside `index.html` so it can be hosted as-is on GitHub Pages, exactly as the
spec requires ("Initial Project: Single index.html File").

## 2. What actually works right now (Phase 1)

| Feature | Status |
|---|---|
| Premium Black + Blue Neon UI, logo, dark/light theme | **WORKING** |
| Sidebar: new/rename/delete/search chat, chat history | **WORKING** |
| Local chat storage (localStorage, this browser only) | **WORKING** |
| Guest mode | **WORKING** |
| Knowledge-based responses (small sample DB: Math/Science/CS, class 9–10) | **WORKING** |
| Simple calculator (Math Mode, basic arithmetic) | **WORKING** |
| Mode selector (Study/Coding/Math/Research/etc.) | **LIMITED** — changes tone of hints only, does not yet route to separate engines |
| Voice input (Web Speech API) | **LIMITED** — works only in browsers that support it (e.g. Chrome); gracefully disables itself otherwise |
| File attach (.txt/.csv/.json/.md) | **LIMITED** — reads file text into the message, no parsing/summarization logic yet |
| PDF reading, image analysis, image generation | **FUTURE** — not implemented, clearly labeled as not available |
| Real internet search | **FUTURE** |
| Actual generative AI model | **FUTURE** — all responses are explicitly knowledge-based or a clear fallback; nothing is faked |
| Google/Email login, cloud sync | **REQUIRES BACKEND** — GitHub Pages is static hosting and cannot run this safely |

This matches the spec's "no fake AI, no fake login, no broken buttons" rule — every
button does something real; anything not yet real is labeled as such in-app (tap the
ⓘ icon in the top bar to see the full status list).

## 3. Sample education database (JSON structure)

The in-app sample follows the structure the spec asked for, extended with
`keywords` (for simple matching) and `mcqs`:

```json
{
  "board": "CBSE-sample",
  "subjects": [
    {
      "subject": "Mathematics",
      "class": "9",
      "chapters": [
        {
          "chapter_id": "math_9_001",
          "chapter_name": "Number Systems",
          "keywords": ["rational number", "irrational number"],
          "summary": "...",
          "mcqs": [{ "q": "...", "options": ["..."], "answer": "..." }]
        }
      ]
    }
  ]
}
```

Only 3 sample chapters are included (Math 9, Science 9, Computer Science 10) —
enough to prove the mechanism works. Expanding this to the full CBSE/NCERT
syllabus is the main work of **Phase 2**; it just means adding more objects to
the `KNOWLEDGE_DB.subjects` array in `index.html` (or later, loading them from
separate JSON files via an import system).

## 4. Deploying to GitHub Pages (from Android mobile)

You said development will happen from an Android phone — here's the simplest path,
no computer needed:

1. **Create the repo**
   - Open the **GitHub** app (or github.com in Chrome) and sign in.
   - Tap **+ → New repository**. Name it e.g. `garib-ai`. Make it **Public**.
2. **Upload the file**
   - Open the new repo → **Add file → Upload files**.
   - Upload `index.html` (and this `README.md`) from your phone's storage.
   - Commit directly to the `main` branch.
3. **Turn on Pages**
   - In the repo, go to **Settings → Pages**.
   - Under "Build and deployment", set **Source: Deploy from a branch**.
   - Branch: `main`, folder: `/ (root)` → **Save**.
4. **Visit your site**
   - After ~1 minute, GitHub shows your live URL:
     `https://<your-username>.github.io/garib-ai/`
   - Open it — Garib AI should load directly in your phone's browser.
5. **Making updates later**
   - In the GitHub app, open `index.html` → pencil/edit icon → make changes → commit.
   - Pages redeploys automatically within a minute or two.

No build step, no npm, no Android Studio — it's one static HTML file.

## 5. Future integration guide (Phases 2–5)

The code is structured so later phases can be added without rewriting the shell:

- **More knowledge** → add chapters to `KNOWLEDGE_DB.subjects` in `index.html`,
  or split into `data/*.json` files and `fetch()` them (once hosted alongside
  `index.html` on Pages, relative fetches work fine).
- **A real AI model** → `generateResponse()` is the single function to change.
  Add a new branch that calls your chosen provider's API from a backend proxy
  (never call a paid API directly from this static frontend — keys would be
  exposed). Keep the existing knowledge-engine fallback for when no model is
  configured.
- **Real search** → add a Search Mode branch in `generateResponse()` that calls
  a backend search endpoint; until then, the UI must not claim to search the
  live internet.
- **Accounts / cloud sync** → requires a real backend (e.g. Firebase Auth +
  Firestore, or your own server). Do not wire up a Google/Email login button
  until that backend exists — Guest Mode should stay the default until then.
- **IndexedDB** → the current MVP uses `localStorage` for simplicity (small,
  synchronous, enough for Phase 1 chat volumes). If chat history grows large,
  swap the storage functions (`loadChats`/`saveChats`) for an IndexedDB wrapper
  without touching the rest of the app.

## 6. What was intentionally left out of Phase 1

Per the spec's own rules, nothing here fakes a capability it doesn't have:
no fake login, no fake "AI-generated" label on scripted answers, no pretend
internet search, no image generation. The ⓘ status panel in the app is the
single source of truth for what's real right now.
