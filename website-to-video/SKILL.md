---
name: website-to-video
description: |
  Capture a website and create a HyperFrames video from it. Use when: (1) a user provides a URL and wants a video, (2) someone says "capture this site", "turn this into a video", "make a promo from my site", (3) the user wants a social ad, product tour, or any video based on an existing website, (4) the user shares a link and asks for any kind of video content. Even if the user just pastes a URL — this is the skill to use.
---

# Website to Video Converter

Capture a website, then produce a professional video from it.

Users say things like:

- "Capture https://... and make me a 25-second product launch video"
- "Turn this website into a 15-second social ad for Instagram"
- "Create a 30-second product tour from https://..."
- "Make a marketing video from my landing page"

The workflow has 7 steps. Each produces an artifact that gates the next.

---

## Step 1: Capture & Understand

**Run the capture**

Create a project directory for your video, then capture the website into a `capture/` subfolder within it:

```bash
npx hyperframes capture <URL> -o <project-dir>/capture
```

Example: `npx hyperframes capture https://stripe.com -o videos/stripe-launch/capture`

Wait for it to complete. Print how many screenshots, assets, sections, and fonts were extracted.

## Read and summarize

Read each file below. After reading each one, **write a 1-2 sentence summary** of what you learned.

### Must read (do not skip)

1. **View the scroll screenshots** — viewport-sized captures covering the full page height. Start with:
   - `capture/screenshots/scroll-000.png` — the hero section at full resolution. Describe: is the background light or dark? What's the dominant visual element? What colors jump out?
   - Then scan through the rest to see the full page.

2. **`capture/extracted/tokens.json`** — Note the top 5-7 colors (HEX), all font families with their weights, number of sections, and number of headings/CTAs.

3. **`capture/extracted/visible-text.txt`** — Each line is prefixed with the HTML tag: `[h1] Heading`, `[p] Body text`, `[a] Link text`. Use these tags to understand hierarchy.

4. **`capture/extracted/asset-descriptions.md`** — One-line-per-file summary of all downloaded assets. Note which assets are most visually striking or useful for video.

### Read if they exist

5. **`capture/extracted/animations.json`** — Note if the site uses scroll-triggered animations, marquees, canvas/WebGL.

6. **`capture/extracted/lottie-manifest.json`** — View each preview image at `capture/assets/lottie/previews/` to see what the animations look like.

7. **`capture/extracted/video-manifest.json`** — View each preview at `capture/assets/videos/previews/` to see what each video shows.

## Gate

Print your site summary before proceeding to Step 2:

- **Site:** [name]
- **Colors:** [top 3-5 HEX values with roles]
- **Fonts:** [font families]
- **Sections:** [count] sections, [count] headings, [count] CTAs
- **Key assets:** [3-5 most useful assets for video]
- **Vibe:** [one sentence describing the visual identity]

---

## Step 2: Write DESIGN.md

DESIGN.md is a **brand cheat sheet** for the captured website. It encodes the visual identity so you can reference exact colors, fonts, and patterns while writing the storyboard and compositions.

**The 6 Sections**

### `## Overview`

3-4 sentences. Describe the visual identity factually: layout patterns, color strategy, typography tone, overall feel.

### `## Colors`

5-10 key colors with HEX values and their roles.

### `## Typography`

Font families with weights, roles, and sizing hierarchy.

### `## Elevation`

One paragraph on depth strategy: borders, shadows, glassmorphism, or flat color shifts.

### `## Components`

Name every notable UI component you see in the screenshot.

### `## Do's and Don'ts`

3-5 rules each, derived from what the site actually does and doesn't do.

## Gate

`DESIGN.md` exists in the project directory.

---

## Step 3: Write SCRIPT.md

Write the narration script. The story backbone. Scene durations come from the narration, not from guessing.

**Pacing:** 2.5 words per second is natural speaking pace
- 15s = ~37 words. 30s = ~75 words. 60s = ~150 words

**Tone:** Write like a person, not a brochure. Use contractions, vary sentence length.

**Structure:**
1. **Hook** — what's surprising or impressive about this product?
2. **Story** — what does the product do?
3. **Proof** — stats, customer names, social proof
4. **CTA** — what should the viewer do?

**Gate:** `SCRIPT.md` exists in the project directory.

---

## Step 4: Write STORYBOARD.md

The storyboard is the creative north star. It tells exactly what to build for each beat — mood, camera, animations, transitions, assets, sound.

**Global Direction**

**Format:** 1920×1080 or 1080×1920
**Audio:** TTS voiceover + underscore + SFX
**Style basis:** DESIGN.md

**Per-Beat Direction**

Each beat should have:
- **Concept** — the big idea for this beat in 2-3 sentences
- **VO cue** — which narration line plays over this beat
- **Visual description** — what the viewer sees
- **Mood direction** — cultural and design references
- **Assets** — which captured files to use
- **Animation choreography** — specific motion verbs per element
- **Transition** — how this beat hands off to the next

**Gate:** `STORYBOARD.md` exists with beat-by-beat direction.

---

## Step 5: Generate VO + Map Timing

**Audition voices**
- **Kokoro** (free, local) — `npx hyperframes tts SCRIPT.md --voice af_nova --output narration.wav`
- **ElevenLabs** (best quality) — requires API key
- **HeyGen TTS** (returns timestamps)

**Generate full narration** as `narration.wav` (or `.mp3`)

**Transcribe** for word-level timestamps:
```bash
npx hyperframes transcribe narration.wav
```

**Map timestamps to beats** — Update STORYBOARD.md with real durations from transcript.json.

---

## Step 6: Build Compositions

Build each composition following the storyboard.

**Gate:** Every composition has been self-reviewed. No overlapping elements, no misplaced assets.

---

## Step 7: Validate & Deliver

**Lint, validate, preview** — Deliver the preview first, only render to MP4 on explicit request.

**Gate:** `npx hyperframes lint` and `npx hyperframes validate` pass with zero errors.

---

## Quick Reference

### Video Types

| Type | Duration | Beats | Narration |
|------|----------|-------|------------|
| Social ad (IG/TikTok) | 10-15s | 3-4 | Optional hook |
| Product demo | 30-60s | 5-8 | Full narration |
| Feature announcement | 15-30s | 3-5 | Full narration |

### Format

- **Landscape**: 1920x1080 (default)
- **Portrait**: 1080x1920 (Instagram Stories, TikTok)
- **Square**: 1080x1080 (Instagram feed)

### Reference Files

All reference files are in the `references/` directory:

| File | When to use |
|------|-------------|
| step-1-capture.md | Step 1 — reading captured data |
| step-2-design.md | Step 2 — writing DESIGN.md |
| step-3-script.md | Step 3 — writing the narration script |
| step-4-storyboard.md | Step 4 — per-beat creative direction |
| step-5-vo.md | Step 5 — TTS, transcription, timing |
| step-6-build.md | Step 6 — building compositions |
| step-7-validate.md | Step 7 — lint, validate, snapshot, preview |
| techniques.md | Steps 4 & 6 — 10 visual techniques |
