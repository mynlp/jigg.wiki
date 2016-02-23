## Requirement

### Sentence
* Provide sentence boundaries.
* Assigned tags:
 * `<sentences>` in `<document>`
 * `<sentence id="*">` in `<sentences>`

### Tokenize
* Segment a sentence into tokens, and provide a POS tag on each.
* Assigned tags:
 * `<token id="*" surf="*" pos="*">` in `<sentence>`,

### TokenizeWithIPA
* A child Requirement of Tokenize, which guarantees the following attributes are given on each token.
 * pos1, pos2, pos3, inflectionType, inflectionForm, base, reading, pronounce

### TokenizeWithJuman
* A child Requirement of Tokenize, which guarantees the following attributes are given on each token.
 * pos1, inflectionType, inflectionForm, base, reading, semantic

## Tags and attributes

@attr means attr is an attribute rather than a tag.

|Name|Description|Note|Example
|----|-----------|----|------
|@surf|Surface form of a token|Should be `word` following CoreNLP?|the, 京都
|@pos |POS tag||DT, 名詞
|@pos1,@pos2,@pos3||Subcategories of POS tag|
|@inflectionType||Should be changed to `conjType`?|
|@inflectionForm||
|@base||`lemma` in CoreNLP|
|@reading|How to read a token (読み)||オショウガツ
|@pronounce|How to pronounce a token (発音)||オショーガツ
|@semantic|Several information in jumandic|`feature` might be more appropriate|"代表表記:京都/きょうと 地名:日本:府"
