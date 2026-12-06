# Pipeline — How the System Runs
Built 2026-12-06. Six stages, same as Harshil described, rebuilt free on
Muse's Linux system.

## Stage 1 — Idea mining (weekly)
Scan Instagram, Google, YouTube, news, X/Twitter, LinkedIn, Reddit for:
what's working in video editing / effects reels this week. Keep only ideas
that fit the BRAIN (one effect, one reel, free tools). Score each idea:
hook strength, fit to the effects library, effort. Top ideas go to QUEUE.md.
Sources used 2026-12-06: Blossom Dec 2026 editing-styles data, makerzz
Dec 3 trends, Reelsy Dec 2026 AI-video trends.

## Stage 2 — Script (per reel)
One page per reel: hook line (first 2s), the one thing it teaches/shows,
the effect + timing, the exact words on screen, the caption + comment prompt.
Written from BRAIN.md — same voice, same formats, same rules.

## Stage 3 — Creation (per reel)
- Talking-head clip from the user (or the practice clip for demos).
- Effect render: `~/workspace/claude-video-effects/.venv/bin/python
  scripts/fx.py` with `LD_LIBRARY_PATH=/home/hatch/mesa-libs/usr/lib/x86_64-linux-gnu`.
- Check frames first, then full render, verify with ffprobe + frame view.
- Kinetic type where the reel needs it (ffmpeg + Pillow skill).
- Output: 1080x1920, 30fps, H.264+AAC, face uncovered.

## Stage 4 — Controller gate (per reel)
Run CONTROLLER.md. PASS / FIX / BLOCK. Blocked posts are logged, never uploaded.

## Stage 5 — Upload + schedule
NOT WIRED YET. Needs: Instagram account connected to Muse, YouTube
connected, and the user's handles. Until then, finished reels are delivered
in chat for the user to post. When connected: schedule via cron, one reel
per slot, caption + cover attached, and the post is logged in QUEUE.md.

## Stage 6 — Analytics loop (weekly)
Check what performed (views, watch-through, comments, saves). Winners go
into BRAIN.md under "What the analytics loop has learned" — which effect,
which hook, which format. Losers get one line: what to stop doing.
That learning is what makes the next week's ideas better. Without it the
system is just a scheduler.

## Cadence (default)
- Idea mining: once a week.
- Output: 3–5 reels a week to start (quality over Harshil's 10-a-day claim).
- Review: user approves each reel before it posts. No silent uploads.

## What this system is NOT
- Not Harshil's tool — he never showed his code or dashboard, and access is
  a DM link behind a comment. This is our own build from his description.
- Not the VAAN patched repo — the clone here is upstream Vibha 51 only.
- Not autopilot upload — see the human rule in CONTROLLER.md.
