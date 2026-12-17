# changil-gyeonggi-intro — 일자리정책 발전 프로그램 강의 인트로

- **Source:** https://www.threads.com/@changil.k/post/Dg-RW35EWSH
- **Author:** HRKIM (@changil.k), posted 2026-12-15
- **Caption:** 경기도 · 고용노동부 경기지방고용노동청 · 경기지역인적자원개발위원회 · 경기도일자리재단 '일자리정책 발전 프로그램' 강의 인트로
- **Video:** 1280×720, 24fps, 94.0s, 16:9
- **Analysis:** rea-video 0.1.0, deterministic decompose + frame review, VLM off. See `VIDEO.md` and `report.html`.
- **Verdict:** 24 shots. The end card states it outright: "이 영상의 장면·나레이션·음악은 생성형 AI로 제작했습니다" (scenes, narration and music made with generative AI).
  - AI-generated video: 23 shots (86.6s)
  - Code / template render: 1 shot (the end card)
  - Mix by duration: AI video 92%, code render 8%
  - Frame review corrected the detector: shots 1, 2, 15–19 read as still-image pan/zoom and shots 4, 13 as 3D render, but they are AI aerials / AI interiors with slow camera moves, same grade and map overlay as the rest.

## What it says

A dawn tour of Gyeonggi-do workplaces — river and lake towns, factories, semiconductor and logistics halls, the port, Pangyo, industrial complexes — each shot tagged with a small province map in the lower-left, the municipality highlighted, city and place named. The camera keeps rising: city lights, sunrise horizon, Earth from orbit, then the title card: "AI 확산에 따른 노동 구조 개편과 대응방안" (labor-structure change and responses as AI spreads), Gyeonggi-do logo.

## How to remake it

- **One AI clip per place, one slow move:** aerial push-in / drift for towns, a single human action for workplaces (walk the aisle, hold the controller, turn the wrench). Dawn/dusk grade throughout — blue hour into sunrise — is what glues 20 different places into one film.
- **Map overlay in code, not in generation:** province outline + highlighted municipality + city/place label, lower-left, composited in the edit and swapped per shot. It fades out as the camera leaves the ground (shot 21).
- **The rise (shots 21–23):** one long pull-up from a night lake town through city-light particles to the sunrise horizon, then orbit. Generate as a chained zoom-out, not three unrelated clips.
- **End card in code:** title, logo, AI-disclosure line on off-white. Never generate the logo or Korean title.
- **Audio:** AI narration (male-leaning TTS-style voice) + AI music bed ~178 BPM (89 BPM half-time reading also possible), per the end-card disclosure.

See `prompts.md` for the shot-by-shot generation prompts.
