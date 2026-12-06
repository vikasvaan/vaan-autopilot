# VAAN Autopilot

A free autopilot content system for faceless AI channels — dashboard, brain,
controller gate, pipeline and queue. Built by Muse for VAAN Consultancy, Karnal.

**Live dashboard:** enable GitHub Pages in this repo (Settings → Pages →
Deploy from branch `main`) and it serves `index.html`.

## What is in here

| File | What it is |
|------|------------|
| `index.html` | The dashboard website: channels, queue, pipeline, gate, rules. |
| `BRAIN.md` | The internal brain — permanent memory: niche, voice, formats, rules, effects library, what never gets posted. |
| `CONTROLLER.md` | The controller brain — 7-point pre-upload quality gate. Pass / fix / block. |
| `PIPELINE.md` | The 6 stages: idea mining, script, creation, gate, upload, analytics loop. |
| `QUEUE.md` | Content queue — ideas with hook, effect/format, status. |

## The 5 channels (AI does everything, faceless)

1. **AI Tools Explainers** — screen-record, AI voice. High CPM ($8–25).
2. **Motivation, Kinetic Type** — one line, words appearing on the voice.
3. **Quiz / Trivia Shorts** — question, 3 options, answer reveal.
4. **Money / Side-Hustle** — voiceover + charts and stock. Highest CPM ($15–45).
5. **History / Science** — long videos, voiceover + stock and maps.

## How any AI can use this repo

1. Read `BRAIN.md` first — it is the memory. Never skip it.
2. Pick the top `IDEA` from `QUEUE.md`.
3. Make the reel (see rendering setup below), run the gate in `CONTROLLER.md`.
4. Update `QUEUE.md` with the new status. Log learnings in `BRAIN.md`.
5. Nothing posts without approval — see the human rule in `CONTROLLER.md`.

## Rendering setup (the engine — runs on a Linux machine, not on GitHub)

- 51 face-tracked effects: https://github.com/Vibha-Ramprakash/claude-video-effects
  (`scripts/fx.py`, run `scripts/setup.sh`, use `.venv/bin/python`).
- Kinetic typography: ffmpeg + Pillow word-by-word text.
- AI voice: free Piper TTS, offline (to be installed).
- Visuals (free route): stock footage + motion + kinetic type + screen recordings.
  AI video generators (Veo, Sora, Runway) cost money and are not used here.
- MediaPipe needs EGL/GLES: Mesa libs `libegl-mesa0 libegl1 libgles2`.
  They do not survive VM resets — keep a copy in home and render with
  `LD_LIBRARY_PATH=<home>/mesa-libs/usr/lib/x86_64-linux-gnu`.
- Output: 1080x1920, 30fps, H.264+AAC. Never cover the face. Zoom never past 2x.

## Honest notes

- This is NOT Harshil Rekhi's tool — he never showed his code or dashboard.
  This is our own build from his description (reel: instagram.com/reel/Dgm44UEPAA3).
- YouTube pays only after 1,000 subs + 4,000 watch hours or 10M Shorts views,
  and the bar doubles on 1 Feb 2027 for new channels. Mass-produced low-effort
  AI content gets demonetised — original scripts and the quality gate are the fix.
- Free only: no paid apps, subscriptions, trials that bill, or cracked downloads.
