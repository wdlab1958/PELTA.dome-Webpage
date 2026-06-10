# ARGUS Webpage

**WDLAB-ASOC Argus** 공식 소개 웹페이지 — 10개 AI 에이전트가 24시간 협업하는 자율형 보안관제(Autonomous SOC) 플랫폼.

🔗 **Live**: https://wdlab1958.github.io/ARGUS-Webpage/

## 소개

ARGUS는 그리스 신화의 100개 눈을 가진 감시자에서 이름을 따온 **자율형 보안관제 센터(ASOC, Autonomous Security Operations Center)** 플랫폼입니다. 이 저장소는 해당 플랫폼을 일반 IT 담당자와 보안관제사가 쉽게 이해할 수 있도록 설계된 소개 웹페이지를 담고 있습니다.

### 주요 내용

| 섹션 | 내용 |
|------|------|
| 왜 ARGUS 인가 | 야간 대응 공백 · 알림 피로 · 인력 부족 · 블랙박스 AI — 전통적 SOC의 4대 문제 |
| 탐지 → 대응 워크플로우 | 수집 → 탐지 → 분석 → 대응 → 보고 → 학습 6단계 파이프라인 |
| 에스컬레이션 4단계 | E0(자율) → E1(SOC 통보) → E2(당직 호출) → E3(즉시 비상 대응) |
| 10개 AI 에이전트 | WDLAB-Master 감독 + 탐지·헌팅·포렌식·TI·UEBA·대응·컴플라이언스·학습·통신 9종 |
| XAI · MITRE ATT&CK | SHAP 설명 가능 AI · Kill Chain 추정 · 탐지 공백 분석 |
| 3계층 메모리 | Working(Redis) · Episodic(Qdrant) · Semantic(Neo4j 공격 그래프) |
| 컴플라이언스 · SLA | ISMS-P · ISO 27001 · PCI-DSS · GDPR · NIST-CSF · KISA-ISMS 자동 감사 |
| 7계층 아키텍처 | 데이터 패브릭(L1)부터 인간 감독 인터페이스(L7)까지 |
| 정직한 한계 | HA/DR 미구현 · 외부 시스템 의존 항목 투명 공개 |

### 설계 목표 수치

| 지표 | 전통적 SOC | ARGUS 목표 |
|------|-----------|-----------|
| MTTR | 4~8시간 (야간) | 30분 이내 |
| 탐지율 | 75% | 95%+ |
| 자동화율 | 12% | 80%+ |
| 인력 구조 | 3교대 상주 | On-call (60~70% 감축) |

## 디자인

- **WDLAB 패밀리 디자인 시스템** — Dark Neumorphism (야간 관제실 최적화 다크 서피스)
- 액센트: Cyan `#22D3EE` (감시·탐지) + Red `#FF4D6D` (위협·대응) + Green `#2EE6A8` (정상·해결)
- 폰트: Noto Sans KR · Inter · JetBrains Mono
- 반응형 사이드바 네비게이션 + 스크롤 스파이, 의존성 없는 순수 HTML/CSS/JS

## 구조

```
.
├── index.html      # 단일 페이지 (16개 섹션)
├── css/style.css   # Dark Neumorphism 디자인 시스템
└── js/app.js       # 스크롤 스파이 · 모바일 메뉴 · To-top
```

## 로컬 실행

```bash
python3 -m http.server 8502
# http://localhost:8502
```

## 관련 저장소

- [ARGUS](https://github.com/wdlab1958/ARGUS) — 플랫폼 본체 (Autonomous Security Operations Center)
- [WDLAB-AlphaForge-Webpage](https://github.com/wdlab1958/WDLAB-AlphaForge-Webpage) · [WDLAB-LLMOps-Webpage](https://github.com/wdlab1958/WDLAB-LLMOps-Webpage) — 패밀리 디자인 레퍼런스

---

© 2026 WDLAB. All rights reserved.
