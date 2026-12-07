# director-kyum-ocean-foundation — 한국해양재단 브랜딩필름

- **Source:** https://www.threads.com/@director_kyum/post/Dgns987Cn9A
- **Author:** 귬감독 STUDIO KYUM (@director_kyum), posted 2026-12-06 12:25
- **Caption:** "이번에 AI로 한국해양재단 브랜딩필름 작업했습니다😄 후반부에 굉장히 복잡한 트랜지션이 있는데도, 씨댄스 2.5는 참 잘 따라주네요 Draft 모드여도 1080이랑 큰 차이 없이도 잘 뽑는 것 같다는 느낌이..?!"
- **Video:** 1280×720, 29.97fps, 30.96s, 16:9 (letterboxed inside the frame)
- **Analysis:** rea-video 0.1.0, deterministic decompose + frame review by eye (VLM off), then `apply-review` and one `correct`. See `VIDEO.md` and `report.html`.
- **Verdict:** 11 shots. **AI video 10 shots (95% of duration), code render 1 shot (5%, the end card). No live action, no 3D render.**
  - The author states the whole film was made with **Seedance 2.5, Draft mode**. The end card itself carries the line "*해당 광고는 생성형 AI를 활용하여 제작되었습니다" (this ad was produced with generative AI).
  - The tool's pixel-only calls disagreed on 3 shots and were corrected by eye: shot 3 (code render → AI video, near-still talking head), shot 8 (3D render → AI video, dark underwater grade), shot 10 (3D render → AI video, flat painterly sea).

## What it says

Six people answer one question — "Q. 바다에 바라는 것이 있나요?" (What do you wish from the sea?) — each in a surreal ocean-themed room. Then a young girl's interview morphs without a cut into a sailboat, a group standing on its deck, and an underwater scene. It ends on a sailboat on a glittering sea and the Korea Ocean Foundation logo.

## Structure

| Part | Time | What happens |
| --- | --- | --- |
| Interviews | 0.0–11.4s | Six answers, hard cuts: diver in a laundry room, woman in a wood hall, man at a porthole desk, young man with a flag on deck, woman in a shell-education room, young man with a camera on a beach |
| Long take (morph) | 11.4–19.1s | One continuous AI morph, no hard cut: girl interview → sailboat → group on deck → blurred underwater with sun rays |
| Underwater | 19.1–21.8s | Two scuba divers collecting into a net |
| Girl at the shell table | 21.8–26.5s | The same girl, magnifying glass, shell displays |
| Seascape + end card | 26.5–31.0s | Sailboat on a glittering sea, pull-out; white end card with the foundation logo |

## How to remake it

- **Interviews (shots 1–6):** one AI clip each, first-frame image-to-video. Fix the person and the pastel set in the first frame, keep the camera static, one short spoken answer. Composite the "Q. 바다에 바라는 것이 있나요?" graphic and the subtitle in the edit.
- **The long take (shot 7):** the hard part. Generate it as one multi-shot AI call with first/last frames, or as separate clips joined with morph transitions. Do not try to cut it into hard-cut shots — the original has no cut inside 11.4–19.1s.
- **Underwater + seascape (shots 8, 10):** single AI clips, slow push-in / pull-out. Dark teal grade for the divers, bright sun glitter for the seascape.
- **End card (shot 11):** rebuild in code (HTML / Remotion). White field, centred logo, small disclosure line. Do not generate it.
- **Voice:** interview answers as separate TTS / voice-over, mixed in the edit — do not bake speech into the video model.
- **Letterbox:** the picture sits inside black bars (about y12%–y88% of the 720p frame). Keep the bars in the edit.

See `prompts.md` for the shot-by-shot generation prompts.
