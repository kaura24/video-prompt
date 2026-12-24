# How this video was made: orbi-study.mp4

**How it was made**: code / template render 100%

- 0:29 · vertical 9:16 · 6 shots, 5.0s each on average
- Confidence 87%, based on: tool measurements
- ⚠️ **No image model has looked at the picture yet**: live action / AI / 3D / code render come from pixel statistics only and are often wrong across the board after platform transcoding. Turn on a VLM or have an agent review the shots before remaking from this report
- ⚠️ 3 points are uncertain, see “Open questions”

![storyboard](storyboard.jpg)

# Part one · Breakdown: how this video is built

## Production pipeline at a glance

| Stage | What this video uses | Remake approach |
|---|---|---|
| **Base picture** | code / template render 6 shots (100%) | screen recording / motion graphics in code |
| **Packaging** | no overlaid subtitles, styled text or stickers | none needed |
| **Sound** | music (99 BPM, to confirm), 7 sound effects | music: find a track with the same tempo and mood; effects: add from a library at the listed times |

## Content and structure

- The whole video's content was not analysed this time (needs AI image reading)

- No narrative line this time (what each shot is doing in the story needs AI image reading); the “Picture” column of the shot list is a start

## Shot list

| # | Frame | Time | Picture | Camera |
|---|---|---|---|---|
| 1 | ![#1](shots/shot_001_first.jpg) | 0:00.0 · 4.1s | — | static |
| 2 | ![#2](shots/shot_002_first.jpg) | 0:04.1 · 2.1s | — | static |
| 3 | ![#3](shots/shot_003_first.jpg) | 0:06.3 · 13.3s | — | static |
| 4 | ![#4](shots/shot_004_first.jpg) | 0:19.6 · 3.5s | — | static |
| 5 | ![#5](shots/shot_005_first.jpg) | 0:23.1 · 3.2s | — | static |
| 6 | ![#6](shots/shot_006_first.jpg) | 0:26.3 · 3.4s | — | static |

## Cast, scenes and props

- No cast extracted this time (needs AI image reading)

## Sound

**Music**

- Tempo: 99 BPM; F major; ending: ends_with_video
- Source: to confirm
- Remake: The original track leans stock library music: search a library by BPM / mood / key for a similar track, or generate a royalty-free track in a similar style with AI

**Sound effects** (7)

| Time | Listen | Type | Description | On screen |
|---|---|---|---|---|
| 4.77s | [listen](sfx/sfx_01.wav) | pop | static sticker / image appears | — |
| 7.78s | [listen](sfx/sfx_02.wav) | pop | animated sticker / GIF appears | — |
| 8.97s | [listen](sfx/sfx_03.wav) | whoosh | static sticker / image appears | — |
| 9.58s | [listen](sfx/sfx_04.wav) | pop | static sticker / image disappears | — |
| 14.98s | [listen](sfx/sfx_05.wav) | whoosh | static sticker / image appears | — |
| 27.59s | [listen](sfx/sfx_06.wav) | ding | static sticker / image appears | — |
| 27.88s | [listen](sfx/sfx_07.wav) | pop | — | — |

- Remake: take a similar effect from your editor's library and place it at that time

<details class="ref"><summary>Sound measurements and evidence</summary>

![audio](audio.png)

- Loudness -14.9 dBFS, peak -1.1 dBFS
- sound runs across cuts, laid in post as one bed (background changes 4.5dB at cuts vs 5.7dB within shots)
- tempo may also be 49.7/198.8 BPM; music on 96% of the duration (0.0–28.46s); section changes at 16.0s; 0% of cuts land on a beat (chance: about 22%)
- Music source: to confirm (stock library music 52%, AI-generated music 30%, well-known song 17%)
  - The music is a bed under the picture: in a regular video the bed usually comes from a stock library (prior)
  - Music and video end together: edited to length or custom-made (either source possible, weak evidence)
  - Nothing about this track beyond the format prior and weak cues like the ending (no source heard, no platform music tag): source to confirm; an AI-generated bed cannot be told from a library bed here
  - How to confirm: Check the music tag on the original Douyin / Xiaohongshu / TikTok post: a song title → existing track; "original sound - @creator" → uploaded by the creator (for music videos, usually an AI song)
  - How to confirm: Run it through Shazam / ACRCloud or another song-ID service: a hit means an existing song
- Effects source: added in post from an SFX library / editor (added in post from an SFX library / editor 57%, generated with the picture by the video model (native audio) 29%, location sound 14%)

</details>

## Open questions

- The VLM did not run (No VLM; live action / AI / 3D are told apart from pixel statistics only, so confidence is limited. An agent that can see images: run rea-video review, look at each shot and merge with apply-review; otherwise configure a VLM: set GEMINI_API_KEY to use Gemini directly; for another multimodal model (GPT-4o, Doubao, Qwen-VL...), set REA_VLM_BASE_URL, REA_VLM_API_KEY and REA_VLM_MODEL. Then rerun with --vlm): live action / AI / 3D is decided by signal forensics alone; configure a multimodal model and rerun with --vlm, or have an agent review the frames
- No AI listened to the soundtrack: real voice versus TTS is inferred from the waveform; the effects were picked off the mix where the sound jumps, so plosives and drum hits can be counted too. Play the stems and each effect under “Sound” to check
- music source to confirm: most likely stock library music (52%); how to check is under “Sound”

# Part two · Remake plan

## Remake it yourself: do it in this order

Copy the method and the rhythm, not the pictures: keep what each part does and fill it with your own content and material.

This is a motion-graphics explainer. Do the steps in this order; the detail for each is in the matching subsection below.

1. **Write the content**: one picture of your own for each of the 6 shots in the shot list
2. **Motion graphics**: have the agent make an editable first version and change the text and pictures on top of it rather than starting from scratch; the first version is only a start, where it differs from the original is under “Code build”
3. **Music**: find a track at the same tempo and mood (source: to confirm, about 99 BPM, F major)
4. **Sound effects**: 7; place similar ones from a library at the times under “Sound”
5. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

### Code build

Have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code as one project, optionally on an HTML video framework such as HyperFrames or Remotion: cuts, transitions and each shot's key frames from "Rhythm and key frames", layout, colours and elements from the scenes below. Text and UI are 100% controllable, changing copy is a data change.

- Part 1: shots #1–#6 (0.0–29.7s)

Remake assets (all in the report folder; hand them over together with the data below to whoever writes the code, or to an LLM):
- `shots/shot_XXX_first.jpg` / `_last.jpg`: first / last frame of each shot at full size, for layout, type size and margins
- `shots/shot_XXX_strip.jpg`: key frames about every 0.5 s, to follow the animation
- `shots/shot_XXX_elements.jpg` and `_el_NN.jpg` / `_st_NN.jpg` / `_ly_NN.jpg`: full-size crop of every element once settled, numbered as in the motion timeline; redraw shapes from them, cut out icons, logos and illustrations that cannot be redrawn
- `packaging/overlays.ass`, `packaging/timeline.json`: timing, position and colour of the text

How to build the pictures (by the measured picture type):
- vector shapes: SVG shapes + interpolate() / spring() keyframes, positions and timing measured from the frame
- gradients / colour fields: CSS linear / radial gradients, or a few large circles with filter: blur() drifting slowly; glass cards with backdrop-filter

| Shot | Time | Build | Picture | Camera | Colours | On-screen text |
|---|---|---|---|---|---|---|
| #1 | 0.0–4.1s | vector shapes | (to fill from the images: what the elements form and how they move) | static | ground #fcecac · #fdfcf4 #fcf3cc #eadcaf #1a1a1d · drawn #1f1c1c #645f55 #aca491 #f2c72a | — |
| #2 | 4.1–6.3s | gradients / colour fields | (to fill from the images: what the elements form and how they move) | static | ground #f7c919 · #fbfcfd #191719 #dad9d7 #514734 · drawn #fefcfe #1c1818 #64542b #8b8782 | — |
| #3 | 6.3–19.6s | gradients / colour fields | (to fill from the images: what the elements form and how they move) | static | ground #f7c919 · #fcfdff #1e1c1d #c5a228 #dedddb · drawn #fefcfd #201d1c #786323 | — |
| #4 | 19.6–23.1s | vector shapes | (to fill from the images: what the elements form and how they move) | static | ground #212023 · #fcfdff #efeeec #313032 #131317 · drawn #fefcfe #9a989a | — |
| #5 | 23.1–26.3s | gradients / colour fields | (to fill from the images: what the elements form and how they move) | static | ground #f8ca1a · #222022 #c09e20 · drawn #24201f #79611a #fdfcfe | — |
| #6 | 26.3–29.7s | vector shapes | (to fill from the images: what the elements form and how they move) | static | ground #212023 · #f4c71a #453e2e #876f22 #c2a022 · drawn #f7c818 #f9f7f5 #87753c #c8b67a | — |

**Picture scenes** (a new scene whenever what is drawn moves or changes shape as a whole inside a shot. `frames/` holds first / middle / last full-size frames per scene, `scene_XX_layer.png` the drawn layer of the middle frame (background and text removed, alpha by how strongly it stands out), `frames/points/scene_XX.json` samples of that layer, one `x y r g b a` per row with x, y in 0–1. Place particles, trace lines or redraw shapes from these instead of guessing from a description. `track` in `frames/scenes.json` follows the layer's centre and spread over time)

| Scene | Shot | Time | Ground | Background glow | Drawn colours | Pieces | Area (x0 y0 x1 y1) | Motion |
|---|---|---|---|---|---|---|---|---|
| scene_01 | #1 | 0.0–1.8s | #fdf9dc | #b6b5a9, centre (0.41, 0.48), radius 0.26 | #1e1d1c #c1b67a #646255 | 163 | 0.13 0.16 0.75 0.94 | near still |
| scene_02 | #1 | 1.8–4.1s | #fdfae6 | #b7b6aa, centre (0.45, 0.57), radius 0.34 | #201f1e #888675 #ebcd2a | 112 | 0.00 0.16 1.00 0.97 | morphs in from the last scene |
| scene_03 | #2 | 4.1–6.3s | #f3d31c | #fafaf9, centre (0.47, 0.54), radius 0.34 | #fbfbfa #1f1d1b #7d7039 | 212 | 0.16 0.17 0.75 0.93 | near still |
| scene_04 | #3 | 6.3–10.5s | #f3d31c | #fcfbfb, centre (0.48, 0.53), radius 0.38 | #fcfcfb #22201d #837742 | 259 | 0.16 0.17 0.81 0.89 | near still |
| scene_05 | #3 | 10.5–15.5s | #f3d31c | #ffffff, centre (0.30, 0.65), radius 0.49 | #1b1917 #fefefd #71673a | 106 | 0.04 0.16 0.72 0.98 | morphs in from the last scene |
| scene_06 | #3 | 15.5–19.6s | #f3d31c | #ffffff, centre (0.48, 0.66), radius 0.47 | #fefdfa #23211e #7c6d2e | 173 | 0.12 0.16 0.87 0.97 | morphs in from the last scene |
| scene_07 | #4 | 19.6–21.6s | #222222 | #f4f3f4, centre (0.50, 0.53), radius 0.35 | #fefefe #b8b8b8 | 65 | 0.13 0.17 0.86 0.69 | near still |
| scene_08 | #4 | 21.6–23.1s | #222222 | #ffffff, centre (0.50, 0.69), radius 0.52 | #fefefe | 95 | 0.13 0.17 0.87 0.98 | morphs in from the last scene, pans (-8.2%, +0.0%)/s |
| scene_09 | #5 | 23.1–26.3s | #f3d31c | #897920, centre (0.40, 0.42), radius 0.20 | #242220 #554710 | 29 | 0.14 0.22 0.59 0.51 | near still |
| scene_10 | #6 | 26.3–27.8s | #222222 | #ae9b2d, centre (0.50, 0.24), radius 0.16 | #f2d320 #9d8a2e | 14 | 0.23 0.16 0.74 0.35 | near still |
| scene_11 | #6 | 27.8–29.7s | #222222 | #ad9a2c, centre (0.50, 0.39), radius 0.28 | #f1d221 #f7f7f2 #978c52 | 108 | 0.25 0.16 0.75 0.62 | morphs in from the last scene |

Per-shot motion timeline (measured: positions in % of frame width / height, colours sampled once the element settles; read together with the key-frame strip)

<details class="ref"><summary>Motion #1 0.0–4.1s · 3 events</summary>

![#1 0.0–4.1s](shots/shot_001_strip.jpg)

- Ground #fcecac; other main colours #fdfcf4 #fcf3cc #eadcaf #1a1a1d; drawn layer #1f1c1c #645f55 #aca491 #f2c72a
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#1 0.0–4.1s](shots/shot_001_elements.jpg)

- S1. never moves: shape / text block · x 0%–100%, y 0%–34% · #fffdfa · [crop](shots/shot_001_st_01.jpg)
- S2. never moves: shape / text block · x 27%–62%, y 80%–86% · #ffeeaf · [crop](shots/shot_001_st_02.jpg)
- [crop L1](shots/shot_001_ly_01.jpg) [crop L2](shots/shot_001_ly_02.jpg) · Continuous layer: 13% of the frame moves through the whole shot (x 0%–100%, y 35%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 1.60–2.00s · middle (x 4%–62%, y 34%–96%) · changes, moves leftward, ease-in-out · #fff4cb · [crop](shots/shot_001_el_01.jpg)
2. 1.80–3.53s · bottom right (x 76%–96%, y 68%–100%) · changes, moves rightward, ease-in-out · #f9e6a7 · [crop](shots/shot_001_el_02.jpg)
3. 3.40–3.73s · bottom (x 4%–71%, y 98%–100%) · appears, unfolds downward (draw-on / grow / wipe), ease-out · #fdeaa3 · [crop](shots/shot_001_el_03.jpg)

</details>

<details class="ref"><summary>Motion #2 4.1–6.3s (whip pan in) · 1 events</summary>

![#2 4.1–6.3s (whip pan in)](shots/shot_002_strip.jpg)

- Ground #f7c919; other main colours #fbfcfd #191719 #dad9d7 #514734; drawn layer #fefcfe #1c1818 #64542b #8b8782
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#2 4.1–6.3s (whip pan in)](shots/shot_002_elements.jpg)

- [crop L1](shots/shot_002_ly_01.jpg) [crop L2](shots/shot_002_ly_02.jpg) · Continuous layer: 17% of the frame moves through the whole shot (x 11%–78%, y 21%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 4.53–4.80s · top (x 11%–60%, y 15%–25%) · changes, moves rightward, ease-out · #5c4a22 · [crop](shots/shot_002_el_01.jpg)

</details>

<details class="ref"><summary>Motion #3 6.3–19.6s (zoom in) · 1 events</summary>

![#3 6.3–19.6s (zoom in)](shots/shot_003_strip.jpg)

- Ground #f7c919; other main colours #fcfdff #1e1c1d #c5a228 #dedddb; drawn layer #fefcfd #201d1c #786323
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#3 6.3–19.6s (zoom in)](shots/shot_003_elements.jpg)

- [crop L1](shots/shot_003_ly_01.jpg) [crop L2](shots/shot_003_ly_02.jpg) · Continuous layer: 10% of the frame moves through the whole shot (x 16%–84%, y 34%–95%), e.g. drifting gradients, particle flow, breathing glow
1. 6.33–6.47s · bottom right (x 89%–98%, y 74%–100%) · changes, instant · #fbca15 · [crop](shots/shot_003_el_01.jpg)

</details>

<details class="ref"><summary>Motion #4 19.6–23.1s (wipe in) · 3 events</summary>

![#4 19.6–23.1s (wipe in)](shots/shot_004_strip.jpg)

- Ground #212023; other main colours #fcfdff #efeeec #313032 #131317; drawn layer #fefcfe #9a989a
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#4 19.6–23.1s (wipe in)](shots/shot_004_elements.jpg)

- [crop L1](shots/shot_004_ly_01.jpg) [crop L2](shots/shot_004_ly_02.jpg) · Continuous layer: 15% of the frame moves through the whole shot (x 9%–91%, y 26%–86%), e.g. drifting gradients, particle flow, breathing glow
1. 19.63–19.70s · top (x 0%–100%, y 0%–20%) · disappears, instant · #fbca15 · [crop](shots/shot_004_el_01.jpg)
2. 19.63–23.03s · middle (x 20%–100%, y 34%–100%) · disappears, unfolds leftward (draw-on / grow / wipe), instant · #fbca15 · [crop](shots/shot_004_el_02.jpg)
3. 21.57–22.97s · bottom right (x 82%–91%, y 68%–88%) · disappears, moves downward, ease-in-out · #3f3a3c · [crop](shots/shot_004_el_03.jpg)

</details>

<details class="ref"><summary>Motion #5 23.1–26.3s (fade in) · 2 events</summary>

![#5 23.1–26.3s (fade in)](shots/shot_005_strip.jpg)

- Ground #f8ca1a; other main colours #222022 #c09e20; drawn layer #24201f #79611a #fdfcfe
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#5 23.1–26.3s (fade in)](shots/shot_005_elements.jpg)

- [crop L1](shots/shot_005_ly_01.jpg) [crop L2](shots/shot_005_ly_02.jpg) · Continuous layer: 6% of the frame moves through the whole shot (x 11%–62%, y 31%–64%), e.g. drifting gradients, particle flow, breathing glow
1. 23.17–23.50s · middle (x 0%–100%, y 0%–100%) · appears, slides upward, linear · #fbca15 · [crop](shots/shot_005_el_01.jpg)
2. 26.10–26.23s · middle (x 4%–96%, y 21%–75%) · changes, moves upward, instant · #222023 · [crop](shots/shot_005_el_02.jpg)

</details>

<details class="ref"><summary>Motion #6 26.3–29.7s (wipe in) · 7 events</summary>

![#6 26.3–29.7s (wipe in)](shots/shot_006_strip.jpg)

- Ground #212023; other main colours #f4c71a #453e2e #876f22 #c2a022; drawn layer #f7c818 #f9f7f5 #87753c #c8b67a
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#6 26.3–29.7s (wipe in)](shots/shot_006_elements.jpg)

1. 26.33–26.40s · top (x 0%–100%, y 0%–28%) · disappears, instant · #fbca15 · [crop](shots/shot_006_el_01.jpg)
2. 26.33–26.40s · bottom (x 0%–100%, y 72%–100%) · disappears, instant · #fbca15 · [crop](shots/shot_006_el_02.jpg)
3. 26.67–27.20s · top (x 38%–62%, y 15%–29%) · appears, slides rightward, linear · #fbca15 · [crop](shots/shot_006_el_03.jpg)
4. 26.87–27.07s · top (x 18%–82%, y 30%–35%) · appears, unfolds rightward (draw-on / grow / wipe), ease-in-out · #ebc517 · [crop](shots/shot_006_el_04.jpg)
5. 27.33–27.80s · middle (x 24%–76%, y 38%–48%) · appears, slides rightward, linear · #dbc353 · [crop](shots/shot_006_el_05.jpg)
6. 27.73–27.87s · middle (x 24%–76%, y 50%–59%) · appears, instant · #f9c915 · [crop](shots/shot_006_el_06.jpg)
7. 28.00–28.07s · middle (x 27%–73%, y 60%–65%) · appears, instant · #525053 · [crop](shots/shot_006_el_07.jpg)

</details>

### Edit

- Cut in the order and lengths of the shot list
- Rhythm: 5.0s per shot; transitions fade×1, whip pan×1, wipe×2, zoom transition×1

**Transitions**

| Time | Into shot | Transition |
|---|---|---|
| 4.0–4.4s | #2 | whip pan, leftwards, 0.4s |
| 6.2–6.7s | #3 | zoom transition, 0.5s |
| 19.5–20.0s | #4 | wipe, downwards, 0.4s |
| 22.6–23.1s | #5 | fade, through white, 0.5s |
| 26.1–26.9s | #6 | wipe, opening from the centre, 0.8s |

## Appendix

### Shot by shot

Each shot has two parts: what is visible on screen, and how the tools infer it was made (with the basis); remake prompts last. Folded by default.

<details class="ref"><summary>#1 00:00.000–00:04.133 · code / template render</summary>

![shot_001](shots/shot_001.jpg)

**Visible on screen** (check against the frames)
- Motion beats within the shot: 1.60s

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 83%, 3D render 8%, screen recording / screenshot 4% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - 71% of adjacent frames are exact duplicates, only local elements move (typical of template / motion-graphics animation, or a hold with local motion)
  - Rendered texture: 70% flat colour blocks, 95% of pixels use only 23 colours, 57% axis-aligned edges
  - 100% of background pixels never change frame to frame while local elements move: 2D compositing / code-driven motion graphics

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#2 00:04.133–00:06.267 · code / template render</summary>

![shot_002](shots/shot_002.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 82%, 3D render 10%, screen recording / screenshot 4% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is large saturated colour fields with almost no material texture (8% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 71% flat colour blocks, 95% of pixels use only 19 colours, 49% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.39) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#3 00:06.267–00:19.567 · code / template render</summary>

![shot_003](shots/shot_003.jpg)

**Visible on screen** (check against the frames)
- Motion beats within the shot: 7.43s, 10.30s, 11.90s, 12.90s, 13.97s

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 91%, 3D render 3%, screen recording / screenshot 2% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - 54% of adjacent frames are exact duplicates, only local elements move (typical of template / motion-graphics animation, or a hold with local motion)
  - The picture is large saturated colour fields with almost no material texture (6% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 74% flat colour blocks, 95% of pixels use only 14 colours, 62% axis-aligned edges
  - 98% of background pixels never change frame to frame while local elements move: 2D compositing / code-driven motion graphics

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#4 00:19.567–00:23.100 · code / template render</summary>

![shot_004](shots/shot_004.jpg)

**Visible on screen** (check against the frames)
- Motion beats within the shot: 20.67s, 21.43s

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 81%, 3D render 11%, screen recording / screenshot 4% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 78% flat colour blocks, 95% of pixels use only 7 colours, 61% axis-aligned edges
  - 97% of background pixels never change frame to frame while local elements move: 2D compositing / code-driven motion graphics

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#5 00:23.100–00:26.267 · code / template render</summary>

![shot_005](shots/shot_005.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 94%, 3D render 2%, screen recording / screenshot 1% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is large saturated colour fields with almost no material texture (2% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 93% flat colour blocks, 95% of pixels use only 2 colours, 50% axis-aligned edges
  - 98% of background pixels never change frame to frame while local elements move: 2D compositing / code-driven motion graphics
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.28) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#6 00:26.267–00:29.700 · code / template render</summary>

![shot_006](shots/shot_006.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 81%, 3D render 11%, screen recording / screenshot 3% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - 68% of adjacent frames are exact duplicates, only local elements move (typical of template / motion-graphics animation, or a hold with local motion)
  - Rendered texture: 85% flat colour blocks, 95% of pixels use only 4 colours, 48% axis-aligned edges
  - 100% of background pixels never change frame to frame while local elements move: 2D compositing / code-driven motion graphics

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

### Metadata clues

- Encoder: `AVC Coding`

### Notes

- Deterministic forensics is reliable on motion, whole-frame pan/zoom, rendered texture and 24→30 fps conversion; telling live action from AI from 3D needs image reading (a VLM or an AI assistant's review), and a look at the frames yourself.
- Platform transcoding usually strips metadata; missing metadata proves nothing.
- The full data is in `breakdown.json`; the package for models starts at `VIDEO.md`.

---

Made with [REA-VIDEO](https://github.com/JuneYaooo/rea-video) · https://github.com/JuneYaooo/rea-video
