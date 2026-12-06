# Controller Brain — Pre-Upload Quality Gate
Built 2026-12-06. Nothing passes this gate, nothing uploads. This is the
"controller brain": it reviews every post before upload and blocks it entirely
if it fails. A blocked post never reaches a page.

## The gate (all must pass)
1. **Face check** — watch the check frame: face fully uncovered, text never
   over the face. Fail = block, move the text or shorten it.
2. **Format check** — 1080x1920, 30fps, audio present, under the platform's
   length limit, hook in the first 2 seconds.
3. **Readability check** — every word readable on a phone screen at arm's
   length. Fail = bigger text or fewer words.
4. **Truth check** — every claim in the reel is true and verifiable. No
   invented view counts, no "viral" claims without proof, no fake news,
   no unverified topic. Fail = block, no exceptions.
5. **Free-only check** — nothing in the reel pitches a paid app, a trial
   that bills, or a cracked download.
6. **Brand check** — word/colour match the user's own word or brand, not a
   leftover demo word (e.g. don't ship "CREATE" or "VIBE" by accident).
7. **Caption check** — caption is short, has the hook, and ends with a
   comment prompt or a clear next step. No "DM for link" without the
   deliverable actually existing.

## Verdicts
- **PASS** — goes to the upload queue.
- **FIX** — one named fix, re-render, re-check. (e.g. "text overlaps chin
  at 1.5s — move up 60px")
- **BLOCK** — fails the truth check or the face check twice. Never uploads.
  Logged in QUEUE.md with the reason, so the system learns from it.

## Human rule (this system is NOT full autopilot on upload)
Harshil's version uploads by itself. This one does not — not yet. Every
PASS still waits for the user's "post it" before anything goes live.
That is deliberate: auto-upload is how pages get strikes, and the user
has never asked for hands-off posting. The day he asks for it, the rule
changes here first, in writing.
