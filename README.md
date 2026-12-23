# matcherator: spaCy pattern-matching libraries

**Currently experimental.** This code uses spaCy's pattern-matching facilities
to match lexical, grammatical, and rhetorical features in texts to facilitate
corpus linguistic analyses.

The ultimate goal is to provide a package with several rulesets for different
features.

## Basic use

### Installation

Clone the repository. Inside its root directory, run

```sh
pip install -e .
```

This should install all the dependencies you need as well; feel free to set up a
virtual environment first.

### Matching patterns in text

Match rules are defined in JSON format in `matcherator/rules/`. A feature
contains one or more subrules, each using spaCy's `Matcher`,
`DependencyMatcher`, or `PhraseMatcher`:

```json
"f_49_emphatics": {
  "description": "Emphatics",
  "examples": ["He did do it."],
  "subrules": {
    "matcher": {
      "type": "Matcher",
      "examples": ["The horse is so big."],
      "rules": [[{"LOWER": {"IN": ["so", "real"]}}, {"TAG": "JJ"}]]
    },
    "phrase": {
      "type": "PhraseMatcher",
      "rules": ["just", "really", "most", "more", "a lot", "for sure", "such a"]
    }
  }
}
```

Some rules require post-processing in Python, so we provide spaCy pipelines that
have the necessary code already loaded. For example, for Biber-style features:

```python
import spacy
import matcherator
import matcherator.biber

nlp = spacy.load("en_core_web_sm", disable=["ner"])
nlp.add_pipe("matcherator_biber")

doc = nlp("The quick brown fox jumps over the lazy dog.")
doc._.matcherator_biber # dictionary of all feature matches
```

Alternately, if you simply want counts of features for texts in a corpus data
frame, you can use the `matcherator.feature_df()` function:

```python
# suppose `corpus` is a pandas data frame with `doc_id` and `text` columns
matcherator.feature_df(corpus, nlp, normalize=True)
```

This returns a data frame with one row per document, giving all the feature
counts. Set the `n_process` to the number of processes you want to use to
automatically get spaCy's pipeline parallelization.

### Debugging and quick use

To quickly see how a sentence is tagged by the Biber matcher, you can use the
`match_biber.py` script:

```
$ python match_biber.py "The quick brown fox jumps over the lazy dog."
f_40_adj_attr: quick; brown; lazy
f_16_other_nouns: fox; dog
f_03_present_tense: jumps
f_39_prepositions: over
```

When you're developing new patterns, it may be helpful to see how spaCy tags a
sample sentence:

```
$ python show-tagging.py "Here's a sample sentence."
Text      Lemma     POS    TAG    DEP
--------  --------  -----  -----  --------
Here      here      ADV    RB     advmod
's        be        AUX    VBZ    ROOT
a         a         DET    DT     det
sample    sample    NOUN   NN     compound
sentence  sentence  NOUN   NN     nsubj
.         .         PUNCT  .      punct
```

Or to see its dependency parse in graphical form:

```
$ python display-dependencies.py "Here's a sample sentence."
/Users/alex/miniconda3/lib/python3.12/site-packages/spacy/util.py:1893: UserWarning: [W124] 0.0.0.0:5000 is already in use, using the nearest available port 5001 as an alternative.
  warnings.warn(Warnings.W124.format(host=host, port=start, serve_port=port))

Using the 'dep' visualizer
Serving on http://0.0.0.0:5001 ...
```

Open your web browser to `http://127.0.0.1:5001` (or whatever port number is
shown) to see a dependency graph.

## Rule sets

### pseudobiber

