# PELTA.dome 상세 화면 (ISMA3SC003M9)

**Nov. 25, 2026**

AI 에이전트가 24시간 위협을 탐지·분석·대응하고, 위험한 조치는 사람에게 먼저 묻는 자율형 보안관제센터을 소개하는 화면입니다.
에이쓰리시큐리티 「One Cycle Dev. Framework」 화면의 **05 운영 감시** 단계 카드에서 「자세히 보기」로 연결됩니다.

- Live: https://wdlab1958.github.io/PELTA.dome-Webpage/
- One Cycle Dev. Framework: https://wdlab1958.github.io/a3sc/ ([저장소](https://github.com/wdlab1958/a3sc))
- 연동 대상 사이트: https://www.a3sc.co.kr/a3sc/ISMA3SC003M4.do (AI 플랫폼)

## 화면 구성

AI·보안 전문가가 아닌 독자도 읽을 수 있게, 비유 한 문장과 용어 풀이·자주 묻는 질문을 두었습니다.

| 구역 | 내용 |
|---|---|
| 히어로 | AI 에이전트 10개(Supervisor 1 + 전문 9) · 내장 탐지 규칙 78개 · 공격 기법 107종(MITRE ATT&CK·ATLAS) · SOAR 플레이북 21종 · 에스컬레이션 4단계 |
| 개요 | 검증이 끝난 뒤에도 계속되는 공격 — 무인 경비 비유, 필요한 상황 4가지 |
| 동작 방식 | 수집 → 탐지 → 분석 → 대응 → 보고 → 학습 |
| 사람과 AI | 에스컬레이션 E0~E3: 어디까지 스스로 하고 언제 사람을 부르는가 |
| 주요 기능 | 에이전트 10개, 탐지 엔진, 자동 대응(SOAR), 판단 근거 설명(XAI), 메신저 경보 |
| 결과물 | 경보 이력·대응 타임라인·리포트 등 8가지 |
| 원칙과 한계 | 자체 형식 검증 사례, 한계 5가지 |
| One Cycle 연결 | 앞뒤 단계와 주고받는 것, 이전·다음 플랫폼 이동 |
| 용어·FAQ | 용어 12개, 질문 7개 |
| 도입 문의 | 기존 화면과 같은 연락처 부품 |

## One Cycle 화면과 연결되는 구조

- 디자인은 기존 사이트의 `b.css` 를 그대로 쓰고, 그 위에 공통 확장 `onecycle_product.css` 만 더합니다. 선택자는 모두 `.pd-` 로 시작하며 다섯 플랫폼 화면이 같은 파일을 씁니다.
- 머리글·바닥글은 기존 화면(003M4)의 것을 그대로 가져옵니다.
- 화면 안에서 One Cycle 로 돌아가는 길이 세 곳 있습니다: 히어로의 현재 위치 표시, 여섯 단계 띠(`.pd-loop`), 아래쪽 이전·전체·다음 이동(`.pd-nav`).

| 단계 | 플랫폼 | 운영 주소(제안값) | 검토용 공개 주소 |
|---|---|---|---|
| 전체 | One Cycle Dev. Framework | `/a3sc/ISMA3SC003M5.do` | https://wdlab1958.github.io/a3sc/ |
| 02 품질 진단 | WDLAB-LLMOps | `/a3sc/ISMA3SC003M6.do` | https://wdlab1958.github.io/WDLAB-LLMOps-Webpage/ |
| 03 보안 분석·수정 | SSC | `/a3sc/ISMA3SC003M7.do` | https://wdlab1958.github.io/SSC-Platform-Webpage/ |
| 04 형식 검증 | WDLAB-Proof-Skills | `/a3sc/ISMA3SC003M8.do` | https://wdlab1958.github.io/webpage_proof_skills/ |
| 05 운영 감시 | PELTA.dome | `/a3sc/ISMA3SC003M9.do` | https://wdlab1958.github.io/PELTA.dome-Webpage/ |
| 06 지식 자산화 | MYELIN | `/a3sc/ISMA3SC003M10.do` | https://wdlab1958.github.io/webpage_myelin/ |

