---
videomd: 1
part: remake
tokens: 5797
---

## Remake plan

### Step by step

This is a tabletop / unboxing / product. Do the steps in this order; the detail for each is in the matching subsection below. 27% of the time is a AI story short; its steps are included.

1. **Write the content**: one picture of your own for each of the 33 shots in the shot list
2. **Collect material**: the real material in the picture (live footage) needs the original files, listed under “What to prepare”
3. **Fill in the prompts**: this run had no image reading, so the shot descriptions in the units are empty; have the agent read the shots first
4. **Generate**: 7 calls (23 s), several shots each. Each shot gets one source frame for composition (subtitles erased, in `remake/refs/`), the swapped-in people, animals and products get reference images, and the prompt lists the shots in order
5. **Adapt the prompts to your model**: each unit's draft is already laid out in MiniMax H3 / H3 Max's shot, tag and audio format; refine it against the model's prompt guide before generating, or have the agent rewrite it against the guide
6. **Shoot**: 6 scenes, shoot each scene in one go; mostly medium close-up; light: three-quarter key + fill (standard set-up) — key from the front-side of the subject, fill light or bounce board on the other side lifting the shadows, key: LED + softbox from 45° high on one side of the desk; grade: natural (close to the original colours) (setups under “Shoot”)
7. **Motion graphics**: have the agent make an editable first version and change the text and pictures on top of it rather than starting from scratch; the first version is only a start, where it differs from the original is under “Code build”
8. **Stills with moves**: swap in your images; the agent moves them the way the original does
9. **Edit**: follow the order and lengths in the shot list; the original has 33 shots at 1.8s each; 4 transitions under “Edit”
10. **Subtitles and styled text**: timing and style under “Packaging layer”
11. **Music**: find a track at the same tempo and mood (source: to confirm, about 178 BPM, F major)
12. **Sound effects**: 25; place similar ones from a library at the times under “Sound”
13. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

**8 AI video shots + 2 3D render shots → 7 generation units, 7 MiniMax H3 / H3 Max calls; live action 18 shots → 6 scenes, 7 camera setups; code render / screen capture 3 shots → 1 code project (3 parts); still-image move / static frame 2 shots → rebuilt locally**

### Generation units

- **How it is generated**: multi-shot from key frames

| Part | Shots | Time | Length | Prepare |
|---|---|---|---|---|
| G1 | #2–#4 | 1.5–4.5s | generate 4s, trim to 3.0s | reference images |
| G2 | #7 | 9.0–12.5s | generate 4s, trim to 3.5s | reference images |
| G3 | #11 | 17.5–19.5s | generate 4s, trim to 2.0s | reference images |
| G4 | #15 | 26.0–27.5s | generate 4s, trim to 1.5s | reference images |
| G5 | #19 | 33.0–34.5s | generate 4s, trim to 1.5s | reference images |
| G6 | #29, #31 | 44.0–49.0s, 50.5–52.5s | 7.0s | reference images |
| G7 | #32 | 52.5–56.5s | 4.0s | reference images |

**Why it is split this way**

- Grouping: consecutive shots share a call where they fit, ≤10s per call, ≤4 shots; a long stretch is cut at a scene change first
- Inputs: the model also takes reference video, but key frames are used here: one key frame per shot fixes composition and look, swapped-in things get their own images
- Audio: the model can generate action sound effects and ambience along with the picture
- Packaging: the sticker on the generated shots is post-production packaging: keep it out of the prompts (erased from source references) and lay it back on from the packaging timeline after generation

**Frames to make first (10)**

When swapping people or products, or switching to shot-by-shot image-to-video, prepare each shot's first frame as below:

| Shot | Role | How | Reference images | Save as |
|---|---|---|---|---|
| #2 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_002_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot002.png` |
| #3 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_003_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot003.png` |
| #4 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_004_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot004.png` |
| #7 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_007_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot007.png` |
| #11 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_011_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot011.png` |
| #15 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_015_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot015.png` |
| #19 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_019_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot019.png` |
| #29 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_029_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot029.png` |
| #31 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_031_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot031.png` |
| #32 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_032_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot032.png` |

