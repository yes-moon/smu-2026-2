# 인공지능개론

MATLAB R2025b + Statistics and Machine Learning Toolbox 사용

> **HW3 (KNN 실습)** : `ex1_dataload_visualization.m` ~ `ex5_knn_space.m` 5개 파일. 아래 3주차 표 참고
> **k-means 과제** : `my_kmeans.m` + `ex_hw_1.m`. 아래 4주차 표 참고
> **7주차 과제 (성능평가)** : `performance_eval.py` (Python). 아래 7주차 참고
> **9주차 과제 (다중회귀)** : `HW_regression.m`. 아래 9주차 참고
> **11주차 과제 (공분산 행렬, 강의자료 12·14쪽)** : `pca_practice1.py`, `pca_practice2.py` (Python). 아래 11주차 참고
> **12주차 과제 (퍼셉트론, 붓꽃 50개)** : `iris_perceptron.py` (Python). 아래 12주차 참고
> **13주차 과제 (강의자료 8·40·44쪽 실습)** : `multi_linreg_practice1.py`, `chain_rule.py`, `chain_rule_2.py` (Python). 아래 13주차 참고

## 2주차 - MATLAB 기초

- `practice1.m` : 행렬 인덱싱, zeros/ones/length, plot/stem/bar, subplot, find 연습
- `HW1.m` : 키-몸무게 데이터로 `Weight = 0.2*Height + 30` 을 행렬곱으로 표현. Height 6x2 (2열은 ones), `t = [0.2; 30]` 으로 `Height*t` 하면 Weight가 나오는지 확인. 차이가 전부 0 나옴

## 3주차 - kNN (k-Nearest Neighbor)

iris 데이터 (150개, 특징 4개, 3종) 로 실습

| 파일 | 내용 |
|---|---|
| ex1_dataload_visualization.m | fisheriris 불러오기, 종별로 색 다르게 그리기, species를 숫자로 바꾸기, 학습/평가 데이터 나누기 |
| ex2_knn_using_matlab.m | fitcknn + predict 로 kNN. k=3, sepal length/width 2개 특징, versicolor vs virginica |
| ex3_knn_my_style.m | kNN 직접 구현. for문으로 거리 계산 -> sort -> k개 -> mode로 다수결. fitcknn 결과랑 비교 |
| ex4_knn_generalization.m | 3종 전부, 특징 4개로 확장. k=5 |
| ex5_knn_space.m | meshgrid로 평면 전체를 분류해서 결정 경계 그려보기. k=50 |


<p align="center">
  <img src="docs/iris_sepal.png" width="48%">
  <img src="docs/iris_petal.png" width="48%">
</p>
<p align="center"><sub>왼쪽 sepal, 오른쪽 petal. 빨강 setosa · 초록 versicolor · 파랑 virginica.<br>sepal만 보면 초록과 파랑이 겹쳐 있고, petal로 보면 세 종이 거의 나뉜다 — ex2·ex3이 60%에 그치고 ex4가 98.3%로 뛰는 이유가 여기 있다.</sub></p>

### 결과

- ex2, ex3: 정확도 24/40 (60%). sepal만 쓰면 versicolor랑 virginica가 많이 겹쳐서 잘 안 나뉨
- ex3 직접 구현이랑 fitcknn 결과 완전히 똑같음
- ex4: 59/60 (98.3%). petal 특징까지 넣으니까 확 올라감
- ex5: 빨강(setosa)/초록(versicolor)/파랑(virginica) 세 영역으로 나뉘는 게 보임


<p align="center">
  <img src="docs/knn_decision_boundary.png" width="62%">
</p>
<p align="center"><sub>ex5 — sepal 평면 130,321개 격자점을 전부 분류해 그린 결정 경계 (k=50)</sub></p>

### 정리

- 학습 데이터로 평가하면 안 됨. 학습 60개 / 평가 40개로 나눔
- kNN은 학습이 따로 없고 (데이터 저장이 끝) 분류할 때마다 전체 거리 계산해서 분류가 느림
- k는 홀수로 (동점 방지). 3종일 때는 동점 날 수 있어서 fitcknn은 BreakTies 옵션으로 처리, mode()는 작은 값 반환
- 거리는 유클리디안(L2) 씀. L1(맨해튼)도 있음

## 4주차 - Clustering (계층적 군집, k-means)

정답(label) 없이 비슷한 것끼리 묶는 비지도 학습. 10/1 수업은 결석해서 강의자료로 따라감

