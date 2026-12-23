# How this video was made: video.mp4

**How it was made**: Mixed production: code / template render 89% + 3D render 11%

- 1:00 · square 1:1 · 13 shots, 4.6s each on average
- Confidence 64%, based on: tool measurements
- ⚠️ **No image model has looked at the picture yet**: live action / AI / 3D / code render come from pixel statistics only and are often wrong across the board after platform transcoding. Turn on a VLM or have an agent review the shots before remaking from this report
- ⚠️ 10 points are uncertain, see “Open questions”

![storyboard](storyboard.jpg)

# Part one · Breakdown: how this video is built

## Production pipeline at a glance

| Stage | What this video uses | Remake approach |
|---|---|---|
| **Base picture** | code / template render 10 shots (89%), 3D render 3 shots (11%) | AI in 1 generation; screen recording / motion graphics in code |
| **Packaging** | Stickers / GIFs: animated sticker / GIF ×2; 2 persistent layers (unchanged across cuts: lay each on once for its span, not per shot): animated sticker / GIF 25.3–31.1s, animated sticker / GIF 25.3–31.1s | export `packaging/timeline.json` for timeline alignment |
| **Sound** | voice（TTS voice-over）, music (185 BPM, to confirm), 7 sound effects | voice: TTS voice-over; music: find a track with the same tempo and mood; effects: add from a library at the listed times |

## Content and structure

- The whole video's content was not analysed this time (needs AI image reading); subtitle text is under “Packaging layer”

- No narrative line this time (what each shot is doing in the story needs AI image reading); the “Picture” column of the shot list is a start

## Shot list

