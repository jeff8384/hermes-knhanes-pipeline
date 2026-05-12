---
name: knhanes-data-handling
description: "Survey-design-aware analysis of KNHANES (Korea National Health and Nutrition Examination Survey) data. Enforces 5 pre-registered rules: WEIGHTING, POOLING, CONVERSION, DOMAIN, MAPPING."
version: 1.0.0
author: HEM Pharma Research Pipeline
license: MIT
metadata:
  hermes:
    tags: [knhanes, korean-health, survey-data, biostatistics, R, meta-analysis]
    related_skills: [meta-analysis-r, quarto-paper, research-paper-writing]
---

# KNHANES Data Handling

KNHANES (국민건강영양조사) 데이터를 R `survey` 패키지로 분석할 때 적용되는 5종 사전 규칙. **규칙 위반 = 결과 무효 = 강제 block**. 각 규칙의 세부 사양은 한국질병관리청 발행 **KNHANES 제9기 이용지침서** (`references/knhanes-9th-user-manual.pdf`) 를 authoritative source 로 한다.

## Goal

KNHANES 원시 데이터에서 통계적으로 유효한 효과크기(effect size)·표본추정치를 산출하고, Quarto 챕터로 재현 가능한 형태로 보존한다.

## Constraints

- **모든 통계량은 survey design 가중치를 적용해 계산** (raw `mean()`, `lm()` 금지)
- **여러 cycle 통합 시 통합 가중치 정책 명시**
- **변수 단위·코드는 명시적 변환 후 사용**
- **부분집합 분석은 `subset(svydesign)` 또는 `svyby`로 처리**
- **Cross-cycle 변수는 매핑 테이블로 정렬 후 사용**
- 분석 코드는 모두 Quarto chunk 로 작성하여 재현성 확보
- `renv::snapshot()` 으로 패키지 환경 고정

## Prerequisites

```r
# 필수 R 패키지
install.packages(c("survey", "dplyr", "haven", "renv"))

# Quarto 통합
install.packages("quarto")
```

KNHANES 데이터 파일 (사용자 다운로드):
- `HN<cycle>_ALL.sav` (SPSS) 또는 `.dta` (Stata) 또는 `.csv`
- 가중치 컬럼: `wt_itvex` (건강설문), `wt_hs` (검진), `wt_dr1`/`wt_dr2` (영양 1·2일차)
- 설계 변수: `psu` (1차 추출단위), `kstrata` (층화변수)

---

## 5 Pre-Registered Rules

### RULE 1 — WEIGHTING

**Goal**: 모든 통계 추정량은 KNHANES 표본설계 가중치를 반영해 모집단 추정치로 산출.

**Required pattern**:
```r
library(survey)

# 분석 전 svydesign 객체 생성 필수
design <- svydesign(
  ids    = ~psu,
  strata = ~kstrata,
  weights = ~wt_itvex,   # 분석 목적에 맞는 가중치 선택
  data   = knhanes_df,
  nest   = TRUE          # KNHANES 표본설계상 필수
)

# 모든 분석은 svy* 함수 사용
svymean(~variable, design)
svyby(~outcome, ~group, design, svymean)
svyglm(outcome ~ predictor, design, family = quasibinomial())
```

**Forbidden**:
```r
mean(knhanes_df$variable)            # ❌ 가중치 무시
lm(y ~ x, data = knhanes_df)          # ❌ 표본설계 무시
prop.table(table(knhanes_df$x))      # ❌ 비가중 비율
```

**Block trigger**: 분석 코드에 `svydesign()` 호출이 없거나, `svy*` 계열이 아닌 함수로 KNHANES 데이터에 직접 통계 산출 시 즉시 `kanban_block(reason="WEIGHTING violation: svydesign not applied")` 호출.