Rules like Biber's. Based on
[pseudobibeR](https://cran.r-project.org/package=pseudobibeR) and
[pybiber](https://browndw.github.io/pybiber/), but with significant reference to
Biber's Appendix II of *Variation across speech and writing* (Cambridge
University Press). Some examples and test cases also based on
[MFTE](https://github.com/mshakirDr/MFTE) when definitions coincide.

Audit notes, comparing to pybiber/pseudobibeR:

- pybiber normalizes curly quotes to straight quotes, curly apostrophes to
  straight ones, and en/em-dashes to hyphens. This can sometimes change spaCy's
  dependency parsing.
- `f_01_past_tense` through `f_11_indefinite_pronouns`: match well, rules are
  simple.
- `f_12_proverb_do`: doesn't match pybiber due to [pybiber issue
  #8](https://github.com/browndw/pybiber/issues/8)
- `f_13_wh_question`: pseudobibeR/pybiber don't allow the WH-word to be a
  determiner; not sure why, but this excludes WH-questions like "What factors
  influence the choice of instruments?"
- `f_14_nominalizations`: We expanded coverage to include *-ance* and *-ence*
  suffixes (performance, importance), *-sion* (emission, decision), words like
  *arrival*, and more exclusions.
- `f_15_gerunds`: Uses a different approach to pybiber to allow both VBG and
  nouns with *-ing* endings.
- `f_16_other_nouns`: pseudobibeR and pybiber filter out tokens containing "-",
  but I don't know why; should I replicate this?
- `f_17_agentless_passives` and `f_18_by_passives`: Good. In a parallel
  construction ("This was done by Steve rather than by Sharon"), the
  `DependencyMatcher` will count two by-passives, not one.
- `f_19_be_main_verb`: we try to replicate pybiber with `strict_be_main_verb =
  False`.
- `f_20_existential_there`: good
- `f_21_that_verb_comp`, `f_22_that_adj_comp`: We incorrectly match some clauses
  do to spaCy's tagging; pybiber incorrectly matches some because it is looking
  at a word sequence and not the dependency structure.
- `f_23_wh_clause`: Replaces Biber's heuristic rule with a dependency-based
  rule. TODO Also, Biber only looks for WH clauses with public, private, or
  suasive verbs, because "other WH clauses could not be identified reliably by
  automatic analysis". Should we replicate this restriction?
- `f_24_infinitives`: good
- For `f_25_present_participle` and `f_26_past_participle`, pseudobibeR requires
  the verb to start the sentence. But is that necessary? Consider "Joe ran out
  the door, stuffing his mouth with cookies." Is it instead sufficient just to
  get VBG/VBNs with advcl or ccomp relation?
  - It at least has to start the clause; see `f_26_past_participle` for
    counterexample when it doesn't start the sentence or clause.
- `f_27_past_participle_whiz` and `f_28_present_participle_whiz`: pybiber relies
  on the verb being immediately after the noun, but `DependencyMatcher` allows
  more complex construction (see examples).
- `f_27_past_participle_whiz`, `f_28_present_participle_whiz`, `f_29_that_subj`,
  `f_30_that_obj`: pybiber only looks for nouns, not proper nouns, so we detect
  additional cases.
- `f_31_wh_subj` and `f_32_wh_obj`: We detect cases like "Our sense of agency
  reflects what our cognitive systems believe about our control, *which* may
  diverge from objective reality." Here *which* is the subject of *diverge*. I'm
  not sure if this matches Biber's intent, but pybiber doesn't detect it.
- `f_33_pied_piping`: TODO Two examples that pybiber finds and we don't, and I'm
  not sure who's right:
  - "The contact angle at the three-phase line increases monotonically with
    applied pressure until reaching the critical advancing angle θa, at which
    point the energetic barrier to meniscus motion is overcome and the interface
    begins to advance."
  - "Brewin, Gregory, Lipton, and Burgess (2010) found that individuals with
    post-traumatic stress disorder, many of whom reported significant childhood
    adversity, exhibited elevated levels of OGM."
- `f_33_pied_piping`: pybiber and pseudobiber only look for the forms "in who",
  "in whom", "in whose", and "in which"; and not, for instance, "on which" or
  "to which", though those can be pied piping too.
- `f_34_sentence_relatives`: Completely rewritten rule. Instead of Biber's ",
  which" heuristic, which has many false positives where "which" is merely
  modifying the subject of a sentence, we detect many more cases.
- `f_35_because`: pseudobibeR and pybiber forbid following "of". Necessary? Need
  test cases/examples. Their rules look just at word occurrence, but ours uses
  DependencyMatcher and explicitly looks for adverbial clauses.
- `f_36_though`, `f_37_if`, `f_38_other_adv_sub`: again, our rules are better.
  Particularly for `f_38_other_adv_sub`, since it allows many other
  subordinators, pybiber finds lots of cases that are not adverbial clauses.
- `f_39_prepositions`: good
- `f_40_adj_attr` and `f_41_adj_pred`: pybiber uses word order to distinguish
  attributive and predicative adjectives; we use spaCy's dependency parse.
- `f_42_adverbs`: pybiber does not count RBS (adverb, superlative); we do
- `f_43_type_token` and `f_44_mean_word_length`: Implemented, but slightly
  differently. Mean word length skips digits and URLs. Type-token ratio defaults
  to ordinary TTR with no token limit, but is configurable to any statistic and
  on a fixed number of tokens (such as the first 100 tokens).
- `f_45_conjuncts`: We match pybiber fine, but I suspect there's a better
  DependencyMatcher rule we could use.
- `f_46_downtoners` through `f_59_contractions`: good
- `f_60_that_deletion`: good, though our approach is fancier than pybiber's
- `f_61_stranded_preposition`: Good, though I don't understand why pybiber
  doesn't get tripped up by hyphens
- `f_62_split_infinitive` and `f_63_split_auxiliary`: We use a DependencyMatcher
  rule that allows more complex split structures than pybiber (or Biber's book),
  which only allows adverbs in the split. We allow any intervening structure,
  such as the split infinitive "to boldly and rapidly go".
- `f_64_phrasal_coordination` and `f_65_clausal_coordination`: good, modulo
  spaCy tagging differences
- `f_66_neg_synthetic` and `f_66_neg_analytic`: good


### LLM patterns

Stylistic features reported to be common among LLMs, so that they can be
automatically detected and quantified. Does not replicate pseudobiber features
that mark AI writing---only includes features not counted by pseudobiber.

Sources for reported style features and examples:

- Wikipedia's [Signs of AI
  writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide
- [tropes.fyi](https://tropes.fyi/)
- sneak's [LLM Prose
  Tells](https://git.eeqj.de/sneak/prompts/src/branch/main/prompts/LLM_PROSE_TELLS.md)

TODO count postnominal and prenominal modification of nouns

## Development

Unit tests work with pytest. Test data is defined in the same rule files, by
`examples` and `counterexamples` files for each rule: the rule must match the
`examples` and must not match the `counterexamples`. Examples on a feature are
checked against the feature's final matches, after any post-processing.
Examples on a subrule are checked against that subrule's own matches, before
post-processing.

`test/test_ruleset.py` uses these to test the matcherator matching engine and
rule definitions.

`test/test_pybiber.py` uses these examples to test pybiber. Many of these tests
are expected to fail, since pybiber's rules are not as flexible, or sometimes
are defined slightly differently.
