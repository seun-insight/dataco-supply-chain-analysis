# DataCo Supply Chain — Delivery Delay Analysis

> **DataCo Smart Supply Chain** 주문·배송 데이터(`180,519`건 × `53`열)로 배송 지연의 구조적 원인을 진단하고, 주문 시점 정보만으로 지연 위험을 예측한 뒤, 현실적인 SLA 재설정 시나리오를 시뮬레이션한 프로젝트입니다.

**한눈에 보기**

- 전체 배송 지연율 **54.8%** — 핵심 원인은 배송 성과가 아닌 **비현실적인 약속 배송일(SLA)** 설정
- `Same Day` 주문은 **정오 12시 컷오프**: 오전 주문 지연율 **0.0%** vs 오후 주문 **95.6%**
- 데이터 누수 제거 + `Order Id` 기준 `GroupShuffleSplit` 검증 → 최종 모델 **Test ROC-AUC 0.7708**, 과적합 Gap **0.0047**
- SLA 현실화 시나리오 적용 시 지연율 **54.8% → 30.2%** (**-24.6%p**)

---

## 1. Dataset

| 항목 | 내용 |
|---|---|
| 데이터 | [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle) |
| 규모 | **180,519행 × 53열** |
| 예측 타깃 | `Late_delivery_risk` (1 = 지연) — `Delivery Status = 'Late delivery'`와 동일 |
| 원본 파일 | `DataCoSupplyChainDataset.csv` (encoding `latin-1`) — 대용량 CSV는 저장소에 포함하지 않음(`.gitignore`의 `*.csv`) |

---

## 2. EDA — 핵심 현황

**배송 상태 분포 (`Delivery Status`)**

| Delivery Status | 비율 |
|---|---:|
| Late delivery | **54.8%** |
| Advance shipping | 23.0% |
| Shipping on time | 17.8% |
| Shipping canceled | 4.3% |

- **전체 배송 지연율: 54.8%** (`Late_delivery_risk = 1`, 0은 45.2%) — 절반 이상의 주문이 지연

**적자 주문 (`Benefit per order < 0`)**

| 지표 | 값 |
|---|---:|
| 적자 주문 건수 | **33,784건 (18.7%)** |
| 총 손실 합계 | **-$3,883,547.35** |
| 평균 / 중앙값 | -$114.95 / -$57.37 |
| 최솟값 | -$4,274.98 |

- 적자율은 배송 방식(`0.183~0.189`), 결제 유형(`0.184~0.188`), 마켓(`0.186~0.189`), 할인율 구간(`0.184~0.190`)별로 거의 평평해 뚜렷한 패턴이 없었습니다.
- 따라서 패턴이 뚜렷한 **배송 지연**을 메인 타겟으로 선정했습니다.

---

## 3. Insight 1 — 비현실적인 SLA 갭

![Promised vs Actual Shipping Days by Shipping Mode](01_sla_gap.png)

| Shipping Mode | 주문 수 | 평균 약속일 (`Days for shipment (scheduled)`) | 평균 실제일 (`Days for shipping (real)`) | 지연율 |
|---|---:|---:|---:|---:|
| First Class | 27,814 | 1.0일 | **2.000일** | **95.3%** |
| Second Class | 35,216 | 2.0일 | **3.991일** | **76.6%** |
| Same Day | 9,737 | 0.0일 | **0.478일** | **45.7%** |
| Standard Class | 107,752 | 4.0일 | **3.996일** | **38.1%** |

- `Second Class`(약속 2일)와 `Standard Class`(약속 4일)의 **실제 평균 배송일이 약 4.0일로 거의 동일**(3.991 vs 3.996)합니다.
- `First Class`은 1일을 약속하지만 실제로는 평균 2.000일이 걸리고, `Same Day`는 0일을 약속하지만 실제로는 0.478일이 걸립니다.
- 즉 지연의 상당 부분은 배송 성과 자체보다 **실제 배송 소요와 동떨어진 약속 배송일(SLA) 설정**에서 비롯됩니다.

---

## 4. Insight 2 — `Same Day` 정오 12시 컷오프

![Late Delivery Rate by Order Hour (0~23h)](03_order_hour_cutoff.png)

- 주문 시간대별 지연율은 `11시` **0.511** → `12시` **0.595**로 **+8.4%p** 급증하며, 12시가 뚜렷한 경계로 나타납니다.
- 오전(0~11시) vs 오후(12~23시)를 배송 방식별로 나눠 검증한 결과:

| Shipping Mode | 오전 (0~11시) | 오후 (12~23시) |
|---|---|---|
| First Class | 13,579건 · 0.954 | 14,235건 · 0.953 |
| Second Class | 17,584건 · 0.770 | 17,632건 · 0.763 |
| Standard Class | 54,152건 · 0.379 | 53,600건 · 0.382 |
| **Same Day** | **5,080건 · 0.000 (0.0%)** | **4,657건 · 0.956 (95.6%)** |

- 다른 배송 방식은 오전·오후 지연율이 사실상 동일한 반면, **`Same Day`만 오전 0.0% vs 오후 95.6%**로 완전히 갈립니다.
- `Same Day`는 **정오 12시 이전 주문만 당일 배송**이 가능하고, 12시 이후 주문은 사실상 다음 날 처리되는 운영 컷오프가 있다고 해석할 수 있습니다.

---

## 5. 예측 모델링 & 검증 전략

### 5.1 데이터 누수 제거 & Baseline

