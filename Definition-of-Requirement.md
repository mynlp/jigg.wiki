# Requirement

@attr means attr is an attribute rather than a tag.

Tag and attribute names, e.g., `@form` and `@characterOffsetBegin` are determined by the following principle:
* Use the naming convention found in [Universal Dependencies](http://universaldependencies.org/format.html) if available (e.g., `@form`, `@lemma`, and `@deprel`).
* Otherwise, follow StanfordCoreNLP if available (e.g., `@characterOffsetBegin`).

Structure of Requirement:
* There are two types of requirements: generic requirements and language-specific requirements.
* Generic requirements provide the common interface across languages. Language-specific or tool-specific annotation can be handled by language-specific requirements. For example, Japanese POS tagger usually provides conjugation type for a verb token, which is handled using Japanese-specific POS requirement (JaPOS).

## Generic requirements (universal across languages)

#### Sentence
* Provide sentence boundaries.
* Assigned tags:
 * `<sentences>` in `<document>`
 * `<sentence id="*">` in `<sentences>`

#### Tokenize
* Segment a sentence into tokens.
* `<tokens>` are provided on `<sentence>`. Each `<tokens>` has several `<token>`.
* Each `<token>` has the following attributes:
 * `@id`, `@form`, `@characterOffsetBegin`, and `@characterOffsetEnd`
* Example:
 * `<token id="s0_0" form="The" characterOffsetBegin="0" characterOffsetEnd="3">`

#### POS
* Assign part-of-speech on each token.
* `@postag` is provided on a `<token>`.

#### Lemma
* Assign lemmatization on each token.
* `@lemma` is provided on a `<token>`.

#### Parse
* Constituent parse for a sentence.

#### Dependencies
* Dependency parse for a sentence.
* `<dependencies>` on `<sentence>` has several `<dependency>`.
* Each `<dependency>` has the following attributes:
 * `@head`, `@dependent`, and `@deprel`

#### NER
* Named entity recognition
* This may be language-specific?

## Language-specific requirements

### Japanese

#### TokenizeWithIPA
* A child Requirement of Tokenize, which guarantees the following attributes are given on each token.
 * postag1, postag2, postag3, inflectionType, inflectionForm, base, reading, pronounce

#### TokenizeWithJuman
* A child Requirement of Tokenize, which guarantees the following attributes are given on each token.
 * postag1, inflectionType, inflectionForm, base, reading, misc

#### Generic (universal across languages)

# Tags and attributes

|Name|Description|Note|Example
|----|-----------|----|------
|@form|Surface form of a token||the, 京都
|@postag|POS tag||DT, 名詞
|@postag1,@postag2,@postag3||Subcategories of POS tag|
|@conjType||@inflectionType in previous version
|@conjForm||
|@lemma||`lemma` in CoreNLP
|@reading|How to read a token (読み)||オショウガツ
|@pronounce|How to pronounce a token (発音)||オショーガツ
|@misc|Several information in jumandic|@semantic or @feature in previous version|"代表表記:京都/きょうと 地名:日本:府"