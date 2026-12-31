# A2-1 설명 자료를 어떻게 골랐나

[개념별로 바로 열기](teaching-references.md) · [과제 원문](codyssey-a2-1.md) · 조사일 2026-12-31

## 조사 기준

1. **자료의 범위를 넓게 잡았다.** 회전·전단을 그림으로 보여주는 자료부터 “왜 가중치는 여러 개인데 편향은 하나인가?”에 답하는 글까지, 실제로 질문했던 주제를 검색했다. 시연 도구, 영상, 그림이 있는 글, 대학 교재, 코드 저장소를 함께 봤다.
2. **언어로 우선순위를 정하지 않았다.** 검색 결과는 영어권 자료가 많았고, 일본어 기술 블로그와 스페인어 활동지도 비교했다. 화면에서 한 가지를 바꿨을 때 결과를 바로 가리킬 수 있는 자료를 우선했다.
3. **다른 학습자의 추천을 추적했다.** 원문을 공유한 토론에서 다른 사람이 링크한 자료를 열고, 그 자료의 토론에서 나온 후속 추천도 확인했다. 작성자가 자기 글이나 코드를 소개한 경우는 별도로 표시했다.
4. **인기 지표와 학습 경험을 구분했다.** 특히 “어디서 이해됐는지”, “어떤 부분이 여전히 모호한지”를 함께 읽었다. 인기 수치를 합산해 순위를 만들지 않았다.
5. **한 장면씩 설명에 쓸 부분을 골랐다.** 원문에서 볼 위치, 먼저 던질 질문, 바꿀 값, 관찰할 변화, 과제와 다른 조건을 [개념별 안내](teaching-references.md)에 남겼다. 추천 자료를 평가에 적용하는 방법과 질문·계산은 이 조사를 위해 작성했다.

## 공개 지표를 읽는 법

수치는 조사 중 검색 색인과 원문이 표시한 값이다. 페이지마다 수집 시점이 다르고 갱신되므로 같은 시점의 실시간 순위로 볼 수 없다. 조회·추천은 관심의 단서이고 댓글은 일부 독자의 경험이다. 스타와 포크는 구현에 대한 관심을 보여 준다. 어느 수치도 초보자의 학습 효과를 직접 측정하지 않는다.

### YouTube 영상별 반응

조회와 좋아요는 검색 당시 YouTube 색인에 표시된 값이다. 제목은 각 영상으로 연결된다. 영상 설명과 저자가 제공하는 강의 글을 참고해 볼 위치를 골랐다.

