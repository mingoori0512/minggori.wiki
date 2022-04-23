## Distributed representation

* Vector representation that encodes information about the distribution of contexts a word appears in

* Words that appear in similar contexts have similar representations(and similar meanings, by the distributional hypothesis)

보충)

분산 표현은 원-핫 벡터의 문제점인 고차원과 내적 값이 항상 '0'인 부분을 해결하기 위한 방법이다.

먼저, sparse vector의 요소 값은 0 또는 1인 이진값을 가지며, dense vector의 요소값은 연속형의 실수 값을 가진다. 

즉, 분산 표현은 sparse한 벡터를 dense한 벡터로 변환하여 표현하는 것이다.

## Word embeddings

* Pre-trained word embeddings great for words that appear frequently in data

* Unseen words are treated as **UNKs** and assigned zero or random vectors; everything **unseen is assigned the same representation**.

## Shared structure

Even in languages like English that are not agglutinative(교착어는 고립어와 굴절어의 중간적 성격을 띠는 것으로 어근과 접사에 의해 단어의 기능이 결정되는 언어의 형태이다. ) and aren't highly inflected(굴절), words share important structure.

Even if we never see the word "unfriendly" in our data, we should be able to reason about is as: un + friend + ly

## Subword models 

* Rather than learning a single representation for each word type w, learn representations z for the set of ngrams that comprise it

문장의 단위인 ngram으로 나누어 학습

* The word itself is included among the ngrams(no matter its length).

* A word representation is the sum of those ngrams

## FastTest

e(*) = embedding for *

## How do we use word embeddings for document classification?

sum, average, weighted sum, max

## Attention(주목도)

어떤 단어가 중요한지 판단해서 weight를 주는 것

* Let's incorporate(통합, 합병시키다) structure(and parameters) into a network that captures which elements in the input we should be attending to(and which we can ignore).

어떤 input x가 더 중요하다고 판단할지 weight를 주는 것

* Define v to be a vector to be learned; think of it as an "important word" vector. The dot product here measures how similar each input vector is to that "important word" vector

* convert r into a vector 