**가중치 선택 표** (제9기 이용지침서 §4 참조):
| 분석 영역 | 사용 가중치 |
|----------|------------|
| 건강설문만 | `wt_itvex` |
| 검진조사만 | `wt_hs` |
| 영양조사 1일차 | `wt_dr1` |
| 영양조사 2일차 | `wt_dr2` |
| 건강설문 + 검진 결합 | `wt_hs` (검진 가중치) |
| 검진 + 영양 결합 | 이용지침서 §4.5 결합가중치 공식 |

---

### RULE 2 — POOLING

**Goal**: 여러 cycle (연도) 데이터 통합 시 통합 가중치를 재계산하고 정책을 명시.

**Required pattern** (제9기 이용지침서 §6 통합 분석 권고):
```r
# N개 cycle 통합 시 통합 가중치 = 원 가중치 / N
knhanes_pooled <- bind_rows(knhanes_22, knhanes_23, knhanes_24) %>%
  mutate(
    wt_combined = wt_itvex / 3,   # 3개 cycle 통합
    cycle_year  = factor(cycle_year)
  )

design_pooled <- svydesign(
  ids    = ~psu,
  strata = ~interaction(kstrata, cycle_year, drop = TRUE),  # cycle별 strata
  weights = ~wt_combined,
  data   = knhanes_pooled,
  nest   = TRUE
)
```

**Forbidden**:
- 가중치 미조정 단순 `bind_rows()` 후 분석
- cycle 정보 없이 strata 통합
- cycle 간 변수 정의가 다른 채로 통합 (→ RULE 5 MAPPING 위반)

**Block trigger**: 통합 분석인데 `wt_combined` (또는 동등 변수) 계산 코드가 없거나, strata가 cycle을 반영하지 않으면 block.

---

### RULE 3 — CONVERSION

**Goal**: 변수 단위·코딩이 분석 목적에 맞게 명시적으로 변환되어야 함.

**Required pattern**:
```r
knhanes_df <- knhanes_df %>%
  mutate(
    # 단위 변환 명시
    cholesterol_mmol = total_chol_mgdl * 0.02586,  # mg/dL → mmol/L
    bmi              = weight_kg / (height_cm/100)^2,
    
    # 코딩 변환 (KNHANES 코드 → 의미 변수)
    sex_label = factor(sex, levels = c(1, 2), labels = c("Male", "Female")),
    
    # 결측치 코드 명시 처리 (KNHANES: 9, 99, 999 등이 무응답/모름)
    income_clean = na_if(income, 9),
    
    # 연령 그룹화
    age_group = cut(age, breaks = c(0, 18, 40, 65, Inf),
                    labels = c("Child", "YoungAdult", "MidAge", "Older"))
  )
```

**Forbidden**:
- raw 변수 (코드 그대로) 를 회귀모델에 직접 투입
- 결측치 코드를 실제 값으로 처리
- 단위 변환 없이 다른 단위 변수와 합산·비교

**Block trigger**: 분석 사용 변수 중 변환 함수 호출이 없는 raw 변수가 발견되면 block. 단, 이미 의미를 갖는 연속변수(예: age) 는 예외.

---

### RULE 4 — DOMAIN

**Goal**: 부분집합(subpopulation) 분석 시 전체 설계 구조를 보존해 표준오차를 정확히 계산.

**Required pattern**:
```r
# 옵션 A: subset() on svydesign
design_male <- subset(design, sex == 1)
svymean(~bmi, design_male)

# 옵션 B: svyby() with domain
svyby(~bmi, ~sex, design, svymean)
```

**Forbidden**:
```r
# ❌ filter() 후 svydesign 재생성: 표준오차 과소추정
knhanes_male <- filter(knhanes_df, sex == 1)
design_wrong <- svydesign(..., data = knhanes_male)
```

**이유**: `filter()` 는 모집단 구조(strata·PSU)를 깨뜨림. KNHANES 의 신뢰구간 계산은 전체 strata 정보를 요구.

**Block trigger**: 분석 코드에 `subset(svydesign(...), ...)` 또는 `svyby` 가 아닌 방식으로 부분집합 분석이 발견되면 block. 즉, `filter()` → `svydesign()` 패턴은 즉시 위반.

