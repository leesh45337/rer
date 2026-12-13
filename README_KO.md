# RER — Reverse Engineering Research (역설계 과학 연구 워크플로우)

**[English](README.md)** | **한국어**

> **실험 원데이터 연구(`Track D`)와 원데이터 없는 문헌조사형 연구(`Track L`)를 모두 지원하는 듀얼 트랙 오픈 과학 워크플로우 — 완결된 논문 초안(`Level 6`)에서 경쟁 해석·스토리라인(`Level 3`), 검증된 통계·쟁점근거표(`Level 2`), 실행 가능한 Python·검색 코드(`Level 1`)까지 역추적하며 AI 개입 수준을 연구자가 직접 조절합니다.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24977075.svg)](https://doi.org/10.5281/zenodo.24977075)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Format: Dual (Agent Skill + Web Prompt)](https://img.shields.io/badge/Format-SKILL.md_%2B_Web_Prompt-brightgreen.svg)](#빠른-시작-듀얼-포맷)
[![Citation: CFF](https://img.shields.io/badge/Citation-CITATION.cff-orange.svg)](CITATION.cff)

---

## 3초 만에 이해하는 RER: 왜 '역설계(Reverse Engineering)'인가?

실험 설계와 데이터 수집 이후의 전처리·통계/ML 분석·시각화·결과 정리·초안 구성 과정은 상당 부분 정형화되어 있습니다. 하지만 기존 AI 도구는 "전혀 쓰지 않기"와 "검증 불가능한 자동 대필" 사이의 양극단만 강요합니다. **RER**은 연구자가 개입 강도를 직접 선택하고, 언제든 완결본에서 코드·원데이터까지 거꾸로 해부할 수 있게 만듭니다.

```text
  [Level 6] 완결된 논문 초안 + 레퍼런스 보강
     "중배전(Agtron 59.0) 구간에서 관능 점수가 정점을 이루며(2차 회귀 R² = 0.946),
      Ultra_Light 파일럿 구간은 [연구자 확인 필요]로 추가 검증이 요구된다..."
            │
            ▼  "Level 3으로 내려서 확인"  (동일 데이터·동일 분석 방향성 유지)
  [Level 3] 동일 결과에 대한 3가지 경쟁 해석 후보
     • 후보 A: 추출 수율 최적 구간 가설 (EY ~19.8–20.8% 스윗스팟)
     • 후보 B: 마이야르·열분해 화학적 균형 가설 (Agtron R² = 0.946 > EY R² = 0.720)
     • 후보 C: 통계·계측 보수적 해석 (n = 3 소표본, p = 0.0763; ΔTDS = 0.03% 계측 오차 경계)
            │
            ▼  "Level 2로 내려서 확인"
  [Level 2] 해석을 철저히 배제한 검증 결과표·수치
     일원분산분석 F(3,17) = 80.97, p < 0.001 | Welch Ultra_Light vs Light: p = 0.0763 [확인 필요]
            │
            ▼  "Level 1로 내려서 확인"
  [Level 1] 로컬에서 직접 실행·재현 가능한 Python 코드 + 원데이터
     sample_experiment_data.csv  →  pandas / scipy / matplotlib 분석 스크립트
```

- **숙련 연구자**는 자신의 윤리 기준에 맞춰 `Level 1`(코드/검색 쿼리) 또는 `Level 2`(결과표/쟁점표)까지만 활용할 수 있습니다.
- **초보 연구자·대학원생**은 `Level 6` 완결 초안을 먼저 보고 전체 논리 구조를 파악한 뒤, `Level 3 → Level 2 → Level 1`로 거꾸로 내려오며 어떤 근거와 통계·문헌으로 주장이 구성되는지 **역설계 학습**을 할 수 있습니다.

### 왜 RER을 공개하는가 (Why Make RER Public?)
현재 학계에는 기묘한 간극이 공존합니다. AI 리터러시가 높은 소수는 이미 AI로 빠르게 논문을 생산하면서도 활용 사실을 숨긴 채 기존 정량적 실적(논문 편수) 시스템에서 이득을 취하는 반면, 다수의 전통 연구자들은 *"AI는 아직 할루시네이션 때문에 멀었다"*며 변화 학습을 미루고 기존의 편수 줄세우기를 유지하고 있습니다. RER은 불투명한 대필을 조장하기 위해서가 아니라 다음 세 가지 목적을 위해 공개합니다.
1. **이미 도래한 현실의 투명한 공개**: 비전문가도 프롬프트와 에이전트만으로 어디까지 논문 구조를 구현할 수 있는지 정직하게 드러내어 정량적 논문 편수 줄세우기의 한계를 공론화합니다.
2. **초보 연구자를 위한 역설계 훈련 도구**: 학부 연구생·대학원생이 결과물(`Level 6`)에서 `Level 3 → Level 2 → Level 1`로 내려오며 어느 부분은 AI에 맡길 수 있고 어느 부분은 인간의 성찰이 필요한지 스스로 판단하는 연습을 돕습니다.
3. **인간 연구자의 새로운 가치 논의**: 단순 텍스트 생산을 넘어, 질문 설계·역설계 감사 및 방어·지적 책임이라는 인간 연구자의 본질적 역할을 함께 재정립하고자 합니다.

---

## 듀얼 트랙 아키텍처 (v2.0 신규 확장)

RER v2.0은 **원데이터 연구(`Track D`)**와 **문헌조사형 연구(`Track L`)**를 하나의 체계로 통합했습니다. 시작 시 번거로운 다중 질문 대신 **단 1개의 빠른 시작 질문**으로 진입합니다: **(A) 완전자동 기본 설정으로 바로 시작**을 고르면 추가 질문 없이 즉시 `Level 6 Full Auto`로 실행되며, **(B) 세부 옵션 직접 선택**을 고를 때만 문헌 규모·실행 모드·언어·최소 인용 수 등을 직접 지정합니다.

| 구분 | **Track D — 원데이터 연구 (`RER-Data`)** | **Track L — 문헌조사형 연구 (`RER-Lit`, v2.0 신규)** |
| :--- | :--- | :--- |
| **출발 입력** | 연구자 본인의 실제 2차원 실험·관측 데이터(`.xlsx`/`.csv`) + 선택적 참고논문 `0–10편` | **연구 주제 문장 1개** *(오리지널 실험 데이터 불필요)* |
| **문헌 규모·비용 통제** | 논문 1편 기준 `30–50편` 실존 검증 (4–5블록 Python 루틴 분석) | **Scale 1 (원저형 `30–50편`)** / **Scale 2 (리뷰형 `80–150편`)** / **Scale 3 (연구자 직접 숫자 입력)** |
| **Level 6 실행 모드** | 3-Pass 조립 + 실시간 문헌 검증 | **Mode A: `Full Auto` (원스톱 완전자동 "한 방")** 또는 **Mode B: `Guided Gate` (3개 핵심 승인 지점 `◆`)** |
| **전개 방식** | JACS Original Article 줄글 + `M&M ↔ R&D` 1:1 소챕터 | 수식 실측 기반 **경로 A (IMRaD 데이터형)** vs **경로 B (논지 중심 서술형)** (`Δ ≥ 15` 자동 권고) |
| **역설계 루프** | `L6 → L3(경쟁 해석) → L2(통계표) → L1(Python 코드)` | `L6 → L4(아웃라인·전문검증) → L3(스토리라인 후보 3개) → L2(쟁점근거표) → L1(검색 쿼리·API 코드)` |
| **웹 복붙용 프롬프트** | [`prompts/rer_master_prompt.md`](prompts/rer_master_prompt.md) | [`prompts/rer_literature_prompt.md`](prompts/rer_literature_prompt.md) |

---

## 전체 워크플로우 구조

```mermaid
flowchart TD
    S0["Step 0: 시작 설정 게이트<br/>1) 선행논문: 0편 또는 1–10편<br/>2) 시작 단계: Level 1–6 선택"] --> L1
    S0 --> L2
    S0 --> L3
    S0 --> L4
    S0 --> L5
    S0 --> L6

    L1["Level 1: Python 코드 제공<br/>실행 가능한 재현 스크립트"]
    L2["Level 2: 연구결과 산출<br/>결과표·정확한 통계·시각화 (해석 제외)"]
    L3["Level 3: 해석 후보 다각도 제시<br/>서로 다른 과학적 해석 3–4가지 비교"]
    L4["Level 4: 최적 분석 선정 및 핵심 해석<br/>적합 분석 근거 + 핵심 해석·안전 플래그"]
    L5["Level 5: 결론 연결<br/>Discussion & Conclusion 초안 연결"]
    L6["Level 6: 전체 논문 재구성 및 레퍼런스<br/>서론–결론 재조립 + 출처 구분 태그"]

    L1 --> SE["Step End: 고정 전환 질문<br/>동일한 분석 방향성과 결과 유지"]
    L2 --> SE
    L3 --> SE
    L4 --> SE
    L5 --> SE
    L6 --> SE

    SE -->|"단계 내리기 (역추적)"| L3
    SE -->|"코드·데이터 검증"| L1
    SE -->|"단계 올리기 (확장)"| L6
    SE -->|"해석 관점 변경"| L3
```

### Step 0: 시작 설정 게이트 (사전 선택)
엑셀/CSV 데이터(권장: **1개 시트·1개 순수 2차원 테이블**)와 참고논문을 입력해도 바로 집필하지 않고 아래 설정을 먼저 확인합니다.
1. **선행논문 반영 여부 (`0–10편`)**
   - **있음 (`1–10편` 첨부)**: 첨부된 논문의 실험·통계 기법, 시각화 및 서술 관행을 우선 기준으로 적용합니다.
   - **없음 (`0편`)**: 데이터 특성에 맞춰 **4–5블록 루틴 분석 체계**(분산·비모수·동역학 / 전역 상관·정규화 / 원시+정규화 이중 PCA·군집 / LOOCV 선형·비선형 모형 / BH-FDR·VIF·Ridge 진단)를 자동 설계합니다.
2. **목표 AI 개입 수준 (`Level 1–6`)**: 원하는 개입 강도를 먼저 선택합니다.
3. **`Materials and Methods` 실험 프로토콜 입력 방식 *(선택)***:
   - **방식 A**: 엑셀과 함께 실측 장비·구입처·설정·IRB 메모를 제공해 반영.
   - **방식 B**: 특정 선행논문의 실험 프로토콜을 준용·인용.
   - **방식 C (엑셀 단독)**: 예시 프로토콜(`2.1–2.3`)을 작성하되 가정 항목마다 `[예시 프로토콜 — 실측값 기입 필요]` 명시 표기.
4. **목표 저널 문체 *(선택 — 기본값: JACS Original Article 원저 흐름)***: `H1/H2/H3` 불릿·`snake_case` 원시 열 이름 노출을 차단하고 `M&M ↔ R&D` 1:1 소챕터 + 표/그래프 배치를 강제하며, 데이터 층위와 저널 스코프 불일치 시 감사 패널에 권고합니다.
5. **측정 기기 오차 및 실험 통제 조건 *(선택)***: 기기 반복 정밀도(예: `±0.03% TDS`)나 시행자·배치 교란 요인을 입력합니다.

### AI 개입 수준 6단계 요약

| 단계 | 명칭 | 산출물 범위 | 통제 및 안전장치 |
| :---: | :--- | :--- | :--- |
| **Level 1** | **Python 코드 제공** | 데이터·분석 방법에 맞는 실행 가능한 Python 코드 | 수치 날조 금지, 서술형 해석 제외 |
| **Level 2** | **연구결과 산출** | 결과표, 정확한 통계량·p값·효과크기, 시각화 구성 | **과학적 해석 철저히 제외** |
| **Level 3** | **해석 후보 다각도 제시** | 동일 결과에 대한 3–4가지 경쟁 과학 해석 후보 | 연구자가 직접 선택·조합·수정 |
| **Level 4** | **최적 분석 및 핵심 해석** | 최적 기법 선정 이유 + 핵심 결과 및 중심 해석 | `[연구자 확인 필요]` 플래그 필수 유지 |
| **Level 5** | **결론 연결** | 검증된 결과·선택 해석 기반 Discussion & Conclusion | 한계점 명시, 과잉 단정 차단 |
| **Level 6** | **전체 원저 논문 완성 (3-Pass 조립 및 문헌 역검증)** | **Pass 6A** 수렴 `Conclusion` 선별 종합 → **Pass 6B** `Conclusion → Introduction` 역방향 재정렬 → **Pass 6C** 실존 문헌 검색 재검증 (**30–50편**: Open Access 기본 + 비-OA는 ≥3,000회 인용 클래식만 허용, 100% 인용 대조) | JACS 원저 문체, DOI 날조 0건, 원고 외부 `연구자 감사 패널` 및 역추적 매핑표 분리 |

### 인간의 주도권과 7대 안전장치
Level 2–6 전반에서 매 출력 상단에 **`[RER State Anchor]`**를 고정해 단계 전환 중 맥락 드리프트를 차단하고, Level 5–6 원고에서는 모든 감사 정보를 원고 바깥의 **`[RER 연구자 감사 패널]`**로 분리하며 아래 7가지 조건에 **`[연구자 확인 필요]`**를 자동 감지합니다:
- **통계적 경계 구간**: $0.04 \le p \le 0.10$
- **소표본 구간**: 집단·셀당 $n < 5$
- **측정 오차 경계**: 기기 반복 정밀도/오차 범위 내의 미세 차이
- **미측정 공백 구간 최적점**: 2차/비선형 예측 정점($x^*$)이 실측 데이터가 없는 공백 구간에 위치한 경우
- **다중공선성 및 억제 효과(부호 반전)**: $\text{VIF} > 10$ 또는 이변량 대 다중회귀 부호 역전 감지 시 정규화·LOOCV Ridge/PCR 후속 검증 강제
- **시행자·배치 편차 및 0-팽창**: 회수율 편차가 PC1을 지배하거나 반복 미검출(`0`)이 다변량 구조를 왜곡하는 경우
- **직접 분석 부재 시 인과 단정 차단**: 직접 화학·생물 측정 없이 거시 상관만으로 분자 메커니즘을 "입증했다"고 서술 금지
- **실행·검색 불가 환경 폴백**: Python 실행 불가 시 Level 1 코드 우선 제공, 실시간 문헌 검색 불가 시 DOI 날조 금지 및 `[문헌검색 재검증 필요]` 슬롯 출력.

### Step End: 종료 시 재선택 및 역추적 루프
모든 단계의 출력 끝에는 항상 아래 고정 전환 질문이 배치됩니다.
> *"지금까지 도출된 동일한 분석 방향성과 결과를 토대로 다른 AI 활용 수준을 확인하시겠습니까?"*

- **단계 내리기 (역추적)**: `Level 6 → Level 3 → Level 2 → Level 1` 순으로 해석 근거, 결과표, Python 코드를 검증
- **단계 올리기 (점진 확장)**: `Level 1/2 → Level 3/5/6`으로 동일 결과 위에 해석·결론·전체 구조를 확장
- **해석 후보 변경 (`Level 3`)**: 다른 과학적 관점의 해석 후보를 선택·조합하여 연구 방향 재정리

---

## 빠른 시작 (듀얼 포맷)

코딩 환경이 없는 일반 연구자와 에이전트·CLI 사용자 모두 동일한 워크플로우를 쓸 수 있도록 **듀얼 포맷**으로 제공합니다.

### 방법 A — 웹 채팅 (ChatGPT, Gemini, Claude 등, 설치 불필요)
1. **원데이터 연구(Track D)**는 [`prompts/rer_master_prompt.md`](prompts/rer_master_prompt.md), **문헌조사형 연구(Track L)**는 [`prompts/rer_literature_prompt.md`](prompts/rer_literature_prompt.md)에서 한국어(또는 영문) 마스터 프롬프트를 복사합니다.
2. 원데이터(`.csv`/`.xlsx`)와 참고논문(`0–10편`, 직접 준비)을 첨부하거나(Track D), 연구 주제 문장을 입력합니다(Track L).
3. 첫 질문에서 **(A) 완전자동 기본 설정으로 바로 시작** 또는 **(B) 세부 옵션 직접 선택**을 골라 실행합니다.

### 방법 B — 에이전트 / CLI 환경 (Antigravity, Claude Code, Codex, Cursor, Gemini CLI) *(Level 6 강력 권장)*
1. [`skills/rer/SKILL.md`](skills/rer/SKILL.md) 표준 Agent Skill을 사용하는 에이전트의 스킬 폴더에 추가합니다.
2. 연구자 본인의 로컬 실험 데이터와 지향하는 방향성의 참고논문 PDF를 지정해 RER 워크플로우를 실행합니다.
3. 에이전트가 로컬에서 직접 Python 코드를 실행하고 실시간 학술 검색(OpenAlex 등)으로 30–50편의 문헌을 검증하며 고해상도 그래프와 `.docx` 원고까지 한 번에 생성합니다.

---

## 실전 테스트 예시: 가장 강력한 Level 6 바로 체험하기

RER의 성능을 가장 확실하게 체감하려면 **연구자 본인의 실제 실험 데이터**와 **본인이 의도하는 방향성이 담긴 참고논문**을 입력해 **가장 강력한 `Level 6`부터 테스트**한 뒤, 결과 맨 아래의 전환 질문에 따라 `Level 3 → Level 2 → Level 1`로 거꾸로 내려오며 역설계 구조를 확인해 보시는 것을 추천합니다.

### 1) 준비물 (연구자 본인이 직접 준비)
1. **RER 워크플로우**: 에이전트 환경이면 [`skills/rer/SKILL.md`](skills/rer/SKILL.md) 로드, 웹 채팅이면 [`prompts/rer_master_prompt.md`](prompts/rer_master_prompt.md)의 한국어 마스터 프롬프트 붙여넣기
2. **연구자 본인의 실제 실험 데이터 1개**: 직접 실험해 얻은 원데이터를 **1개 시트·1개 순수 2차원 표**로 정리한 `.xlsx` 또는 `.csv` 파일
3. **본인이 의도하는 방향성이 담긴 참고논문 3–5편 *(직접 준비 — 저장소 미포함)***: 이 저장소에는 참고논문 PDF가 포함되어 있지 않습니다. 본인이 지향하는 분석 기법, 논리 전개, 저널 문체가 담긴 관련 선행논문 PDF 3–5편을 직접 준비해 함께 첨부하세요. *(참고논문이 아직 없다면 `0편`으로도 4–5블록 루틴 분석이 자동 실행됩니다.)*

> **주의 — 저장소의 가상 샘플 데이터(`examples/sample_experiment_data.csv`)에 대해**:
> 이 저장소에 포함된 [`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv)는 인위적으로 만든 **가상(모의) 데이터**이므로 의미 있는 실제 과학적 결론을 얻기 어렵습니다. 실전 연구나 RER의 진짜 성능을 평가하는 용도로는 **권장하지 않으며**, 정말 당장 손에 실험 데이터가 전혀 없는 상태에서 RER의 동작 흐름만 가볍게 확인해 보고 싶을 때만 제한적으로 사용해 주세요.

### 2) 실제 입력 예시 (본인의 실험 데이터 + 의도하는 방향성의 참고논문 3–5편을 첨부한 뒤 그대로 사용)
```text
함께 첨부한 제 실제 실험 데이터 파일과, 제가 지향하는 연구 방향 및 분석 관행이 담긴
참고논문 3–5편을 바탕으로 RER 워크플로우를 시작해 줘.

- 선행논문 반영: 첨부한 참고논문 3–5편의 분석 기법, 논리 전개, 서술 관행을 우선 기준으로 반영
- 시작 단계: Level 6 (전체 원저 논문 완성 — 3-Pass 조립 및 30–50편 실존 문헌 재검증)
- 실험 프로토콜: 방식 C (엑셀 단독 테스트이므로 예시 프로토콜 태그 명시 / 실제 실험 메모를 함께 첨부했다면 방식 A로 변경)
- 목표 저널 문체: 기본값 (JACS Original Article 원저 줄글 흐름)

※ (웹 채팅 사용 시 추가 권장) 답변 길이 제한으로 잘리지 않도록
   1차로 [전체 Python 분석 검증 + 표/그래프 스펙 + 서론–결과]를 출력하고,
   2차로 [결론 + 30–50편 실존 문헌 검증 + 연구자 감사 패널]로 이어서 완성해 줘.
```

> **테스트 핵심 팁**: `Level 6` 완성본을 받아본 직후, 맨 아래 전환 질문에 **`"같은 분석 결과를 바탕으로 Level 3으로 내려서 경쟁 해석 후보 3가지를 보여줘"`** 또는 **`"Level 1 Python 코드를 보여줘"`**라고 이어서 물어보세요. 하나의 원고에서 해석·통계표·실행 코드까지 흔들림 없이 역추적되는 RER의 진가를 바로 확인할 수 있습니다.

---

## 어디에서, 어떤 모델로 써야 할까? (Level 6 최소 권장 환경 — 3사 비교)

`Level 1–4`는 일반 웹 채팅에서도 충분히 활용할 수 있지만, **최종 `Level 6`(4–5블록 Python 전수 실행 + 30–50편 실존 문헌·DOI·OA 역검증 + 고해상도 그래프 및 `.docx` 조판)**을 100% 끝까지 발휘하려면 **일반 웹 채팅보다 로컬 에이전트/IDE 환경**(예: Gemini 웹보다 **Google Antigravity**, ChatGPT 웹보다 **OpenAI Codex**, Claude 웹보다 **Claude Code**)을 강력히 권장합니다.

| 제공사 | 최우선 추천 환경 *(Full Level 6)* | 웹 채팅 대안 *(분할·경량 Level 6)* | 최소 권장 모델 *(권장 플래그십)* | 최소 사고/추론 단계 *(Reasoning / Thinking)* | 필수 활성화 기능 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google (Gemini)** | **Google Antigravity** *(또는 Gemini CLI)* + `SKILL.md` | Gemini 웹 (`gemini.google.com`) + 마스터 프롬프트 | **Gemini Pro / Thinking 계열** *(Antigravity 권장: **Gemini 4 Carbon** 또는 **Orchestrator / Argon**)* | **`High` 이상** *(Pass 6A–6C 권장: **`xHigh`**)* | 로컬 Python 실행(또는 코드 실행) + 실시간 웹/OpenAlex 검색 |
| **OpenAI (ChatGPT)** | **OpenAI Codex** *(CLI / IDE / Cloud)* + `SKILL.md` | ChatGPT 웹 (`chatgpt.com`, Work / Chat) + 마스터 프롬프트 | **GPT-6 Sol** 이상 *(권장: **GPT-6 Astra / Pro**)* | **Reasoning Effort `high` 이상** *(Pass 6A–6C 권장: **`xhigh` / `max`**)* | Python(Data Analysis) + Web Search |
| **Anthropic (Claude)** | **Claude Code** *(CLI / IDE)* + `SKILL.md` | Claude 웹/데스크톱 (`claude.ai`) + 마스터 프롬프트 | **Claude Sonnet** 이상 *(권장: **Claude Opus**, 예: 5.5 계열)* | **Extended / Adaptive Thinking ON + `/effort high` 이상** *(권장: **`xhigh` / `max`**)* | 코드 실행(Analysis Tool) + Web Search |

> **모델·사고단계 선택 시 주의사항 (Level 6 기준)**
> - **경량·고속 모델 제외 권장**: Flash 전용, Instant, Luna/Terra, Haiku 같은 경량 모델이나 사고/추론 끔(`none` / `low`) 모드에서는 4–5블록 통계 교차검증, VIF/Ridge 공선성 감사, `Conclusion → Introduction` 역방향 재정렬, 30–50편 문헌 인용 전수 대조가 축약되거나 생략될 수 있습니다.
> - **웹 채팅에서 `Level 6`를 돌릴 때**: 한 번의 답변에 4,000단어 원고와 40편 문헌을 모두 담으면 플랫폼 출력 한도에 걸릴 수 있으므로, 위 예시처럼 **2–3턴으로 나누어 출력**하도록 요청하면 완성도가 크게 올라갑니다.
> - **환경별 기대 산출물 차이**:
>   - **에이전트/IDE (`Antigravity`, `Codex`, `Claude Code`)**: 실제 로컬 Python 전수 계산 + OpenAlex/학술 API 실시간 30–50편 검증 + 고해상도 PNG 그래프 + 학술지 투고형 `.docx` 파일까지 원스톱 생성.
>   - **일반 웹 채팅 (`Gemini`, `ChatGPT`, `Claude` 웹)**: 코드 실행·웹 검색 토글이 켜진 상태에서 Markdown 원고와 핵심 표·10–25편 검증 레퍼런스 생성 (검색 미지원 시 DOI 날조 대신 `[문헌검색 재검증 필요]` 슬롯으로 안전하게 표시).

---

## 저장소 구조

```text
rer/
├── README.md                          # 영문 메인 소개
├── README_KO.md                       # 국문 메인 소개 (현재 문서)
├── LICENSE                            # Apache-2.0 라이선스
├── CITATION.cff                       # 논문·연구 활용 시 인용 표기 메타데이터 (ORCID · DOI 포함)
├── skills/
│   └── rer/
│       ├── SKILL.md                   # v2.0 듀얼 트랙 Agent Skill 라우터
│       └── references/
│           ├── track_data.md          # Track D: 실험·관측 원데이터 연구 모듈
│           └── track_lit.md           # Track L: 문헌조사·공개데이터 연구 모듈
├── prompts/
│   ├── rer_master_prompt.md           # 웹 채팅 복붙용 마스터 프롬프트 — Track D (영문 + 국문)
│   └── rer_literature_prompt.md       # 웹 채팅 복붙용 마스터 프롬프트 — Track L (영문 + 국문)
└── examples/
    ├── sample_experiment_data.csv     # 가상 모의 샘플 데이터 (데이터가 전혀 없을 때만 제한적 참고용)
    └── walkthrough_L6_to_L1.md        # Level 6 → Level 3 → Level 2 → Level 1 축약 역추적 구조 시연
```

---

## 포함된 역추적 구조 시연 살펴보기 (축약 예시 문서)

[`examples/walkthrough_L6_to_L1.md`](examples/walkthrough_L6_to_L1.md)를 클릭하시면 가상 모의 데이터([`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv))를 대상으로 실제 Python 검증을 거친 **읽기용 역추적 구조 시연 문서**를 바로 확인하실 수 있습니다.
- 선형 상관분석에서는 경계선($r = -0.426, p = 0.0542$)으로 보이는 `EY–관능 점수` 관계가 2차 회귀($R^2 = 0.720$)에서 뚜렷한 최적점을 드러내는 과정
- 소표본 파일럿(`Ultra_Light`, $n = 3, p = 0.0763$)과 굴절계 오차 경계(`Light vs Medium` $\Delta\text{TDS} = 0.030\%$)에 `[RESEARCHER CHECK REQUIRED]`가 자동 작동하는 방식
- Level 6 논문 문장에서 Level 3 경쟁 해석, Level 2 통계표, Level 1 Python 코드로 이어지는 역추적 연결 구조

> **중요 안내 — 이 시연 문서는 '축약(Condensed) 예시'일 뿐 실제 Level 6 출력이 아닙니다**:
> `walkthrough_L6_to_L1.md`는 `Level 6 → Level 3 → Level 2 → Level 1` 역추적 흐름을 한 페이지에서 빠르게 보여주기 위해, 학술적 의미가 없는 가상 데이터를 바탕으로 서론·방법·고찰을 의도적으로 짧게 **축약(`Condensed`)**해 둔 구조 안내 문서입니다.
> **실제 RER v1.1.0 `Level 6`는 축약본으로 출력되지 않으며**, 약 3,500–5,000단어 분량의 JACS 원저 학술 줄글, `M&M ↔ R&D` 1:1 소챕터와 표·그래프, `Conclusion → Introduction` 역방향 재정렬, 30–50편의 실존 검증 레퍼런스, 분리된 연구자 감사 패널까지 완전한 논문 초안으로 생성됩니다.
> 특히 **연구자 본인의 실제 실험 데이터**와 **지향하는 방향성이 담긴 참고논문 3–5편**으로 직접 실행해 보시면, 가상 데이터 시연보다 훨씬 깊이 있고 설득력 높은 결과물을 확인하실 수 있습니다.

---

## 향후 로드맵

- **v1.0.0**: 핵심 6단계 워크플로우, 역추적 루프, 듀얼 포맷(`SKILL.md` + 웹 마스터 프롬프트), 검증 완료된 샘플 시연 공개
- **v1.1.0–v1.1.1**: 모의 심사(Reviewer #2) 및 실제 출판 GC/MS 데이터 실전 검증 반영 — JACS 원저 문체 규칙, `M&M ↔ R&D` 1:1 소챕터, 4–5블록 루틴 분석 → 선별 종합, Level 6 3-Pass, 3사 모델·사고단계 권장표, 공식 Zenodo DOI 발급
- **v2.0.0 (현재 버전)**: **듀얼 트랙 확장 (`Track D` + `Track L: 문헌조사형 연구`)** — 오리지널 실험 데이터 없는 문헌조사형 파이프라인 신규 탑재, 1-질문 빠른 시작 게이트(`완전자동 기본 설정` vs `세부 옵션 직접 선택`), 문헌 규모 프리셋(`Scale 1: 30–50편`, `Scale 2: 80–150편`, `Scale 3: 직접 입력`), IMRaD 대 서술형 수식 실측 적합도, `Full Auto` vs `Guided Gate ◆`, 9대 문헌 안전장치(핵심 문헌 병렬 전문 대조 감사·문헌유형 게이트·자기 프레임워크 투명 고지·공개 데이터셋 중복 경고), 에이전트 터미널 승인 최소화 통합 실행 규칙 반영
- **v2.1 (예정)**: 연구 분야별(생명과학, 식품·분석화학, 임상·관찰, 사회과학) 분석 기법 매핑 템플릿 및 원클릭 `.docx`/PDF 자동 조판 스크립트 제공

---

## 저자, 소속 및 인용

- **저자**: 이승훈 (Seung-Hun Lee) — **과학커피연구소 (Science Coffee Institute, SCI)** | **ORCID**: [0000-0001-7811-0523](https://orcid.org/0000-0001-7811-0523)
- **YouTube**: [@sciencecoffeeinstitute](https://www.youtube.com/@sciencecoffeeinstitute)
- **저장소**: [github.com/leesh45337/rer](https://github.com/leesh45337/rer)
- **DOI**: [10.5281/zenodo.24977075](https://doi.org/10.5281/zenodo.24977075)
- **라이선스**: [Apache License 2.0](LICENSE)
- **인용**: 연구, 강의, 연구실 세미나에 RER 워크플로우를 활용하실 경우 공식 DOI([`10.5281/zenodo.24977075`](https://doi.org/10.5281/zenodo.24977075)), GitHub의 **"Cite this repository"** 버튼, 또는 아래 인용 형식을 그대로 복사해 사용해 주세요.

**APA 형식**
```text
Lee, S.-H. (2026). RER: Reverse Engineering Research — An Open Dual-Track 6-Level AI-Assisted Scientific Research Workflow (Version 2.0.0). Science Coffee Institute (SCI). https://doi.org/10.5281/zenodo.24977075
```

**BibTeX 형식**
```bibtex
@software{lee_2026_rer,
  author       = {Lee, Seung-Hun},
  title        = {{RER: Reverse Engineering Research — An Open Dual-Track 6-Level AI-Assisted Scientific Research Workflow}},
  year         = 2026,
  publisher    = {Zenodo},
  version      = {2.0.0},
  doi          = {10.5281/zenodo.24977075},
  url          = {https://doi.org/10.5281/zenodo.24977075}
}
```
