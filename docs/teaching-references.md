# A2-1 평가에서 보여 줄 수학과 신경망

[과제 원문](codyssey-a2-1.md) · [선정 근거와 독자들의 추천 경로](teaching-reference-evidence.md) · 2026-12-31

평가자가 **결과를 먼저 예상하고 눈으로 확인할 수 있는 장면**을 골랐다. 첫 표의 12가지 질문에 연결된 실습 페이지 13개를 브라우저에서 직접 조작했다. 수치는 각 절에 적은 설정으로 관찰한 값이며, 별도의 손계산은 [과제 예제](codyssey-a2-1.md)에 맞췄다.

## 바로 열어 볼 장면

| 설명할 질문 | 바로 열기 | 조작 방법과 관찰할 변화 |
|---|---|---|
| 행렬의 네 숫자가 그림을 어떻게 바꿀까? | [MatVis](https://shad.io/MatVis/) | `Show Determinant`를 켜고 `t`를 0에서 1로 움직인다. 노란 한 칸이 어떻게 되는지 본다. |
| 행렬곱과 내적은 어떻게 연결될까? | [Newman의 행렬곱](https://dustinnewman.net/posts/matmul-visualizer/) | 입력 칸에 `A = [[0.1,0.2],[0.3,0.4]]`와 `B = [[1],[0]]`의 값만 넣고 `Compute`와 `Next`를 누른다. 한 행과 입력의 내적이 한 뉴런의 점수가 된다. |
| 고유벡터는 눈으로 어떻게 찾을까? | [Setosa](https://setosa.io/ev/eigenvectors-and-eigenvalues/) · [거듭제곱법](https://trung-tinnguyen.github.io/courses/pml/power-method-demo.html?preset=2) | Setosa의 빨간 점을 `[2,2]`로 옮겨 원점·입력·출력이 나란해지는지 본다. 반복 실습은 1번과 2번을 각각 5회로 맞춘다. |
| SVD에서 왜 V를 전치할까? | [NTNU의 SVD 그림](https://andreyac.folk.ntnu.no/svd_complete.html) | 초록 슬라이더 b를 1 근처로 옮기고 왼쪽 위 원의 분홍 점을 파란 v1에 겹친다. 왼쪽 아래 그림에서 어느 축에 놓이는지 본다. |
| 숫자를 얼마나 지워도 사진을 알아볼까? | [Baumann의 사진 압축](https://timbaumann.info/svd-image-compression-demo/) | 사진 밖에 마우스를 두고 특이값 개수를 1에서 70까지 올린다. 산의 윤곽과 나무가 보이는 시점을 비교한다. |
| 왜 미분할 때 양쪽을 살펴볼까? | [Notedeck](https://notedeck.ai/interactive/numerical_methods/finite_difference_derivative/) | `x³`, `x₀=1`에서 간격을 0.1에서 0.01로 줄인다. 파랑과 주황 중 어느 쪽이 초록 접선과 더 가까울까? |
| 가장 가파르게 오르는 방향과 높이가 그대로인 방향은 어디일까? | [Math Insight](https://mathinsight.org/applet/gradient_directional_derivative_mountain_level_curves) | 왼쪽 아래 파란 손잡이를 0, 1/4, 1/2 지점으로 옮긴다. 변화율이 양수, 0, 음수가 된다. |
| 가중치와 편향은 각각 무슨 일을 할까? | [Jay Alammar의 집값 예제](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/#train-your-dragon-) | 첫 그림의 `Weight`와 `Bias`를 따로 바꾼다. 선이 기울어지는지 통째로 움직이는지 본다. |
| 뉴런을 더 쌓아도 안 되는 일이 있을까? | [Linear](https://playground.tensorflow.org/#activation=linear&batchSize=10&dataset=xor&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.30070&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false) · [Tanh](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=xor&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.30070&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false) | 두 링크를 각각 새 탭에서 열어 재생한다. 오른쪽에서 대각선의 같은 색 두 무리를 함께 구분하는지 본다. |
| 자신 있게 틀리면 손실이 왜 커질까? | [이진 분류](https://ancilcleetus.github.io/AI-ML-Explainers/Deep-Learning/cross_entropy_loss_explainer.html#sec-bce) · [다섯 가지 분류](https://ancilcleetus.github.io/AI-ML-Explainers/Deep-Learning/cross_entropy_loss_explainer.html#sec-cce) | 정답을 1로 두고 예측을 0.9에서 0.1로 바꾼다. 이번에는 예측을 그대로 두고 정답만 뒤집는다. |
| 이번 입력에서 어떤 연결의 기울기가 0일까? | [역전파 18단계](https://www.overfitting.io/backpropagation) | 마지막 단계에서 `x2`를 0으로 바꾼다. `w22`의 기울기와 편향의 기울기를 비교한다. |
| 관측값이 같은데 우도는 왜 바뀔까? | [Seeing Theory의 우도](https://seeing-theory.brown.edu/bayesian-inference/index.html#section2) | `Bernoulli`에서 `n=10`으로 맞추고 `Sample`을 한 번 누른다. 아래 보라색 손잡이를 밀어 봉우리의 위치를 찾는다. |

## 행렬을 그림으로 읽기

### 원을 돌렸는데 왜 똑같아 보일까?

[3Blue1Brown의 선형변환 강의](https://www.3blue1brown.com/lessons/linear-transformations)에서 **Matrices**와 **Examples**를 본다. 격자 전체를 외우기보다 오른쪽 한 칸과 위쪽 한 칸에 색을 칠하고 두 점이 어디로 가는지 따라간다. 두 도착 좌표가 행렬의 첫째 열과 둘째 열이다. 두 화살표를 더하거나 늘린 뒤 변환해도, 각각 변환한 뒤 더하거나 늘려도 결과가 같다는 [선형성](https://betterexplained.com/articles/linear-algebra-guide/) 덕분에 두 열만으로 평면의 모든 점이 어디로 갈지 알 수 있다. [MatVis](https://shad.io/MatVis/)에서 초록·빨강 표적을 끌면 실제로 왼쪽 위 행렬의 열이 바뀐다.

| 손으로 그릴 변환 | ASCII 행렬 | 원 위에 점을 하나 찍어 두면 보이는 것 |
|---|---|---|
| 반시계 90도 회전 | `[[0,-1],[1,0]]` | 원은 그대로 겹쳐도 오른쪽 점 `[1,0]`이 꼭대기 `[0,1]`로 간다. |
| 가로 2배, 세로 절반 | `[[2,0],[0,0.5]]` | 원이 납작한 타원이 된다. 가로와 세로 배율을 곱하면 1이다. |
| 가로 전단 | `[[1,1],[0,1]]` | 위쪽 점 `[0,1]`이 `[1,1]`로 밀린다. 정사각형의 밑변과 높이는 유지된다. |

**셋 중 넓이가 줄어든 것은 무엇일까?** 셋 다 넓이가 같다. 모양이 달라도 [면적 배율은 행렬식의 절댓값](https://www.3blue1brown.com/lessons/determinant)이다. 차이가 보이게 하려면 `[[2,0],[0,1]]`도 비교한다. 이때는 두 배다. MatVis 기본값은 `[[3,1],[0,2]]`로, 끝점에서 노란 한 칸은 밑변 3, 높이 2가 된다. 슬라이더의 중간 그림은 시작과 끝을 잇는 과정이다.

### 행렬곱은 왜 한 행씩 계산할까?

[Newman의 도구](https://dustinnewman.net/posts/matmul-visualizer/) 아래 입력 칸에 그대로 붙여 넣는다. B는 세로 두 칸으로 적어야 한다. `Compute` 이후 `Next`를 눌러 두 출력이 모두 나타날 때까지 진행한다.

```text
A = [[0.1,0.2],[0.3,0.4]]
B = [[1],[0]]

[ 0.1  0.2 ]   [ 1 ]   [ 0.1*1 + 0.2*0 ]   [ 0.1 ]
[ 0.3  0.4 ] * [ 0 ] = [ 0.3*1 + 0.4*0 ] = [ 0.3 ]
```

**두 번째 열의 수를 크게 바꾸면 결과가 달라질까?** 두 번째 입력이 0인 동안은 그대로다. 한 칸을 만드는 ‘짝끼리 곱해 더하기’가 [실수 벡터의 내적](https://www.3blue1brown.com/lessons/dot-products)이다. 두 행렬의 곱은 왼쪽의 각 행과 오른쪽의 각 열로 이 계산을 반복한다. [변환을 이어 붙이는 그림](https://www.3blue1brown.com/lessons/matrix-multiplication)에서는 `A * B`가 B부터 적용되는 이유도 보인다.

### 어떤 방향은 왜 그대로 남을까?

[Setosa의 첫 그림](https://setosa.io/ev/eigenvectors-and-eigenvalues/)에서 행렬을 그대로 두고 빨간 `v`만 옮긴다. 기본 행렬은 `[[1,0.5],[0.5,1]]`이다. 드래그로 `[1.99,2.00]`을 만들자 `Av`가 약 `[2.99,3.00]`으로 움직였다. 정확히 `[2,2]`라면 `[3,3]`이다.

- 원점을 지나는 같은 직선 위에서 **1.5배**가 되는 방향을 찾았다. 영벡터가 아닌 이런 입력이 고유벡터이고 배율이 고윳값이다. 음수 배율은 반대쪽, 0배는 원점으로 간다.
- 같은 행렬로 종이에 `[2,-2]`도 계산하면 `[1,-1]`이 된다. 다른 직선에서는 **0.5배**다. 고유벡터 하나를 찾았다고 다른 방향이 사라지지 않는다.
- 왜 반복하면 하나가 두드러질까? 두 방향이 섞인 화살표에서 한 성분은 매번 1.5배, 다른 성분은 0.5배가 된다. 작은 쪽의 상대적 크기는 매번 1/3로 줄어든다. 길이를 함께 줄여도 비율은 유지된다.

[Nguyen의 거듭제곱법 실습](https://trung-tinnguyen.github.io/courses/pml/power-method-demo.html?preset=2)에서 `Try these`의 1번과 2번을 고를 때마다 `Iteration shown`을 5로 맞춘다. 시작각 100도, 첫 고유축 30도에서 두 경우 모두 목표는 3이다. 화면의 `Rayleigh quotient`는 각각 **2.999744**와 **2.841784**였다. 두 배율이 비슷할수록 방향을 가려내는 데 오래 걸린다. 4번은 절댓값이 같은 반례다. 대칭행렬에서는 절댓값이 가장 큰 고윳값이 하나이고 시작 벡터에 그 방향 성분이 있어야 이 설명대로 된다. 주된 고윳값이 음수면 화살표가 매번 뒤집힐 수 있다.

## SVD로 원과 사진을 연결하기

### 원과 타원에서 세 단계를 분리하기

원이 기울어진 타원으로 바뀌었다. **어느 방향으로 얼마나 늘렸는지 알아낼 수 있을까?**

[NTNU의 SVD 실습](https://andreyac.folk.ntnu.no/svd_complete.html)에서 초록 손잡이 b만 1 근처로 옮긴다. `Show test directions`를 켠 채 아래로 내려간다. 네 그림의 순서는 **왼쪽 위 → 왼쪽 아래 → 오른쪽 아래 → 오른쪽 위**다. 왼쪽 위 원에서 분홍 점을 파란 `v1` 끝에 겹치면, 왼쪽 아래에서는 가로축 방향 `[1,0]`에 겹친다. 이것이 `V^T * v1 = [1,0]`이라는 뜻이다. b가 0.99일 때 오른쪽 아래 타원의 두 반지름은 약 1.61과 0.62로 표시됐다.

[Hadrien Jean의 Medium 글, 그림 3~5](https://medium.com/data-science/essential-math-for-data-science-visual-introduction-to-singular-value-decomposition-svd-ca549ab7eb9c#aed4)는 같은 원과 색칠한 두 화살표를 세 장에 걸쳐 보여 준다. 이 2차원 그림은 오른쪽 연산부터 읽는다.

```text
A = U * S * V^T

x  ->  V^T * x  ->  S * (V^T * x)  ->  U * (S * (V^T * x))
```

1. **V^T**가 입력을 새 눈금으로 읽는다. V의 열에 새 축들이 들어 있다. 전치해서 각 축을 한 행에 놓으면, 그 행과 입력의 내적이 곧 그 축 방향의 좌표다. 원 모양은 이 단계에서 같으므로 색칠한 화살표를 보자.
2. **S**가 축마다 정해진 배율로 늘이거나 줄인다. 단위원이 타원이 되면 두 반지름을 읽는다. 배율이 0이면 그 방향은 납작하게 사라진다.
3. **U**가 결과를 출력 공간의 방향에 맞춘다. 이 그림에서 앞뒤의 직교변환에는 뒤집기도 포함될 수 있다.

[고유벡터 그림](https://www.3blue1brown.com/lessons/eigenvalues)에서는 입력과 출력이 같은 직선 위인 방향을 찾았다. SVD에서는 입력 쪽과 출력 쪽에 서로 다른 축을 허용한다. 가령 평면을 90도 돌리면 실수 고유벡터는 없어도 SVD는 된다. [MIT 강의 노트](https://math.mit.edu/classes/18.095/2016IAP/lec2/SVD_Notes.pdf)처럼 행과 열 수가 다른 경우까지 모든 실수 행렬에 SVD가 존재한다.

### 사진에서 성분 하나를 더 남기면 무엇이 생길까?

[Tim Baumann의 슬라이더](https://timbaumann.info/svd-image-compression-demo/)를 연다. **사진 위에 마우스를 올리면 원본이 보이니**, 조작 뒤에는 손을 사진 밖으로 뺀다. 기본 산과 호수 사진에서 확인한 값은 다음과 같다.

| 남긴 개수 k | 한 채널에 저장할 숫자 수 | 화면에서 볼 것 |
|---:|---:|---|
| 1 | 1,003 | 큰 색 띠가 보인다. 슬라이더에 초점을 두고 `Home`을 누르면 첫 칸이다. |
| 5 | 5,015 | 기본값이다. 이 정도 정보로 장면을 추측할 수 있을까? |
| 70 | 70,210 | 산의 윤곽, 나무, 물에 비친 경치가 보인다. |

사진의 밝기를 숫자로 쭉 적은 표에 똑같이 SVD를 한다. [저랭크 근사 그림](https://dmicz.github.io/machine-learning/svd-image-compression/)처럼 성분 하나는 세로 무늬 하나와 가로 무늬 하나를 곱해 만든 한 장에 배율을 준 것이다. 이런 장들을 큰 특이값 순서대로 더한다. **처음 k개를 고르는 대상은 사진 전체에 걸친 무늬**다. 픽셀 k개만 남긴다고 설명하면 혼동이 생긴다.

- **글자와 동물 사진도 비교해 보자.** 일본어 [Qiita의 글자 사진](https://qiita.com/kaityo256/items/48de63526b469235d16a)과 [강아지 사진](https://qiita.com/hsmto25519/items/3cf461b501eb5de01c68)에는 복원 그림이 있다. 글자가 읽히는 시점과 동물이 알아보이는 시점이 같은지 묻는다. [Brunton의 Python 영상](https://www.youtube.com/watch?v=H7qMMudo3e8)은 사진을 행렬로 바꾸는 과정까지 보고 싶을 때 적합하다.
- [과제 원문](codyssey-a2-1.md)은 64×64 이하를 권하면서 `k=10,50,100` 비교를 요구한다. 이 크기의 **특이값은 최대 64개다.** 64×64를 쓰면 100 요청은 최대 64개에서 끝난다고 표시한다. 세 조건의 차이를 제대로 보려면 짧은 변도 100 이상이고, 100번째까지 충분한 성분이 있는 예시를 따로 쓴다.
- 원래 사진 600×402의 한 채널은 241,200개다. 근사에 쓰는 수는 `k * (600 + 402 + 1)`개다. [독자 지적](https://news.ycombinator.com/item?id=38695478#38741533)대로 원본과 근사에 쓰는 숫자의 바이트 수가 다르면 실제 파일 크기 비율도 다르다. 64×64에서 k=50이면 6,450개가 되어 원래 4,096개보다 많다.

## 미분과 기울기

### 자동차의 위치를 한 번만 보고 속도를 알 수 있을까?

[3Blue1Brown의 자동차 장면](https://www.3blue1brown.com/lessons/derivatives)에서 속도계를 가렸다고 생각하자. 한 장으로는 위치만 안다. 앞뒤 두 사진의 위치 차이를 시간 차이로 나누면 평균 속도가 나온다. 그 간격을 줄여 가며 한 순간의 변화율을 추측한다.

[Notedeck의 수치 미분](https://notedeck.ai/interactive/numerical_methods/finite_difference_derivative/)에서 `x³`, `x₀=1`을 고른다. 파란 선은 기준점과 오른쪽 점을 잇는다. 주황 선은 기준점 양쪽에 같은 간격을 두고 잡은 두 점을 잇는다. 초록 접선의 기울기는 3이다.

| 간격 h | 파랑 · 전진차분 | 주황 · 중심차분 |
|---:|---:|---:|
| 0.1 | 3.31000 | 3.01000 |
| 0.01 | 3.03010 | 3.00010 |

[중심차분](https://uclnatsci.github.io/2022/NSCI0011/fdiff/dif/formulae.html)은 `(f(x+h) - f(x-h)) / (2*h)`다. 과제의 `f(x)=x²`에서 중심을 3으로 놓고 2와 4를 읽으면 `(16-4)/2=6`이다. 이 이차식에서는 양쪽 오차가 정확히 상쇄돼 어떤 양의 h에서도 이론상 6이다. 그래서 간격을 줄이는 효과는 위의 세제곱으로 보는 게 더 잘 드러난다. 컴퓨터에서는 너무 가까운 두 값을 빼면 반올림의 영향이 커질 수 있다.

### 등고선을 따라 움직이면 왜 변화율이 0일까?

[Math Insight의 산 지도](https://mathinsight.org/applet/gradient_directional_derivative_mountain_level_curves)에서 빨간 점을 기본 위치에 둔다. 빨간 화살표는 가장 가파르게 올라가는 방향이고 초록 화살표는 내가 걷기로 한 방향이다. **점은 고정하고 방향만 바꾼다.** 왼쪽 아래 파란 손잡이를 움직여 초록색 경사 표시 아래 숫자를 본다.

| 손잡이 | 각도 표시 | 관찰한 방향미분 | 의미 |
|---|---:|---:|---|
| 맨 왼쪽 | 0 | 2.00 | 가장 가파른 오르막 |
| 1/4 지점 | 1.57 | 약 0 | 등고선에 접하는 방향 |
| 중간 | 3.14 | -2.00 | 가장 가파른 내리막 |

등고선은 높이가 같은 점들을 이은 선이다. 그 선을 따라가는 순간의 높이 변화는 0이다. [그래디언트](https://mathinsight.org/gradient_vector)가 0이 아닌 점에서 이 화살표는 [등고선의 접선과 직각](https://mathinsight.org/directional_derivative_gradient_introduction)이다. 손실을 높이로 생각하면 내려갈 때는 반대쪽을 본다.

과제의 `f(x,y)=x²+y²`에서 점 `[2,1]`의 그래디언트는 `[4,2]`다. 접선 방향 `[-1,2]`와 내적하면 `4*(-1)+2*2=0`이다. [색을 쓴 다른 예시](https://luis-alberto-g-efe.medium.com/an-intuitive-and-visual-guide-to-the-mathematics-behind-gradient-descent-92a437dad652#d676)처럼 기울기 크기에 색을 더하더라도 부호와 숫자를 같이 남기면 방향을 놓치지 않는다.

## 뉴런은 왜 이런 구조일까?

### 가중치는 입력마다, 편향은 뉴런마다

[Jay Alammar의 집값 실습](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/#train-your-dragon-)은 집 세 채의 면적과 가격이 점으로 그려져 있다. 분홍 선은 예측이고 세로로 그은 선은 오차다. 맨 처음 나오는 `Train Your Dragon`의 두 손잡이를 하나씩 만져 본다.

| 가중치 | 편향 | 화면의 Error | 질문 |
|---:|---:|---:|---|
| 0.100 | 100 | 4,579 | 작은 집과 큰 집을 모두 너무 낮게 예측한다면? |
| 0.100 | 150 | 799 | 모든 집의 예측을 똑같이 50 올리니 어떻게 됐나? |
| 0.120 | 150 | 1,638 | 이번에는 어느 집의 예측이 가장 많이 올랐나? |

여기서 가격의 한 단위는 천 달러이고 면적 단위는 제곱피트다. 편향을 50 올리면 모든 집의 예측이 50 오른다. 가중치를 0.02 올리면 면적이 1,600인 집은 32, 2,400인 집은 48 오른다. **편향은 기준을, 가중치는 각 입력에 얼마나 반응할지를 정한다.**

[욕실 수가 추가되는 대목](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/#and-then-there-were-two-)에서는 같은 면적에 욕실만 하나 더 있다고 가정한다. 면적 한 단위와 욕실 한 개의 효과를 다르게 주려면 각각의 가중치가 필요하다. 반대로 각 항에 고정금을 더하면 어떻게 될까?

```text
(w1*x1 + b1) + (w2*x2 + b2) = w1*x1 + w2*x2 + (b1+b2)
```

활성화 직전에 합치는 상수는 합계만 알아도 된다. 30과 20을 더하든 10과 40을 더하든 결과가 같아 뉴런 하나에 편향 하나로 충분하다. 서로 다른 뉴런은 각자 다른 기준을 배울 수 있다. [Collis의 그림](https://medium.com/deeper-learning/glossary-of-deep-learning-bias-cf49d9c895e2)에서 시그모이드를 붙이면 어느 입력에서 출력이 0.5를 넘는지 달라진다.

### 입력마다 가중치가 다른데 왜 비선형 함수까지 필요할까?

[손글씨 뉴런 그림](https://www.3blue1brown.com/lessons/neural-networks)에서는 같은 픽셀을 보고도 어떤 뉴런은 위쪽 가로획에, 다른 뉴런은 세로획에 반응하도록 가중치를 다르게 줄 수 있다. **서로 다른 가중치**와 **층을 쌓아 표현할 수 있는 모양**은 다음 실험으로 구분한다.

[Linear로 열기](https://playground.tensorflow.org/#activation=linear&batchSize=10&dataset=xor&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.30070&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false) · [Tanh로 열기](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=xor&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.30070&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false) · [XOR 그림과 수학적 근거](https://www.deeplearningbook.org/contents/mlp.html)

- 점 네 무리가 사각형 모서리에 있고 대각선끼리 같은 색이다. 먼저 한 줄을 그어 두 색을 완전히 가를 수 있을지 묻는다.
- 각 링크를 새 탭에서 열고 재생한다. `X1`과 `X2`만 켜고 첫 은닉층에 뉴런 4개, 둘째 은닉층에 2개를 두었다. 이번에 입력을 새로 만드는 `X1 X2` 곱이나 제곱 항을 켜면 실험의 조건이 달라진다.
- 50회 학습한 화면에서 Linear의 분류 영역은 대각선 무리를 나누지 못했다. Tanh에서는 같은 색이 대각선 양쪽에 나타났다. 한 번의 관찰에서 훈련 손실은 각각 0.495, 0.069였다. 초기화와 조작 순서에 따라 수치는 달라질 수 있다. **경계의 모양에 주목하자.**

활성화가 항등함수이면 두 층을 전개해 한 번의 가중합과 편향으로 정리할 수 있다. 아래에서 각 W는 입력별로 서로 다른 수가 든 행렬이다.

```text
W2 * (W1 * x + b1) + b2 = (W2 * W1) * x + (W2 * b1 + b2)
```

각 층에서 만든 선형 점수에 Tanh 같은 비선형 함수를 적용하면 일반적으로 이렇게 정리할 수 없다. 비선형성이 들어간 층을 조합하면 굽은 경계도 만들 수 있다. 선형층을 여러 개로 나누는 것이 최적화 과정에 미치는 영향은 별도의 문제다.

**Linear는 은닉층 설정이다.** [분류 출력은 두 조건 모두 Tanh](https://github.com/tensorflow/playground/blob/master/src/playground.ts#L894-L896)이고 [손실 계산](https://github.com/tensorflow/playground/blob/master/src/playground.ts#L792)은 [오차 제곱의 절반](https://github.com/tensorflow/playground/blob/master/src/nn.ts#L87-L90)을 사용한다. 마지막 Tanh는 0을 기준으로 부호를 보존해 직선 경계를 구부리지 않는다. 과제의 시그모이드·BCE 수치는 다음 도구로 설명한다.

## 손실함수와 우도

### 틀렸다는 사실만으로 두 예측을 똑같이 평가해도 될까?

정답이 고양이라고 하자. 고양이일 확률을 49%라고 한 모델과 1%라고 한 모델은 둘 다 50% 기준에서 틀린다. 두 모델이 다음에 고쳐야 할 정도도 같을까?

[이진 교차 엔트로피 실습](https://ancilcleetus.github.io/AI-ML-Explainers/Deep-Learning/cross_entropy_loss_explainer.html#sec-bce)의 `True label`과 슬라이더를 번갈아 바꾼다. 여기서 p는 모델이 1에 준 확률이다.

| 정답 | p | 정답에 준 확률 | 화면의 한 건 손실 |
|---:|---:|---:|---:|
| 1 | 0.90 | 0.90 | 0.1054 |
| 1 | 0.10 | 0.10 | 2.3026 |
| 0 | 0.10 | 0.90 | 0.1054 |

[다섯 후보 화면](https://ancilcleetus.github.io/AI-ML-Explainers/Deep-Learning/cross_entropy_loss_explainer.html#sec-cce)에서는 점수 손잡이를 그대로 두고 정답만 `Cat`과 `Dog`로 바꾼다. 같은 예측표에서 고양이 칸은 약 71.0%라 손실이 0.343, 개 칸은 약 13.0%라 2.043이었다. 표에 보이는 확률은 반올림한 값이다.

**왜 ‘교차 엔트로피’라고 부를까?** 예상한 일이 일어나면 덜 놀라고, 거의 일어나지 않을 거라던 일이 일어나면 더 놀란다. [Frye의 설명](https://charlesfrye.github.io/stats/2016/03/29/info-theory-surprise-entropy.html)에서 이 놀라움은 `-log(확률)`이다. 자연로그를 쓴다. [교차 엔트로피](https://d2l.ai/chapter_linear-classification/softmax-regression.html)는 **실제 결과가 나타나는 빈도**에 따라 **모델이 매긴 놀라움**을 평균낸다. 결과를 뽑는 분포 P와 점수를 매기는 분포 Q가 서로 다른 역할을 하므로 ‘교차’라고 부른다. 둘 다 P를 쓰면 엔트로피다.

**실제 P를 모르는데 어떻게 계산할까?** [Lau의 애니메이션](https://medium.com/data-science/cross-entropy-negative-log-likelihood-and-all-that-jazz-47a95bd2e81#3bfb)처럼 데이터 한 줄마다 관측된 정답 칸을 고른다. 그 확률에 음의 로그를 취한 뒤 표본 전체를 평균낸다. 이것이 학습에서 쓰는 경험적 교차 엔트로피다. 모집단의 정확한 평균은 여전히 모른다. [흔한 오해](https://stats.stackexchange.com/questions/209107/intuitively-why-is-cross-entropy-a-measure-of-distance-of-two-probability-distr)는 이 값을 두 분포 사이의 거리로 부르는 것이다. 공정한 동전을 정확하게 예측해도 평균 놀라움은 `-log(0.5)`로 0보다 크다.

### 같은 동전 기록에서 우도가 바뀌는 이유

[Seeing Theory의 Likelihood Function](https://seeing-theory.brown.edu/bayesian-inference/index.html#section2)에서 `Bernoulli`를 선택하고 `n=10`으로 맞춘다. `Sample`은 한 번만 누른다. 관측한 결과를 고정한 채 보라색 손잡이를 움직이면, 후보 확률마다 같은 관측 기록이 얼마나 그럴듯한지 곡선으로 보인다. 아래 수치는 따로 정한 예시다. 실제 화면에서는 매번 다른 표본이 나온다.

앞면 7회, 뒷면 3회가 나온 **특정 순서의 기록**을 보자. 후보 동전의 앞면 확률을 q라고 한다.

| 후보 q | 그 기록의 우도 `q^7 * (1-q)^3` | 한 번당 평균 교차 엔트로피 |
|---:|---:|---:|
| 0.3 | 0.0000750 | 0.9498 |
| 0.5 | 0.0009766 | 0.6931 |
| 0.7 | 0.0022236 | 0.6109 |

**같은 기록을 가장 그럴듯하게 만드는 q가 평균 손실도 가장 작게 만든다.** 확률을 곱한 것에 음의 로그를 취하면 작은 값이 좋은 점수로 바뀌고, 곱셈은 덧셈이 된다. 10으로 나누어도 순위는 유지된다. 우도는 ‘q가 참일 확률’과 구별해야 한다. 후보마다 사전확률을 주어 관측 뒤의 분포까지 구하려면 [다음 절](https://seeing-theory.brown.edu/bayesian-inference/index.html#section3)로 간다.

### 회귀에서는 왜 오차를 제곱할까?

[집값 예제의 오차표](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/)에서 예상보다 10 높은 집과 10 낮은 집을 고른다고 하자. 부호가 있는 오차의 평균은 0이지만 둘 다 틀렸다. 제곱해 평균을 내면 100이다. **왜 하필 제곱인지**는 아래 확률 가정을 붙여야 설명할 수 있다.

| 가정 | 같은 관측을 잘 설명하는 모델을 고르는 방법 |
|---|---|
| [집값의 오차가 서로 독립이고 평균 0, 분산이 동일한 고정 정규분포를 따름](https://d2l.ai/chapter_linear-regression/linear-regression.html) | 각 예측값 위에 폭이 같은 종 모양을 그린다. 관측점의 확률밀도를 서로 곱한다. 음의 로그를 취하면 상수와 오차 제곱합의 양의 배수만 남아 MSE 최소화와 일치한다. |
| [각 답이 0과 1 중 하나이거나 여러 종류 중 하나인 독립 표본](https://d2l.ai/chapter_linear-classification/softmax-regression.html) | 베르누이 또는 범주형 모델이 정답에 준 확률을 곱한다. 음의 로그를 취하면 교차 엔트로피의 합이다. |

연속값인 집값에는 **밀도**를 쓴다. 상쇄를 피하는 방법에는 절댓값도 있다. 손실을 고를 때는 틀림을 어떤 방식으로 반영할지, 어떤 관측 모형을 가정하는지를 함께 본다.

## 순전파와 역전파

### 계산한 길을 왜 거꾸로 갈까?

[Stanford CS231n의 계산 그림](https://cs231n.github.io/optimization-2/)에서 초록은 앞으로 계산한 값, 빨강은 각 값을 조금 바꾸면 최종 결과가 얼마나 달라질지 나타낸다. 종이에 `(2+3)*4=20`을 그려도 같은 질문을 할 수 있다.

- 2에 0.1을 더하면 결과는 0.4 커진다. 덧셈을 그대로 통과한 변화가 마지막에 4배가 된다.
- 마지막 4에 0.1을 더하면 결과는 0.5 커진다. 앞서 계산한 합이 5이기 때문이다.
- 각 단계를 지날 때 변화의 배율을 곱한다. 이것이 [연쇄법칙](https://www.3blue1brown.com/lessons/chain-rule-and-product-rule)이다. 같은 값이 여러 경로로 결과에 영향을 주면 [각 경로의 기여를 더한다](https://medium.com/data-science/understanding-backpropagation-abcc509ca9d0#1fba).

신경망은 끝에 손실을 놓는다. 가중치를 하나씩 흔들어 매번 처음부터 다시 계산할 수도 있다. [역전파](https://www.3blue1brown.com/lessons/backpropagation)는 출력 쪽에서 이미 구한 기울기를 공유해 앞의 많은 가중치에 대한 기울기를 한꺼번에 구한다. **역전파가 구하는 것은 기울기다.** 그 기울기를 이용해 가중치를 실제로 바꾸는 일은 경사하강법 같은 최적화 방법이 맡는다.

### 실제로 멈춰 볼 세 지점

[overfitting.io](https://www.overfitting.io/backpropagation)에서 `Next`로 한 단계씩 넘긴다. 아래는 도구의 기본 예제이며, 입력 2개·은닉 뉴런 2개·출력 1개다.

| 화면 | 관찰한 값 | 물어볼 것 |
|---|---|---|
| 8 / 18 | 예측 0.6653, 정답 1, BCE 약 0.4076 | 정답에 확률을 더 주면 손실은 커질까? 정답 칸의 확률이 커지면 손실은 줄어든다. |
| 10 / 18 | 출력의 시그모이드 직전 점수에 대한 기울기 `0.6653 - 1 = -0.3347` | 기울기가 음수일 때 손실을 줄이려면? 이 점수를 조금 올린다. |
| 18 / 18 | `x2=-0.4`에서 `w22` 기울기가 약 -0.04352다. `x2=0`으로 바꾸면 0이다. | 같은 뉴런의 편향 기울기는 왜 여전히 0이 아닐까? |

마지막 질문은 첫 행렬곱과 이어진다. 이 입력이 0이면 해당 가중치를 아무리 움직여도 이 사례의 점수는 그대로다. 편향은 직접 더해져 영향을 준다. **이번 한 사례의 데이터 손실에 한정**한 설명이다. 다른 사례나 정규화 항까지 포함하면 그 가중치도 바뀔 수 있다.

### 과제 숫자로 대조할 때

[과제의 요구 사항과 결과 예시](codyssey-a2-1.md)를 함께 읽었다. 요구 사항의 `y_true`가 비어 있어 결과 예시의 **1**을 썼다. 실습 도구의 은닉층은 Tanh, 과제는 시그모이드다. 기호도 다르다. 실습의 출력 직전 `z3`가 과제의 `z2`에 해당한다.

```text
x = [1, 0]           W1 = [[0.1, 0.2], [0.3, 0.4]]
b1 = [0, 0]          W2 = [0.5, 0.6]        b2 = 0

z1 = [0.1, 0.3]     a1 = [0.52497919, 0.57444252]
z2 = 0.60715510      p = 0.64729157         BCE = 0.43495844

dL/dp  = -1/p = -1.54489885
dL/dz2 = p - 1 = -0.35270843
dL/dW2 = [-0.18516459, -0.20261072]
dL/da1 = [-0.17635422, -0.21162506]
dL/dz1 = [-0.04397852, -0.05173350]
dL/dW1 = [[-0.04397852, 0],
          [-0.05173350, 0]]
```

중간값을 반올림하지 않고 다시 계산했다. 소수 넷째 자리까지 쓰면 `z2=0.6072`, `dL/dW1`의 둘째 행 첫째 칸은 `-0.0517`이다. 원문의 예시 `0.6071`, `-0.0513`과 차이가 있다. 그 칸의 가중치 0.3을 양쪽으로 0.00001씩 움직여 손실의 중심차분을 구해도 `-0.05173350`이다. 이 한 칸으로 수치 미분이 역전파를 어떻게 검산하는지 보여 줄 수 있다.

계산을 더 자세히 볼 때는 세 가지 자료가 있다. [Mazur의 수치 예제](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/)는 출력 두 개와 제곱오차를 쓴다. [3Blue1Brown의 수식 편](https://www.3blue1brown.com/lessons/backpropagation-calculus)은 긴 연쇄법칙을 쪼개 보여 준다. [Karpathy의 강의 14분 12초](https://www.youtube.com/watch?v=VMj-3S1tku0&t=852s)는 여러 입력을 따로 흔들어 보는 부분이다. 모두 계산 원리를 확인하는 자료로 쓰고 과제의 정답 수치와 구별한다.

[어떤 독자 반응과 추천을 근거로 골랐는지 보기](teaching-reference-evidence.md)