**예외**: 분석 전 data cleaning (결측치 제거, 변수 변환) 단계의 `filter()` 는 허용. 부분집단 *분석* 단계의 `filter()` 만 차단.

---

### RULE 5 — MAPPING

**Goal**: Cross-cycle 분석 시 변수명·코딩이 cycle 간 다르면 명시적 매핑 테이블로 정렬.

**Required pattern**:
```r
# 매핑 테이블 정의 (Quarto chunk 또는 별도 yaml)
variable_mapping <- tibble::tribble(
  ~concept,         ~cycle_7,           ~cycle_8,           ~cycle_9,
  "smoking_status", "BS3_1",            "BS3_1",            "BS3_1",
  "diabetes_diag",  "DI1_dg",           "DI1_dg",           "DI1_dg",
  "vitamin_d",      NA,                 "VD_25OHD",         "VD_25OHD",  # 7기엔 없음
  # ...
)

# 매핑 적용 + 가용 cycle만 통합
applicable_cycles <- variable_mapping %>%
  filter(!is.na(cycle_7) & !is.na(cycle_8) & !is.na(cycle_9))
```

**Forbidden**:
- 매핑 테이블 없이 cycle 7·8·9 변수 직접 결합
- 같은 concept 인데 cycle 별 코딩값이 다른 변수를 그대로 합산
- 매핑 테이블이 incomplete 한데 fallback 정책 명시 없이 분석 강행

**Block trigger**: Cross-cycle 분석인데 매핑 테이블 객체(`variable_mapping` 또는 동등)가 분석 코드에 없거나, `applicable_cycles` 같은 cycle-가용성 필터 단계가 누락되면 block.

---

## Decision Tree: When to `kanban_block`

```
Is data multi-cycle?  →  Yes  →  POOLING applied?     → No → BLOCK ("POOLING violation")
                                  ↓ Yes
                                  MAPPING applied?    → No → BLOCK ("MAPPING violation")
                                  ↓ Yes
                                  
WEIGHTING applied?    →  No  →  BLOCK ("WEIGHTING violation: svydesign missing")
        ↓ Yes
Subpop analysis?      →  Yes  →  Using subset/svyby?  → No → BLOCK ("DOMAIN violation")
        ↓ No
Variables converted?  →  No  →  BLOCK ("CONVERSION violation: raw codes used")
        ↓ Yes
                                 PROCEED → compute effect sizes
```

Block 시 `reason` 에 위반 규칙명 명시 (예: `"WEIGHTING violation: svydesign() not called before svyglm() at line N"`). 위반 사례 발견은 즉시. 분석 다 끝나고 발견하면 retroactive block.

## Output Schema (`kanban_complete` metadata)

분석 task 완료 시 다운스트림 워커(meta-analyst, paper-drafter)가 dict로 파싱하므로 아래 형식 준수:

```python
kanban_complete(
    summary="KNHANES 9기 데이터로 <topic> 분석 완료. 5규칙 검증 통과, effect size <N>개 산출",
    metadata={
        "rules_applied": ["WEIGHTING", "POOLING", "CONVERSION", "DOMAIN", "MAPPING"],
        "rules_status": {
            "WEIGHTING":  {"applied": True, "weights_used": "wt_itvex"},
            "POOLING":    {"applied": True, "cycles": [9.1, 9.2, 9.3], "formula": "wt/N"},
            "CONVERSION": {"applied": True, "converted_vars": ["bmi", "chol_mmol", "age_group"]},
            "DOMAIN":     {"applied": True, "method": "subset(svydesign)"},
            "MAPPING":    {"applied": False, "reason": "single cycle, mapping N/A"}
        },
        "hypotheses_tested": 5,
        "effect_sizes": [
            {"id": "H1", "estimate": 1.42, "se": 0.18, "ci_lower": 1.07, "ci_upper": 1.88, "n": 7892, "outcome": "..."},
            # ...
        ],
        "quarto_chapters": [
            "analysis/01-data-prep.qmd",
            "analysis/02-eda.qmd",
            "analysis/03-meta-analysis.qmd"
        ],
        "renv_lock_path": "renv.lock",
        "violations": []   # 5규칙 위반 발견 시 [{rule, location, fix_suggestion}, ...]
    },
)
```

