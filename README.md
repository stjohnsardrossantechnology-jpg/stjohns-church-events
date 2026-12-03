# St. John's Lutheran Church — Upcoming Events Widget

A lightweight, static event feed and embeddable calendar widget for [stjohnsardrossan.org](https://www.stjohnsardrossan.org/events), hosted via GitHub Pages.

## How It Works

1. **Automated Sync (`n8n`):** Every 15 minutes, a scheduled workflow pulls the next 10 upcoming events from the church's Google Calendar, formats and sorts them chronologically, and commits an updated `events.json` file to the `main` branch of this repository via the GitHub API.
2. **Static Hosting (GitHub Pages):** GitHub Pages serves `index.html` and `events.json` directly from `https://stjohnsardrossantechnology-jpg.github.io/stjohns-church-events/`.
3. **Website Embed:** `index.html` fetches `./events.json` on load (with a cache-busting timestamp parameter) and renders the upcoming events list inside an `<iframe>` on the church website.

## Repository Structure

```text
.
├── index.html    # Standalone widget UI (HTML, CSS, and client-side fetch/render logic)
├── events.json   # Auto-generated JSON payload updated every 15 minutes by n8n
└── README.md     # Documentation
