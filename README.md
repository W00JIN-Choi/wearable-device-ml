# 패치형 ECG(Hi-Cardi) 생체신호 기반 심신 상태 분류

> 패치형 심전도 센서(Hi-Cardi, 250Hz)로 직접 측정한 생체 데이터를 정제하고, 청각 자극(**백색소음 vs 빠른 템포 음악**)에 따른 심신 상태 차이를 머신러닝으로 분류·검증한 개인 프로젝트입니다.

---

## 1. 프로젝트 개요

- **목표**: 패치형 ECG 센서에서 수집되는 심박수(HR), RR 간격, 호흡, 원시 심전도 데이터를 활용해 **백색소음 청취 상태(Label 0)**와 **빠른 음악 청취 상태(Label 1)**를 이진 분류
- **측정 설계**: 일별 생체 리듬 편차를 통제하기 위해 매일 밤 10시 이후 동일 환경에서 총 7회차(S1~S7) 직접 착용·측정

---

## 2. 핵심 전처리 및 모델 검증 설계

### ① 센서 노이즈 및 통신 패킷 정제
- **패치 이탈·움직임 제거**: 패치 탈착 신호(`Lead-off`)와 격한 신체 움직임(`Motion Status`) 구간 필터링
- **수신 튐 보정**: 5초 크기 중앙값 필터(`Rolling Median`) 적용
- **중복 패킷 제거**: 통신 패킷 특성상 중복 수신되는 RR 데이터를 필터링(`rr[j] != rr[j-1]`)해 순수 심박 간격(True Beats) 추출

### ② 1:1 Delta 정규화 & 데이터 누수(Data Leakage) 방지
- **1:1 Delta 정규화**: 매일 달라지는 신체 컨디션·기저 심박수 편차를 제거하기 위해 자극(Task) 구간에서 해당 세션의 기저(Base) 평균값을 차감
- **세션 단위 Hold-out 분할**: 30초 윈도우(10초 오버랩) 시계열 데이터를 무작위 분할할 경우 발생하는 데이터 누수를 막기 위해 **S1~S4(학습 671행) / S6~S7(평가 395행)**으로 날짜 단위 완전 분리

### ③ 이상치(S5) 생리학적 원인 규명
- 5회차(S5)에서 백색소음 청취 시 오히려 심박수가 상승하는 역전 현상 발견 → 센서 불량이 아닌 **시험기간 수면 부족·피로 누적**에 의한 신체 컨디션 저하임을 규명하고 학습 신뢰도 확보를 위해 합리적으로 배제

---

## 3. 실험 결과 요약

| 분류 모델 | 테스트 정확도 (Accuracy) | 비고 |
| :--- | :---: | :--- |
| **Logistic Regression** | **68.86%** | 최고 성능 (Macro F1: 0.6882) |
| Random Forest Classifier | 61.52% | 최상위 중요 피처: `pNN50`, `Mean_RR`, `Raw_Energy` |
| Support Vector Machine (RBF) | 60.76% | `StandardScaler` 적용 |

---

## 4. 폴더 구조

```text
.
├── docs/
│   └── Wearable_ECG_ML_Report.pdf        # 최종 실험·분석 보고서 (PDF)
├── src/
│   ├── ecg_classification_baseline.ipynb # 기본 파이프라인 노트북
│   ├── ecg_classification_baseline.py    # 기본 파이프라인 스크립트
│   ├── ecg_classification_advanced.ipynb # 1:1 Delta 정규화·검증 고도화 노트북
│   └── ecg_classification_advanced.py    # 1:1 Delta 정규화·검증 고도화 스크립트
└── README.md
```

---

## 5. 사용 기술

- **Hardware**: Hi-Cardi 패치형 ECG 센서 (250Hz)
- **Language & ML**: Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
