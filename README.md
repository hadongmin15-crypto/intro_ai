# Intro AI

상명대학교 인공지능개론 수업 실습·과제 모음. 주제별로 폴더를 나눠 정리한다.

## 목차

| 폴더 | 주차 | 주제 | 내용 |
|---|---|---|---|
| [`knn/`](knn) | 3~4주차 | KNN | MATLAB으로 KNN을 단계별로 구현·비교한 실습 5개 |
| [`naive-bayes/`](naive-bayes) | 5주차 | 나이브 베이즈 | 꽃받침 길이 하나로 Setosa / Versicolor 판별 (MATLAB, Python) |
| [`evaluation/`](evaluation) | 9주차 | 성능평가 | 혼동행렬로 정확도·민감도·F1 등 7개 지표 계산 |
| [`covariance/`](covariance) | 11주차 | 공분산 행렬 | 평균 제거 후 행렬 곱으로 공분산 행렬을 직접 구하고 NumPy와 검산 (모공분산·표본공분산) |
| [`perceptron/`](perceptron) | 12주차 | 퍼셉트론 | 붓꽃 50개를 퍼셉트론으로 분류하고 사용하는 특징에 따라 비교 |
| [`chain-rule/`](chain-rule) | 13주차 | 연쇄법칙 | 계산 그래프의 순전파·역전파로 각 입력의 기울기를 구하고 수치 미분으로 검산 |
| [`data/`](data) | — | — | 실습용 데이터셋 |

## knn (3~4주차)

| 파일 | 내용 |
|---|---|
| `ex1_dataload_visualization.m` | 데이터 적재와 시각화 |
| `ex2_knn_using_matlab.m` | MATLAB 내장 함수로 KNN |
| `ex3_knn_my_style.m` | KNN 직접 구현 |
| `ex4_knn_generalization.m` | 일반화 성능 확인 |
| `ex5_knn_space.m` | 결정 공간 시각화 |

## naive-bayes (5주차)

같은 주제를 두 가지로 풀었다. 둘 다 꽃받침 길이(sepal length) 하나만 쓴다.

**`ex_naive_bayes.m`** — 베이즈정리 실습 과제. Setosa·Versicolor 100개를 분류한다.

`fitcnb`로 만든 MATLAB 모델과, 사전확률 × 조건부확률을 직접 계산해 큰 쪽을 고르는 방식을 나란히 돌려 결과가 같은지 비교한다. 마지막에 `find`로 맞춘 개수를 세어 정확도를 계산한다.

**`iris_nb.ipynb`** — 길이가 7.2cm인 꽃 하나가 어느 품종인지 판별한다.

품종별 평균·표준편차로 정규분포를 그리고(확률분포를 구한다 = 평균과 표준편차를 구한다), 두 곡선이 만나는 결정경계를 계산한 뒤, 우도 → 사후확률 → 판정 순서로 분류한다. 사전확률을 바꾸면 경계가 어떻게 움직이는지도 확인한다. 실행 결과와 그래프가 저장돼 있어 따로 돌리지 않아도 볼 수 있다.

## evaluation (9주차)

**`binary_eval.py`** — 혼동행렬 값(TP·FP·FN·TN)을 입력받아 이진 분류 성능을 평가한다.

정확도·민감도·특이도·정밀도·음성예측도·F1-score·오분류율 7개를 계산해 출력하고, FP와 FN이 각각 어떤 문제로 이어지는지(비용 / 위험) 같이 보여준다.

## covariance (11주차)

평균을 뺀 데이터로 `X.T @ X`를 직접 계산해 공분산 행렬을 구하고, `np.cov` 결과와 같은지 검산한다. 두 실습의 차이는 나누는 값 하나다.

**`ex1_covariance_population.py`** — 모공분산. 관측값 10개(x1, x2)에서 평균을 뺀 뒤, 데이터 개수 `n`으로 나눈다(`ddof=0`).

**`ex2_covariance_sample.py`** — 표본공분산. 데이터 4개(x1, x2)에서 평균을 뺀 뒤, `n-1`로 나눈다(`ddof=1`).

## perceptron (12주차)

**`iris_perceptron.py`** — 붓꽃 Setosa·Versicolor 50개(각 25개)를 퍼셉트론으로 분류한다.

가중합 `s = w·x + b`가 0 이상이면 Versicolor(+1), 아니면 Setosa(-1)로 판정한다. 틀린 샘플이 나올 때만 w와 b를 고치고, 한 에폭 동안 전부 맞히면 학습을 멈춘다. 특징 4개 / 꽃잎 2개 / 꽃받침 2개로 나눠 각각 몇 에폭 만에 수렴하는지 보고, 마지막에 학습된 모델로 새 꽃 3개를 판정한다.

## chain-rule (13주차)

계산 그래프를 순전파(forward)로 계산한 뒤, 출력에서 1을 들고 거꾸로 내려오며(backward) 각 입력의 기울기를 구한다. 덧셈 노드는 들어온 기울기를 양쪽에 그대로 넘기고, 곱셈 노드는 상대편 입력을 곱해 돌려보낸다. 표준 라이브러리만 쓴다.

**`ex1_computation_graph.py`** — `f = w^T x + b` (벡터). Dot·Add 노드로 순전파·역전파를 돌려 ∂f/∂w, ∂f/∂x, ∂f/∂b를 구하고, 수치 미분으로 검산한다.

**`ex2_chain_rule_numeric.py`** — `f = w·x + b`를 수치 예제(w=-2, x=5, b=3)로 따라간다. Mul·Add 노드로 역전파한 뒤, 입력을 1씩 움직여 f의 실제 변화량과 기울기가 맞는지 표로 확인한다.

## data

| 파일 | 내용 |
|---|---|
| `iris.csv` | Iris 데이터셋 150행 (sepal/petal length·width, variety) |

MATLAB 실습은 내장 `fisheriris`를 쓰므로 이 파일이 필요 없다. 노트북만 사용한다.

## 실행

MATLAB 실습은 MATLAB에서 각 `.m` 파일을 연다.

노트북은 아래와 같이 실행한다.

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook naive-bayes/iris_nb.ipynb
```

파이썬 스크립트는 아래와 같이 실행한다.

```bash
python3 evaluation/binary_eval.py
python3 covariance/ex1_covariance_population.py
python3 covariance/ex2_covariance_sample.py
python3 perceptron/iris_perceptron.py
python3 chain-rule/ex1_computation_graph.py
python3 chain-rule/ex2_chain_rule_numeric.py
```