- `Delivery Status`, `Days for shipping (real)` 등 **주문 시점에는 알 수 없는 사후 정보 컬럼을 제외**하고, 주문 시점 피처만 사용했습니다.
- 초기 Baseline: Stratified 랜덤 분할(Train 144,415 / Test 36,104, 80:20), 90개 인코딩 피처, `RandomForestClassifier(max_depth=12)`
  - **Accuracy 0.7205 · ROC-AUC 0.7865**
  - 기본 임계값 `0.50`: Precision **0.857** / Recall **0.588** / F1 **0.698**
  - 임계값 `0.40` 조정: Precision **0.672** / Recall **0.800** / F1 **0.730**
- 상위 중요 변수: `Days for shipment (scheduled)` 0.4035, `Shipping Mode_Standard Class` 0.2632, `Shipping Mode_Second Class` 0.0846, `order_hour` 0.0775, `Shipping Mode_Same Day` 0.0613

**예측 확률 분포 (`02_prob_distribution.png`)**

![Predicted Probability Distribution (Late Delivery)](02_prob_distribution.png)

- 예측 확률이 약 `0.46~0.62` 구간에서 비어 있는 **이봉(bimodal) 분포**를 보입니다. 그래서 임계값을 `0.50`에서 `0.40`으로 낮추면 Recall이 0.588 → 0.800으로 크게 오르고 F1도 0.698 → 0.730으로 개선됩니다.

### 5.2 과적합 진단

- 깊이 무제한 RandomForest: **Train AUC 1.0000 vs Test AUC 0.8289 (Gap 0.1711)** — 랜덤 분할에서는 과적합이 크게 나타났습니다.

### 5.3 최종 검증 — `Order Id` 기준 `GroupShuffleSplit`

같은 주문(`Order Id`)이 Train/Test에 섞이지 않도록 그룹 분할을 적용하고(Test 35,869 · Train 144,650, **겹치는 `Order Id` 0건**), 가설 기반 파생변수 `is_afternoon`, `same_day_afternoon`을 추가해 최종 모델 3종을 비교했습니다.

| Model | Train AUC | Test AUC | Gap | Precision@0.4 | Recall@0.4 | F1@0.4 |
|---|---:|---:|---:|---:|---:|---:|
| **LogisticRegression (Scaled)** | 0.7755 | **0.7708** | **0.0047** | 0.645 | **0.816** | **0.721** |
| RandomForest (depth=12) | 0.8266 | 0.7693 | 0.0572 | 0.698 | 0.723 | 0.710 |
| HistGradientBoosting (depth=6) | 0.8020 | 0.7666 | 0.0355 | 0.697 | 0.713 | 0.705 |

- **최종 채택: `LogisticRegression (Scaled)`** — 과적합이 거의 없고(Gap 0.0047), 해석이 용이하며, Test AUC·Recall·F1 모두 가장 높습니다.

---

## 6. SLA 개선 시뮬레이션

![Late Delivery Rate Under Realistic SLA Scenarios](04_sla_simulation.png)

| Scenario | 변경 내용 | Late Rate | 감소 |
|---|---|---:|---:|
| As-Is (Current SLA) | 현재 SLA | **54.8%** | — |
| S1: Same Day PM +1d | `Same Day` 오후(12시 이후) 주문 약속일 +1일 | **52.4%** | -2.4%p |
| S2: + First Class +1d | + `First Class` 약속일 1일 → 2일 | **37.7%** | -17.1%p |
| S3: + Second Class +2d | + `Second Class` 약속일 2일 → 4일 | **30.2%** | **-24.6%p** |

> **계산 기준:** 시나리오 지연율은 취소 주문(`Shipping canceled`)을 지연에서 제외한 `(Days for shipping (real) > new_sla) & (Delivery Status != 'Shipping canceled')` 기준입니다(취소 미발생 가정). As-Is `54.8%`는 전체 주문의 `Late_delivery_risk` 평균입니다.

---

## 7. 프로젝트 구조

```
.
├── 01_eda.ipynb               # EDA: 데이터 개요, 배송 상태·지연율, 적자 주문 분석, 배송방식별 SLA 갭 → 01_sla_gap.png
├── 02_modeling.ipynb          # 누수 제거 Baseline RF, 임계값 분석, 과적합 진단, 주문시간대·컷오프 검증 → 02_prob_distribution.png, 03_order_hour_cutoff.png
├── 03_final_simulation.ipynb  # Order Id GroupShuffleSplit 최종 모델 비교 + SLA 개선 시뮬레이션 → 04_sla_simulation.png
├── 01_sla_gap.png
├── 02_prob_distribution.png
├── 03_order_hour_cutoff.png
├── 04_sla_simulation.png
├── README.md
└── .gitignore                 # *.csv, .DS_Store
```

## 8. 재현 방법 (How to Reproduce)

1. Kaggle에서 `DataCoSupplyChainDataset.csv`를 내려받아 저장소 루트에 둡니다 (저장소에는 커밋되지 않음).
2. Python 3.11.5 환경에서 `pandas`, `numpy`, `scikit-learn`, `matplotlib`을 설치합니다.
3. 노트북을 순서대로 실행합니다: `01_eda.ipynb` → `02_modeling.ipynb` → `03_final_simulation.ipynb`.
   - 각 노트북은 실행 시 위 차트 PNG를 저장소 루트에 같은 파일명으로 다시 생성합니다.
   - 차트의 한글 라벨은 `AppleGothic` 폰트를 사용하므로, 다른 OS에서는 노트북 상단의 `font.family` 설정을 환경에 맞는 한글 폰트로 바꿔 주세요.

---

## Tech Stack

- **Python** · pandas · numpy · scikit-learn · matplotlib