| 파일 | 내용 |
|---|---|
| my_kmeans.m | k-means 직접 구현 함수. `[Final_label, my_CP] = my_kmeans(setdata, grp, class)`. 초기 중심은 1~grp번째 데이터, for문으로 배정 -> 평균으로 중심 갱신 -> 할당이 안 바뀔 때까지 while |
| ex_hw_1.m | 과제 메인. iris 특징 4개 전부 써서 my_kmeans 와 내장 kmeans('Start' 고정) 비교 |

<p align="center">
  <img src="docs/dendrogram5.png" width="80%">
</p>
<p align="center"><sub>수업 예제 — 5개 점의 덴드로그램 (pdist → linkage → dendrogram). 4·5와 1·3이 먼저 묶이고 2가 마지막에 붙는다</sub></p>

<p align="center">
  <img src="docs/kmeans_space.png" width="80%">
</p>
<p align="center"><sub>k=3 k-means 중심(×)과 영역 (sepal 2개 특징), 오른쪽은 실제 종. 빨강 setosa · 초록 versicolor · 파랑 virginica</sub></p>

### 결과

- ex_hw_1: my_kmeans 와 내장 kmeans 결과 150개 전부 같음 (차이 0). 중심좌표도 소수점까지 동일
- 특징 4개 쓰면 setosa 50/50, versicolor 47/50, virginica 36/50 이 같은 군집으로 묶임. sepal 2개만 쓰면 38/50, 35/50
- 초기 중심을 'Start'로 고정하지 않으면 내장 kmeans는 돌릴 때마다 중심이 조금씩 달라짐

### 정리

- 계층적: k를 미리 안 정하고 덴드로그램을 잘라서 군집 결정. 비계층적(k-means): k를 먼저 정하고 중심을 옮기며 반복
- k-means 군집 번호엔 의미가 없음 (1이 항상 setosa가 아님)

## 7주차 - 성능평가 (혼동행렬)

이번 과제는 Python 3.12 로 작성

- `performance_eval.py` : TP, FP, FN, TN 을 입력받아 정확도, 민감도(Recall), 특이도, 정밀도(PPV), 음성예측도(NPV), F1-score, 오분류율 계산
  - 과제 1: 빈칸 5개(accuracy, sensitivity, specificity, precision, npv) 채움
  - 과제 2: TP~TN 을 `input()` 으로 받도록 변경
- 실행 : `python performance_eval.py` 후 TP, FP, FN, TN 순서로 입력

### 결과

| 입력 (TP, FP, FN, TN) | 정확도 | 민감도 | 특이도 | 정밀도 | NPV | F1 | 오분류율 |
|---|---|---|---|---|---|---|---|
| 450, 50, 50, 450 (슬라이드 예) | 90.00% | 90.00% | 90.00% | 90.00% | 90.00% | 90.00% | 10.00% |
| 71, 33, 29, 304 | 85.81% | 71.00% | 90.21% | 68.27% | 91.29% | 69.61% | 14.19% |
| 90, 90, 10, 810 (강아지:고양이 = 1:9) | 90.00% | 90.00% | 90.00% | 50.00% | 98.78% | 64.29% | 10.00% |

### 정리

- 민감도는 실제 양성(TP+FN)이 분모, 정밀도는 예측 양성(TP+FP)이 분모. 분자는 둘 다 TP
- 위 1:1 과 1:9 는 민감도·특이도·정확도가 다 90% 인데 정밀도만 90% → 50%. 음성 데이터가 많으면 FP가 늘어나서 그럼
- FP는 불필요한 검사 같은 '비용', FN은 놓치는 '위험'. 의료처럼 놓치면 안 되는 경우는 FN을 줄이는 게(민감도) 중요

## 9주차 - 상관·회귀분석 (다중회귀, stepwise)

auto-mpg 데이터 (392개) 로 연비(mpg)를 배기량·마력·무게·가속으로 예측. 데이터 파일 `auto-mpg_ex.csv` 는 수업 배포 파일이라 저장소에 없음

- `HW_regression.m` : 마력이 45 이하인 데이터(171개)만 골라서 `stepwiselm` 으로 단계별 선택 회귀. 수업 참고 파일(마력 > 60) 구조 그대로, 거르는 조건과 `y_est` 식만 바꿈

### 결과

stepwise 가 고른 모델 : `y ~ 1 + x2 + x1*x3` (x1 배기량, x2 마력, x3 무게, x4 가속)
들어간 순서 : 무게 → 배기량 → 배기량×무게 → 마력. 가속은 안 들어감

```
추정 연비 = 44.305 - 0.0466*배기량 - 0.0955*마력 - 0.00713*무게 + 0.0000129*배기량*무게
```

