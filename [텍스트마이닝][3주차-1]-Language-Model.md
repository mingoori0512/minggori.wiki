## Language Model

* vocabulary V is a finite set of discrete symbols(e.g. words, characters); V =|V|

* V+ is the infinite set of sequences of symbols from V; each sequence ends with STOP

* x is an element of V+

* P(w) = P(w1,...,wn)

   P("Call me Ishmael") = P(w1="call", w2="me", w3="Ishmael") X P(STOP)

* Language Models provide us with a way to quantify the likelihood of a sequence-i.e. plausible sentences(말이 되는지 안되는지)

* OCR(Optical Character Recognition), Machine translation(1. fidelity to source context(충실도) 2. fluency of the translation(얼마나 해당 나라 사람들과 비슷하게 유창하게), Query Auto Completion(검색어 자동 완성), Speech Recognition, Dialogue generation

## Information theoretic view(정보 이론의 관점)

## Language Model

* Language modeling is the task of estimating P(w)

* Why is this hard?

## Markov Assumption

현재 혹은 다음에 올 상태는 이전의 상태들에 의해 결정된다. 

이전의 몇 개를 볼 것인가?

1. bigram model(first-order markov): 하나를 보고 1개를 맞추는 것

2. trigram model(second-order markov): 2개를 보고 1개를 맞추는 것

## Generating

* What we learn in estimating language model is P(word|context), where context-at least here-is the previous n-1 words(for ngram of order n)

* We have one multinominal over the vocabulary(including STOP) for each context

(주사위 1~6은 독립적이지만, LM의 각 단어들은 독립적이지 않다고 보는 것임)

* As we sample, the words we generate form the new context we condition on(각 단어에 확률값을 부여하는 것 자체가 Language Model)


## Unigram Model

* 



