---
videomd: 1
part: remake
tokens: 7505
---

## Remake plan

### Step by step

This is a motion-graphics explainer. Do the steps in this order; the detail for each is in the matching subsection below. 35% of the time is a 3D / animation; its steps are included.

1. **Write the content**: one picture of your own for each of the 24 shots in the shot list
2. **Collect material**: the real material in the picture (live footage, screen recording) needs the original files, listed under “What to prepare”
3. **Generate**: 4 calls (17 s), several shots each. Each shot gets one source frame for composition (subtitles erased, in `remake/refs/`), the swapped-in people, animals and products get reference images, and the prompt lists the shots in order
4. **Adapt the prompts to your model**: each unit's draft is already laid out in MiniMax H3 / H3 Max's shot, tag and audio format; refine it against the model's prompt guide before generating, or have the agent rewrite it against the guide
5. **Live shots**: 1 shots to film yourself; camera and light under “Shoot” below
6. **Motion graphics**: have the agent make an editable first version and change the text and pictures on top of it rather than starting from scratch; the first version is only a start, where it differs from the original is under “Code build”
7. **Stills with moves**: swap in your images; the agent moves them the way the original does
8. **Edit**: follow the order and lengths in the shot list; the original has 24 shots at 1.6s each; 7 transitions under “Edit”
9. **Subtitles and styled text**: timing and style under “Packaging layer”
10. **Music**: find a track at the same tempo and mood (source: to confirm, about 140 BPM, C major)
11. **Sound effects**: 3; place similar ones from a library at the times under “Sound”
12. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

**2 AI video shots + 11 3D render shots → 4 generation units, 4 MiniMax H3 / H3 Max calls; live action 1 shot → 1 scene, 1 camera setup; code render / screen capture 9 shots → 1 code project (5 parts); still-image move / static frame 1 shot → rebuilt locally**

### Generation units

- **How it is generated**: multi-shot from key frames

| Part | Shots | Time | Length | Prepare |
|---|---|---|---|---|
| G1 | #1 | 0.0–1.3s | generate 4s, trim to 1.3s | reference images |
| G2 | #5, #7, #8, #11 | 3.5–5.2s, 9.3–12.7s, 15.0–15.6s | 5.7s | reference images |
| G3 | #13–#16 | 16.3–20.2s | 3.9s | reference images |
| G4 | #18–#21 | 23.2–29.2s | generate 7s, trim to 6.1s | reference images |

**Why it is split this way**

- Grouping: consecutive shots share a call where they fit, ≤10s per call, ≤4 shots; a long stretch is cut at a scene change first
- Inputs: the model also takes reference video, but key frames are used here: one key frame per shot fixes composition and look, swapped-in things get their own images
- Audio: the model can generate action sound effects and ambience along with the picture

**Frames to make first (13)**

When swapping people or products, or switching to shot-by-shot image-to-video, prepare each shot's first frame as below:

| Shot | Role | How | Reference images | Save as |
|---|---|---|---|---|
| #1 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_001_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot001.png` |
| #5 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_005_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot005.png` |
| #7 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_007_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot007.png` |
| #8 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_008_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot008.png` |
| #11 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_011_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot011.png` |
| #13 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_013_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot013.png` |
| #14 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_014_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot014.png` |
| #15 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_015_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot015.png` |
| #16 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_016_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot016.png` |
| #18 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_018_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot018.png` |
| #19 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_019_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot019.png` |
| #20 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_020_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot020.png` |
| #21 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_021_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot021.png` |

- **#1 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject in the lower middle of the frame. Hold on the PPT tombstone
- **#5 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the lower middle of the frame, camera pan / track. Enter one topic
- **#7 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. full shot, subject in the upper middle of the frame. Follow individual slide builds
- **#8 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject centred in frame. Return to the deck overview
- **#11 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper middle of the frame. Inspect slides 3–4
- **#13 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper middle of the frame. Inspect slides 7–8
- **#14 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper middle of the frame. Inspect slides 9–10
- **#15 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. full shot, subject in the lower right of the frame, camera push-in. Select PPT download
- **#16 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject in the left of the frame. Open the exported deck
- **#18 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper middle of the frame. Expand to nine projects
- **#19 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the left of the frame. Inspect concurrent builds
- **#20 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the left of the frame. Pan across the wall
- **#21 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper left of the frame, camera pull-out. Pull back for the second count

