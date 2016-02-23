## Attributes for generic tags:

* token
 * @form = surface form (_the, 京都_)
 * @postag = POS tag (_DT, 名詞_)
 * @lemma = canonical or base (dictionary) form

* dependency = a dependency arc between two tokens
 * @head = id of a head element (usually token) in the sentence (`ROOT` for a sentence root token)
 * @dependent = id of a dependent element
 * @deprel = relation label

## Attributes for language-specific tags:

### Japanese

* token
 * @postag1
 * @postag2
 * @postag3
 * @conjType
 * @conjForm
 * @reading = How to read a token (読み): _オショウガツ_
 * @pronounce = How to pronounce a token (発音): _オショーガツ_
 * @misc = Several information in jumandic: "代表表記:京都/きょうと 地名:日本:府"