| # | Frame | Time | Picture | Camera | Made with |
|---|---|---|---|---|---|
| 1 | ![#1](shots/shot_001_first.jpg) | 0:00.0 · 2.2s | — | smooth move | 3D render |
| 2 | ![#2](shots/shot_002_first.jpg) | 0:02.2 · 2.4s | — | smooth move | 3D render |
| 3 | ![#3](shots/shot_003_first.jpg) | 0:04.6 · 2.0s | — | smooth move | 3D render |
| 4 | ![#4](shots/shot_004_first.jpg) | 0:06.6 · 3.7s | — | smooth move | code / template render |
| 5 | ![#5](shots/shot_005_first.jpg) | 0:10.2 · 0.5s | — | smooth move | code / template render |
| 6 | ![#6](shots/shot_006_first.jpg) | 0:10.7 · 2.2s | — | smooth move | code / template render |
| 7 | ![#7](shots/shot_007_first.jpg) | 0:12.9 · 7.8s | — | smooth move | code / template render |
| 8 | ![#8](shots/shot_008_first.jpg) | 0:20.7 · 4.4s | — | static | code / template render |
| 9 | ![#9](shots/shot_009_first.jpg) | 0:25.2 · 3.0s | — | smooth move | code / template render |
| 10 | ![#10](shots/shot_010_first.jpg) | 0:28.1 · 3.0s | — | smooth move | code / template render |
| 11 | ![#11](shots/shot_011_first.jpg) | 0:31.2 · 13.0s | — | smooth move | code / template render |
| 12 | ![#12](shots/shot_012_first.jpg) | 0:44.2 · 2.6s | — | smooth move | code / template render |
| 13 | ![#13](shots/shot_013_first.jpg) | 0:46.7 · 13.3s | — | static (subject moves) | code / template render |

## Cast, scenes and props

- No cast extracted this time (needs AI image reading)

## Packaging layer (subtitles / styled text / stickers / sound-effect hits)

- Stickers / GIFs: animated sticker / GIF ×2
- 2 persistent layers (unchanged across cuts: lay each on once for its span, not per shot): animated sticker / GIF 25.3–31.1s, animated sticker / GIF 25.3–31.1s

**Stickers / GIFs / picture-in-picture**

| Time | Kind | Position | Motion | Confidence | Crop |
|---|---|---|---|---|---|
| 25.30–31.10s | animated sticker / GIF | x25% y45% w10% h10% | animated | medium (unchanged across a cut) | ![sticker_01](packaging/sticker_01.jpg) |
| 25.30–31.10s | animated sticker / GIF | x65% y45% w10% h10% | animated | medium (unchanged across a cut) | ![sticker_02](packaging/sticker_02.jpg) |
- 3 more things that pop up in the picture were not counted as stickers (elements appear on their own in 3D / animation / layout shots)

- Remake: find matching stickers and GIFs in an asset library

## Sound

**Voice**

- Source: TTS voice-over
- Remake: TTS voice-over: CapCut text-to-speech or another TTS tool, with a similar voice and pace

**Music**

- Tempo: 185 BPM; F major; ending: ends_with_video
- Source: to confirm
- Remake: The original track leans stock library music: search a library by BPM / mood / key for a similar track, or generate a royalty-free track in a similar style with AI

**Sound effects** (7)

| Time | Listen | Type | Description | On screen |
|---|---|---|---|---|
| 6.35s | [listen](sfx/sfx_01.wav) | whoosh | — | — |
| 7.04s | [listen](sfx/sfx_02.wav) | ding | — | — |
| 33.89s | [listen](sfx/sfx_03.wav) | whoosh | static sticker / image appears | — |
| 38.51s | [listen](sfx/sfx_04.wav) | whoosh | — | — |
| 47.51s | [listen](sfx/sfx_05.wav) | ding | — | — |
| 48.30s | [listen](sfx/sfx_06.wav) | ding | — | — |
| 55.81s | [listen](sfx/sfx_07.wav) | ding | animated sticker / GIF disappears | — |

- Remake: take a similar effect from your editor's library and place it at that time

<details class="ref"><summary>Sound measurements and evidence</summary>

![audio](audio.png)

- Loudness -16.2 dBFS, peak -2.7 dBFS
- sound runs across cuts, laid in post as one bed (background changes 6.1dB at cuts vs 6.1dB within shots)
- Voice on 33% of the duration, pitch about 167.0Hz
- Voice source: TTS voice-over (TTS voice-over 64%, human recording 27%, native dialogue from the AI video model 9%)
  - Voice and background sound run across cuts: the voice-over was laid on separately in post (TTS or a human voice-over)
- tempo may also be 92.3/369.1 BPM; music on 78% of the duration (0.5–59.41s); section changes at 21.5s, 26.5s, 31.5s, 35.5s, 55.5s; 8% of cuts land on a beat (chance: about 34%)
- Music source: to confirm (stock library music 52%, AI-generated music 30%, well-known song 17%)
  - The music is a bed under the picture: in a regular video the bed usually comes from a stock library (prior)
  - The voice is speech / narration, not singing (sustained-pitch ratio 0.28): a regular "voice-over + music bed" video
  - Music and video end together: edited to length or custom-made (either source possible, weak evidence)
  - Nothing about this track beyond the format prior and weak cues like the ending (no source heard, no platform music tag): source to confirm; an AI-generated bed cannot be told from a library bed here
  - How to confirm: Check the music tag on the original Douyin / Xiaohongshu / TikTok post: a song title → existing track; "original sound - @creator" → uploaded by the creator (for music videos, usually an AI song)
  - How to confirm: Run it through Shazam / ACRCloud or another song-ID service: a hit means an existing song
- Effects source: added in post from an SFX library / editor (added in post from an SFX library / editor 57%, generated with the picture by the video model (native audio) 29%, location sound 14%)
  - Cartoon SFX in 3D / animated videos are also often procedurally synthesised or added from a library (e.g. the capsule-cinema plush recipe synthesises them)

</details>

## Open questions

- The VLM did not run (No VLM; live action / AI / 3D are told apart from pixel statistics only, so confidence is limited. An agent that can see images: run rea-video review, look at each shot and merge with apply-review; otherwise configure a VLM: set GEMINI_API_KEY to use Gemini directly; for another multimodal model (GPT-4o, Doubao, Qwen-VL...), set REA_VLM_BASE_URL, REA_VLM_API_KEY and REA_VLM_MODEL. Then rerun with --vlm): live action / AI / 3D is decided by signal forensics alone; configure a multimodal model and rerun with --vlm, or have an agent review the frames
- Shot #1 (0.0–2.2s): 3D render at only 55% confidence, runner-up code / template render
- Shot #2 (2.2–4.6s): 3D render at only 48% confidence, runner-up code / template render
- Shot #3 (4.6–6.6s): 3D render at only 57% confidence, runner-up code / template render
- Shot #4 (6.6–10.2s): code / template render at only 52% confidence, runner-up 3D render
- Shot #10 (28.1–31.2s): code / template render at only 52% confidence, runner-up 3D render
- Shot #12 (44.2–46.7s): code / template render at only 56% confidence, runner-up 3D render
- Shot #13 (46.7–60.0s): code / template render at only 52% confidence, runner-up 3D render
- No AI listened to the soundtrack: real voice versus TTS is inferred from the waveform; the effects were picked off the mix where the sound jumps, so plosives and drum hits can be counted too. Play the stems and each effect under “Sound” to check
- music source to confirm: most likely stock library music (52%); how to check is under “Sound”

# Part two · Remake plan

Planned for **MiniMax H3 / H3 Max**: ≤15 s per call, several shots per call, takes reference video (3 clips, ≤15 s in all), ≤9 reference images, first / last frame, native sound. Name another model and the split, lengths and prompts are redone for it.

## Remake it yourself: do it in this order

Copy the method and the rhythm, not the pictures: keep what each part does and fill it with your own content and material.

This is a motion-graphics explainer. Do the steps in this order; the detail for each is in the matching subsection below.

1. **Write the content**: one picture of your own for each of the 13 shots in the shot list
2. **Voice**: the original is TTS voice-over; record it yourself or use TTS
3. **Motion graphics**: have the agent make an editable first version and change the text and pictures on top of it rather than starting from scratch; the first version is only a start, where it differs from the original is under “Code build”
4. **Subtitles and styled text**: timing and style under “Packaging layer”
5. **Music**: find a track at the same tempo and mood (source: to confirm, about 185 BPM, F major)
6. **Sound effects**: 7; place similar ones from a library at the times under “Sound”
7. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

### AI generation

**1 generation, 7 s in total**

> ⚠️ G1: the prompts are the tool's drafts, already in MiniMax H3 / H3 Max's layout. Check them against the model's conventions and good prompts for similar shots, then put the finals into `remake/prompts.json` and have the agent check the format.

- **How it is generated**: multi-shot from key frames

| Part | Shots | Time | Length | Prepare |
|---|---|---|---|---|
| G1 | #1–#3 | 0.0–6.6s | 6.6s | reference images |

<details class="ref"><summary>Why it is split this way</summary>

- Grouping: consecutive shots share a call where they fit, ≤10s per call, ≤4 shots; a long stretch is cut at a scene change first
- Inputs: the model also takes reference video, but key frames are used here: one key frame per shot fixes composition and look, swapped-in things get their own images
- Audio: the model can generate action sound effects and ambience along with the picture; voice-over is better done as separate TTS and mixed in, so copy and timing stay editable

</details>

<details><summary>Frames to make first (3)</summary>

When swapping people or products, or switching to shot-by-shot image-to-video, prepare each shot's first frame as below:

| Shot | Role | How | Reference images | Save as |
|---|---|---|---|---|
| #1 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_001_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot001.png` |
| #2 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_002_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot002.png` |
| #3 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_003_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot003.png` |

- **#1 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Square 1:1. medium shot, subject centred in frame, camera pull-out
- **#2 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Square 1:1. medium shot, subject centred in frame, camera pan / track
- **#3 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Square 1:1. medium close-up, subject in the left of the frame, camera push-in

</details>

<details><summary>G1 · shots #1–#3 · 6.6s</summary>

- reference images: source frames of shots #1, #2, #3 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Square 1:1; night / low-light ambient, no dedicated fill, soft light, cool tones, background clearly blurred.
[Shot 1] (no description: write one in the image review) (composition: <Picture 1>)
[Shot 2] At 00:02.200, the camera cuts to: (no description: write one in the image review) (composition: <Picture 2>)
[Shot 3] At 00:04.600, the camera cuts to: (no description: write one in the image review) (composition: <Picture 3>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>Prompt guides for MiniMax H3 / H3 Max</summary>

- https://huggingface.co/MiniMaxAI/MiniMax-H3/raw/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md
- https://huggingface.co/MiniMaxAI/MiniMax-H3/raw/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md
- https://platform.minimax.io/docs/api-reference/video-generation-v2-create
- https://docs.comfy.org/tutorials/video/minimax/minimax-h3-prompt-guide.md
- https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/SKILL.md
- https://fuser.studio/articles/minimax-h3-prompt-guide
- https://fal.ai/learn/devs/minimax-h3-prompting-guide

</details>

### Code build

Have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code as one project, optionally on an HTML video framework such as HyperFrames or Remotion: cuts, transitions and each shot's key frames from "Rhythm and key frames", layout, colours and elements from the scenes below. Text and UI are 100% controllable, changing copy is a data change.

- Part 1: shots #4–#13 (6.6–60.0s)

Remake assets (all in the report folder; hand them over together with the data below to whoever writes the code, or to an LLM):
- `shots/shot_XXX_first.jpg` / `_last.jpg`: first / last frame of each shot at full size, for layout, type size and margins
- `shots/shot_XXX_strip.jpg`: key frames about every 0.5 s, to follow the animation
- `shots/shot_XXX_elements.jpg` and `_el_NN.jpg` / `_st_NN.jpg` / `_ly_NN.jpg`: full-size crop of every element once settled, numbered as in the motion timeline; redraw shapes from them, cut out icons, logos and illustrations that cannot be redrawn
- `packaging/overlays.ass`, `packaging/timeline.json`: timing, position and colour of the text

How to build the pictures (by the measured picture type):
- gradients / colour fields: CSS linear / radial gradients, or a few large circles with filter: blur() drifting slowly; glass cards with backdrop-filter
- procedural colour field: GLSL fragment shader (fractal / noise / plasma) via Three.js ShaderMaterial or a WebGL canvas, time passed as a uniform each frame
- line art / dots: SVG paths drawn on with stroke-dashoffset, or Canvas flow lines from a noise field / dots placed on a target shape; match stroke width, colour and density from the frame
- UI / document: HTML / CSS cards and layout matched to the frame (radius, shadow, type sizes), elements enter with spring(); a real UI can be screen-recorded

| Shot | Time | Build | Picture | Camera | Colours | On-screen text |
|---|---|---|---|---|---|---|
| #4 | 6.6–10.2s | gradients / colour fields | (to fill from the images: what the elements form and how they move) | push in 23%/s, picture drifts left | ground #484c2f · #365453 #1a424a #0a2734 #3d402c · drawn #448387 #8b924f #2c5762 #5f6548 | — |
| #5 | 10.2–10.7s | procedural colour field | (to fill from the images: what the elements form and how they move) | pull out 18%/s, picture drifts right | ground #4c9c91 · #447e61 #3b6e4f #468c74 #489686 · drawn #aad0c0 #b4ddd6 #95bfad #81ae9a | — |
| #6 | 10.7–12.9s | gradients / colour fields | (to fill from the images: what the elements form and how they move) | push in 5%/s, picture drifts left | ground #6aaa98 · #4f987f #57a08b #4b8f72 #4d7f61 #488767 · drawn #d2dfd8 #e5f7f1 #bee2da #aec9bd | — |
| #7 | 12.9–20.7s | line art / dots | (to fill from the images: what the elements form and how they move) | picture drifts up | ground #f3f1f1 · #020002 #0d0c10 · drawn #030203 #abb8bb #6f878b #3a3f43 | — |
| #8 | 20.7–25.2s | gradients / colour fields | (to fill from the images: what the elements form and how they move) | static | ground #6fa08e · #74aa97 #81b3a2 #91bcaf #e7f0ec · drawn #ccdfd8 #58947c #e9f1ed #4a705c | — |
| #9 | 25.2–28.1s | UI / document | (to fill from the images: what the elements form and how they move) | pull out 12%/s, picture drifts right | ground #f1f0ee · #e9ebeb #e4e6e3 #fbfcfd #060306 · drawn #040204 #333236 #6a6a6f | — |
| #10 | 28.1–31.2s | gradients / colour fields | (to fill from the images: what the elements form and how they move) | push in 3%/s, picture drifts up | ground #cee2df · #bfd9d3 #bbcec6 #b0c5ba #a5b8ab · drawn #eef3f2 #4b6f55 #639581 | — |
| #11 | 31.2–44.2s | line art / dots | (to fill from the images: what the elements form and how they move) | push in 2%/s | ground #f3f1f1 · #000005 · drawn #bdbab7 #050505 #858865 #2d92ca | — |
| #12 | 44.2–46.7s | gradients / colour fields | (to fill from the images: what the elements form and how they move) | pull out 16%/s, picture drifts down, rotates | ground #7fbcb2 · #69ad9d #5d9e88 #558a6f #4b775b · drawn #fbfdfc #eff2ee #e5fcf5 #cbe9e3 | — |
| #13 | 46.7–60.0s | UI / document | (to fill from the images: what the elements form and how they move) | static frame, elements move inside it | ground #f3f1f1 · #030406 #d5d3d3 #bab8b8 #999697 · drawn #060505 #4b694e #aeaf90 #2d86c7 | — |

**Picture scenes** (a new scene whenever what is drawn moves or changes shape as a whole inside a shot. `frames/` holds first / middle / last full-size frames per scene, `scene_XX_layer.png` the drawn layer of the middle frame (background and text removed, alpha by how strongly it stands out), `frames/points/scene_XX.json` samples of that layer, one `x y r g b a` per row with x, y in 0–1. Place particles, trace lines or redraw shapes from these instead of guessing from a description. `track` in `frames/scenes.json` follows the layer's centre and spread over time)

| Scene | Shot | Time | Ground | Background glow | Drawn colours | Pieces | Area (x0 y0 x1 y1) | Motion |
|---|---|---|---|---|---|---|---|---|
| scene_01 | #4 | 6.6–10.2s | #020202 | #778451, centre (0.51, 0.56), radius 0.14 | #859558 #498f7f #455f54 | 17 | 0.36 0.15 0.64 0.85 | zoom out 2%/s, turns anticlockwise 1.6°/s, pans (+0.7%, +1.0%)/s |
| scene_02 | #5 | 10.2–10.7s | #498669 | #395e3d, centre (0.35, 0.55), radius 0.38 | #b8e3d2 #a7d3bb #8cbca1 | 6 | 0.40 0.47 0.66 0.53 | — |
| scene_03 | #6 | 10.7–12.9s | #8ab49a | #4c8159, centre (0.64, 0.59), radius 0.37 | #f2fef5 #dff5e7 #c9e8d8 | 16 | 0.28 0.48 0.70 0.52 | zoom in 12%/s, pans (-2.2%, +0.1%)/s |
| scene_04 | #7 | 12.9–15.2s | #f4f3ef | #c3c3c2, centre (0.89, 0.50), radius 0.06 | #0a090c #9db6b8 #505558 | 26 | 0.15 0.47 0.91 0.53 | zoom out 4%/s, pans (-2.7%, -0.6%)/s |
| scene_05 | #7 | 15.2–18.9s | #f4f3ef | — | #212222 #b1b2b2 #5e605f | 5 | 0.44 0.41 0.56 0.43 | morphs in from the last scene, zoom out 5%/s, turns clockwise 0.6°/s, pans (-0.4%, -4.8%)/s |
| scene_06 | #7 | 18.9–20.7s | #f4f3ef | #4c4c4c, centre (0.50, 0.51), radius 0.19 | #020202 #18191a | 14 | 0.31 0.35 0.70 0.67 | morphs in from the last scene, zoom in 3%/s, turns clockwise 0.9°/s, pans (-0.4%, -15.7%)/s |
| scene_07 | #8 | 20.7–25.2s | #8bc1a8 | #436f4a, centre (0.58, 0.82), radius 0.28 | #cde4d7 #589873 #3c514a | 59 | 0.15 0.41 0.85 0.60 | pans (-0.2%, -0.8%)/s |
| scene_08 | #9 | 25.2–28.1s | #f4f3ef | #797876, centre (0.49, 0.52), radius 0.18 | #030303 | 12 | 0.10 0.47 0.90 0.57 | zoom out 5%/s, pans (-0.2%, -6.0%)/s |
| scene_09 | #10 | 28.1–31.2s | #96c2ab | #436947, centre (0.76, 0.81), radius 0.26 | #ebf5ef #3b573e #587d5e | 41 | 0.28 0.21 0.76 0.86 | zoom in 2%/s, pans (-0.1%, -2.1%)/s |
| scene_10 | #11 | 31.2–34.4s | #f4f3ef | #abd0d0, centre (0.72, 0.55), radius 0.10 | #c0c28f #379cc3 #5b7e33 | 29 | 0.10 0.23 0.89 0.80 | zoom in 2%/s, turns anticlockwise 5.4°/s, pans (+0.9%, +0.6%)/s |
| scene_11 | #11 | 34.4–36.4s | #f4f3ef | — | #c7c6c2 #d4d3cf #cecdc9 | 3 | 0.50 0.02 0.52 0.98 | morphs in from the last scene, zoom in 31%/s, pans (-0.9%, -1.5%)/s |
| scene_12 | #11 | 36.4–39.4s | #f4f3ef | #e5e5e4, centre (0.29, 0.47), radius 0.13 | #b6b5b7 #7d7c7f #272629 | 92 | 0.15 0.42 0.79 0.57 | morphs in from the last scene, pans (+0.0%, -4.0%)/s |
| scene_13 | #11 | 39.4–41.9s | #f4f3ef | #ebebeb, centre (0.49, 0.47), radius 0.15 | #bfbebf #918f90 #5f5d5f | 62 | 0.15 0.33 0.83 0.67 | morphs in from the last scene, zoom out 1%/s, pans (+2.4%, -0.3%)/s |
| scene_14 | #11 | 41.9–44.2s | #f4f3ef | #717170, centre (0.50, 0.49), radius 0.13 | #020202 | 8 | 0.39 0.39 0.60 0.61 | morphs in from the last scene, zoom out 18%/s |
| scene_15 | #12 | 44.2–46.7s | #82bfa3 | #3b6841, centre (0.71, 0.74), radius 0.34 | #fbfefb #ecf8f0 #ceefe2 | 8 | 0.27 0.27 0.67 0.68 | zoom out 19%/s, turns anticlockwise 19.8°/s, pans (-1.1%, +3.1%)/s, points wander |
| scene_16 | #13 | 46.7–50.2s | #eef2ed | #e1e8e0, centre (0.68, 0.17), radius 0.15 | #c3c5bf #a9aca8 #939291 | 3 | 0.37 0.40 0.63 0.60 | zoom in 10%/s |
| scene_17 | #13 | 50.2–53.2s | #f4f3ef | #418d8d, centre (0.48, 0.50), radius 0.24 | #349dda #3d8076 #82a95d | 16 | 0.24 0.25 0.71 0.76 | morphs in from the last scene, zoom out 6%/s, pans (+0.6%, -0.4%)/s, points wander |
| scene_18 | #13 | 53.2–60.0s | #f4f3ef | #bfbebb, centre (0.52, 0.47), radius 0.13 | #060504 #8a8986 #403f3d | 8 | 0.33 0.43 0.77 0.51 | morphs in from the last scene, zoom out 15%/s, pans (+1.5%, -0.0%)/s |

Per-shot motion timeline (measured: positions in % of frame width / height, colours sampled once the element settles; read together with the key-frame strip)

<details class="ref"><summary>Motion #4 6.6–10.2s (wipe in) · 5 events</summary>

![#4 6.6–10.2s (wipe in)](shots/shot_004_strip.jpg)

- Ground #484c2f; other main colours #365453 #1a424a #0a2734 #3d402c; drawn layer #448387 #8b924f #2c5762 #5f6548
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#4 6.6–10.2s (wipe in)](shots/shot_004_elements.jpg)

- [crop L1](shots/shot_004_ly_01.jpg) [crop L2](shots/shot_004_ly_02.jpg) · Continuous layer: 61% of the frame moves through the whole shot (x 0%–100%, y 0%–93%), e.g. drifting gradients, particle flow, breathing glow
1. 9.10–10.17s · bottom (x 4%–100%, y 73%–100%) · appears, slides rightward, ease-in-out · #152621 · [crop](shots/shot_004_el_01.jpg)
2. 9.37–10.17s · top (x 16%–93%, y 0%–29%) · disappears, moves leftward, ease-in-out · #14150f · [crop](shots/shot_004_el_02.jpg)
3. 9.57–10.17s · top left (x 0%–13%, y 0%–38%) · appears, slides downward, linear · #1c312b · [crop](shots/shot_004_el_03.jpg)
4. 9.83–10.17s · bottom left (x 0%–18%, y 71%–100%) · changes, moves downward, ease-in-out · #122527 · [crop](shots/shot_004_el_04.jpg)
5. 10.17–10.23s · top right (x 76%–100%, y 0%–33%) · changes, instant · #17261d · [crop](shots/shot_004_el_05.jpg)

</details>

<details class="ref"><summary>Motion #5 10.2–10.7s (dissolve in) · 0 events</summary>

![#5 10.2–10.7s (dissolve in)](shots/shot_005_strip.jpg)

- Ground #4c9c91; other main colours #447e61 #3b6e4f #468c74 #489686; drawn layer #aad0c0 #b4ddd6 #95bfad #81ae9a
- Continuous layer: 1% of the frame moves through the whole shot (x 20%–62%, y 4%–56%), e.g. drifting gradients, particle flow, breathing glow

</details>

<details class="ref"><summary>Motion #6 10.7–12.9s (dissolve in) · 1 events</summary>

![#6 10.7–12.9s (dissolve in)](shots/shot_006_strip.jpg)

- Ground #6aaa98; other main colours #4f987f #57a08b #4b8f72 #4d7f61 #488767; drawn layer #d2dfd8 #e5f7f1 #bee2da #aec9bd
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#6 10.7–12.9s (dissolve in)](shots/shot_006_elements.jpg)

- [crop L1](shots/shot_006_ly_01.jpg) [crop L2](shots/shot_006_ly_02.jpg) · Continuous layer: 91% of the frame moves through the whole shot (x 0%–100%, y 0%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 12.20–12.87s · middle right (x 44%–100%, y 40%–93%) · changes, moves rightward, ease-in · #7ba48c · [crop](shots/shot_006_el_01.jpg)

</details>

<details class="ref"><summary>Motion #7 12.9–20.7s (zoom in) · 5 events</summary>

![#7 12.9–20.7s (zoom in)](shots/shot_007_strip.jpg)

- Ground #f3f1f1; other main colours #020002 #0d0c10; drawn layer #030203 #abb8bb #6f878b #3a3f43
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#7 12.9–20.7s (zoom in)](shots/shot_007_elements.jpg)

- [crop L1](shots/shot_007_ly_01.jpg) [crop L2](shots/shot_007_ly_02.jpg) · Continuous layer: 10% of the frame moves through the whole shot (x 9%–91%, y 31%–58%), e.g. drifting gradients, particle flow, breathing glow
1. 13.00–13.13s · middle (x 0%–100%, y 0%–100%) · disappears, instant · #b6cdc2 · [crop](shots/shot_007_el_01.jpg)
2. 13.60–14.07s · middle (x 0%–100%, y 42%–55%) · changes, moves leftward, ease-in-out · #fefcff · [crop](shots/shot_007_el_02.jpg)
3. 16.47–16.60s · middle (x 7%–93%, y 27%–56%) · disappears, moves downward, instant · #fefcff · [crop](shots/shot_007_el_03.jpg)
4. 17.13–17.67s · middle (x 0%–100%, y 56%–78%) · appears, slides upward, ease-out · #fefcff · [crop](shots/shot_007_el_04.jpg)
5. 18.40–20.67s · top (x 9%–91%, y 0%–56%) · appears, unfolds downward (draw-on / grow / wipe), ease-in · #b1aead · [crop](shots/shot_007_el_05.jpg)

</details>

<details class="ref"><summary>Motion #8 20.7–25.2s (wipe in) · 3 events</summary>

![#8 20.7–25.2s (wipe in)](shots/shot_008_strip.jpg)

- Ground #6fa08e; other main colours #74aa97 #81b3a2 #91bcaf #e7f0ec; drawn layer #ccdfd8 #58947c #e9f1ed #4a705c
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#8 20.7–25.2s (wipe in)](shots/shot_008_elements.jpg)

- [crop L1](shots/shot_008_ly_01.jpg) [crop L2](shots/shot_008_ly_02.jpg) · Continuous layer: 92% of the frame moves through the whole shot (x 0%–100%, y 0%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 20.80–21.07s · middle right (x 73%–84%, y 53%–56%) · disappears, moves rightward, ease-out · #73947a · [crop](shots/shot_008_el_01.jpg)
2. 24.60–25.07s · middle (x 62%–71%, y 51%–56%) · appears, linear · #e8ebec · [crop](shots/shot_008_el_02.jpg)
3. 24.87–25.07s · middle (x 13%–84%, y 27%–56%) · changes, moves rightward, ease-in · #95b8a9 · [crop](shots/shot_008_el_03.jpg)

</details>

<details class="ref"><summary>Motion #9 25.2–28.1s (dissolve in) · 2 events</summary>

![#9 25.2–28.1s (dissolve in)](shots/shot_009_strip.jpg)

- Ground #f1f0ee; other main colours #e9ebeb #e4e6e3 #fbfcfd #060306; drawn layer #040204 #333236 #6a6a6f
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#9 25.2–28.1s (dissolve in)](shots/shot_009_elements.jpg)

- [crop L1](shots/shot_009_ly_01.jpg) [crop L2](shots/shot_009_ly_02.jpg) · Continuous layer: 8% of the frame moves through the whole shot (x 7%–93%, y 18%–60%), e.g. drifting gradients, particle flow, breathing glow
1. 25.70–26.17s · middle (x 0%–100%, y 0%–100%) · appears, unfolds upward (draw-on / grow / wipe), ease-in-out · #f5f2f1 · [crop](shots/shot_009_el_01.jpg)
2. 27.03–28.10s · middle (x 0%–100%, y 0%–96%) · disappears, moves leftward, ease-in · #f5f2f1 · [crop](shots/shot_009_el_02.jpg)

</details>

<details class="ref"><summary>Motion #10 28.1–31.2s (blur in) · 1 events</summary>

![#10 28.1–31.2s (blur in)](shots/shot_010_strip.jpg)

- Ground #cee2df; other main colours #bfd9d3 #bbcec6 #b0c5ba #a5b8ab; drawn layer #eef3f2 #4b6f55 #639581
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#10 28.1–31.2s (blur in)](shots/shot_010_elements.jpg)

- [crop L1](shots/shot_010_ly_01.jpg) [crop L2](shots/shot_010_ly_02.jpg) · Continuous layer: 98% of the frame moves through the whole shot (x 0%–100%, y 0%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 30.73–31.07s · top left (x 4%–24%, y 20%–40%) · disappears, moves leftward, ease-in-out · #96c4bb · [crop](shots/shot_010_el_01.jpg)

</details>

<details class="ref"><summary>Motion #11 31.2–44.2s (fade in) · 2 events</summary>

![#11 31.2–44.2s (fade in)](shots/shot_011_strip.jpg)

- Ground #f3f1f1; other main colours #000005; drawn layer #bdbab7 #050505 #858865 #2d92ca
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#11 31.2–44.2s (fade in)](shots/shot_011_elements.jpg)

1. 42.70–44.10s · middle (x 38%–62%, y 38%–62%) · disappears, moves upward, linear · #020003 · [crop](shots/shot_011_el_01.jpg)
2. 43.50–44.10s · middle (x 0%–100%, y 0%–100%) · disappears, moves rightward, ease-in · #f5f2f1 · [crop](shots/shot_011_el_02.jpg)

</details>

<details class="ref"><summary>Motion #12 44.2–46.7s (blur in) · 1 events</summary>

![#12 44.2–46.7s (blur in)](shots/shot_012_strip.jpg)

- Ground #7fbcb2; other main colours #69ad9d #5d9e88 #558a6f #4b775b; drawn layer #fbfdfc #eff2ee #e5fcf5 #cbe9e3
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#12 44.2–46.7s (blur in)](shots/shot_012_elements.jpg)

- [crop L1](shots/shot_012_ly_01.jpg) [crop L2](shots/shot_012_ly_02.jpg) · Continuous layer: 95% of the frame moves through the whole shot (x 0%–100%, y 0%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 46.37–46.70s · middle left (x 11%–38%, y 29%–47%) · changes, moves leftward, ease-in · #9cc5ba · [crop](shots/shot_012_el_01.jpg)

</details>

<details class="ref"><summary>Motion #13 46.7–60.0s (wipe in) · 3 events</summary>

![#13 46.7–60.0s (wipe in)](shots/shot_013_strip.jpg)

- Ground #f3f1f1; other main colours #030406 #d5d3d3 #bab8b8 #999697; drawn layer #060505 #4b694e #aeaf90 #2d86c7
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#13 46.7–60.0s (wipe in)](shots/shot_013_elements.jpg)

- Continuous layer: 2% of the frame moves through the whole shot (x 36%–64%, y 42%–55%), e.g. drifting gradients, particle flow, breathing glow
1. 46.80–46.87s · middle (x 31%–69%, y 0%–100%) · disappears, instant · #b3cdc1 · [crop](shots/shot_013_el_01.jpg)
2. 50.33–51.93s · middle (x 33%–69%, y 0%–100%) · appears, slides downward, ease-in · #e3ebe7 · [crop](shots/shot_013_el_02.jpg)
3. 56.53–58.07s · middle (x 16%–84%, y 42%–87%) · appears, unfolds downward (draw-on / grow / wipe), linear · #4e4b4c · [crop](shots/shot_013_el_03.jpg)

</details>

### Edit

- Cut in the order and lengths of the shot list
- Rhythm: 4.6s per shot; transitions blur transition×2, cut×1, dissolve×3, fade×1, wipe×4, zoom transition×1

**Transitions**

| Time | Into shot | Transition |
|---|---|---|
| 4.5–4.7s | #3 | wipe, opening from the centre, 0.1s |
| 6.5–6.6s | #4 | wipe, 0.1s |
| 10.2–10.3s | #5 | dissolve, 0.1s |
| 10.6–10.9s | #6 | dissolve, 0.3s |
| 12.6–13.2s | #7 | zoom transition, 0.5s |
| 20.6–20.8s | #8 | wipe, opening from the centre, 0.2s |
| 25.0–25.3s | #9 | dissolve, 0.3s |
| 27.9–28.3s | #10 | blur transition, 0.5s |
| 30.6–31.7s | #11 | fade, through white, 1.1s |
| 44.0–44.4s | #12 | blur transition, 0.4s |
| 46.5–46.9s | #13 | wipe, 0.4s |

## Appendix

### Shot by shot

Each shot has two parts: what is visible on screen, and how the tools infer it was made (with the basis); remake prompts last. Folded by default.

<details class="ref"><summary>#1 00:00.000–00:02.200 · 3D render</summary>

![shot_001](shots/shot_001.jpg)

**Visible on screen** (check against the frames)
- Framing / light: medium shot; centred; camera pull-out; key light frame right, three-quarter front; medium-soft; cool tone

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 55%, code / template render 24%, AI-generated video 14% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 85% flat colour blocks, 95% of pixels use only 2 colours, 11% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.43) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#2 00:02.200–00:04.600 · 3D render</summary>

![shot_002](shots/shot_002.jpg)

**Visible on screen** (check against the frames)
- Framing / light: medium shot; centred; camera pan / track; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); cool tone

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 48%, code / template render 31%, AI-generated video 14% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 77% flat colour blocks, 95% of pixels use only 7 colours, 10% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 6 frames, correlation 0.12) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#3 00:04.600–00:06.567 · 3D render + code / editor overlays (static graphics)</summary>

![shot_003](shots/shot_003.jpg)

**Visible on screen** (check against the frames)
- Framing / light: medium close-up; left of centre; camera push-in; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); cool tone

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 57%, code / template render 34%, screen recording / screenshot 3% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 65% flat colour blocks, 95% of pixels use only 22 colours, 51% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.46) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#4 00:06.567–00:10.233 · code / template render</summary>

![shot_004](shots/shot_004.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 52%, 3D render 27%, AI-generated video 15% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is smooth colour gradients with almost no material texture (4% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 78% flat colour blocks, 95% of pixels use only 23 colours, 17% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 6 frames, correlation 0.00) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#5 00:10.233–00:10.733 · code / template render</summary>

![shot_005](shots/shot_005.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 78%, 3D render 15%, screen recording / screenshot 1% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is procedural rainbow colour fields (fractal / shader) with almost no material texture (1% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 66% flat colour blocks, 95% of pixels use only 15 colours, 36% axis-aligned edges

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#6 00:10.733–00:12.933 · code / template render</summary>

![shot_006](shots/shot_006.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 72%, 3D render 19%, AI-generated video 3% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is large saturated colour fields with almost no material texture (1% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 37% flat colour blocks, 95% of pixels use only 35 colours, 36% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.41) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#7 00:12.933–00:20.733 · code / template render</summary>

![shot_007](shots/shot_007.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 80%, AI-generated video 7%, 3D render 5% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - On a light ground the dark part is almost all thin lines / dots (only 25% shade gently): line art, generative strokes or dot graphics, not a shaded photo or 3D surface
  - Rendered texture: 90% flat colour blocks, 95% of pixels use only 1 colours, 24% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.24) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI
  - Nearly colourless frame (saturation 0.02) with only 1 colours: a flat UI / document picture, not a shaded 3D render

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#8 00:20.733–00:25.167 · code / template render</summary>

![shot_008](shots/shot_008.jpg)

**Visible on screen** (check against the frames)
- Motion beats within the shot: 22.67s

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 69%, 3D render 18%, AI-generated video 6% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is smooth colour gradients with almost no material texture (3% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 22% flat colour blocks, 95% of pixels use only 46 colours, 47% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.69) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#9 00:25.167–00:28.133 · code / template render + code / editor overlays (animated sticker / GIF)</summary>

![shot_009](shots/shot_009.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 65%, 3D render 25%, screen recording / screenshot 4% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 88% flat colour blocks, 95% of pixels use only 2 colours, 47% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.20) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI
  - Nearly colourless frame (saturation 0.03) with only 2 colours: a flat UI / document picture, not a shaded 3D render

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#10 00:28.133–00:31.167 · code / template render + code / editor overlays (animated sticker / GIF)</summary>

![shot_010](shots/shot_010.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 52%, 3D render 33%, AI-generated video 8% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is smooth colour gradients with almost no material texture (5% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 26% flat colour blocks, 95% of pixels use only 47 colours, 62% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.39) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#11 00:31.167–00:44.167 · code / template render</summary>

![shot_011](shots/shot_011.jpg)

**Visible on screen** (check against the frames)
- Motion beats within the shot: 41.27s

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 76%, AI-generated video 11%, 3D render 6% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - On a light ground the dark part is almost all thin lines / dots (only 34% shade gently): line art, generative strokes or dot graphics, not a shaded photo or 3D surface
  - Rendered texture: 91% flat colour blocks, 95% of pixels use only 1 colours, 20% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.26) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI
  - Nearly colourless frame (saturation 0.02) with only 1 colours: a flat UI / document picture, not a shaded 3D render

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#12 00:44.167–00:46.733 · code / template render</summary>

![shot_012](shots/shot_012.jpg)

**Visible on screen** (check against the frames)
- No image description (no VLM or agent image review in this run)

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 56%, 3D render 25%, AI-generated video 10% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is large saturated colour fields with almost no material texture (8% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 23% flat colour blocks, 95% of pixels use only 42 colours, 27% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 4 frames, correlation 0.63) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#13 00:46.733–01:00.000 · code / template render</summary>

![shot_013](shots/shot_013.jpg)

**Visible on screen** (check against the frames)
- Motion beats within the shot: 50.10s, 53.50s

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 52%, 3D render 22%, AI-generated video 15% (deterministic)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 89% flat colour blocks, 95% of pixels use only 4 colours, 24% axis-aligned edges
  - Nearly colourless frame (saturation 0.03) with only 4 colours: a flat UI / document picture, not a shaded 3D render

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
