# MIRAI — Plan today. Shape tomorrow.

MIRAI is a student productivity workspace for planning study, tracking subjects and chapters, organising examinations, taking notes, and reviewing progress.

## Current baseline

This repository starts from the latest standalone browser prototype. It is intentionally a static HTML app so it can be opened and tested without installing a toolchain.

### Included in this prototype
- Responsive dashboard with desktop navigation and mobile bottom navigation
- Calendar with tasks and examination scheduling
- Subject and chapter progress tracking
- Notes
- Study/focus timer and session logging
- Progress view
- Exam Kit checklist
- After Exams task list
- Light and dark themes
- Class timetable photo upload and camera capture preview
- Local browser persistence

### Not production-connected yet
- The Google sign-in screen is a prototype flow, not real authentication.
- Data is stored in the current browser using `localStorage`; it does not sync across devices.
- Timetable photos are previewed/stored locally; OCR and automatic timetable extraction are not implemented.
- Push notifications, cloud backup, and Android packaging are not part of this static baseline.

## Run locally

Open `index.html` in a modern browser. No build step is required for this prototype.

For a local web server (optional):

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Project direction

See [`docs/ROADMAP.md`](docs/ROADMAP.md) for the planned path from prototype to a tested production app.

## Data and privacy

Prototype data remains in the browser profile where the app is used. Clearing site data can remove it. Do not enter sensitive personal information into this prototype. Never commit Firebase service-account keys, private keys, OAuth client secrets, `.env.local`, or personal exports to Git.
