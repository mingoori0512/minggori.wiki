##  How do we find the best h(x) to approximate the true maaping?

1. rule based

   ex) if x has characters in unicode point range 0370-03FF: h(x) = greek

2. supervised learning(지도학습)

   given training data in the form of <x,y> pairs, learn h(x)



##  Text categorization problems

language ID

spam classification

authorship attribution

genre classification

sentiment analysis



##  Sentiment Analysis

* Sentiment Dictionaries

   General Inquirer(1966)

   MPQA subjectivity lexicon

   LIWC

   AFINN

   NRC Word-Emotion Association Lexicon(EmoLex)

* Hard: requires deep world + contextual knowledge


##  Supervised Learning

components

   1. the formal structure of the learning method(what's the relationship between the input and output?)

      -> Naive Bayes, Logistic Regression, convolutional neural network, etc.
   
   2. the representation of the data(X 벡터의 숫자의 나열)

##  Representation for Sentiment Analysis_

   _1. Only positive/negative words in MPQA_

   _2. Only words in isolation(bag of words)_

   _3. Conjunctions of words(sequential, skip ngrams, other non-linear combination)_

   _4. Higher-order linguistic structure(ex. syntax)_

* Bag of words: representation of text only as the counts of words that it contains

##  Naive Bayes

   * Given access to <x,y> pairs in training data, we can train a model to estimate the class probabilities for a new review.
 
   * With a bag of words representation(in which each word is independent of the other), we can use Naive Bayes

   * 특징: Probabilistic model; not as accurate as other models(see next two classes) but fas to train and the foundation for many other probabilisitc techniques.

##  Random variable

   A variable that can take values within a fixed set(discrete-분류) or within some range(continous-회귀)

##  P(X=x)

   probability that the random variable X takes the value x(ex. 1)
   
   2개의 조건

   1. Between 0 and 1

   2. Sum of all probabilities = 1

   We want to infer the probability distribution that generated the data we see.

##  Independence

   * Two random variables are independent if:
   P(A, B) = P(A) X P(B) -> 각각의 확률이 서로의 확률에 영향을 미치지 X

   * Information about one random variable (B) gives no information about the value of another (A)
   P(A) = P(A|B), P(B) = P(B|A)

##  Data Likelihood

   The likelihood gives us a way of discriminating between possible alternative parameters, but also a strategy for picking a single best parameter among all possibilities

##  Maximum Likelihood Estimate

   This is a maximum likelihood estimate for P(X); the parameter values for which the data we observe (X) is most likely

##  Conditional Probability(조건부 확률)

   P(X=x|Y=y)
   
   Probability that one random variable takes a particular value given the fact that a different variable takes another

   P(Xi=hate|Y=+)

##  Aside: use logs

   Multiplying lots of small probabilities(all are under 1) can lead to **numerical underflow**(converging to 0)

##  A simple classifier

   The classifier we just specified is a maximum likelihood classifier, where we compare the likelihood of the data under each class and choose the class with the highest likelihood

   - Likelihood: probability of data(here, under class y)  P(X=xi....xn|Y=y) [y라는 조건 하에서 X의 곱들이 나올 확률)

   - Prior probability of class y P(Y=y)

   P(Y=y|X=x) = P(Y=y)P(X=x|Y=y) / Sigma y P(Y=y)P(X=x|Y=y)
   
   P(Y=y|X=x): Posterior belief that Y=y given that X=x
   
   P(Y=y): Prior belief that Y=y(before you see any data)

   P(X=x|Y=y): Likelihood of the data given that Y=y

   Sigma y P(Y=y)P(X=x|Y=y): This sum ranges over p=positive + y=negative (so that is sums to 1)

##  Priors
  
   Priors can be informed(reflecting expert knowledge) but in practice, but in priors in Naive Bayes are often simply estimated from training data

   P(Y=+) = + / total tests

##  Smoothing

   Maximum likelihood estimates can fail miserably when features are never observed with a particular class.

   solution 1. add a little probability mass to every element.

   - Maximum likelihood estimate

   P(xi|y) = ni,y / ny

   - Smoothed estimates

   P(xi|y) = ni,y+alpha / ny +V*alpha (same alpha for all xi)
   
   P(xi|y) = ni,y+alpha(i) / ny +sigmaV*alpha(j) (possibly different alpha for each xi)

   ni,y = count of word in class y
   
   ny = number of words in y

   V = size of vocabulary

##  Naive Bayes training

   P(Y=y|X=x) = P(Y=y)P(X=x|Y=y) / Sigma y P(Y=y)P(X=x|Y=y)

   At test time, use those estimated probabilities to calculate the posterior probability of each class y and select the class with the highest probability

   P(Y=y)P(X=x|Y=y): Training a Naive Bayes classifier consists of estimating these two quantities from training data for all classes y

   * Naive Bayes' independence assumption can be killer

   * One instance of hate makes seeing others much more likely(each mention does contribute the same amount of information)

   * We can mitigate(완화시키다) this by not reasoning over counts of tokens but by their presence or absence

## Chain rule of probability

   P(X, Y) = P(Y)P(X|Y) 

## Bayes' Rule

   P(Y=y|X=x) = P(Y=y)P(X=x|Y=y) / P(X=x)
   
   P(Y=y|X=x) = P(X=x, Y=y) / P(X=x)

###  베이즈 정리

1. 베이지언 확률은 사후확률(posterior probability)을 사전확률(prior probability)과 likelihood를  이용해서 계산할 수 있도록 해주는 확률 변환식이다. 

p(x|z) = p(z|x)p(x) / p(z)

* likelihood: p(z|x), 어떤 모델에서 해당 데이터(관측값)이 나올 확률

* 사전확률: p(x), 관측자가 관측을 하기 전에 시스템 또는 모델에 대해 가지고 있는 선험적 확률, 예를 들어 남여의 구성비를 나타내는 p(남자), p(여자) 등이 사전확률에 해당한다.

* 사후확률: p(x|z), 사건이 발생한 후(관측이 진행된 후) 그 사건이 특정 모델에서 발생했을 확률

2. ML과 MAP

확률을 이용해서 classification 문제를 푸는 방법은 크게 2가지가 있다.

ML(Maximum Likelihood)와 MAP(Maximum a posteriori)

관측값을 z, 그 값이 나온 클래스(또는 모델)를 x라 하자. 예를 들어, 바닥에 떨어진 머리카락의 길이(z)를 보고 그 머리카락이 남자 것인지 여자 것인지 성별(x)를 판단하는 문제를 생각해보자.

ML 방법: ML 방법은 남자에게서 그러한 머리카락이 나올 확률 p(z|남)과 여자에게서 그러한 머리카락이 나올 확률 p(z|여)을 비교해서 가장 확률이 큰, 즉 likelihood가 가장 클래스(성별)을 선택하는 것이다.

MAP 방법: MAP 방법은 z라는 머리카락이 발견되었는데 그것이 남자 것일 확률 p(남|z), 그것이 여자 것일 확률 p(여|z)를 비교해서 둘 중 큰 값을 갖는 클래스(성별)을 선택하는 방법이다. 즉, 사후확률을 최대화시키는 방법으로서 MAP에서 사후확률을 계산할 때 베이즈 정리가 사용된다. 

더 자세하게)