| 모델 (마력 ≤ 45, 171개) | MAE | %error | RMSE |
|---|---|---|---|
| 4개 변수 다 넣은 선형 회귀 | 1.9184 | 10.71% | 2.6567 |
| stepwise (HW_regression.m) | 1.8473 | 10.18% | 2.5865 |

### 정리

- 회귀 계수는 정규방정식 `w = (A'A)^-1 A'y`. MATLAB 에서는 `A\y` 로 같은 값. A 마지막 열을 1로 채워야 절편이 생김
- 전체 데이터로 하면 마력 계수가 + 로 나옴 (마력이 높을수록 연비가 좋다?) → 그림을 그려보면 마력 45 근처에서 두 덩어리로 나뉨. 45 이하만 쓰면 마력 계수가 - 로 바뀜
- stepwiselm 은 기본으로 두 변수를 곱한 항(x1:x3)까지 후보로 봐서, 결과에 나온 항 순서대로 `y_est` 를 직접 써야 함. 계수 표 순서 = 절편 → 단독 항 → 곱 항
- `w` 를 그냥 출력하면 곱 항 계수가 0.0000 으로 보이지만 실제로는 1.2855e-05 (0 아님)

## 11주차 - 차원축소 (PCA, 공분산 행렬)

이번 과제는 Python 3.12 + NumPy 로 작성. 강의자료 12, 14쪽 실습 코드

- `pca_practice1.py` : 실습1. 10개 자료(x1, x2)의 평균 → 평균 뺀 X → 공분산 행렬 `C = X.T @ X / n` → `np.cov(ddof=0)` 와 비교
- `pca_practice2.py` : 실습2. 4개 자료 (1,2) (2,6) (3,9) (5,12) 의 표본 공분산 행렬 `C = X.T @ X / (n-1)` → `np.cov(ddof=1)` 와 비교
- 실행 : `python pca_practice1.py`, `python pca_practice2.py`

### 결과

| | 평균 | 분산(x1) | 분산(x2) | 공분산(x1, x2) | np.cov 와 일치 |
|---|---|---|---|---|---|
| 실습1 (÷n) | [1.45, 0.22] | 0.0105 | 0.0056 | 0.0040 | True |
| 실습2 (÷(n-1)) | [2.75, 7.25] | 2.9167 | 18.2500 | 7.0833 | True |

### 정리

- 평균을 뺀 행렬 X 로 `X.T @ X` 를 하면 대각선은 같은 열끼리 내적(편차 제곱 합), 나머지는 다른 열끼리 내적(편차 곱 합). n 이나 n-1 로 나누면 각각 분산, 공분산
- `np.cov` 는 기본이 행을 변수로 봐서 `rowvar=False` 를 줘야 열 = 변수. `ddof=0` 이면 n, `ddof=1` 이면 n-1 로 나눔
- 공분산 > 0 이면 두 변수가 같은 방향, < 0 이면 반대 방향. 0 이라고 독립인 건 아님
- PCA 는 이 공분산 행렬의 고유벡터를 새 축(PC1 = 분산이 가장 큰 방향, PC2 = 수직)으로 쓰고, 고유값 = 그 축으로 투영한 데이터의 분산

## 12주차 - 인공신경망 (퍼셉트론)

이번 과제는 Python 3.12 로 작성 (표준 라이브러리만 사용)

- `iris_perceptron.py` : 참고 파일의 붓꽃 데이터 10개를 50개로 늘림 (iris 데이터의 setosa 1~25번, versicolor 51~75번). 정답은 setosa = -1, versicolor = +1
  - 엑셀 '붓꽃 분류' 시트를 50개로 늘려서 찾은 가중치 `EXCEL_W = [0, 0, 1, 1]`, `EXCEL_B = -3.25` 를 넣어 확인하는 부분(`run_excel`) 추가
  - 나머지(퍼셉트론 학습 규칙, 특징 4개 / 꽃잎 2개 / 꽃받침 2개 비교, 새 꽃 판정)는 참고 파일 그대로
- 실행 : `python iris_perceptron.py`

### 결과

| | 결정식 s(x) | 수렴 | 정확도 |
|---|---|---|---|
| 엑셀에서 찾은 값 (학습 없음) | PL + PW - 3.25 | - | 50 / 50 |
| 특징 4개 학습 | 0.020·SL - 0.152·SW + 0.209·PL - 0.093·PW - 0.120 | 8 에폭 | 50 / 50 |
| 꽃잎 2개 (PL, PW) 학습 | 0.054·PL + 0.208·PW - 0.200 | 2 에폭 | 50 / 50 |
| 꽃받침 2개 (SL, SW) 학습 | 0.130·SL - 0.178·SW - 0.120 | 12 에폭 | 50 / 50 |

