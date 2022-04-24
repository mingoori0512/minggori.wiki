## Distribution(=vector): review

* Words that appear in similar contexts have similar representations(and similar meanings, by the distributional hypothesis)

## Parts of speech

* Parts of speech are categories of words defined distributionally by the morphological(형태학적) and syntactic(문법적) contexts a word appears in.

## Morphological distribution

* POS often defined by distributional properties; verbs=class of words that each combine with the same set of affixes(접사들)-'distributional'의 뜻 이해 안됨

   동사 or 명사의 원형 기준으로 분류

* 보충: The distributional hypothesis suggests that the more semantically similar two words are, the more distributionally similar they will be in turn, and thus the more that they will tend to occur in similar linguistic contexts.

* 보충: Computational analyses of child-directed speech have shown that distributional information—**information about how words pattern with one another in sentences**—could be a useful source of initial category information.

* We can look to the function of the affix(denoting(나타내다) past tense) to include irregular inflections(굴절, 내가 생각하기에는 '활용'): 불규칙형도 파악을 해야 함.

## Syntactic distribution

* Substitution test: if a word is replaced by another word, does the sentence remain grammatical?

* These can often be too strict; some contexts admit substitutability for some pairs but not others.

ex. both verbs but transitive vs intransitive / both nouns but common vs proper

~~~~~~~~

Open class

Nouns: People, places, things, actions-made-nouns("I like swimming"). Inflected for singular/plural

Verbs: Actions, processes. Inflected for tense, aspect, number, person

Adjectives: Properties, qualities. Usually modify nouns

Adverbs: Qualify the manner of verbs("She ran downhill extremely quickly yesterday")

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Closed class

Determiner: Mark the beginning of a noun phrase("a dog")

Pronouns: Refer to a noun phrase(he, she, it)

Prepositions: Indicate spatial/temporal relationships(on the table)

Conjunctions: Conjoin two phrases, clauses, sentences(and, or)


* OOV(out of vocabulary)? Guess Noun(word2vec은 할 수 없음, 단어가 등장->명사로 추측하면 그나마 맞출 확률이 올라감)

## POS tagging

: Labeling the tag that's correct for the context.

* 같은 벡터를 가지더라도, 다른 pos tag를 가질 수 있음

* "Classification": 여러가지 tagging 중 어떤 것에 해당되는지

## State of the art(SOTA): 해당 태스크의 가장 뛰어난 모델

* Baseline: Most frequent class = 92.34%

* Token accuracy: 97% (English news)

   * Optimistic: includes punctuation, words with only one tag(deterministic tagging)

   * Substantial drop across domains(e.g., train on news, test on literature)-domain적인 특성에 따라 달라짐

* Whole sentence accuracy: 55%

## Why is part of speech tagging useful? 언어 구조를 이해하는 데 더 도움이 됨

## POS indicative(척도) of syntax

## POS is indicative of pronunciation

음성 인식을 하는 경우 v, n으로 쓰였을 때 tone이 달라지는 경우가 있음

## Tagsets

dataset: 사람이 문장에 대해서 tagging한 것들이 있음

* Penn Treebank

* Universal Dependencies

* Twitter POS

## Verbs

VB: base form

VBD: past tense

VBG: present participle

VBP: present(non 3rd-sing)

VBZ: present(3rd-sing)

MD: modal verbs

## Nouns

NN: non-proper, singular or mass

NNS: non-proper, plural

NNP: proper, singular

NNPS: proper, plural


