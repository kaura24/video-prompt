---
videomd: 1
name: 0322795e12b55713ee2c43295e1e6e5d45b633e56db0482ad0e2b1e45b114396
description: '“e12b55713ee2c43295e1e6e5d45b633e56db0482ad0e2b1e45b”. Made with (inferred): AI-generated video 97% (to confirm), live action 3% (to confirm)'
source:
  file: 0322795e12b55713ee2c43295e1e6e5d45b633e56db0482ad0e2b1e45b114396.mp4
  sha256: 0322795e12b55713ee2c43295e1e6e5d45b633e56db0482ad0e2b1e45b114396
  duration: 30.0
  size: 1280x720
  fps: 24.0
  aspect: '16:9'
shots: 2
lang: en
made_mix:
  ai_video: 0.9736
  live_action: 0.0264
confidence: 0.568
readers:
- tools
open_questions: 5
generator:
  name: rea-video
  version: 0.1.0
---

# 0322795e12b55713ee2c43295e1e6e5d45b633e56db0482ad0e2b1e45b114396.mp4

**Verdict** (inferred): live action or AI, to confirm 100%; real material used: live footage (whether it is filmed at all, and own footage or a film / drama clip, confirm by looking) (0.8s); audio: music 127.6BPM (to confirm, leaning stock library music)
**Made with** (inferred, by duration): AI-generated video 97% (to confirm), live action 3% (to confirm)
**Remake**: 1 AI video shot → 1 generation unit, 2 MiniMax H3 / H3 Max calls; live action 1 shot → 1 scene, 1 camera setup
**Real material to collect**: 1 shots (3% of the duration), list in `video/remake.md`

## Next steps

- No VLM ran: if you can see images, review first: `rea-video review <this dir>` → fill `review_answers.json` → `rea-video apply-review <this dir>`
- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again
- AI shots: prompts are in the generation units of `video/remake.md`; for automatic generation use Capsule Cinema: `scripts/remake_reference.py prepare <this dir>`, then `run <jobs.json> --dry-run` (paid: ask the user first)

## Open questions

- The VLM did not run (No VLM; live action / AI / 3D are told apart from pixel statistics only, so confidence is limited. An agent that can see images: run rea-vi…
- Shot #1 (0.0–29.2s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image rea…
- Shot #2 (29.2–30.0s): Live action or AI, to confirm by an image model: no VLM or image-reading agent has looked at the frames yet, and frame rate, noise and dev…
- No AI listened to the soundtrack: real voice versus TTS is inferred from the waveform; the effects were picked off the mix where the sound jumps, so plosives an…
- music source to confirm: most likely stock library music (60%); how to check is under “Sound”

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 265 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 75 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 32 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 325 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 143 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/look.md | 610 | Camera, lighting and editing · for filmed shots: framing, camera, lighting, kit
video/remake.md | 1261 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 559 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 9619 | Full raw data · for programs; a model rarely needs it
shots/ | - | contact sheet, first and last frame of each shot · checking by eye
storyboard.jpg | - | storyboard of the whole video · the whole video at a glance
stems/ | - | voice, music and effects stems · listening, remaking the sound
audio.png | - | waveform and beat chart · seeing the rhythm
```

## How to read

- One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
- `story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
- Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).
- What is “seen” can be checked against the frames; what is “inferred” is the tools' and image readers' judgement, with the basis in each shot file. When they disagree, trust the frames.
