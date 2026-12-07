# changil-intro — 중부지방국세청 인트로 영상

- **Source:** https://www.threads.com/@changil.k/post/DgmM0zREc9N
- **Author:** HRKIM (@changil.k), posted 2026-12-05 22:24
- **Caption:** "강의를 시작하자마자 큰 박수를 받았던 중부지방국세청 인트로 영상 공개."
- **Video:** 1280×720, 30fps, 156.5s, 16:9
- **Views:** 6.4k, likes 72 (at time of analysis, 2026-12-06)
- **Analysis:** rea-video 0.1.0, deterministic decompose + frame review, VLM off. See `VIDEO.md` and `report.html`.
- **Verdict:** 38 shots. No shot can be positively assigned to live-action capture.
  - AI reconstruction: 16 shots
  - Motion graphics / compositing: 14 shots
  - 3D render (probable): 8 shots
  - Mix by duration: code/template render 53%, AI video 34%, 3D render 13%

## What it says

From historical tax collection through computerization to AI-assisted services, the film returns to the people using those services.

## How to remake it

- **3D shots (gates, ports, offices, paper stacks):** build simple 3D sets, reuse roof/window modules, keep the camera mostly fixed.
- **AI shots (people doing one action):** one short AI clip per action — sack handoff, coin threading, document exchange, typing. Keep the camera fixed and the action to a single movement.
- **Map / card / tunnel shots:** rebuild in code (HyperFrames / Remotion). Split terrain, nodes and routes into separate layers so the same map can be reused from the 1997 national network to the final regional map.
- **Years, numbers, logos, monitor UI:** composite in the edit, do not generate them.
- **Audio:** voice + music ~132.5 BPM (leaning stock library, to confirm) + sound effects on text/sticker pops.

See `prompts.md` for the shot-by-shot generation prompts.
