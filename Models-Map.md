## Language models (surprisal)

| Language | Model |
|---|---|
| English | `openai-community/gpt2-medium` |
| German | `benjamin/gerpt2` |
| Arabic | `aubmindlab/aragpt2-medium` |

A word's surprisal is summed over all its subword tokens, given the preceding words of
the sentence. Target and candidates are scored the same way, without punctuation.
Change the model with `hf_model_name`; it must be a causal (GPT-style) model.

## Part of speech

**Input sentences** are tagged in context: spaCy (`en_core_web_lg`) for English,
Stanza for German and Arabic.

**Candidates** get their POS from a lexicon shipped with the code
(`src/maze_automate/lexicons/<lang>.json`). It is built from published norms and records
each word's main part of speech and the share of its uses that reading accounts for:

| Language | Source | Terms of the lexicon file |
|---|---|---|
| English | SUBTLEX-US with PoS (Brysbaert et al., 2012) | no licence stated by the authors; non-commercial research use |
| German | dlexDB (Heister et al., 2011) | CC BY-SA 4.0 |
| Arabic | CAMeL Tools, calima-msa-r13 (Obeid et al., 2020) | GPL-2.0 |

Taggers are not used for candidates: on a single word without context they guess
(e.g. German *gut* as a noun). Words missing from the lexicon are not used when
`pos_match` ≥ 1. If a lexicon file is missing, the run asks before falling back to a
tagger (HanTa for German, spaCy for English); Arabic has no fallback.

The lexicon files are not covered by the code's MIT licence; see
`src/maze_automate/lexicons/LICENSE.md`. Each lexicon's `_meta` block records its source and build date. Rebuilding a lexicon
changes which candidates qualify, so note the lexicon version with your stimuli.
Rebuilding is only needed after changing the build; see `tools/build_lexicon.py` for
how to get the raw norms.

## Language-specific rules

Every language follows the same selection rules; these differences come from the
languages themselves.

**English**
- Demonyms and group names (*italian*, *soviet*) are marked as proper nouns, so
  `exclude_propn_candidates` removes them.
- Candidates are lowercase words (`lowercase_only`); known acronyms (*NASA*, *FBI*)
  count as proper nouns.

**German**
- Casing follows the distractor's own POS: nouns are capitalised, everything else is
  lowercase.
- wordfreq writes *ß* as *ss*; the lexicon restores the *ß* spelling (*weiß*, *Straße*)
  where the current spelling rules require it.

**Arabic**
- Words with an attached و, ف, ب, ك or ل (والكتاب, بالبيت) are never distractors;
  stems that merely begin with those letters (وزير) are kept.
- Common misspellings in wordfreq (wrong hamza, ه for ة, ي for ى) are excluded when
  the correct spelling is much more frequent.
- Diacritics (tashkeel) and tatweel are ignored when measuring, comparing and scoring a
  word; the sentence participants see keeps them.
- CAMeL follows the Arabic Treebank, where adverbial nouns such as بعد and قبل are
  nouns, while Stanza tags the input in UD style (بعد = ADP). Such words can fall on
  different sides of the noun/non-noun line.
- `exclude_propn_candidates` is `False` in `params_ar.txt`; set it to `True` to remove
  proper nouns.

## Semantic filter (optional)

With `semantic_filter: True`, fastText vectors (`cc.<lang>.300.bin`, ~7 GB per
language, in `~/.fasttext/`) reject candidates whose cosine similarity to the target
reaches `semantic_threshold`.
