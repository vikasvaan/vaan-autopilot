# Internal Brain — VAAN Autopilot System
Built 2026-12-06. This is the system's permanent memory: the part Harshil's
"internal brain" plays. Everything here is a default from what the user has
already shown me — correct any line and the system changes with it.

## Who this is for
- Brand: VAAN Consultancy, Karnal (from the user's Nov 2026 skills-effects catalog)
- Person in the catalog: Vikas Sharma — NOT confirmed by the user; treat as
  unconfirmed until he says so.
- Niche (default): video editing effects + kinetic typography for creators —
  talking-head reels that teach one effect, fast, free.
- Audience: creators who edit on their phone and want reels that look edited
  without paying for After Effects.
- Pages: TBD — user has not given Instagram / YouTube handles yet.
  Instagram is NOT connected to Muse yet; YouTube is NOT connected either.
  Nothing can auto-upload until those are linked.

## Voice
- Short, direct, casual "bro" register. No lectures, no tool lists for their
  own machine, no prices for paid apps.
- Free only: no paid apps, subscriptions, trials that bill, no cracked downloads.
- Editing happens on Muse's Linux system, never pushed onto the user's tablet.

## Formats that work here (the house formats)
1. **One effect, one reel** — 3s demo of a single effect on a talking-head
   clip, face uncovered, word/colour swappable. (orbit, lean-in, spotlight,
   backdrop-word, cover-star, led-sign, red-collage — all rendered and delivered)
2. **Before / after** — plain clip first, then the same clip with the effect.
3. **Screen-record explainer** — record the tool doing the thing, cut to the
   40 seconds where something visibly changes, narrate over it.
4. **Static-image reel** — one still frame + on-screen text + one voiceover line.
5. **Problem / solution** — "your reel looks flat" → one effect fixes it.
6. **Comment-bait closer** — end with a question or a fill-in-the-blank, never
   a dead end. (Dec 2026 data: comment prompts gained the most share.)

## Editing rules (never forget these)
- 1080x1920 vertical, 30fps, H.264+AAC. Short windows: 1.5–4s per effect.
- Never cover the face. Effects go behind the person or avoid the face.
- Zoom never past 2x. Text must be readable on a phone screen.
- Every reel: hook in the first 2 seconds (text hook + movement, not a slow setup).
- One idea per reel. One effect per reel unless stacking is planned.

## Effects library (on disk, tested)
- 51 face-tracked effects in `~/workspace/claude-video-effects/scripts/fx.py`
  (upstream Vibha repo, NOT the VAAN patched version — no FX_NO_TRACK,
  no x/y/scale params, no @vaan_consultancy branding in the clone).
- Rendered + delivered demos: orbit, lean-in, spotlight, backdrop-word,
  cover-star, led-sign, red-collage. Gallery: `~/workspace/all-demos.html`
  (7 demos) and `~/workspace/all-demos-gallery.zip`.
- Kinetic typography: custom skill `kinetic_typography` (ffmpeg + Pillow).
- Mesa libs live in home at `~/mesa-libs/` — renders must prefix
  `LD_LIBRARY_PATH=/home/hatch/mesa-libs/usr/lib/x86_64-linux-gnu`.
- Free editors on this system: Shotcut, Kdenlive, OpenShot, Blender, ffmpeg.

## Competitors / accounts to watch (defaults — user to correct)
- Vibha / Hop Studio (claude-video-effects) — the source of the 51 effects.
- Harshil Rekhi (@harshilrekhi) — autopilot system reference, Dec 2026.
- CapCut / editing-template creators — what templates are winning this week.

## What never gets posted
- Fake claims, unverified "viral" numbers, fake news, anything that could
  get the page struck.
- Paid-app pitches, cracked downloads, "DM for the link" bait without a
  real deliverable behind it.
- A reel whose check frame covers the face or has unreadable text.

## What the analytics loop has learned so far
- (Empty — no user clip, no post, no performance data yet. First learning
  goes here after the first real posts: which effect, which hook, which
  format got watched through.)
