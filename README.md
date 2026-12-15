# 머신러닝 기반 기상 예측 오차 보정 모델
Machine Learning-Based Weather Forecast Bias Correction

## 1. 프로젝트 소개

기존 LDAPS 수치예보 모델의 다음 날 최고기온 예측 오차(Bias)를 머신러닝으로 학습하고, 예측한 Bias를 기존 예측값에 반영하여 예측 정확도를 개선하는 프로젝트입니다.

### 비교 모델

- LDAPS Baseline
- Station Correction
- Linear Regression
- Random Forest
- CatBoost

### 평가 지표

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

## 2. 데이터셋

- 데이터명: Bias Correction of Numerical Prediction Model Temperature Forecast
- 출처: UCI Machine Learning Repository
- 수집 기간: 2013~2017년 여름철
- 수집 지역: 서울 지역 25개 기상 관측소
- 원본 데이터: 7,752행 × 25열
- 데이터 파일: `data/Bias_correction_ucl.csv`

데이터 출처:
https://archive.ics.uci.edu/dataset/514/bias+correction+of+numerical+prediction+model+temperature+forecast

## 3. 저장소 구조

```
weather-bias-correction/
├── README.md
├── weather_bias_correction.ipynb
└── data/
    └── Bias_correction_ucl.csv
```

- `README.md`: 프로젝트 소개 및 실행 방법
- `weather_bias_correction.ipynb`: 데이터 전처리, 모델 학습, 성능 평가 및 시각화 코드
- `data/Bias_correction_ucl.csv`: 분석에 사용한 원본 데이터

## 4. 실행 환경

- Google Colab
- Python 3
- CPU 런타임

### 사용 라이브러리

- pandas
- numpy
- scikit-learn
- catboost
- matplotlib

CatBoost는 노트북 내 설치 코드를 통해 설치되므로 별도로 설치할 필요가 없습니다. GPU 또한 필요하지 않습니다.

## 5. 실행 방법 (Google Colab)

### STEP 1. Google Colab에서 노트북 열기

아래 링크를 클릭하여 프로젝트 노트북을 엽니다.

[Google Colab에서 실행하기](https://colab.research.google.com/github/parkge0397-ux/weather-bias-correction/blob/main/weather_bias_correction.ipynb)

또는 다음 방법으로 실행할 수 있습니다.

1. Google Colab(https://colab.research.google.com/) 에 접속합니다.
2. Google 계정으로 로그인합니다.
3. 상단 메뉴에서 `파일 → 노트 열기`를 선택합니다.
4. `GitHub` 탭을 선택합니다.
5. 아래 저장소 주소를 입력합니다.

   https://github.com/parkge0397-ux/weather-bias-correction

6. `main` 브랜치의 `weather_bias_correction.ipynb` 파일을 선택합니다.

### STEP 2. 런타임 설정

1. 상단 메뉴에서 `런타임 → 런타임 유형 변경`을 선택합니다.
2. 런타임 유형을 Python 3으로 설정합니다.
3. 하드웨어 가속기는 CPU(없음)로 설정합니다.
4. 설정을 저장하고 우측 상단의 `연결` 버튼을 클릭합니다.

### STEP 3. 데이터 경로 확인

데이터는 GitHub 저장소의 `data` 폴더에 저장되어 있으며, 노트북의 첫 번째 코드 셀에서 GitHub Raw URL을 통해 자동으로 불러옵니다.

```python
import pandas as pd

# GitHub 저장소에서 데이터 불러오기
url = "https://raw.githubusercontent.com/parkge0397-ux/weather-bias-correction/main/data/Bias_correction_ucl.csv"

df = pd.read_csv(url)
df.head()
```

- CSV 파일을 별도로 다운로드하거나 업로드할 필요가 없습니다.
- Google Drive 연결이 필요하지 않습니다.
- 데이터 경로 및 파일명을 수정할 필요가 없습니다.
- 첫 번째 코드 셀 실행 시 데이터프레임의 상위 5개 행이 출력됩니다.

### STEP 4. 전체 코드 실행

1. 상단 메뉴에서 `런타임 → 모두 실행`을 선택합니다.
2. 외부 노트북 실행에 대한 경고가 표시되면 코드를 확인한 후 실행을 선택합니다.
3. 첫 번째 셀부터 마지막 셀까지 순서대로 실행합니다.
4. 라이브러리 설치 및 모델 학습이 완료될 때까지 기다립니다.
5. 각 셀의 성능 평가 결과 및 그래프를 확인합니다.

모든 코드는 순차적으로 실행할 수 있도록 구성되어 있으며, 별도의 변수 설정이나 코드 수정은 필요하지 않습니다.

## 6. 코드 실행 순서

1. GitHub 데이터 불러오기
2. 데이터 구조 및 결측치 확인
3. 데이터 전처리 및 연도별 데이터 분할
4. 예측 대상인 Bias 생성
5. LDAPS Baseline 및 Station Correction 성능 평가
6. 범주형 변수 인코딩 및 표준화
7. Linear Regression, Random Forest, CatBoost 학습
8. Validation 성능 비교 및 시각화
9. Train과 Validation 데이터 결합 후 모델 재학습
10. Test 데이터 최종 성능 평가 및 시각화
11. 실제값과 예측값 비교 산점도 출력
12. 관측소별 MAE 개선율 분석 및 시각화

## 7. 최종 실행 결과

### Test 데이터 성능 비교

| Model | MAE | RMSE |
|---|---:|---:|
| LDAPS Baseline | 1.4684 | 1.8672 |
| Station Correction | 1.2429 | 1.6956 |
| Linear Regression | **1.1966** | **1.6638** |
| Random Forest | 1.3275 | 1.8451 |
| CatBoost | 1.2728 | 1.8059 |

### 주요 결과

- 최종 선정 모델: Linear Regression
- 기존 LDAPS 대비 MAE 감소율: 18.5%
- 기존 LDAPS 대비 RMSE 감소율: 10.9%
- 성능 개선 관측소: 20/25개 (80%)
- 최대 관측소별 MAE 개선율: 49.03% (관측소 4번)

### 주요 출력 그래프

- Validation 모델별 MAE 및 RMSE 비교 그래프
- 최종 Test 모델별 성능 비교 그래프
- 실제 최고기온과 보정된 예측 최고기온 비교 산점도
- 관측소별 MAE 개선율 막대그래프

라이브러리 버전 및 실행 환경에 따라 일부 결과에 미세한 차이가 발생할 수 있습니다.

## 8. 오류 발생 시 확인 사항

- 데이터 불러오기 오류: 인터넷 연결 상태와 GitHub 데이터 파일 경로를 확인합니다.
- CatBoost 관련 오류: 노트북 내 CatBoost 설치 코드가 정상적으로 실행되었는지 확인합니다.
- 변수 미정의(NameError) 오류: 런타임을 다시 시작한 후 첫 번째 셀부터 전체 코드를 순서대로 실행합니다.

## 9. 프로젝트 발표 영상

https://youtu.be/uvwvS-krB7E
