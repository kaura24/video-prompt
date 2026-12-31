---
videomd: 1
name: source
description: '“source”. Made with (inferred): AI-generated video 100% (to confirm)'
source:
  file: source.mp4
  sha256: 3ef8abf541c8f6aa404351df5e43ffc90b533936db51a2d54f5549e8e2b53a10
  duration: 15.0
  size: 720x1280
  fps: 24.0
  aspect: '9:16'
shots: 1
lang: en
made_mix:
  ai_video: 1.0
confidence: 0.598
readers:
- tools
open_questions: 4
generator:
  name: rea-video
  version: 0.1.0
---

# source.mp4

**Verdict** (inferred): live action or AI, to confirm 100%; audio: music 89.1BPM (to confirm, leaning stock library music) + 1 possible sound effects (unconfirmed signal candidates)
**Made with** (inferred, by duration): AI-generated video 100% (to confirm)
**Remake**: 1 AI video shot → 1 generation unit, 1 MiniMax H3 / H3 Max call

## Next steps

- No VLM ran: if you can see images, review first: `rea-video review <this dir>` → fill `review_answers.json` → `rea-video apply-review <this dir>`
- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again
- AI shots: prompts are in the generation units of `video/remake.md`; for automatic generation use Capsule Cinema: `scripts/remake_reference.py prepare <this dir>`, then `run <jobs.json> --dry-run` (paid: ask the user first)

## Open questions

- The VLM did not run (No VLM; live action / AI / 3D are told apart from pixel statistics only, so confidence is limited. An agent that can see images: run rea-vi…
- Shot #1 (0.0–15.0s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image rea…
- No AI listened to the soundtrack: real voice versus TTS is inferred from the waveform; the effects were picked off the mix where the sound jumps, so plosives an…
- music source to confirm: most likely stock library music (60%); how to check is under “Sound”

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 208 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 75 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 32 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 421 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 126 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/remake.md | 990 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 597 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 5866 | Full raw data · for programs; a model rarely needs it
shots/ | - | contact sheet, first and last frame of each shot · checking by eye
storyboard.jpg | - | storyboard of the whole video · the whole video at a glance
stems/ | - | voice, music and effects stems · listening, remaking the sound
sfx/ | - | a clip of each sound effect · finding matching effects
audio.png | - | waveform and beat chart · seeing the rhythm
```

## How to read

- One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
- `story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
- Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).
- What is “seen” can be checked against the frames; what is “inferred” is the tools' and image readers' judgement, with the basis in each shot file. When they disagree, trust the frames.