본문의 링크는 운영 주소로 적혀 있고, `build_preview.py` 가 `index.html` 을 만들 때만 `ROUTES` 표에 따라 공개 주소로 바꿉니다.

## 파일

```
.
├── fragment/ISMA3SC003M9_main.html   # 본문 (운영 화면의 <main> 안에 넣는 부분, 페이지 전용 스크립트 포함)
├── resources/css/A3/renewal/
│   ├── onecycle_product.css              # 플랫폼 상세 화면 공통 확장 (.pd-*)  ← 운영 서버에 올릴 파일
│   └── b.css                             # 기존 사이트 사본 (미리보기용, 올리지 않음)
├── resources/font, resources/images      # 기존 사이트 사본 (미리보기용, 올리지 않음)
├── reference/ISMA3SC003M4.html           # 머리글·바닥글을 가져오는 기존 화면 사본
├── build_preview.py                      # 미리보기·공개용 페이지 생성
├── ISMA3SC003M9.html                 # 미리보기 (운영과 같은 절대 경로)
├── legacy/                               # 이전 소개 페이지 (참고용 보존)
└── index.html                            # GitHub Pages 용 (상대 경로, noindex)
```

## 운영 사이트에 붙이는 방법

1. 003M4 화면의 JSP를 복사해 새 화면(`ISMA3SC003M9`)을 만들고, `<main>` 안쪽을 `fragment/ISMA3SC003M9_main.html` 로 바꿉니다.
2. `<head>` 의 `b.css` 다음 줄에 추가합니다. (다섯 화면 공통, 한 번만 올리면 됩니다)
   `<link rel="stylesheet" href="/resources/css/A3/renewal/onecycle_product.css">`
3. `<title>`, description, canonical, og 값을 바꿉니다. (값은 `build_preview.py` 상단)
4. 상단 메뉴는 「AI 플랫폼」에 `class="on"` 을 둡니다. (003M4·003M5와 같음)

화면 번호는 제안값입니다. 다른 번호를 쓰면 본문의 `/a3sc/ISMA3SC003M…` 링크와 `build_preview.py` 의 `PAGE`·`ROUTES` 를 함께 바꿉니다.

## 미리보기

    python3 build_preview.py            # 본문을 고친 뒤 다시 만들기
    python3 -m http.server 8765         # http://127.0.0.1:8765/ISMA3SC003M9.html

## 내용 출처와 확인할 점

프로젝트 폴더 `ARGUS/` 의 `Users-Guide-ARGUS-Rev4.docx`, `ARGUS_Guide.md`, `README.md`, `backend/siem/detection_rules.py` 를 기준으로 썼습니다.
공개 화면이므로 가격·일정·내부 주소·고객 이름은 싣지 않았습니다.

- 탐지 규칙·기법 수와 플레이북 수는 PELTA.dome v2.3.0 README(2026-11-30 갱신) 기준 78개·107종(ATT&CK 105 + ATLAS 2)·21종입니다(`DETECTION_RULES`, `implemented_techniques()`, `playbook_catalog.py`). One Cycle 화면도 같은 수치로 맞췄습니다. 이전 수치 44개·45종은 갱신 전 값입니다. 사용자 가이드 Rev4의 「28개 · 33개」는 이전 시점 수치입니다.
- 「PELTA.dome 경보가 재진단을 호출」은 자동 연동이 아니라 사람이 결정하는 운영 절차라고 주석을 달았습니다.
- 이전 소개 페이지의 설계 목표 수치(MTTR 30분, 탐지율 95% 등)는 실측이 아니어서 싣지 않았습니다.
- 내부 주소·토큰·채팅 ID, 응답 시간 목표, 보존 기간은 싣지 않았습니다.

## 이전 페이지

이 저장소에 있던 기존 소개 페이지(Dark Neumorphism 디자인, 2026-06 판)는 지우지 않고 `legacy/` 로 옮겼습니다.
https://wdlab1958.github.io/PELTA.dome-Webpage/legacy/ 에서 그대로 열립니다. 필요 없으면 폴더째 지우면 됩니다.

---

© 2026 A3 Security. All rights reserved.
