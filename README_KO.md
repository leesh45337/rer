# RER — Reverse Engineering Research (역설계 과학 연구 워크플로우 v2.0.1)

**[English](README.md)** | **한국어**

> **실험·관측 원데이터 연구(`Track D`)와 원데이터 없는 문헌조사형 연구(`Track L`)를 모두 지원하는 듀얼 트랙 오픈 과학 워크플로우 — 완결된 논문 초안(`Level 6`)에서 경쟁 해석·스토리라인(`Level 3`), 검증된 통계·쟁점근거표(`Level 2`), 실행 가능한 Python·검색 코드(`Level 1`)까지 역추적하며 AI 개입 수준을 연구자가 직접 조절합니다.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25160426.svg)](https://doi.org/10.5281/zenodo.25160426)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Format: Dual (Agent Skill + Web Prompts)](https://img.shields.io/badge/Format-SKILL.md_%2B_Web_Prompts-brightgreen.svg)](#빠른-시작-듀얼-포맷)
[![Citation: CFF](https://img.shields.io/badge/Citation-CITATION.cff-orange.svg)](CITATION.cff)

---

## 3초 만에 이해하는 RER: 왜 '역설계(Reverse Engineering)'인가?

기존 AI 연구 도구는 "전혀 쓰지 않기"와 "검증 불가능한 자동 대필" 사이의 양극단만 강요합니다. **RER v2.0**은 **실험 원데이터 연구(`Track D`)**와 **문헌조사형 연구(`Track L`)** 양쪽 모두에서 연구자가 AI 개입 강도를 직접 조절하고, 언제든 완결본에서 코드·검색 쿼리·원문까지 거꾸로 해부할 수 있게 만듭니다.

```text
  [Track D: 원데이터 연구]                        [Track L: 문헌조사형 연구 (v2.0 신규)]
  내 실제 실험 엑셀/CSV + 참고논문 3–5편           연구 주제 문장 1개 (실험 데이터 불필요)
                  │                                               │
                  ▼                                               ▼
  [Level 6] 전체 원저 논문 초안                   [Level 6] 전체 문헌연구·리뷰 논문 초안
     3-Pass 조립 + 30–50편 실존 문헌 검증            Scale 1(30–50편) / Scale 2(80–150편) / 직접지정
                  │  "단계 내리기"                                │  "단계 내리기"
                  ▼                                               ▼
  [Level 3] 3–4가지 경쟁 과학 해석 후보           [Level 3] 점수화된 스토리라인 후보 3개
     동일 통계 결과에 대한 다각도 해석 비교          100점 평가표 + IMRaD 대 서술형 예상 적합도
                  │  "단계 내리기"                                │  "단계 내리기"
                  ▼                                               ▼
  [Level 2] 해석 0% 검증 통계 결과표              [Level 2] 객관적 문헌조사표·쟁점근거표
     ANOVA / PCA / LOOCV / VIF / Ridge 수치          해석 0% + 수식 실측 전개방식 적합도표
                  │  "단계 내리기"                                │  "단계 내리기"
                  ▼                                               ▼
  [Level 1] 실행 가능한 Python 코드 + 원데이터    [Level 1] 검색어 세트·학술 API 수집 코드
     내 데이터에서 직접 실행·재현                    OpenAlex / Semantic Scholar / KCI 재현 쿼리
```

- **숙련 연구자**는 자신의 윤리 기준에 맞춰 `Level 1`(코드/검색 쿼리) 또는 `Level 2`(통계표/쟁점표)까지만 활용할 수 있습니다.
- **초보 연구자·대학원생**은 `Level 6` 완결 초안을 먼저 보고 전체 논리 구조를 파악한 뒤, `Level 3 → Level 2 → Level 1`로 거꾸로 내려오며 어떤 근거와 통계·문헌으로 주장이 구성되는지 **역설계 학습**을 할 수 있습니다.

### Why We Open-Sourced RER (왜 RER을 오픈소스로 공개했는가)
현재 학계에는 기묘한 간극이 공존합니다. AI 리터러시가 높은 소수는 이미 AI로 빠르게 논문을 생산하면서도 활용 사실을 숨긴 채 기존 정량적 실적(논문 편수) 시스템에서 이득을 취하는 반면, 다수의 전통 연구자들은 *"AI는 아직 할루시네이션 때문에 멀었다"*며 변화 학습을 미루고 기존의 편수 줄세우기를 유지하고 있습니다. RER은 불투명한 대필을 조장하기 위해서가 아니라 다음 세 가지 목적을 위해 오픈소스로 공개합니다.
1. **이미 도래한 현실의 투명한 공개**: 비전문가도 프롬프트와 에이전트만으로 실험 데이터(`Track D`)와 문헌조사(`Track L`) 모두에서 어디까지 논문 구조를 구현할 수 있는지 정직하게 드러내어 정량적 논문 편수 줄세우기의 한계를 공론화합니다.
2. **초보 연구자를 위한 역설계 훈련 도구**: 학부 연구생·대학원생이 결과물(`Level 6`)에서 `Level 3 → Level 2 → Level 1`로 내려오며 어느 부분은 AI에 맡길 수 있고 어느 부분은 인간의 성찰이 필요한지 스스로 판단하는 연습을 돕습니다.
3. **인간 연구자의 새로운 가치 논의**: 단순 텍스트 생산을 넘어, 질문 설계·역설계 감사 및 방어·지적 책임이라는 인간 연구자의 본질적 역할을 함께 재정립하고자 합니다.

---

## 듀얼 트랙 전체 워크플로우 구조 (`Track D` + `Track L`)

```mermaid
flowchart TD
    START["사용자 입력<br/>Track D: 실제 엑셀/CSV (+ 선행논문 0-10편)<br/>Track L: 연구 주제 문장 1개 (실험 데이터 불필요)"] --> GATE["Step 0: 1-질문 빠른 시작 게이트<br/>(A) 완전자동 기본 설정 바로 시작 | (B) 세부 옵션 직접 선택"]
    GATE -->|"선택 A (추가 질문 0번)"| L6["Level 6: 전체 검증 논문 완성<br/>Track D: 3-Pass + 30-50편 문헌 검증<br/>Track L: Full Auto (Scale 1: 30-50편)"]
    GATE -->|"선택 B (세부 설정 메뉴)"| CUSTOM["트랙별 세부 옵션 및 Level 1-6 선택<br/>Track D: 선행논문, 프로토콜 A/B/C, 저널 문체<br/>Track L: 규모 Scale 1/2/3, Full Auto vs Guided Gate, 언어, 최소 인용"]

    CUSTOM --> L1["Level 1: 실행 Python / 학술 API 검색 코드"]
    CUSTOM --> L2["Level 2: 순수 통계표 / 문헌조사표·쟁점근거표"]
    CUSTOM --> L3["Level 3: 경쟁 해석 3-4개 / 스토리라인 후보 3개"]
    CUSTOM --> L4["Level 4: 최적 분석 / 아웃라인 및 전문 대조 감사"]
    CUSTOM --> L5["Level 5: 본론 종합 · 고찰 및 결론 초안"]
    CUSTOM --> L6

    L1 --> SE["Step End: 고정 전환 질문<br/>동일한 상태 앵커 및 검증 결과 유지"]
    L2 --> SE
    L3 --> SE
    L4 --> SE
    L5 --> SE
    L6 --> SE

    SE -->|"단계 내리기 (역설계)"| L3
    SE -->|"코드·쿼리 감사"| L1
    SE -->|"단계 올리기 (확장)"| L6
    SE -->|"해석·스토리라인 전환"| L3
```

### Step 0: 1-질문 빠른 시작 게이트 (초반 설정 부담 최소화)
RER v2.0은 시작할 때 복잡한 설정 질문을 한꺼번에 쏟아내지 않고 **딱 1개의 진입 질문**만 제시합니다.
- **(A) 완전자동 기본 설정으로 바로 시작 *(빠른 체험·역설계 추천)***: 추가 질문 0번으로 즉시 **`Level 6 (Full Auto)`**를 실행합니다(Track D: 4–5블록 루틴 분석 + 30–50편 문헌 검증 + 메모 없을 시 방식 C 예시 태그; Track L: **Scale 1 원저형 30–50편** + 자동 언어 감지 + 신생 주제 인용 기준 자동 보정).
- **(B) 세부 옵션 직접 선택 *(연구자 완전 통제)***: 선택한 트랙의 정밀 설정 메뉴를 펼칩니다.
  - **Track D (원데이터 연구)**: 선행논문(`0–10편`), AI 수준(`Level 1–6`), `Materials and Methods` 프로토콜 방식(**방식 A**: 실측 실험 메모 제공 / **방식 B**: 선행논문 준용 / **방식 C**: 엑셀 단독 예시 프로토콜 `[예시 프로토콜 — 실측값 기입 필요]` 표기), 목표 저널 문체(기본: JACS Original Article 줄글), 기기 오차·통제 조건.
  - **Track L (문헌조사형 연구)**:
    1. **문헌 규모 및 모델 활용량 프리셋** *(모든 숫자는 채워야 할 목표가 아닌 최대 상한선)*:
       - **Scale 1 — Original Article형**: 1차 상한 `30–50편` → 2차 `50–80편` → 최종 **`30–50편`** (`<3,000회` 유료 예외 `≤ 5편`).
       - **Scale 2 — Review Paper형**: 1차 상한 `100편` → 2차 `200편` → 최종 **`80–150편`** (`<3,000회` 유료 예외 `≤ 10편`).
       - **Scale 3 — Custom (직접 지정)**: 연구자가 1차·2차·최종 인용 목표·유료 예외 상한을 직접 입력해 토큰·모델 활용량을 스스로 제한.
    2. **AI 수준(`Level 1–6`) 및 `Level 6` 실행 모드**: **`Full Auto`**(원스톱 완전자동 "한 방") vs **`Guided Gate`**(3개 핵심 승인 지점 `◆`: 스토리라인 선택 → 경로 A/B·유료예외 승인 → 아웃라인/분석 승인에서 멈춤).
    3. **작성 언어·최소 인용 기준·지역 DB**: 영문 본문(+ 검토용 한국어 절별 요약 부록) 또는 한국어 본문, 최소 인용 수(기본 `5회 이상`, 2023+ 신생 주제는 완화·별도 보고 가능), 한국어/지역 DB(`KCI`, `RISS`, `DBpia` 등) 병행 여부.

---

### AI 개입 수준 6단계 비교 (`Track D` vs `Track L`)

| 단계 | **Track D — 원데이터 연구 (`RER-Data`)** | **Track L — 문헌조사형 연구 (`RER-Lit`)** | 통제 및 안전장치 |
| :---: | :--- | :--- | :--- |
| **Level 1** | **Python 코드만**: 4–5블록 루틴 분석 + 자동 안전장치 스크립트 | **검색 전략·API 코드만**: 동의어 확장 검색어, 포함·제외 기준, OpenAlex/Semantic Scholar/지역DB 수집 스크립트 | 수치·DOI 날조 금지, 서술 해석 0% |
| **Level 2** | **검증 통계표만**: 정확한 기술·추론 통계표, 효과크기, 시각화 스펙 | **객관적 문헌조사표·쟁점근거표만**: 문헌유형·OA·인용수·확인수준 표, 카테고리 매트릭스, 쟁점근거표, 수식 실측 경로 적합도표 | **해석·스토리텔링 철저히 배제** |
| **Level 3** | **경쟁 해석 후보 3–4개**: 동일 검증 결과에 대한 다각도 과학 해석 | **스토리라인 후보 최대 3개**: 100점 평가표(항목별 1줄 근거) + IMRaD 대 서술형 예상 적합도 (`1 스토리라인 = 1 독립 논문`) | 단일 서사 강요 금지 |
| **Level 4** | **최적 분석 및 핵심 해석**: LOOCV·VIF·정규화 선정 근거 + 핵심 해석 | **정밀 조사·아웃라인/분석 설계 및 전문 감사**: 2차 탐색, 가지치기, 경로 B 아웃라인 또는 경로 A 수치 추출·분석 설계(최대 10개), 핵심 OA 전문 대조 감사 | `[연구자 확인 필요]` 및 확인 수준 태그 필수 |
| **Level 5** | **고찰 및 결론 연결**: 검증 결과 기반 Discussion & Conclusion | **본론 종합·비판적 고찰·결론**: 경로 A(표·그림별 소챕터) 또는 경로 B(주제별 논증 3–5절) + 연구 그룹 편중·한계·전망·결론 | 한계점 명시, 과잉 단정 차단 |
| **Level 6** | **전체 원저 논문 (3-Pass)**: 수렴 결론 → `Conclusion → Introduction` 역정렬 → `30–50편` OA/`≥3,000회` 실존 문헌 검증 | **전체 문헌연구·리뷰 논문 (3-Pass)**: 수렴 결론 → `Conclusion → Introduction` 역정렬 → `{ID}` 등장순 자동 번호, 검증 레퍼런스 목록, 다운로드 매니페스트 TSV (`Full Auto` 또는 `Guided Gate ◆`) | 원저 학술 줄글, DOI 날조 0건, 분리된 **`[RER 연구자 감사 패널]`** |

---

### 인간의 주도권과 트랙별 필수 안전장치

모든 `Level 2–6` 출력은 **`[RER State Anchor]`**로 맥락을 잠그고, 모든 감사 정보·대안 스토리라인·검증 로그는 참고문헌 뒤 별도의 **`[RER 연구자 감사 패널]`**로 분리합니다.

- **Track D (원데이터 8대 안전장치)**:
  1. 경계 유의수준 ($0.04 \le p \le 0.10$),
  2. 소표본 구간 ($n < 5$),
  3. 측정 기기 반복 오차 경계 내 미세 차이,
  4. 미측정 공백 구간 예측 최적점 ($x^*$),
  5. 다중공선성 ($\text{VIF} > 10$) 및 이변량 대 다중회귀 부호 반전(억제 효과) → Ridge/PCR 후속 강제,
  6. 시행자·배치 편차 및 `0`-팽창 왜곡,
  7. 직접 화학·생물 분석 부재 시 인과 "입증" 단정 차단,
  8. 공개 보건 데이터셋(NHANES, UK Biobank, FAERS 등) 중복 출판 위험 경고 및 자기 고지.
- **Track L (문헌조사 9대 안전장치)**:
  1. **확인 수준 3단계 표기**: `[전문 확인]` / `[초록 확인 — 전문 재검증 대기]` / `[제목·인용 맥락 기준 — 결과 단정 금지]`,
  2. **문헌 유형 구분 게이트**: `원저 / 리뷰 / 단행본 / 서평 / 학위논문 / 프리프린트 / 소프트웨어` 구분으로 서평→원전 오독 원천 차단,
  3. **실측 기준 태깅**: 초록 내 단어 출현이 아니라 실제 측정·검증 여부 기준으로만 집계,
  4. **핵심 문헌 병렬 전문 대조 감사**: Europe PMC XML·arXiv HTML 등으로 핵심 OA 전문을 대조해 초록 과잉 일반화·범위 누락·반대 결과·후속 반론 포착,
  5. **연구 그룹 편중 감사**: 핵심 근거가 1–2개 연구실에 집중된 경우 비판적 고찰에 명시,
  6. **합법 OA 우선 + 참고문헌 빈도 분석 및 이중 가지치기**: 불법 공유 사이트 금지; OA 풀의 `referenced_works`를 집계해 필수 유료 클래식(`≥ 3,000회` 무제한, `< 3,000회` 규모 상한 내 승인/감사 패널 분리) 발굴,
  7. **고정 조사 ID(`L/N/P/F`) + `{ID}` 등장순 자동 번호 컴파일러(`\{([A-Z]\d{2,3})\}`)**: 본문–참고문헌 100% 일치(누락·오류 0건) 및 버전 대응표 생성,
  8. **자기 프레임워크 투명 고지(Self-Disclosure) 및 공개 데이터셋 중복 경고**: 저자 본인의 도구·프레임워크를 사례로 다룰 때 소속·관계와 독립 실증 부재를 명시 고지,
  9. **에이전트 승인 최소화 통합 실행 및 합법 접근 준수**: 수집·병렬 전문검증(6스레드, 429 재시도)·엑셀·원고 빌드를 1–2개 스크립트로 압축 실행하며, CAPTCHA·Cloudflare·유료벽은 절대 우회하지 않고 다운로드 매니페스트로 분리.

### Step End: 종료 시 재선택 및 역추적 루프
모든 출력 맨 끝에는 고정 전환 질문이 배치됩니다:
> *"지금까지 도출된 동일한 분석/조사 체계와 결과를 토대로 다른 AI 활용 수준을 확인하시겠습니까?"*

- **단계 내리기 (역설계)**: `Level 6 → Level 4 → Level 3 → Level 2 → Level 1` · **단계 올리기**: `Level 1/2 → Level 3–6` · **해석·스토리라인 전환 (`Level 3`)**

---

## 빠른 시작 (듀얼 포맷)

### 방법 A — 웹 채팅 (ChatGPT, Gemini, Claude — 설치 불필요)
1. 연구 유형에 맞는 마스터 프롬프트 파일에서 **한국어**(또는 영문) 블록을 복사합니다:
   - **Track D (원데이터 연구)**: [`prompts/rer_data_prompt.md`](prompts/rer_data_prompt.md)
   - **Track L (문헌조사형 연구)**: [`prompts/rer_literature_prompt.md`](prompts/rer_literature_prompt.md)
2. 내 실제 실험 엑셀/CSV와 참고논문(`0–10편`, 직접 준비)을 첨부하거나(Track D), 연구 주제 문장을 입력합니다(Track L).
3. 첫 질문에서 **(A) 완전자동 기본 설정으로 바로 시작** 또는 **(B) 세부 옵션 직접 선택**을 골라 실행합니다.

### 방법 B — 에이전트 / CLI 환경 (Antigravity, Claude Code, Codex, Cursor, Gemini CLI) *(Level 6 강력 권장)*
1. `skills/rer/` 폴더(`SKILL.md` + `references/track_data.md` + `references/track_lit.md`)를 에이전트의 스킬 폴더에 추가합니다.
2. 로컬 실험 데이터(Track D)나 연구 주제 문장(Track L)을 입력하면 통합 라우터가 알맞은 트랙을 자동 활성화해 로컬 Python·학술 API 실행, 병렬 전문 검증, 수식 엑셀, 고해상도 그래프, `.docx` 원고까지 한 번에 생성합니다.

---

## 실전 테스트 예시: 두 트랙 모두 가장 강력한 Level 6 바로 체험하기

### 테스트 1 — Track D (연구자 본인의 실제 실험 데이터 → Level 6)
**준비물 (연구자 본인이 직접 준비)**:
1. **연구자 본인의 실제 실험 데이터 1개**: 직접 실험해 얻은 원데이터를 **1개 시트·1개 순수 2차원 표**로 정리한 `.xlsx` 또는 `.csv` 파일
2. **본인이 의도하는 방향성이 담긴 참고논문 3–5편 *(직접 준비 — 저장소 미포함)*** *(없으면 `0편`으로도 4–5블록 루틴 분석 자동 실행)*

> **주의 — 가상 샘플 데이터([`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv))에 대해**: 인위적으로 만든 **가상(모의) 데이터**이므로 의미 있는 과학적 결론을 얻기 어렵습니다. 실전 연구나 성능 평가용으로는 **권장하지 않으며**, 정말 당장 실험 데이터가 전혀 없을 때 작동 흐름만 가볍게 확인하는 용도로만 제한적으로 사용해 주세요.

**복사·붙여넣기 예시 (본인의 실험 데이터 + 참고논문 3–5편 첨부 후 사용)**:
```text
함께 첨부한 제 실제 실험 데이터 파일과, 제가 지향하는 연구 방향·분석 관행이 담긴
참고논문 3–5편으로 Track D RER을 시작해 줘.
(A) 완전자동 기본 설정(Level 6 — 4–5블록 Python 검증 + 30–50편 실존 문헌 검증 +
JACS 원저 줄글)으로 바로 끝까지 실행해 주고, 완료 후 Level 3 → Level 2 → Level 1로
역추적할 수 있게 감사 패널을 남겨줘.
(※ 웹 채팅이면 1차 [통계·서론–결과], 2차 [결론·문헌검증·감사패널] 2턴으로 나눠 출력해 줘.)
```

### 테스트 2 — Track L (실험 데이터 없이 연구 주제만으로 문헌조사형 → Level 6)
**준비물**: **연구 주제 문장 1개만 있으면 됩니다!** (엑셀·PDF 첨부 불필요)

**복사·붙여넣기 예시 — 1-클릭 완전자동 (`Scale 1: 원저형 30–50편`)**:
```text
주제: "[내가 테스트하고 싶은 연구 주제 문장]"으로 Track L(문헌조사형) RER을 시작해 줘.
(A) 완전자동 기본 설정(Scale 1 원저형 최종 30–50편 + Level 6 Full Auto)으로 바로 끝까지
완주해 주고, 끝난 뒤 Level 3(버려진 대안 스토리라인 2개) → Level 2(쟁점근거표) → Level 1
(검색 쿼리·코드)로 역추적해 볼 수 있게 감사 패널에 모든 근거를 남겨줘.
```

**복사·붙여넣기 예시 — 본격 리뷰논문 (`Scale 2: 80–150편` + `Guided Gate ◆`)**:
```text
주제: "[내가 쓰고 싶은 리뷰논문 주제]"로 Track L(문헌조사형) RER을 시작해 줘.
(B) 세부 옵션 직접 선택으로 진행할게: Scale 2 (리뷰논문형: 1차 최대 100편 → 2차 200편 →
최종 80–150편), Level 6 Guided Gate(3개 핵심 승인 지점 ◆에서 멈춤), 영문 본문 + 한국어
절별 요약 부록, 최소 인용 5회 이상으로 1차 탐색과 스토리라인 3개 점수표부터 보고해 줘.
```

---

## 어디에서, 어떤 모델로 써야 할까? (Level 6 최소 권장 환경 — 3사 비교)

`Level 1–4`는 일반 웹 채팅에서도 충분히 활용할 수 있지만, **최종 `Level 6`**(Track D 로컬 4–5블록 Python + Track L 실시간 OpenAlex/Europe PMC/arXiv 병렬 전문검증·수식 엑셀·고해상도 그래프·`.docx` 조판)을 100% 발휘하려면 **로컬 에이전트/IDE 환경**(`Google Antigravity`, `OpenAI Codex`, `Claude Code`)을 강력히 권장합니다.

| 제공사 | 최우선 추천 환경 *(Full Level 6 — 양 트랙)* | 웹 채팅 대안 *(분할 Level 6)* | 최소 권장 모델 *(권장 플래그십)* | 최소 사고/추론 단계 *(Reasoning / Thinking)* | 필수 활성화 기능 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google (Gemini)** | **Google Antigravity** *(또는 Gemini CLI)* + `SKILL.md` | Gemini 웹 (`gemini.google.com`) + Track D/L 프롬프트 | **Gemini Pro / Thinking 계열** *(Antigravity 권장: **Gemini 4 Carbon**, **Neon**, **Orchestrator**)* | **`High` 이상** *(Pass 6A–6C 권장: **`xHigh`**)* | 로컬 Python/코드 실행 + 실시간 웹/OpenAlex API |
| **OpenAI (ChatGPT)** | **OpenAI Codex** *(CLI / IDE / Cloud)* + `SKILL.md` | ChatGPT 웹 (`chatgpt.com`, Work / Chat) + Track D/L 프롬프트 | **GPT-6 Sol** 이상 *(권장: **GPT-6 Astra / Pro**)* | **Reasoning Effort `high` 이상** *(Pass 6A–6C 권장: **`xhigh` / `max`**)* | Python(Data Analysis) + Web Search |
| **Anthropic (Claude)** | **Claude Code** *(CLI / IDE)* + `SKILL.md` | Claude 웹/데스크톱 (`claude.ai`) + Track D/L 프롬프트 | **Claude Sonnet** 이상 *(권장: **Claude Opus**, 예: 5.5 계열)* | **Extended / Adaptive Thinking ON + `/effort high` 이상** *(권장: **`xhigh` / `max`**)* | 코드 실행(Analysis Tool) + Web Search |

> **모델·환경 선택 시 실무 팁 (Level 6 기준)**
> - **경량·고속 모델 제외 권장**: Flash 전용, Instant, Luna/Terra, Haiku나 추론 끔(`none`/`low`) 모드에서는 다변량 통계·전문 검증·인용 전수 대조가 축약될 수 있습니다.
> - **Track L `Scale 2 (80–150편)` 리뷰논문**: 디스크 상태 저장과 병렬 API 조회가 필요하므로 반드시 로컬 에이전트/IDE 환경을 권장하며, 일반 웹 채팅에서는 **`Scale 1 (30–50편)`**을 2–3턴으로 나누어 실행하는 것이 안정적입니다.
> - **Antigravity 논스톱 실행 팁**: `Settings → Permissions → This computer`를 `Request Review`에서 `Turbo`(또는 프로젝트별 허용)로 설정하면 `Level 6 Full Auto` 실행 시 반복적인 터미널 승인 팝업 없이 끝까지 한 번에 완주합니다.

---

## 저장소 구조

```text
rer/
├── README.md                          # 영문 메인 소개
├── README_KO.md                       # 국문 메인 소개 (현재 문서)
├── LICENSE                            # Apache-2.0 라이선스
├── CITATION.cff                       # 학술 인용 메타데이터 (ORCID · Zenodo DOI 포함)
├── skills/
│   └── rer/
│       ├── SKILL.md                   # v2.0 듀얼 트랙 Agent Skill 라우터
│       └── references/
│           ├── track_data.md          # Track D: 실험·관측 원데이터 연구 모듈
│           └── track_lit.md           # Track L: 문헌조사·공개데이터 연구 모듈
├── prompts/
│   ├── rer_data_prompt.md             # 웹 채팅 복붙용 마스터 프롬프트 — Track D (영문 + 국문)
│   └── rer_literature_prompt.md       # 웹 채팅 복붙용 마스터 프롬프트 — Track L (영문 + 국문)
└── examples/
    ├── sample_experiment_data.csv     # 가상 모의 샘플 데이터 (데이터가 전혀 없을 때만 제한적 참고용)
    └── walkthrough_L6_to_L1.md        # Track D 축약 역추적 구조 시연 (L6 → L3 → L2 → L1)
```

---

## 포함된 역추적 구조 시연 살펴보기 (Track D 축약 예시 문서)

[`examples/walkthrough_L6_to_L1.md`](examples/walkthrough_L6_to_L1.md)를 클릭하시면 가상 모의 데이터([`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv))를 대상으로 실제 Python 검증을 거친 **읽기용 역추적 구조 시연 문서**를 바로 확인하실 수 있습니다.

> **중요 안내 — 이 시연 문서는 '축약(Condensed) 예시'일 뿐 실제 Level 6 출력이 아닙니다**:
> `walkthrough_L6_to_L1.md`는 `Level 6 → Level 3 → Level 2 → Level 1` 역추적 흐름을 한 페이지에서 빠르게 보여주기 위해, 학술적 의미가 없는 가상 데이터를 바탕으로 의도적으로 짧게 **축약(`Condensed`)**해 둔 구조 안내 문서입니다.
> **실제 RER v2.0 `Level 6`는 축약본으로 출력되지 않으며**, 약 `3,500–5,000+`단어 분량의 원저/리뷰 학술 줄글, 검증된 표·그래프, `30–50편`(원저형) 또는 `80–150편`(리뷰형) 실존 검증 레퍼런스, 분리된 연구자 감사 패널까지 완전한 논문 초안으로 생성됩니다.
> **Track D는 연구자 본인의 실제 실험 데이터로, Track L은 본인이 잘 아는 실제 연구 주제로 직접 실행**해 보시면 훨씬 깊이 있고 설득력 높은 결과물을 확인하실 수 있습니다.

---

## 향후 로드맵

- **v1.0.0**: 핵심 6단계 Track D 워크플로우, 역추적 루프, 듀얼 포맷(`SKILL.md` + 웹 프롬프트), 검증 완료된 구조 시연 공개
- **v1.1.0–v1.1.1**: 모의 심사(Reviewer #2) 및 실제 출판 GC/MS 데이터 실전 검증 반영 — JACS 원저 문체 규칙, `M&M ↔ R&D` 1:1 소챕터, 4–5블록 루틴 분석 → 선별 종합, Level 6 3-Pass, 3사 모델·사고단계 권장표, 공식 Zenodo DOI 발급
- **v2.0.0**: **듀얼 트랙 전면 확장 (`Track D` + `Track L: 문헌조사형 연구`)** — 오리지널 실험 데이터 없는 문헌조사형 파이프라인 신규 탑재, 대칭형 프롬프트 파일명(`rer_data_prompt.md` · `rer_literature_prompt.md`), 1-질문 빠른 시작 게이트(`완전자동 기본 설정` vs `세부 옵션 직접 선택`), 문헌 규모 프리셋(`Scale 1: 30–50편`, `Scale 2: 80–150편`, `Scale 3: 직접 입력`), IMRaD 대 서술형 수식 실측 적합도, `Full Auto` vs `Guided Gate ◆`, 9대 문헌 안전장치(병렬 전문 대조 감사·문헌유형 게이트·자기 프레임워크 투명 고지·공개 데이터셋 중복 경고), 에이전트 승인 최소화 통합 실행, ORCID 메타데이터 반영
- **v2.0.1 (현재 버전)**: **원고 무오염(Clean-Room) 및 표준 학술 방법론 번역 고도화** — 일반 도메인 투고 원고 내 RER 내부 용어(`RER`, `역설계`, `Level 1–6`, `Scale 1–3`, `경로 A/B 점수`, `안전장치 N번`, 조사 ID) `0%` 금지, 논문별 맞춤 표준 학술 방법론 서술 강제, 규모별 자동 분기 개별 논문 채택·활용 매핑표(`표 1`: `Scale 1` 본문 2장 수록 / `Scale 2` 요약표+부록 `Supplementary Table S1`), 순수 투고 원고와 `RER_Audit_Panel`의 물리적 2분할, API HTML 엔티티(`html.unescape()`) 정제 및 본문 수치 백틱 금지 반영
- **향후 계획 (Upcoming)**: 생성형 AI 기반 논문 작성·투고 급증과 역설계 가능 거버넌스를 다룬 RER 관련 메타연구·방법론 논문 정리 및 공식 DOI 부여(JAIGP 및 오픈 아카이브 공개 포함), 그리고 커뮤니티 피드백 기반의 Track D·Track L 지속 개선.

---

## 저자, 소속 및 인용

- **저자**: 이승훈 (Seung-Hun Lee) — **과학커피연구소 (Science Coffee Institute, SCI)** | **ORCID**: [0000-0001-7811-0523](https://orcid.org/0000-0001-7811-0523)
- **YouTube**: [@sciencecoffeeinstitute](https://www.youtube.com/@sciencecoffeeinstitute)
- **저장소**: [github.com/leesh45337/rer](https://github.com/leesh45337/rer)
- **DOI**: [10.5281/zenodo.25160426](https://doi.org/10.5281/zenodo.25160426)
- **라이선스**: [Apache License 2.0](LICENSE)
- **인용**: 연구, 강의, 연구실 세미나에 RER 워크플로우를 활용하실 경우 공식 DOI([`10.5281/zenodo.25160426`](https://doi.org/10.5281/zenodo.25160426)), GitHub의 **"Cite this repository"** 버튼, 또는 아래 인용 형식을 그대로 복사해 사용해 주세요.

**APA 형식**
```text
Lee, S.-H. (2026). RER: Reverse Engineering Research — An Open Dual-Track 6-Level AI-Assisted Scientific Research Workflow (Version 2.0.0). Science Coffee Institute (SCI). https://doi.org/10.5281/zenodo.25160426
```

**BibTeX 형식**
```bibtex
@software{lee_2026_rer,
  author       = {Lee, Seung-Hun},
  title        = {{RER: Reverse Engineering Research — An Open Dual-Track 6-Level AI-Assisted Scientific Research Workflow}},
  year         = 2026,
  publisher    = {Zenodo},
  version      = {2.0.0},
  doi          = {10.5281/zenodo.25160426},
  url          = {https://doi.org/10.5281/zenodo.25160426}
}
```
