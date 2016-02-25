## Attributes for generic tags:

* token
 * @form = surface form (_the, 京都_)
 * @pos = POS tag (_DT, 名詞_)
 * @lemma = canonical or base (dictionary) form

* dependency = a dependency arc between two tokens
 * @head = id of a head element (usually token) in the sentence (`ROOT` for a sentence root token)
 * @dependent = id of a dependent element
 * @deprel = relation label

* span (?) = A span of in constituent tree (draft)
 * @type = "preterminal" or "nonterminal" (or "empty")? (distinguish the meaning of child id)
 * @symbol = nonterminal or terminal symbol of the span
 * @child = sequence of ids of children (from left to right) (id of the token if @type="preterminal"?)

## Attributes for language-specific tags:

### Japanese

* token
 * @pos1
 * @pos2
 * @pos3
 * @cType
 * @cForm
 * @yomi = How to read a token (読み): _オショウガツ_
 * @pron = How to pronounce a token (発音): _オショーガツ_
 * @misc = Several information in jumandic: "代表表記:京都/きょうと 地名:日本:府"