- **#2 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium shot, subject in the lower middle of the frame, camera pan / track
- **#3 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium close-up, subject in the lower middle of the frame, camera push-in
- **#4 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium shot, subject centred in frame, camera push-in
- **#7 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium close-up, subject centred in frame
- **#11 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium close-up, subject in the left of the frame, camera push-in
- **#15 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium close-up, subject centred in frame, camera push-in
- **#19 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium shot, subject in the upper left of the frame, camera pull-out
- **#29 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium close-up, subject centred in frame, camera pull-out
- **#31 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium close-up, subject in the left of the frame
- **#32 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium close-up, subject in the left of the frame, camera push-in

**G1 · shots #2–#4 · 3.0s**

- reference images: source frames of shots #2, #3, #4 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, cool tones, background clearly blurred.
[Shot 1] (no description: write one in the image review) (composition: <Picture 1>)
[Shot 2] At 00:00.917, the camera cuts to: (no description: write one in the image review) (composition: <Picture 2>)
[Shot 3] At 00:01.500, the camera cuts to: (no description: write one in the image review) (composition: <Picture 3>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G2 · shots #7 · 3.5s**

- reference images: source frames of shots #7 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, cool tones, background clearly blurred.
[Shot 1] (no description: write one in the image review) (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G3 · shots #11 · 2.0s**

- reference images: source frames of shots #11 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, cool tones, background clearly blurred.
[Shot 1] (no description: write one in the image review) (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G4 · shots #15 · 1.5s**

- reference images: source frames of shots #15 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, cool tones, background clearly blurred.
[Shot 1] (no description: write one in the image review) (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G5 · shots #19 · 1.5s**

- reference images: source frames of shots #19 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, cool tones, background clearly blurred.
[Shot 1] (no description: write one in the image review) (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G6 · shots #29, #31 · 7.0s**

- reference images: source frames of shots #29, #31 (subtitles erased)

- these shots are separated by inserts in the cut: generate them together and put the inserts back in the edit

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, cool tones, background clearly blurred.
[Shot 1] (no description: write one in the image review) (composition: <Picture 1>)
[Shot 2] At 00:05.000, the camera cuts to: (no description: write one in the image review) (composition: <Picture 2>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G7 · shots #32 · 4.0s**

- reference images: source frames of shots #32 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, cool tones, background clearly blurred.
[Shot 1] (no description: write one in the image review) (composition: <Picture 1>)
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

**S1**: shots #5 (2.0s on screen)
- Lighting: three-quarter key + fill (standard set-up), key light frame left, three-quarter front, cool (daylight / cool-white LED)
- Setup medium close-up · moving camera (gimbal / handheld pan) · pull-out: shots #5, 2.0s on screen, shoot about 4.0s

**S2**: shots #6, #8, #13, #16–#18, #20, #22, #23, #25–#28 (19.04s on screen)
- Lighting: three-quarter key + fill (standard set-up), key light frame left, three-quarter front, cool (daylight / cool-white LED)
- Setup medium shot · moving camera (gimbal / handheld pan) · pan / track/pull-out/push-in: shots #6, #8, #17, #20, #23, #26, #27, 9.0s on screen, shoot about 23.0s
- Setup medium close-up · moving camera (gimbal / handheld pan) · pan / track/pull-out/push-in: shots #13, #16, #18, #22, #25, #28, 10.04s on screen, shoot about 22.0s

**S3**: shots #9 (1.5s on screen)
- Lighting: backlit / background brighter than subject, key light frontal, cool (daylight / cool-white LED)
- Setup medium close-up · moving camera (gimbal / handheld pan) · push-in: shots #9, 1.5s on screen, shoot about 3.5s

**S4**: shots #10 (2.0s on screen)
- Lighting: three-quarter key + fill (standard set-up), key light frame right, three-quarter front, neutral (about 5000K)
- Setup medium close-up · moving camera (gimbal / handheld pan) · push-in: shots #10, 2.0s on screen, shoot about 4.0s

**S5**: shots #21 (1.5s on screen)
- Lighting: soft frontal light (flat light), key light frontal, cool (daylight / cool-white LED)
- Setup medium shot · moving camera (gimbal / handheld pan) · pan / track: shots #21, 1.5s on screen, shoot about 3.5s

**S6**: shots #24 (0.5s on screen)
- Lighting: three-quarter key + fill (standard set-up), key light frame left, three-quarter front, cool (daylight / cool-white LED)
- Setup medium shot · moving camera (gimbal / handheld pan) · push-in: shots #24, 0.5s on screen, shoot about 2.5s

### Code composition

Have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code as one project, optionally on an HTML video framework such as HyperFrames or Remotion: cuts, transitions and each shot's key frames from "Rhythm and key frames", layout, colours and elements from the scenes below. Text and UI are 100% controllable, changing copy is a data change.

- Part 1: shots #12 (19.5–23.0s)
- Part 2: shots #14 (25.1–26.0s)
- Part 3: shots #33 (56.5–60.0s)

Remake assets (all in the report folder; hand them over together with the data below to whoever writes the code, or to an LLM):
- `shots/shot_XXX_first.jpg` / `_last.jpg`: first / last frame of each shot at full size, for layout, type size and margins
- `shots/shot_XXX_strip.jpg`: key frames about every 0.5 s, to follow the animation
- `shots/shot_XXX_elements.jpg` and `_el_NN.jpg` / `_st_NN.jpg` / `_ly_NN.jpg`: full-size crop of every element once settled, numbered as in the motion timeline; redraw shapes from them, cut out icons, logos and illustrations that cannot be redrawn
- `packaging/overlays.ass`, `packaging/timeline.json`: timing, position and colour of the text

How to build the pictures (by the measured picture type):
- vector shapes: SVG shapes + interpolate() / spring() keyframes, positions and timing measured from the frame
- particles / point cloud: Three.js particle system (points sampled on the target shape, morph between shapes, bloom), rendered frame by frame with @remotion/three
- line art / dots: SVG paths drawn on with stroke-dashoffset, or Canvas flow lines from a noise field / dots placed on a target shape; match stroke width, colour and density from the frame

Particle shots: what shape the particles form in each shot and how it moves decides whether the remake works; chapter cards, labels and counters go in an HTML layer on top. Build shot by shot from the table below, not one shared background.

| Shot | Time | Build | Picture | Camera | Colours | On-screen text |
|---|---|---|---|---|---|---|
| #12 | 19.5–23.0s | vector shapes | (to fill from the images: what the elements form and how they move) | static | ground #002e44 · #003950 #004560 #00516b #9fbec5 · drawn #87b1bc #bbcdd2 #6498a8 #386a7d | — |
| #14 | 25.1–26.0s | particles / point cloud | (to fill from the images: what the elements form and how they move) | push in 26%/s, picture drifts left | ground #0b0a0c · #191618 #242226 #343133 #494242 · drawn #4e4848 #766a65 #a59489 #e2d0be | — |
| #33 | 56.5–60.0s | line art / dots | (to fill from the images: what the elements form and how they move) | static | ground #e5edf5 · #d1d9e1 · drawn #7c8a85 #afb9b3 #414146 #db6252 | — |

**Picture scenes** (a new scene whenever what is drawn moves or changes shape as a whole inside a shot. `frames/` holds first / middle / last full-size frames per scene, `scene_XX_layer.png` the drawn layer of the middle frame (background and text removed, alpha by how strongly it stands out), `frames/points/scene_XX.json` samples of that layer, one `x y r g b a` per row with x, y in 0–1. Place particles, trace lines or redraw shapes from these instead of guessing from a description. `track` in `frames/scenes.json` follows the layer's centre and spread over time)

| Scene | Shot | Time | Ground | Background glow | Drawn colours | Pieces | Area (x0 y0 x1 y1) | Motion |
|---|---|---|---|---|---|---|---|---|
| scene_01 | #12 | 19.5–23.0s | #053a47 | #9ac0c2, centre (0.51, 0.35), radius 0.17 | #86b3b7 #c3d5d5 #477a85 | 107 | 0.11 0.07 0.87 0.91 | near still |
| scene_02 | #14 | 25.1–26.0s | #151615 | #6b5c50, centre (0.47, 0.68), radius 0.14 | #524d4b #887c73 #d3c5b6 | 282 | 0.20 0.06 0.94 0.97 | zoom in 20%/s, pans (-1.0%, +2.3%)/s, points wander |
| scene_03 | #33 | 56.5–60.0s | #e7f0f5 | #cdd6d6, centre (0.50, 0.49), radius 0.10 | #acaea0 #687868 #452e34 | 33 | 0.38 0.39 0.62 0.64 | near still |

Per-shot motion timeline (measured: positions in % of frame width / height, colours sampled once the element settles; read together with the key-frame strip)

**Motion #12 19.5–23.0s · 3 events**

- Ground #002e44; other main colours #003950 #004560 #00516b #9fbec5; drawn layer #87b1bc #bbcdd2 #6498a8 #386a7d
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: shape / text block · x 0%–13%, y 0%–20% · #215470 · [crop](shots/shot_012_st_01.jpg)
- S2. never moves: shape / text block · x 0%–6%, y 15%–33% · #144a65 · [crop](shots/shot_012_st_02.jpg)
- S3. never moves: shape / text block · x 51%–56%, y 24%–28% · #7dadb9 · [crop](shots/shot_012_st_03.jpg)
- S4. never moves: shape / text block · x 24%–29%, y 62%–72% · #246a81 · [crop](shots/shot_012_st_04.jpg)
- S5. never moves: shape / text block · x 33%–42%, y 84%–96% · #5f9dac · [crop](shots/shot_012_st_05.jpg)
- S6. never moves: shape / text block · x 80%–98%, y 87%–92% · #4b6575 · [crop](shots/shot_012_st_06.jpg)
- [crop L1](shots/shot_012_ly_01.jpg) [crop L2](shots/shot_012_ly_02.jpg) · Continuous layer: 4% of the frame moves through the whole shot (x 38%–62%, y 8%–60%), e.g. drifting gradients, particle flow, breathing glow
1. 19.70–21.37s · bottom (x 42%–55%, y 88%–96%) · changes, ease-in-out · #003c54 · [crop](shots/shot_012_el_01.jpg)
2. 20.03–21.30s · middle (x 38%–64%, y 4%–64%) · changes, moves downward, ease-in-out · #a5c1c7 · [crop](shots/shot_012_el_02.jpg)
3. 20.83–20.97s · middle left (x 9%–31%, y 32%–52%) · changes, instant · #426e81 · [crop](shots/shot_012_el_03.jpg)

**Motion #14 25.1–26.0s (dissolve in) · 0 events**

- Ground #0b0a0c; other main colours #191618 #242226 #343133 #494242; drawn layer #4e4848 #766a65 #a59489 #e2d0be
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- [crop L1](shots/shot_014_ly_01.jpg) [crop L2](shots/shot_014_ly_02.jpg) · Continuous layer: 25% of the frame moves through the whole shot (x 13%–100%, y 0%–100%), e.g. drifting gradients, particle flow, breathing glow

**Motion #33 56.5–60.0s (blur in) · 2 events**

- Ground #e5edf5; other main colours #d1d9e1; drawn layer #7c8a85 #afb9b3 #414146 #db6252
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

1. 56.63–57.17s · middle (x 42%–60%, y 36%–48%) · appears, slides leftward, ease-in-out · #abb193 · [crop](shots/shot_033_el_01.jpg)
2. 57.57–57.90s · middle (x 36%–64%, y 52%–64%) · appears, ease-in-out · #a4abb3 · [crop](shots/shot_033_el_02.jpg)

### Local rebuild

- #1 still image + pan/zoom 1.5s; #30 still image + pan/zoom 1.5s: one image + the measured zoom / pan parameters, rendered straight from ffmpeg

### Real material in the picture (the original files are needed)

18 shots, 26.54s (44%) contain real material (screen recordings, screenshots, photos, embedded video); a model cannot stand in for them:

- **live footage (whether it is filmed at all, and own footage or a film / drama clip, confirm by looking)** (whole frame): shots #5, #6, #8–#10, #13, #16–#18, #20–#28, 26.5s in all