위반 발견 시 `violations` 채우고 `kanban_block` 으로 사람 호출.

## Gotchas

KNHANES 분석에서 흔히 빠지는 함정. 분석 시작 전에 모두 확인.

1. **`nest=TRUE` 누락**: `svydesign(..., nest=TRUE)` 안 쓰면 strata 안에서 PSU 가 중복되어 계산 실패. KNHANES 는 항상 `nest=TRUE`.

2. **결측치 코드 함정**: KNHANES 무응답·모름 코드 (`9`, `99`, `999`, `8888` 등) 를 실제 값으로 오인. cycle·변수별로 코드 의미가 다름 → 이용지침서 §3 결측치 처리 참조.

3. **건강설문 vs 검진 가중치 혼용**: 같은 분석에서 두 가중치를 혼합 사용 금지. 결합 분석 시 결합가중치 공식 적용 (이용지침서 §4.5).

4. **표본 크기 vs 모집단 추정치**: `svymean()` 결과는 모집단 추정. 그대로 "표본 N명에서 X%" 라고 보고하면 안 됨. "전국 만 N세 이상 추정 X% (95% CI ...)" 로 표현.

5. **인코딩 (CP949 vs UTF-8)**: KNHANES SPSS 파일 (`.sav`) 의 한글 라벨은 CP949. `haven::read_sav()` 시 `encoding = "EUC-KR"` 명시. CSV는 cycle 마다 다름.

6. **공개 vs 미공개 변수**: 일부 식별 가능 변수(시군구·동·생년월일 등) 는 일반 공개 데이터에 없음. 사전 가용성 확인 후 분석 계획. 미공개 변수 필요 시 별도 신청.

7. **`svyby()` 결과 객체 처리**: `svyby` 반환값은 data.frame 처럼 보이지만 attribute 가 풍부. `as.data.frame()` 으로 평탄화 시 표준오차 손실 가능.

8. **multiple comparison 보정**: KNHANES 로 다중 hypothesis 검정 시 `p.adjust()` 또는 사전등록된 가설만 검정 (이용지침서 권고 없으나 출판 시 reviewer 요구).

9. **연속 cycle 통합 시 sampling design 변경**: 표본설계는 cycle마다 미세 변경됨. 통합 시 이용지침서 §6 의 통합 가중치 공식을 반드시 사용. **임의로 단순평균하지 말 것**.

10. **세부 인구집단 추정 시 표본수 한계**: 도메인 분석 시 가중치 적용 후 n_eff 가 너무 작으면 (예: <100) 추정치 신뢰 불가. `degf()` 로 유효 자유도 확인.

11. **AI 활용 명시**: 분석 결과를 논문에 사용 시 Acknowledgments 에 AI 활용 명시 자동 추가 (quarto-paper 스킬과 연동). 위반 시 사전규칙 `AI_AUTHORSHIP_MISSING` 트리거.

## References

- `references/knhanes-9th-user-manual.pdf` — KNHANES 제9기 이용지침서 (authoritative source). 사용자가 KDCA 사이트에서 다운로드하여 배치
- [KNHANES 공식 사이트](https://knhanes.kdca.go.kr/) — 최신 cycle 데이터·이용지침서 배포
- [R survey 패키지 문서](https://cran.r-project.org/web/packages/survey/survey.pdf) — Lumley T. (저자)
- Lumley T. *Complex Surveys: A Guide to Analysis Using R* (Wiley, 2010)

## Related Skills

- `meta-analysis-r` — KNHANES 산출 effect size 를 PubMed effect size 와 통합 메타분석
- `quarto-paper` — Quarto 챕터를 IMRaD manuscript 로 통합
- `pubmed-search` — PubMed 에서 비교 가능한 기존 연구 발굴
- `research-paper-writing` (빌트인) — 논문 글쓰기 일반 가이드
