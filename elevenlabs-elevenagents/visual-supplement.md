# visual supplement — elevenlabs-elevenagents

자동 리포트는 앞 3샷(0.0–6.6초)을 3D render로 분류했지만, 실제로는 전부 코드/모션그래픽 렌더다. 실사도, 본격 3D 장면도 없다.

## 실제 구조

- 검은 배경에 그라데이션 오브(구체)와 궤도 링이 도는 오프닝. 오브는 3D 모델이라기보다 그라데이션·블러로 만든 2D 모션그래픽에 가깝다.
- UI 카드가 작게 떴다가 사라지고, 초록 그라데이션 배경으로 전환되며 "Eleven Agents" 로고 타이틀이 뜬다.
- 밝은 배경에서 워크플로 다이어그램(Start → Sales / Order support / FAQ subagent)이 그려진다.
- 채팅 말풍선으로 상담 예시가 지나간다. 예: "I've processed your refund. The funds will arrive in 3–5 business days."
- 채널 아이콘(전화·메일·메시지 등), Variant A/B 분기선과 오브, 가드레일 토글 카드(Financial advice / Refund eligibility / Medical advice guardrail)가 차례로 등장한다.
- 지구본 와이어프레임 + 자물쇠, 클라우드 자물쇠 아이콘으로 보안·프라이버시를 보여준다.
- 마지막은 오브가 궤도를 그리며 모이고 "Eleven Agents — Intelligent, empathetic customer experiences" 엔드카드로 끝난다.

## 색·톤

검정 → 초록 그라데이션 → 밝은 오프화이트로 밝아지는 흐름. 오브의 파랑·초록·노랑 그라데이션이 전 구간을 잇는 시각 모티프다. 글자는 검정 산세리프, UI 카드는 흰색 라운드 카드로 통일돼 있다.

## 재현 포인트

- 샷 전환보다 한 화면 안에서 요소가 그려지고 모이는 연속 모션이 핵심이다. rea-video의 13샷은 큰 배경 전환 기준이라, 실제 체감 컷은 그보다 많다.
- 오브 + 궤도 링 + 얇은 연결선이 브랜드 모티프. 이걸 고정하고 UI 카드만 갈아 끼우면 같은 결이 나온다.
- 음악 BPM 184.6은 자동 추정이라 확정값으로 쓰지 말 것. 보이스오버 + 배경음악 구조다.