| 개별 영상 | 조회 | 좋아요 | 이 자료를 고른 이유 |
|---|---:|---:|---|
| [3Blue1Brown · 행렬과 선형변환](https://www.youtube.com/watch?v=kYB8IZa5AuE) | 7,512,627 | 154,000 | [두 기저벡터의 도착점](https://www.3blue1brown.com/lessons/linear-transformations)에서 행렬의 열을 읽을 수 있다. |
| [Steve Brunton · SVD 사진 압축, MATLAB](https://www.youtube.com/watch?v=QQ8vxj-9OfQ) | 103,062 | 1,600 | [독자가 직접 추천한 영상](https://news.ycombinator.com/item?id=34731679#34732649)이다. |
| [Steve Brunton · SVD 사진 압축, Python](https://www.youtube.com/watch?v=H7qMMudo3e8) | 114,644 | 2,300 | 같은 주제의 Python 판을 추가로 찾았다. 노트북으로 이어 볼 때 편하다. |
| [3Blue1Brown · 미분의 역설](https://www.youtube.com/watch?v=9vKqVkMQHKk) | 4,605,889 | 110,000 | [시간과 위치 그림](https://www.3blue1brown.com/lessons/derivatives)에서 순간 속도가 왜 어려운 질문인지 먼저 보여 준다. |
| [3Blue1Brown · 뉴런이란 무엇인가](https://www.youtube.com/watch?v=aircAruvnKk) | 25,866,275 | 575,000 | [2분 42초부터](https://www.youtube.com/watch?v=aircAruvnKk&t=162s) 픽셀 밝기와 뉴런 값을 대응시킬 수 있다. |
| [3Blue1Brown · 역전파 직관](https://www.youtube.com/watch?v=Ilg3gGewQ5U) | 6,593,120 | 110,000 | [Changing the Weights](https://www.3blue1brown.com/lessons/backpropagation)에서 강하게 켜진 입력의 연결을 찾게 할 수 있다. |

### 저장소·블로그·질문 사이트

| 공개 페이지 | 확인한 값 | 해석 범위 |
|---|---|---|
| [TensorFlow Playground](https://github.com/tensorflow/playground) | 스타 13.1k · 포크 2.8k | 저장소 전체. 시연을 실행한 사람 수는 알 수 없다. |
| [Karpathy의 micrograd](https://github.com/karpathy/micrograd) | 스타 19.6k · 포크 3.1k | 구현과 예제에 대한 관심. [강의 영상](https://www.youtube.com/watch?v=VMj-3S1tku0)의 조회수는 따로 추정하지 않았다. |
| [Baumann의 SVD 데모](https://github.com/timjb/svd-image-compression-demo) | 스타 55 · 포크 7 | 수치는 작지만 사진과 저장량이 동시에 변하고, 아래에 별도의 사용자 추천이 있다. |
| [Matt Mazur의 역전파 예제](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/) | 본문 하단 토론 1,112건 표기 | 답글 등도 들어간 토론 규모다. 추천한 사람 수로 해석할 수 없다. |
| [Cross Validated의 교차 엔트로피 질문](https://stats.stackexchange.com/questions/209107/intuitively-why-is-cross-entropy-a-measure-of-distance-of-two-probability-distr) | 조회 15k · 질문 점수 16 · 답변 3개 | ‘거리’라는 표현에서 생기는 혼동을 찾는 데 썼다. 답변의 평점과는 별개다. |

별도 수치가 없는 자료는 **미확인**이다. 공개되지 않은 공유·저장·시청 완료율을 0으로 채우지 않았다.

### Medium에서 직접 확인한 여섯 편

조사 때 각 글의 공개 통계에서 박수·응답 수와 회원 전용 여부를 확인했다. 여섯 편 모두 공개 상태였다. 박수는 누적 횟수다. 독자 수와 조회수는 추정하지 않았다.

| 원문과 찾아볼 위치 | 박수 | 응답 | 가져올 아이디어와 주의점 |
|---|---:|---:|---|
| Hadrien Jean · [SVD 그림 3~5](https://medium.com/data-science/essential-math-for-data-science-visual-introduction-to-singular-value-decomposition-svd-ca549ab7eb9c#aed4) | 193 | 0 | 원에 색이 다른 화살표 두 개를 겹치면 첫 회전도 드러난다. 글에서 연결한 [그림 함수](https://gist.github.com/hadrienj/a70c476826cb9ea2489a773d6e84bc6c)의 `matrix_2d_effect`도 확인했다. |
| Luis Garcia Fuentes · [기울기의 색 표현](https://luis-alberto-g-efe.medium.com/an-intuitive-and-visual-guide-to-the-mathematics-behind-gradient-descent-92a437dad652#d676) | 13 | 0 | 접선을 여럿 그려 복잡해지면 가로축에 기울기 정보를 색으로 옮긴다. 발표 때는 부호와 숫자를 함께 쓴다. |
| Jaron Collis · [편향과 시그모이드](https://medium.com/deeper-learning/glossary-of-deep-learning-bias-cf49d9c895e2) | 549 | 3 | 가중치를 고정하고 반응이 절반이 되는 위치를 찾는다. 하나의 입력에 대한 선형 점수의 절편과 시그모이드 곡선의 이동을 구분한다. |
| Luciano Strika · [왜 활성화 함수가 필요한가](https://medium.com/data-science/why-do-neural-networks-need-an-activation-function-3a5f6a5f00a#f185) | 276 | 1 | 응답에서 sampath kovvali는 다차원에서도 확인할 방법을 물었다. 그래서 두 좌표를 쓰는 XOR를 별도 실습으로 골랐다. |
| Brent Scarff · [Deeper Layers 그림 7~8](https://medium.com/data-science/understanding-backpropagation-abcc509ca9d0#1fba) | 299 | 7 | 한 가중치에서 여러 갈래로 나간 경로를 색으로 구분하고 합쳐지는 곳을 짚는다. 과제는 출력이 하나이므로 그림 속 경로 수를 그대로 옮기지 않는다. |
| Remy Lau · [이진 분류 정답 칸](https://medium.com/data-science/cross-entropy-negative-log-likelihood-and-all-that-jazz-47a95bd2e81#3bfb)과 [여러 종류의 정답 칸](https://medium.com/data-science/cross-entropy-negative-log-likelihood-and-all-that-jazz-47a95bd2e81#5e62) | 643 | 2 | 확률표의 각 행에서 정답 열만 골라 로그 값을 모으는 그림을 본다. 구현 라이브러리의 세부사항은 생략해도 된다. |

## 독자가 추천한 자료를 따라간 경로

괄호 안의 두 수는 해당 **Hacker News 게시물의 점수와 댓글 수**다. 발언자 이름이나 토론 링크에서 관련 발언을 찾을 수 있다. 아래 반응은 발언의 취지를 한국어로 요약했다. 각 주제에서 마지막 항목은 이 의견을 참고해 내린 활용 판단이다.

### 1. 행렬과 고유벡터

- [pdkl95](https://news.ycombinator.com/item?id=15946418)는 3Blue1Brown이 계산을 소개하기 전에 도형이 무엇을 뜻하는지 움직임으로 보여 준 점을 추천했다. [Reddit 공학도 토론](https://www.reddit.com/r/EngineeringStudents/comments/175wf6k)에서도 도형을 회전시키고 바꾸는 응용을 본 뒤 이해했다는 경험이 있었다. 그중 발표에 맞는 [선형변환 강의](https://www.3blue1brown.com/lessons/linear-transformations)와 [행렬곱 강의](https://www.3blue1brown.com/lessons/matrix-multiplication)를 골랐다.
- [Setosa 원문](https://setosa.io/ev/eigenvectors-and-eigenvalues/)의 [토론](https://news.ycombinator.com/item?id=8918259) (523점 · 52댓글)에서 [floatrock](https://news.ycombinator.com/item?id=8918259#8919152)은 직접 움직여 정렬과 반복의 효과를 보는 점을 강조했다. [Pyxl101](https://news.ycombinator.com/item?id=8918259#8919530)은 움직임 사이의 상관은 보이지만 왜 그런지는 여전히 모르겠다고 했다.
- **처음에는 빨간 점 하나만 움직인다.** “원점까지 포함해 세 점을 한 직선에 놓아 보세요”라는 목표를 먼저 준다. [토론에서 필자가 직접 소개한 글](https://betterexplained.com/articles/linear-algebra-guide/)은 ‘두 배를 넣으면 결과도 두 배일까?’로 선형성을 시험한다. 편향이 붙은 직선의 예까지 있어 수학적으로 선형인 경우와 아핀 변환을 구별할 때 유용하다.

### 2. 사진 압축

- [Dennis Miczek의 고양이 예제](https://dmicz.github.io/machine-learning/svd-image-compression/) → [그 글의 토론에서 hyperific이 건 링크](https://news.ycombinator.com/item?id=38695478#38742186) (141점 · 22댓글) → [Tim Baumann의 실습](https://timbaumann.info/svd-image-compression-demo/) → [그 실습의 별도 토론에서 abetusk가 추천](https://news.ycombinator.com/item?id=34731679#34732649) (165점 · 43댓글) → [Steve Brunton의 MATLAB 강의](https://www.youtube.com/watch?v=QQ8vxj-9OfQ).
- [radioactivist](https://news.ycombinator.com/item?id=38695478#38741533)는 원본 픽셀과 근사 행렬에 쓰는 숫자 한 개의 크기가 다를 수 있다고 지적했다. [Baumann의 본문](https://timbaumann.info/svd-image-compression-demo/)도 표시값이 저장량에 비례하는 추정임을 밝힌다.
- **슬라이더로 복원 품질을 비교한다.** 파일 크기 질문에는 숫자 개수와 바이트 수를 구분해서 답한다. [Miczek이 직접 연결한 노트북 모음](https://github.com/dmicz/devblognotebooks)과 [별도로 찾은 Python 강의](https://www.youtube.com/watch?v=H7qMMudo3e8)는 계산 절차가 궁금할 때 쓴다. [Qiita의 글자 사진](https://qiita.com/kaityo256/items/48de63526b469235d16a)에서 연결한 [소스](https://github.com/kaityo256/image_svd)는 정적인 복원 사진을 비교하는 방법을 보여 준다.

### 3. 미분과 그래디언트

- [3Blue1Brown 미적분 시리즈 토론](https://news.ycombinator.com/item?id=38687809) (319점 · 51댓글)에서 [raincole](https://news.ycombinator.com/item?id=38687809#38690386)은 직관을 얻은 뒤 실제 계산에 익숙해질 연습문제와 해설을 찾았다. 이 반응은 시리즈 전체에 대한 것이다.
- **자동차 그림을 실제 수치와 연결한다.** 자동차 한 장면 뒤에 [간격을 직접 줄이는 도구](https://notedeck.ai/interactive/numerical_methods/finite_difference_derivative/)와 [UCL의 오차 비교 그림 3.2](https://uclnatsci.github.io/2022/NSCI0011/fdiff/dif/formulae.html)를 붙여 숫자로도 확인할 수 있게 했다. [BetterExplained의 온도 비유](https://betterexplained.com/articles/vector-calculus-understanding-the-gradient/)는 산 지도가 낯설 때 쓸 수 있다. 방 안의 한 점에서 어느 쪽으로 조금 움직여야 온도가 가장 빨리 오를지 묻는다. [Math Insight의 기하 설명](https://mathinsight.org/directional_derivative_gradient_introduction)은 그 방향과 등고선이 직각인 이유를 보충한다.

### 4. 뉴런과 비선형성

- [Jay Alammar의 집값 글](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/) [토론](https://news.ycombinator.com/item?id=13183171) (63점 · 8댓글)에서 pdm55는 대학 초반 미적분과 통계를 아는 머신러닝 입문자로서 핵심 개념을 파악했다고 했다. [thefalcon](https://news.ycombinator.com/item?id=13183171#13190021)은 구체적인 사례와 직접 조작하는 부분을 함께 꼽았다. 수학을 전혀 모르는 사람의 반응이라고 확대하지 않았다.
- [TensorFlow Playground 토론](https://news.ycombinator.com/item?id=11483934) (855점 · 116댓글)에서 [erostrate](https://news.ycombinator.com/item?id=11486811)는 나선형 데이터에서 입력 특징을 사람이 만들 때와 모델이 배울 때를 비교했다. [beardicus](https://news.ycombinator.com/item?id=11483934#11487343)는 혼자 오래 만진 것보다 비교 사례 두 개에서 더 배웠다고 했다.
- [Strika 글 하단의 다차원 질문](https://medium.com/data-science/why-do-neural-networks-need-an-activation-function-3a5f6a5f00a)과 연결해, **입력 좌표와 층 수를 고정한** [Linear](https://playground.tensorflow.org/#activation=linear&batchSize=10&dataset=xor&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.30070&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false)와 [Tanh](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=xor&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.30070&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false)를 준비했다. 토론의 나선형 사례를 참고해 평가에서는 구분이 쉬운 XOR를 택했다. [Deep Learning 6.1절](https://www.deeplearningbook.org/contents/mlp.html)은 왜 직선 하나로 네 모서리를 나눌 수 없는지 검산하는 자료다.

### 5. 역전파와 손계산

- [다른 역전파 토론에서 annnnd와 cjf101이 나눈 경험](https://news.ycombinator.com/item?id=13215590#13220168)은 중간값이 실제 숫자로 나와 구현을 대조할 수 있다는 것이었다. 추천을 따라 [Matt Mazur의 예제](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/)를 확인했다. 다시 [이 글을 다룬 토론의 Geee](https://news.ycombinator.com/item?id=33487167)가 추천한 [Karpathy의 micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0)와 [직접 역전파하기](https://www.youtube.com/watch?v=q8SA3rM6ckI)까지 확인했다. 두 번째 영상은 배치 정규화까지 포함해 평가자에게는 첫 영상의 작은 예가 더 간결하다.
- [Reddit의 학습 경험 토론](https://www.reddit.com/r/learnmachinelearning/comments/13unyh1)에서도 micrograd를 보고 이해했다는 반응과 ‘연쇄법칙’이라는 말만으로는 학습이 되는 이유가 불분명하다는 반응이 있었다.
- [Mazur의 예제](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/)는 세부 계산을 따라가기 좋지만 출력이 두 개다. [18단계 도구](https://www.overfitting.io/backpropagation)는 과제와 같은 2→2→1 구조에 BCE를 쓰므로 **기울기가 어디로 전달되는지 보여 주기 좋다.** [Karpathy가 회로로 설명한 글](https://karpathy.github.io/neuralnets/)과 [Stanford 강의 노트](https://cs231n.github.io/optimization-2/)는 색 두 개로 값과 기울기를 구분하는 근거다.

### 6. 우도와 손실함수

- [Seeing Theory 토론](https://news.ycombinator.com/item?id=24633484) (519점 · 89댓글)에서 [jtsuken](https://news.ycombinator.com/item?id=24633484#24634902)은 공식보다 구체적인 확률 문제로 시작해 달라고 요청했다. 시리즈에 대한 의견을 참고해 [우도 실습](https://seeing-theory.brown.edu/bayesian-inference/index.html#section2)의 베르누이 표본에 동전 이야기를 붙였다.
- [Rob DiPietro의 교차 엔트로피 글](https://rdipietro.github.io/friendly-intro-to-cross-entropy-loss/)을 다룬 [토론](https://news.ycombinator.com/item?id=17246287) (88점 · 5댓글)에서 [happy4crazy](https://news.ycombinator.com/item?id=17246287#17255485)는 비트보다 ‘놀라움’이 와닿는다며 [Charles Frye의 해설](https://charlesfrye.github.io/stats/2016/03/29/info-theory-surprise-entropy.html)을 연결했다. 같은 댓글에 heavenlyblue는 부호화의 기본 단위인 비트를 강조했다.
- [Chris Olah의 그림 설명](https://colah.github.io/posts/2015-09-Visual-Information/) 중 Cross-Entropy에서는 빈도와 부호 길이를 함께 본다. [이 글의 토론에서 Rainymood](https://news.ycombinator.com/item?id=20514755#20516936) (543점 · 45댓글)는 같은 저자의 [신경망과 공간 변형](https://colah.github.io/posts/2014-03-NN-Manifolds-Topology/)도 추천했다. 첫 두 곡선 그림은 뉴런 층이 좌표를 바꿔 분류를 쉽게 만드는 이유로 돌아갈 때 유용하다.
- **확률부터 조작한다.** [정답의 확률만 바꾸는 실험](https://ancilcleetus.github.io/AI-ML-Explainers/Deep-Learning/cross_entropy_loss_explainer.html#sec-bce)을 한다. 이름이 궁금하면 비트와 놀라움을 소개한다. [회귀의 정규분포 가정](https://d2l.ai/chapter_linear-regression/linear-regression.html)과 [분류의 최대우도 및 교차 엔트로피](https://d2l.ai/chapter_linear-classification/softmax-regression.html)는 수식의 조건을 확인하는 자료로 남겼다.

## 현장에서의 제약과 대체 자료

| 확인한 제약 | 대체 방법 |
|---|---|
| [멜버른대 GeoGebra](https://www.geogebra.org/m/mdvN0HTt)는 활동 안내와 미리보기를 확인했지만 조사 환경에서 로딩이 끝나지 않았다. [스페인어 활동지](https://www.geogebra.org/m/w2j4vcj9)는 사각형의 꼭짓점을 옮겨 두 넓이를 비교하는 아이디어만 참고했다. | [MatVis](https://shad.io/MatVis/)에서 격자와 넓이를, [Setosa](https://setosa.io/ev/eigenvectors-and-eigenvalues/)에서 고유방향을 각각 조작할 수 있었다. |
| [일리노이대 거듭제곱법](https://heath.web.engr.illinois.edu/iem/eigenvalues/EigenIteration/)은 설명 페이지에서 단계별 실행 버튼을 확인하지 못했다. | [Nguyen의 예제](https://trung-tinnguyen.github.io/courses/pml/power-method-demo.html?preset=2)에서 고윳값의 차이와 반복 횟수를 조절했다. |
| [Michael Nielsen의 책 1장](https://neuralnetworksanddeeplearning.com/chap1.html)은 [저자의 게시 중단 안내](https://neuralnetworksanddeeplearning.com/)로 연결됐다. | 손글씨 뉴런은 [3Blue1Brown](https://www.3blue1brown.com/lessons/neural-networks), 연쇄법칙은 [CS231n](https://cs231n.github.io/optimization-2/)을 쓴다. |
| [교차 엔트로피 실습](https://ancilcleetus.github.io/AI-ML-Explainers/Deep-Learning/cross_entropy_loss_explainer.html#sec-bce) 첫 절의 제목은 MSE를 분류에 쓸 수 없다고 오해하게 할 수 있다. | 이진 분류와 다중 분류 부분만 고른다. 분류 확률에도 제곱오차를 정의할 수 있으며 [실제 Playground](https://github.com/tensorflow/playground/blob/master/src/playground.ts#L792)가 한 예다. |
| Reddit은 검색 색인의 공개 발췌로만 확인했고, YouTube 수치는 검색 색인 기준이다. 일부 개별 댓글 주소는 직접 열리지 않았다. | 댓글은 확인한 토론 본문으로 연결하고 발언자도 명시했다. 특정 시각 자료의 사용성을 판단할 때는 직접 조작 결과를 우선했다. |

[평가용 장면 목록으로 돌아가기](teaching-references.md)
