# website-to-video

A Claude Code skill that captures websites and creates professional HyperFrames videos from them.

## What It Does

When you provide a URL, this skill runs a complete 7-step pipeline to transform a website into a polished video:

1. **Capture & Understand** - Extract screenshots, assets, fonts, and content from the website
2. **Design System** - Create a brand cheat sheet (colors, typography, patterns)
3. **Script** - Write the narration script
4. **Storyboard** - Plan per-beat creative direction
5. **Voice Over** - Generate TTS audio and map timing
6. **Build** - Create HyperFrames compositions
7. **Deliver** - Lint, validate, and render the final video

## Installation

```bash
# Copy the skill to your Claude skills directory
cp -r website-to-video ~/.claude/skills/
```

## Usage

When using Claude Code, invoke the skill by saying:

- "Capture https://example.com and make me a 30-second product video"
- "Turn this website into a 15-second Instagram ad"
- "Create a video from https://mysite.com"

The skill will automatically guide Claude through the entire workflow.

## Supported Video Formats

| Format | Resolution | Use Case |
|--------|------------|----------|
| Landscape | 1920×1080 | YouTube, web |
| Portrait | 1080×1920 | Instagram Stories, TikTok |
| Square | 1080×1080 | Instagram feed |

## Video Types

| Type | Duration | Beats | Narration |
|------|----------|-------|-----------|
| Social ad | 10-15s | 3-4 | Optional hook |
| Product demo | 30-60s | 5-8 | Full narration |
| Feature announcement | 15-30s | 3-5 | Full narration |
| Brand reel | 20-45s | 4-6 | Music focus |
| Launch teaser | 10-20s | 2-4 | Minimal, high energy |

## Requirements

- [HyperFrames CLI](https://github.com/heygen-com/hyperframes) installed
- Node.js 18+
- Claude Code with skills enabled

## License

MIT

## Credits

Based on the [website-to-hyperframes](https://github.com/heygen-com/hyperframes) skill from HeyGen.