### 정리

- 퍼셉트론 = 가중합 `s = w·x + b` 를 구한 뒤 계단 함수로 -1 / +1 을 내놓는 것. s >= 0 이면 versicolor, 아니면 setosa
- 엑셀에서는 꽃잎 길이 + 꽃잎 너비(PL + PW) 만 봐도 나뉨. 50개에서 setosa 는 최대 2.2, versicolor 는 최소 4.3 이라 그 가운데인 3.25 를 기준으로 잡음 (b = -3.25)
- 학습은 틀렸을 때만 `w ← w + η(t - y)x`, `b ← b + η(t - y)`. 한 에폭 동안 틀린 게 0개면 멈춤
- 데이터가 10개일 때보다 수렴이 늦어짐 (특징 4개 6 → 8 에폭, 꽃받침 2개 4 → 12 에폭). 꽃잎 2개는 오히려 2 에폭 만에 끝남 → 꽃잎 정보가 두 품종을 훨씬 잘 가름

## 13주차 - 인공신경망 Part2 (다중 선형회귀, 연쇄법칙)

이번 과제는 Python 3.12 로 작성. 강의자료 8, 40, 44쪽 실습 코드

- `multi_linreg_practice1.py` : 실습1. 퀴즈 1·2, 중간고사 점수(입력 3개 × 학생 5명)로 기말 점수 예측. `H = w.T @ X + b` 를 행렬 곱 한 번으로 계산하고 MSE 를 구함 (NumPy)
- `chain_rule.py` : 실습_chain_rule. `f = wᵀx + b` 를 곱셈(Dot) 노드와 덧셈(Add) 노드로 나눠서 순방향 계산 → 역방향 미분(연쇄법칙). 수치 미분으로 검산
- `chain_rule_2.py` : 실습_chain_rule_2. 숫자 하나짜리 예제 (w = -2, x = 5, b = 3). 역방향으로 구한 기울기를, 입력을 1씩 올려 본 결과와 비교
- 실행 : `python multi_linreg_practice1.py`, `python chain_rule.py`, `python chain_rule_2.py`
  - `chain_rule.py` 는 출력에 `ᵀ` 같은 글자가 있어서, 한글 윈도우에서 출력을 파일로 넘길 때는 `python -X utf8 chain_rule.py`

### 결과

실습1 (ω = [0.5, 0.3, 1.2], b = 1.5)

| 학생 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 예측값 H | 152.0 | 186.0 | 181.3 | 198.9 | 141.8 |
| 실제값 y | 152 | 185 | 180 | 196 | 142 |

예측값 모양 (1, 5), MSE = 2.228

chain rule

| | 입력 | g | f | ∂f/∂w | ∂f/∂x | ∂f/∂b |
|---|---|---|---|---|---|---|
| `chain_rule.py` | w = [2, 4], x = [3, 5], b = 5 | 26 | 31 | [3, 5] | [2, 4] | 1 |
| `chain_rule_2.py` | w = -2, x = 5, b = 3 | -10 | -7 | 5 | -2 | 1 |

`chain_rule_2.py` 검산 : w 를 1 올리면 f 가 -7 → -2 (+5), x 를 1 올리면 -7 → -9 (-2), b 를 1 올리면 -7 → -6 (+1). 역방향으로 구한 기울기와 같음

### 정리

- 가중치 (1×3) @ 입력 행렬 (3×5) = 예측값 (1×5). 가운데 3끼리 맞아야 곱해지고, 절편 b 는 모든 학생에게 똑같이 더해짐
- `f = wᵀx + b` 를 `g = wᵀx`, `f = g + b` 두 단계로 나누면 노드마다 미분 규칙이 하나씩만 남음
  - 덧셈 노드 : 들어온 기울기를 양쪽 입력에 그대로 넘김 → ∂f/∂g = ∂f/∂b = 1
  - 곱셈 노드 : 들어온 기울기에 상대편 입력을 곱해서 넘김 → ∂f/∂w = x, ∂f/∂x = w
- 역방향은 맨 끝의 ∂f/∂f = 1 에서 시작해서 이 두 규칙을 뒤에서부터 차례로 적용하는 것
- w 가 음수(-2)여도 ∂f/∂w = x = 5 로 양수. 기울기는 자기 값이 아니라 상대편 입력으로 정해짐
