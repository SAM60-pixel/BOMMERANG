# 🪃 Boomerang

**What goes missing comes home.**

A beautiful, mobile-first lost & found web app. Report items, browse the board, get smart match suggestions, and connect privately — without exposing phone numbers or emails.

![Boomerang](https://img.shields.io/badge/status-ready-0f766e?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

## Why Boomerang?

Most lost & found pages are ugly bulletin boards or Facebook groups. Boomerang is designed as a product:

- Clean, modern UI with a calm teal palette
- Private messaging between finder and owner
- Auto-suggested matches (e.g. lost “blue bottle” ↔ found “blue bottle”)
- Photo support, search, filters, and one-tap “Mark as returned”
- Zero backend — works offline from a single folder

## Features

| Feature | Details |
|--------|---------|
| **Post lost or found** | Name, category, place, date, description, optional photo |
| **Browse & filter** | All / Lost / Found + category dropdown |
| **Search** | Instant filter across name, description, place, category |
| **Private connect** | “This is mine” / “I found this” → in-app message only |
| **Messages panel** | Poster can read claims and mark the item returned |
| **Smart matching** | Token similarity on name + description + light location boost |
| **Photo upload** | Client-side, stored as base64 (≤ 2.5 MB) |
| **Responsive** | Feels native on phone and desktop |

## Tech

- Pure HTML, CSS, vanilla JS
- `localStorage` persistence (`boomerang_items_v1`)
- Google Fonts: Outfit + DM Sans
- No frameworks, no build step, no server required

## Project structure

```
boomerang/
├── index.html
├── css/style.css
├── js/app.js
├── README.md
├── LICENSE
└── .gitignore
```

## Quick start

```bash
git clone https://github.com/YOUR_USERNAME/boomerang.git
cd boomerang

# Option A – open directly
open index.html

# Option B – local server
python -m http.server 8080
# → http://localhost:8080
```

## Privacy

This is a **client-side demo**. Everything lives in the browser. Clearing site data wipes the board. For a real multi-user product you would add authentication, a database, and proper messaging.

## License

MIT