**G1 · shots #1 · 1.3s**

- reference images: source frames of shots #1 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; night / low-light ambient, no dedicated fill, soft light, neutral tones, background slightly soft.
[Shot 1] Hold on the PPT tombstone (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G2 · shots #5, #7, #8, #11 · 5.7s**

- reference images: source frames of shots #5, #7, #8, #11 (subtitles erased)

- these shots are separated by inserts in the cut: generate them together and put the inserts back in the edit

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; night / low-light ambient, no dedicated fill, soft light, neutral tones, background slightly soft.
[Shot 1] Enter one topic (composition: <Picture 1>)
[Shot 2] At 00:01.633, the camera cuts to: Follow individual slide builds (composition: <Picture 2>)
[Shot 3] At 00:03.000, the camera cuts to: Return to the deck overview (composition: <Picture 3>)
[Shot 4] At 00:05.100, the camera cuts to: Inspect slides 3–4 (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G3 · shots #13–#16 · 3.9s**

- reference images: source frames of shots #13, #14, #15, #16 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; night / low-light ambient, no dedicated fill, soft light, neutral tones, background slightly soft.
[Shot 1] Inspect slides 7–8 (composition: <Picture 1>)
[Shot 2] At 00:00.833, the camera cuts to: Inspect slides 9–10 (composition: <Picture 2>)
[Shot 3] At 00:01.500, the camera cuts to: Select PPT download (composition: <Picture 3>)
[Shot 4] At 00:02.767, the camera cuts to: Open the exported deck (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G4 · shots #18–#21 · 6.1s**

- reference images: source frames of shots #18, #19, #20, #21 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; night / low-light ambient, no dedicated fill, soft light, neutral tones, background slightly soft.
[Shot 1] Expand to nine projects (composition: <Picture 1>)
[Shot 2] At 00:02.133, the camera cuts to: Inspect concurrent builds (composition: <Picture 2>)
[Shot 3] At 00:04.100, the camera cuts to: Pan across the wall (composition: <Picture 3>)
[Shot 4] At 00:05.400, the camera cuts to: Pull back for the second count (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**Prompt guides for MiniMax H3 / H3 Max**

- https://huggingface.co/MiniMaxAI/MiniMax-H3/raw/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md
- https://huggingface.co/MiniMaxAI/MiniMax-H3/raw/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md
- https://platform.minimax.io/docs/api-reference/video-generation-v2-create
- https://docs.comfy.org/tutorials/video/minimax/minimax-h3-prompt-guide.md
- https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/SKILL.md
- https://fuser.studio/articles/minimax-h3-prompt-guide
- https://fal.ai/learn/devs/minimax-h3-prompting-guide

### Shooting scenes

Shoot every shot of one scene before moving to the next; within a scene, shoot the wider sizes first and the close-ups last so the lighting is set only once. Leave about 1s of handle at both ends of every take.

**S1**: shots #2 (0.83s on screen); Rush into the cracked stone
- Lighting: soft frontal light (flat light), key light frontal, neutral (about 5000K)
- Setup medium close-up · moving camera (gimbal / handheld pan) · push-in: shots #2, 0.83s on screen, shoot about 2.8s

### Code composition

Have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code as one project, optionally on an HTML video framework such as HyperFrames or Remotion: cuts, transitions and each shot's key frames from "Rhythm and key frames", layout, colours and elements from the scenes below. Text and UI are 100% controllable, changing copy is a data change.

- Part 1: shots #3, #4 (2.1–3.5s)
- Part 2: shots #6 (5.2–9.3s)
- Part 3: shots #9, #10 (12.7–15.0s)
- Part 4: shots #17 (20.2–23.2s); #17 use real screen recordings
- Part 5: shots #22–#24 (29.2–38.6s); #23 use real screen recordings

Remake assets (all in the report folder; hand them over together with the data below to whoever writes the code, or to an LLM):
- `shots/shot_XXX_first.jpg` / `_last.jpg`: first / last frame of each shot at full size, for layout, type size and margins
- `shots/shot_XXX_strip.jpg`: key frames about every 0.5 s, to follow the animation
- `shots/shot_XXX_elements.jpg` and `_el_NN.jpg` / `_st_NN.jpg` / `_ly_NN.jpg`: full-size crop of every element once settled, numbered as in the motion timeline; redraw shapes from them, cut out icons, logos and illustrations that cannot be redrawn
- `packaging/overlays.ass`, `packaging/timeline.json`: timing, position and colour of the text

How to build the pictures (by the measured picture type):
- gradients / colour fields: CSS linear / radial gradients, or a few large circles with filter: blur() drifting slowly; glass cards with backdrop-filter
- vector shapes: SVG shapes + interpolate() / spring() keyframes, positions and timing measured from the frame
- UI / document: HTML / CSS cards and layout matched to the frame (radius, shadow, type sizes), elements enter with spring(); a real UI can be screen-recorded

| Shot | Time | Build | Picture | Camera | Colours | On-screen text |
|---|---|---|---|---|---|---|
| #3 | 2.1–2.6s | gradients / colour fields | Wipe to yellow | push in 11%/s, picture drifts up | ground #fcdf0e · #0b0b0f #2b2412 #4d4316 #dec616 · drawn #0c0a11 #190e03 | — |
| #4 | 2.6–3.5s | gradients / colour fields | Reveal the slide tool | push in 4%/s, picture drifts up | ground #0b0b0f · #f9fbfe #f8dc0e #3c3628 · drawn #fbfbfd #fcde05 #b3b1ab | — |
| #6 | 5.2–9.3s | vector shapes | Assign slides to agents | static | ground #0a0b11 · #151c23 #747981 #2f353f #5a544d · drawn #f6f5f8 #5b6560 #99a6b7 #f2c017 | — |
| #9 | 12.7–14.4s | vector shapes | Show the first speed claim | static | ground #000206 · #343330 #343004 #191915 #fafbfc · drawn #fcfcfd #363113 #f8dd05 | — |
| #10 | 14.4–15.0s | vector shapes | Inspect slides 1–2 | static frame, elements move inside it | ground #0e0d12 · #fbde0a #4b4641 #2e2c26 #ecedef · drawn #fcde03 #f7f5f6 | — |
| #17 | 20.2–23.2s | vector shapes | Edit the title | static | ground #0f1015 · #f1f3f6 #4d4a49 #cac8ca #302e2f · drawn #f4f2f6 #f4dc32 | — |
| #22 | 29.2–30.9s | vector shapes | Show the second speed claim | static | ground #010308 · #353030 #1f211e #25121c #fafbfc · drawn #fbfcfd #2d312b #f8dc05 | — |
| #23 | 30.9–33.1s | UI / document | Show account settings | push in 3%/s, picture drifts left | ground #141e24 · #242736 #0b0b0f #4d4e58 #f7f9fd · drawn #f8f9fb #616165 #9999a0 #f3d90b | — |
| #24 | 33.1–38.6s | vector shapes | Ask for a follow and keyword comment | static | ground #0a060c · #232122 #efd60d #f3f4f6 #bfc0c2 · drawn #fafafb #f8dc05 #a9a59a #544e2c | — |

**Picture scenes** (a new scene whenever what is drawn moves or changes shape as a whole inside a shot. `frames/` holds first / middle / last full-size frames per scene, `scene_XX_layer.png` the drawn layer of the middle frame (background and text removed, alpha by how strongly it stands out), `frames/points/scene_XX.json` samples of that layer, one `x y r g b a` per row with x, y in 0–1. Place particles, trace lines or redraw shapes from these instead of guessing from a description. `track` in `frames/scenes.json` follows the layer's centre and spread over time)

| Scene | Shot | Time | Ground | Background glow | Drawn colours | Pieces | Area (x0 y0 x1 y1) | Motion |
|---|---|---|---|---|---|---|---|---|
| scene_01 | #3 | 2.1–2.6s | #f9ec07 | #2a2710, centre (0.51, 0.49), radius 0.43 | #0c0b0f | 2 | 0.02 0.25 0.98 0.75 | — |
| scene_02 | #4 | 2.6–3.5s | #0c0b10 | #8f9192, centre (0.50, 0.50), radius 0.33 | #f9fcfc #f7eb0c | 27 | 0.09 0.27 0.90 0.62 | zoom in 3%/s, pans (+1.0%, +0.9%)/s |
| scene_03 | #6 | 5.2–7.4s | #0c0b10 | #5f5f53, centre (0.47, 0.14), radius 0.21 | #f4f5f6 #6d6e6a #f0e815 | 70 | 0.07 0.07 0.86 0.65 | near still |
| scene_04 | #6 | 7.4–9.3s | #0c0b10 | #606060, centre (0.52, 0.24), radius 0.28 | #e6eaeb #588183 #e6aa27 | 142 | 0.07 0.07 0.96 0.81 | morphs in from the last scene |
| scene_05 | #10 | 14.4–15.0s | #0c0b10 | #efe208, centre (0.51, 0.74), radius 0.41 | #f6eb0b #f7f7f7 | 102 | 0.04 0.08 0.96 0.89 | zoom out 1%/s, turns anticlockwise 0.6°/s |
| scene_06 | #23 | 30.9–33.1s | #171f22 | #83888c, centre (0.49, 0.77), radius 0.28 | #f7fafa #7d8183 #f1e912 | 260 | 0.07 0.07 0.92 0.91 | zoom in 2%/s |
| scene_07 | #24 | 33.1–34.6s | #050608 | #6a683d, centre (0.31, 0.25), radius 0.31 | #f5f6f5 #29342b #f0e814 | 92 | 0.10 0.10 0.83 0.95 | near still |
| scene_08 | #24 | 34.6–38.6s | #090a0a | #837b1b, centre (0.39, 0.45), radius 0.46 | #f6f7f7 #f3eb0f #5a5f47 | 123 | 0.10 0.10 0.83 0.92 | morphs in from the last scene |

Per-shot motion timeline (measured: positions in % of frame width / height, colours sampled once the element settles; read together with the key-frame strip)

**Motion #3 2.1–2.6s (flash cut: the picture opens bright and settles in 0.1s) · 1 events**

- Ground #fcdf0e; other main colours #0b0b0f #2b2412 #4d4316 #dec616; drawn layer #0c0a11 #190e03
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- [crop L1](shots/shot_003_ly_01.jpg) [crop L2](shots/shot_003_ly_02.jpg) · Continuous layer: 16% of the frame moves through the whole shot (x 0%–100%, y 21%–79%), e.g. drifting gradients, particle flow, breathing glow
1. 2.20–2.27s · middle (x 0%–100%, y 0%–100%) · appears, instant · #fedf00 · [crop](shots/shot_003_el_01.jpg)

**Motion #4 2.6–3.5s · 1 events**

- Ground #0b0b0f; other main colours #f9fbfe #f8dc0e #3c3628; drawn layer #fbfbfd #fcde05 #b3b1ab
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- [crop L1](shots/shot_004_ly_01.jpg) [crop L2](shots/shot_004_ly_02.jpg) · Continuous layer: 7% of the frame moves through the whole shot (x 4%–96%, y 25%–64%), e.g. drifting gradients, particle flow, breathing glow
1. 2.63–3.10s · middle (x 13%–93%, y 35%–61%) · changes, moves rightward, ease-out · #0c0a11 · [crop](shots/shot_004_el_01.jpg)

**Motion #6 5.2–9.3s · 1 events**

- Ground #0a0b11; other main colours #151c23 #747981 #2f353f #5a544d; drawn layer #f6f5f8 #5b6560 #99a6b7 #f2c017
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- [crop L1](shots/shot_006_ly_01.jpg) [crop L2](shots/shot_006_ly_02.jpg) · Continuous layer: 7% of the frame moves through the whole shot (x 2%–98%, y 24%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 6.43–6.70s · bottom (x 11%–89%, y 62%–98%) · changes, moves rightward, ease-out · #0e0c14 · [crop](shots/shot_006_el_01.jpg)

**Motion #9 12.7–14.4s (flash cut: the picture opens bright and settles in 0.0s) · 3 events**

- Ground #000206; other main colours #343330 #343004 #191915 #fafbfc; drawn layer #fcfcfd #363113 #f8dd05
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: shape / text block · x 51%–62%, y 39%–44% · #fefeff · [crop](shots/shot_009_st_01.jpg)
- S2. never moves: shape / text block · x 82%–84%, y 39%–49% · #fefeff · [crop](shots/shot_009_st_02.jpg)
- S3. never moves: shape / text block · x 87%–89%, y 39%–49% · #fefeff · [crop](shots/shot_009_st_03.jpg)
- S4. never moves: shape / text block · x 53%–69%, y 46%–49% · #fefeff · [crop](shots/shot_009_st_04.jpg)
- S5. never moves: shape / text block · x 29%–40%, y 55%–64% · #fefeff · [crop](shots/shot_009_st_05.jpg)
- S6. never moves: shape / text block · x 16%–24%, y 56%–64% · #fefeff · [crop](shots/shot_009_st_06.jpg)
- S7. never moves: shape / text block · x 71%–84%, y 59%–64% · #fefeff · [crop](shots/shot_009_st_07.jpg)
- S8. never moves: shape / text block · x 44%–58%, y 60%–64% · #fefeff · [crop](shots/shot_009_st_08.jpg)
- [crop L1](shots/shot_009_ly_01.jpg) [crop L2](shots/shot_009_ly_02.jpg) · Continuous layer: 21% of the frame moves through the whole shot (x 4%–96%, y 22%–99%), e.g. drifting gradients, particle flow, breathing glow
1. 12.80–12.93s · middle (x 9%–91%, y 29%–85%) · changes, moves upward, instant · #373225 · [crop](shots/shot_009_el_01.jpg)
2. 12.80–12.87s · bottom (x 38%–89%, y 86%–97%) · changes, instant · #383100 · [crop](shots/shot_009_el_02.jpg)
3. 13.93–14.00s · bottom right (x 51%–91%, y 99%–100%) · appears, instant · #2b2408 · [crop](shots/shot_009_el_03.jpg)

**Motion #10 14.4–15.0s · 0 events**

- Ground #0e0d12; other main colours #fbde0a #4b4641 #2e2c26 #ecedef; drawn layer #fcde03 #f7f5f6
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- [crop L1](shots/shot_010_ly_01.jpg) [crop L2](shots/shot_010_ly_02.jpg) · Continuous layer: 6% of the frame moves through the whole shot (x 0%–100%, y 28%–91%), e.g. drifting gradients, particle flow, breathing glow

**Motion #17 20.2–23.2s (wipe in) · 3 events**

- Ground #0f1015; other main colours #f1f3f6 #4d4a49 #cac8ca #302e2f; drawn layer #f4f2f6 #f4dc32
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: shape / text block · x 56%–96%, y 26%–32% · #fdfdff · [crop](shots/shot_017_st_01.jpg)
- S2. never moves: shape / text block · x 47%–51%, y 28%–29% · #fdfdff · [crop](shots/shot_017_st_02.jpg)
- S3. never moves: shape / text block · x 9%–100%, y 35%–45% · #f5f3f8 · [crop](shots/shot_017_st_03.jpg)
- S4. never moves: shape / text block · x 71%–76%, y 51%–57% · #302e33 · [crop](shots/shot_017_st_04.jpg)
- S5. never moves: shape / text block · x 84%–91%, y 51%–57% · #302e33 · [crop](shots/shot_017_st_05.jpg)
- S6. never moves: shape / text block · x 82%–96%, y 60%–68% · #444247 · [crop](shots/shot_017_st_06.jpg)
- S7. never moves: shape / text block · x 71%–78%, y 68%–69% · #f9de4b · [crop](shots/shot_017_st_07.jpg)
- S8. never moves: shape / text block · x 4%–100%, y 78%–91% · #f5f3f8 · [crop](shots/shot_017_st_08.jpg)
- [crop L1](shots/shot_017_ly_01.jpg) [crop L2](shots/shot_017_ly_02.jpg) · Continuous layer: 9% of the frame moves through the whole shot (x 0%–100%, y 21%–97%), e.g. drifting gradients, particle flow, breathing glow
1. 20.23–20.43s · bottom (x 0%–100%, y 90%–98%) · changes, moves leftward, linear · #f5f3f8 · [crop](shots/shot_017_el_01.jpg)
2. 20.63–20.77s · top (x 11%–89%, y 6%–19%) · changes, instant · #6a6311 · [crop](shots/shot_017_el_02.jpg)
3. 21.17–21.23s · middle (x 0%–87%, y 21%–60%) · changes, instant · #4b4950 · [crop](shots/shot_017_el_03.jpg)

**Motion #22 29.2–30.9s (flash cut: the picture opens bright and settles in 0.0s) · 2 events**

- Ground #010308; other main colours #353030 #1f211e #25121c #fafbfc; drawn layer #fbfcfd #2d312b #f8dc05
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: shape / text block · x 40%–47%, y 39%–44% · #fee100 · [crop](shots/shot_022_st_01.jpg)
- S2. never moves: shape / text block · x 60%–67%, y 39%–44% · #fefeff · [crop](shots/shot_022_st_02.jpg)
- S3. never moves: shape / text block · x 78%–89%, y 39%–48% · #fefeff · [crop](shots/shot_022_st_03.jpg)
- S4. never moves: shape / text block · x 20%–29%, y 41%–47% · #fee100 · [crop](shots/shot_022_st_04.jpg)
- S5. never moves: shape / text block · x 33%–49%, y 45%–48% · #fee100 · [crop](shots/shot_022_st_05.jpg)
- S6. never moves: shape / text block · x 20%–27%, y 55%–62% · #fefeff · [crop](shots/shot_022_st_06.jpg)
- S7. never moves: shape / text block · x 29%–40%, y 55%–62% · #fefeff · [crop](shots/shot_022_st_07.jpg)
- S8. never moves: shape / text block · x 44%–58%, y 59%–61% · #fefeff · [crop](shots/shot_022_st_08.jpg)
- [crop L1](shots/shot_022_ly_01.jpg) [crop L2](shots/shot_022_ly_02.jpg) · Continuous layer: 30% of the frame moves through the whole shot (x 0%–98%, y 21%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 29.30–29.37s · middle (x 2%–100%, y 24%–74%) · changes, instant · #332b25 · [crop](shots/shot_022_el_01.jpg)
2. 29.30–29.43s · bottom (x 36%–96%, y 91%–95%) · changes, moves leftward, instant · #353036 · [crop](shots/shot_022_el_02.jpg)

**Motion #23 30.9–33.1s · 3 events**

- Ground #141e24; other main colours #242736 #0b0b0f #4d4e58 #f7f9fd; drawn layer #f8f9fb #616165 #9999a0 #f3d90b
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- [crop L1](shots/shot_023_ly_01.jpg) [crop L2](shots/shot_023_ly_02.jpg) · Continuous layer: 34% of the frame moves through the whole shot (x 0%–100%, y 22%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 33.03–33.10s · middle (x 0%–100%, y 0%–100%) · disappears, instant · #222427 · [crop](shots/shot_023_el_01.jpg)
2. 33.03–33.10s · middle (x 27%–69%, y 39%–43%) · changes, instant · #645860 · [crop](shots/shot_023_el_02.jpg)
3. 33.03–33.10s · bottom (x 40%–69%, y 86%–87%) · appears, instant · #645d71 · [crop](shots/shot_023_el_03.jpg)

**Motion #24 33.1–38.6s · 4 events**

- Ground #0a060c; other main colours #232122 #efd60d #f3f4f6 #bfc0c2; drawn layer #fafafb #f8dc05 #a9a59a #544e2c
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: shape / text block · x 47%–51%, y 10%–12% · #fefcfe · [crop](shots/shot_024_st_01.jpg)
- S2. never moves: shape / text block · x 27%–31%, y 11%–12% · #fcfcfe · [crop](shots/shot_024_st_02.jpg)
- S3. never moves: shape / text block · x 51%–53%, y 25%–30% · #fefeff · [crop](shots/shot_024_st_03.jpg)
- S4. never moves: shape / text block · x 11%–16%, y 26%–27% · #fde100 · [crop](shots/shot_024_st_04.jpg)
- [crop L1](shots/shot_024_ly_01.jpg) [crop L2](shots/shot_024_ly_02.jpg) · Continuous layer: 5% of the frame moves through the whole shot (x 0%–100%, y 0%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 33.67–33.80s · middle left (x 9%–44%, y 34%–41%) · appears, slides rightward, instant · #fdfcfe · [crop](shots/shot_024_el_01.jpg)
2. 34.33–34.53s · middle (x 9%–100%, y 41%–54%) · appears, slides leftward, linear · #fcdf00 · [crop](shots/shot_024_el_02.jpg)
3. 34.93–35.13s · middle (x 9%–82%, y 10%–62%) · changes, moves rightward, linear · #fcfbfe · [crop](shots/shot_024_el_03.jpg)
4. 36.47–36.60s · middle (x 9%–76%, y 20%–77%) · changes, moves rightward, instant · #dad4a1 · [crop](shots/shot_024_el_04.jpg)

### Local rebuild

- #12 still image + pan/zoom 0.7s: one image + the measured zoom / pan parameters, rendered straight from ffmpeg

### Real material in the picture (the original files are needed)

3 shots, 6.0s (16%) contain real material (screen recordings, screenshots, photos, embedded video); a model cannot stand in for them:

- **live footage** (whole frame): shots #2, 0.8s in all
- **screen recording** (whole frame): shots #17, #23, 5.2s in all
