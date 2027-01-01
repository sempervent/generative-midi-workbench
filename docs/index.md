---
title: MIDINecromancer
description: Make a short chord or rhythm segment, preview in the browser, arrange, and export Standard MIDI files.
---

# MIDINecromancer (Generative MIDI Workbench)

**MIDINecromancer** is a full-stack generative MIDI composition workbench: FastAPI + PostgreSQL backend, Vue frontend, Web MIDI and Tone.js playback, and **MIDI export** to `.mid` or per-track ZIP.

This site documents how to **run the application locally**. GitHub Pages hosts **documentation only** — not the API or audio engine.

## Start here

1. **[Getting Started](getting-started.md)** — Docker Compose or local `uv` + `npm` setup.
2. **[Playback](playback.md)** — hear a segment in the browser.
3. **[Export MIDI](export.md)** — download `.mid` or a ZIP of parts.

## Reader path (about five minutes)

1. Create or open a project in the UI (localhost).
2. Add a short segment (chords, drums, or melody).
3. Preview with playback controls.
4. Export via **Export MIDI** (documented API routes in [export.md](export.md)).

## Requirements (summary)

- Python 3.12+, Node 18+, PostgreSQL (Docker recommended).
- Web MIDI is optional; Tone.js fallback works without hardware synths.
- Browsers: recent Chromium or Firefox for dev; Web MIDI needs a supporting browser and user gesture for audio.

## Elsewhere

- [Source repository](https://github.com/sempervent/generative-midi-workbench)
- [Joshua’s project index](https://sempervent.github.io/projects/)