눈 앞에 한 명의 사람이 서 있다. 그런데 이 사람은 커튼에 가려져 있으며 우리가 볼 수 있는 것은 커튼에 비친 그 사람의 형상뿐이다.

이 사람은 누구일까? 철수일까 아닐까? 철수일까 영희일까 설까치일까? 아니면 남자일까 여자일까?

이러한 모든 문제들은 결국 확률적 classification 문제로 볼 수 있으며, 베이지안 확률이 사용되는 전형적인 예가 된다.

조건부 확률로 사용해 보면, p(눈앞의사람|철수)와 p(철수|눈앞의사람) 2가지 확률로 생각할 수 있다.

p(눈앞의사람|철수)는 철수가 눈앞의사람의 형상을 나타낼 확률이고, p(철수|눈앞의사람)은 눈앞의사람의 형상을 나타내는 사람이 철수일 확률이다. 여기서 p(눈앞의사람|철수)는 보통 likelihood라고 부르고, p(철수|눈앞의사람)은 posterior 확률이라고 부른다. 

눈앞의 사람이 누구인지를 확률적으로 알아내는 방법은 크게 ML(Maximum Likelihood) 방법과 MAP(Maximum A Posteriori) 방법이 있는데, ML은 가능한 사람들에 대해서 P(눈앞의사람|철수), P(눈앞의사람|영희), ... 등을 각각 계산해서 그중 likelihood가 가장 높은 사람을 선택하는 방식이고 MAP는 posterior 확률 P(철수|눈앞의사람), P(영희|눈앞의사람), ... 을 계산해서 가장 확률이 높은 사람을 선택하는 방식이다.

그런데, likelihood P(눈앞의사람|철수)는 철수가 가질 수 있는 다양한 형상들 중에서 눈앞의 형상이 나올 확률을 구하는 문제이므로 비교적 직관적인 이해가 가능하다. 그러나 posterior 확률 P(철수|눈앞의사람)은 대체 어떻게 계산해야 하는 걸까?

여기서 유명한 Bayes 정리가 나온다.

