# wonderstory-jagae-newyear — 디지털 자개 아트 2027 새해 축전

- **Source:** https://www.threads.com/@wonderstory_art/post/DhKinMBEYNM (공유 링크 https://www.threads.com/share/D_GRLU_86)
- **Author:** wonderstory_art | 디지털 자개 아트 (@wonderstory_art), posted 2026-12-20
- **Caption:** 새해 자개 축전 — 저장해 두었다가 가족·친구들에게 보내라는 2027 Happy New Year 인사
- **Video:** Threads 본문은 텍스트 + 인스타 릴스 링크 프리뷰(https://www.instagram.com/reel/DhC5cw-t_G8/). 릴스 영상 1080×1920, 약 20.5fps, 11.7s, 9:16
- **Analysis:** rea-video 0.1.0, deterministic decompose + frame review, VLM off. See `VIDEO.md` and `report.html`.
- **Verdict:** 1 shot, no cuts. A single static mother-of-pearl (자개) illustration animated in place.
  - AI-generated / digital illustration animation: 1 shot (100% by duration; detector 45% AI video, frame review agrees — no live-action element)
  - Mix by duration: AI video / motion graphics 100%

## What it shows

검은 배경 위에 자개로 만든 한국 풍경 한 장면이 고정돼 있다. 보라·은빛 자개 지붕의 한옥, 소나무, 분홍 모란, 자개 강물, 멀리 남산타워와 구름, 왼쪽 위 자개 보름달. 시간이 지나며 달이 사라지고 불꽃이 하나둘 터지다가, 약 4초쯤 금빛 자개 질감의 "2027"과 필기체 "Happy New Year"가 나타나고, 이후 불꽃이 점점 화려해지며 끝까지 이어진다. 카메라는 움직이지 않고, 반짝이는 자개 질감과 불꽃·글자 등장만으로 영상이 진행된다.

## How to remake it

- **One keyframe first:** 자개 일러스트 한 장을 먼저 완성해 고정한다. 인물·카메라 이동이 없으므로 키프레임 일관성이 전부다.
- **Animate in layers, not one generation:** 배경 일러스트는 정지, 불꽃은 파티클/오버레이, "2027 Happy New Year" 글자는 편집에서 페이드·글로우로 등장. 한 번에 생성하면 글자와 자개 무늬가 뭉개진다.
- **Sparkle pass:** 자개 표면의 무지개빛 반짝임을 약하게 흔들어 살아 있게 한다. 과하면 싸구려가 된다.
- **Audio:** 원본은 약 103 BPM, A minor 추정의 스톡풍 배경음악 + 시작부 딩 효과음. 국악 악기(가야금·해금·대금) 중심의 세련된 연주곡으로 교체하면 자개·한옥 그림과 더 맞는다.

See `prompts.md` for the generation prompts.
