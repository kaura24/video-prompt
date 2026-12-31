# 유통을 모르던 팀장 재현용 프롬프트

원작자의 프롬프트나 사용 툴은 확인되지 않았다. 아래는 [프레임 분석](README.md)을 바탕으로 한 제작안이다. 공통 지시문에 한 행씩 붙여 프리비즈를 만든다. 같은 세트의 렌더를 시작 이미지로 쓰고 각 동작의 끝 자세를 다음 구도에서도 유지한다.

## Common direction

> Vertical 9:16, 24 fps. A miniature 3D office on an uninterrupted deep cobalt blue field. One chunky ivory desk with rounded edges. A small opaque white water bottle with a ribbed screw cap, tapered shoulders, one broad blue band and stacked molded ribs at its base. Two tiny black oval eyes directly above the band. Keep the bottle mouthless and limbless. Express thoughts through eye compression, slight turns and whole-body tilts pivoting at the base. Soft overhead studio light, pale blue bounce, short contact shadows. Keep the desk and bottle dimensions consistent. Allow blank space for lower-center captions. No generated letters, labels, subtitles or watermarks.

## Motion by setup

| rea | Direction |
|---|---|
| 01 | High three-quarter view. Start with the bottle suspended above the desk. Drop it upright, settle with a tiny bounce. Leave the upper left open for a title. |
| 02 | Cut slightly closer on the same axis. Tip the cap sideways, compress both eyes into slits, then turn toward a single white parcel with blue tape on the right. |
| 03 | Widen to show the monitor. Track right along the desk from one bottle to its counterpart. Swap simple white chat bubbles and form shapes on the blue screen. Place three shallow app trays beside the display in sequence. |
| 04 | Cut low to the stack. Start with three trays. Drop more face-up trays from above, one after another, until the tower dwarfs the bottle. Let the bottle lean away in small increments as it watches. |
| 05 | Raise the camera slightly. Straighten the bottle and blink. Darken selected trays in alternating positions from bottom to top. Hold all other trays still. |
| 06 | Widen right. Keep the app tower on the left. Drop chunky taped parcels to the right and into the foreground. Squeeze the bottle between the piles. Narrow and angle the eyes, then duck away from the incoming box. |
| 07–08 | One uninterrupted overhead oblique view. A slim blue notebook lands to the left of the bottle. Swing the cover open about its spine. Follow it with the eyes. Hold both blank pages flat for typesetting. |
| 09a · 33.75–39.25 s | Return to the crowded front view. Pause with downcast eyes. Hop onto the front parcel, pop the cap up and reseat it. Settle upright. |
| 09b · 39.25–44.25 s | Pull back to center. Clear both piles, leaving only the bottle centered on a bare desk. Close the eyes. Foreshorten the bottle to a circular top view while keeping the desk frontal. Flatten the shading, enlarge the white disc, and bring the two desk legs inward under the crossbar. Hold the white silhouette on blue. |

## 합성 순서

1. Blender에서 병 바닥과 뚜껑 피벗을 분리한다. 눈 두 개를 표면에 붙이고 세로 스케일과 각도를 따로 키잉한다. 입 모양은 만들지 않는다.
2. 프로그램은 동일한 트레이 인스턴스에 서로 다른 UI 텍스처를 붙인다. 각 트레이의 도착 높이는 앞 트레이 상면에 맞춘다. 착지 키를 3–5프레임 간격으로 복제한 뒤 회전과 반동만 조금씩 바꾼다. 상자는 크기와 착지 깊이까지 바꾼다.
3. ‘끔’ 다섯 개는 해당 층에 고정하고 크게 나타났다가 작아지게 한다. 수첩 문구는 양쪽 페이지에 따로 합성한다. 제목과 [자막](captions.ko.srt)은 화면 좌표에 고정하고 자막 진입에 약 4프레임의 페이드를 준다.
4. [엔딩 기준 프레임](logo.jpg)에 맞춰 병과 책상을 별도 패스로 렌더한다. F1008의 병 윗면에 벡터 원을 맞춘다. F1012부터 상판·다리를 흰 사각형으로 교체하고 원의 크기와 다리 간격을 조정한다. 마지막에 워드마크와 계정을 조판한다.