![](https://t1.daumcdn.net/cfile/tistory/2268093F52D8C8900A)

위의 식에서 P(눈앞의사람)은 그 값이 무엇이든지간에 고정된 상수값이기에 MAP에서는 결국 P(눈앞의사람|철수)P(철수), P(눈앞의사람|영희)P(영희),...들 중에서 가장 높은 값을 나타내는 사람을 선택하는 것이 된다. 즉, 결과적으로 ML와 MAP의 차이는 뒤에 P(철수), P(영희), ... 과 같은 확률을 곱하느냐 곱하지 않느냐의 차이가 되는데, P(철수), P(영희), ... 와 같이 클래스 고유의 확률값을 prior 확률이라고 부른다 (만일 눈앞의 사람형상이 남자인지 여자인지를 구분하는 문제라고 생각해 보면 prior 확률이 어떤 의미를 갖는지 알 수 있음).

P(눈앞의사람)도 사실 계산이 가능한 상수값인데, 만일 가능한 사람이 철수, 영희, 까치라고 한다면 P(눈앞의사람) = P(눈앞의사람|철수)P(철수) + P(눈앞의사람|영희)P(영희) + P(눈앞의사람|까치)P(까치) 로 계산된다.

ML와 MAP 중 어느 것이 보다 정확한 방법이냐고 물으면 대답은 MAP이 보다 정확한 방법이다. 커튼에 비친 사람의 형상을 보고 그 사람이 누구인지 맞춘다고 했을 때, P(철수|눈앞의사람), P(영희|눈앞의사람), ... 가 가장 높은 사람을 선택하는 것이 원래의 문제를 있는 그대로 푸는 것이다. 그리고 ML로 문제를 푸는 것은 모든 prior 확률이 같다는 가정(P(철수)=P(영희)=...)하에 일종의 근사적인 해를 구하는 것이다. 하지만 MAP로 문제를 풀더라도 식에 의해서 likelihood 식으로 변환하여 계산하기 때문에 어느 경우나 결국은 likelihood의 계산이 필요하게 된다.

## Generative vs. Discriminative models

* Generative models specify a joint distribution over the labels and the data. With this you could **generate** new date(순서에 따라 다음에 올 확률이 가장 높은 X?)

P(X,Y) = P(Y)P(X|Y)

* Discriminative models specify the conditional distribution of the label y given the data x. These models focus on how to discriminate between the classes(input이 X일때, output y(예: pos, neg)이 될 확률이 가장 높은가?

P(Y|X)

## Generating

P(X|Y=+)
P(X|Y=-)

## Generative models

* With generative models(e.g. Naive Bayes), we ultimately also care about P(Y|X), but we get there by modeling more.

   P(Y=y|X=x) = P(Y=y)P(X=x|Y=y) / Sigma y P(Y=y)P(X=x|Y=y)

   P(Y=y|X=x): posterior

   P(Y=y): prior

   P(X=x|Y=y): likelihood

* Discriminative models focus on modeling P(Y|X), and only P(Y|X) directly.

## Generation

How many parameters do we have with a Naive Bayes model for binary sentiment classification with a vocabulary of 100,000 words?


## Discriminative model vs Generative model

* discriminative model

discriminative model이란 데이터 𝑋가 주어졌을 때 레이블 𝑌가 나타날 조건부확률 𝑝(𝑌|𝑋)를 직접적으로 반환하는 모델을 가리킵니다. 레이블 정보가 있어야 하기 때문에 지도학습(supervised learning) 범주에 속하며 𝑋의 레이블을 잘 구분하는 결정경계(decision boundary)를 학습하는 것이 목표가 됩니다. discriminative model은 generative model에 비해 가정이 단순하고, 학습데이터 양이 충분하다면 좋은 성능을 내는 것으로 알려져 있습니다. 선형회귀와 로지스틱회귀는 disciminative model의 대표적인 예시입니다.

* generative model

generative model이란 데이터 𝑋가 생성되는 과정을 두 개의 확률모형, 즉 𝑝(𝑌), 𝑝(𝑋|𝑌)으로 정의하고, 베이즈룰을 사용해 𝑝(𝑌|𝑋)를 간접적으로 도출하는 모델을 가리킵니다. generative model은 레이블 정보가 있어도 되고, 없어도 구축할 수 있습니다. 전자를 지도학습기반의 generative model이라고 하며 선형판별분석이 대표적인 사례입니다. 후자는 비지도학습 기반의 generative model이라고 하며 가우시안믹스처모델, 토픽모델링이 대표적인 사례입니다.

generative model은 discriminative model에 비해 가정이 많습니다. 그 가정이 실제 현상과 맞지 않는다면 generative model의 성능은 discriminative model보다 성능이 좋지 않을 수 있지만, 가정이 잘 구축되어 있다면 이상치에도 강건하고 학습데이터가 적은 상황에서도 좋은 예측 성능을 보일 수 있습니다. generative model은 범주의 분포(distribution)을 학습하는 것이 목표가 됩니다. 또한 generative model은 일반적인 베이지안 추론과 마찬가지로 학습데이터가 많을 수록 discriminative model과 비슷한 성능으로 수렴하는 경향이 있다고 합니다. 아울러 generative model은 𝑝(𝑋|𝑌)을 구축하기 때문에 이 모델을 활용해 𝑋를 샘플링할 수도 있습니다.


   





   

   



   



