# DataCo Supply Chain Delivery Delay Analysis

글로벌 공급망 주문·배송 데이터(180,519건)로 **배송 지연 원인을 진단하고, 주문 시점 정보만으로 지연 위험을 예측**한 프로젝트입니다.

## Dataset
- Kaggle: [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
- 규모: 180,519행 × 53열

## Key Findings (EDA)
- 전체 배송 지연율(`Late delivery`): **54.8%** (`Late_delivery_risk`와 동일)
- 적자 주문(`Benefit per order < 0`): **33,784건 (18.7%)**, 총 손실 **-$3,883,547.35** (평균 -$114.95 / 중앙값 -$57.37)
- 배송 방식별 실제 지연율 및 SLA 갭:
  - **First Class:** 지연율 **95.3%** (예정 1.0일 vs 실제 평균 2.000일)
  - **Second Class:** 지연율 **76.6%** (예정 2.0일 vs 실제 평균 3.991일)
  - **Same Day:** 지연율 **45.7%** (예정 0.0일 vs 실제 평균 0.478일)
  - **Standard Class:** 지연율 **38.1%** (예정 4.0일 vs 실제 평균 3.996일)
- 결론: Second Class와 Standard Class의 실제 배송일이 거의 같아, **비현실적인 예정 배송일(SLA) 설정**이 배송 지연의 핵심 원인

![Promised vs Actual Shipping Days by Shipping Mode](01_sla_gap.png)

## Baseline Modeling (RandomForest · 데이터 누수 제거)
- 제외 컬럼: `Delivery Status`, `Days for shipping (real)` 등 사후 정보 제거
- 분할: Train 144,415 / Test 36,104 (80:20, Stratified, 90 encoded features)
- 성능: **Accuracy 0.7205** · **ROC-AUC 0.7865**
  - 지연(`1`) Precision **0.857** / Recall **0.588** / F1 **0.698**
  - 정상(`0`) Precision **0.638** / Recall **0.881** / F1 **0.740**
- 상위 중요 변수 (Feature Importance):
  1. `Days for shipment (scheduled)`: **0.4035**
  2. `Shipping Mode_Standard Class`: **0.2632**
  3. `Shipping Mode_Second Class`: **0.0846**
  4. `order_hour`: **0.0775**
  5. `Shipping Mode_Same Day`: **0.0613**

## Tech Stack
- Python · pandas · numpy · scikit-learn · matplotlib
