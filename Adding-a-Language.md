Adding a language means writing its language-specific parts; the selection rules are
shared. Example: French (`fr`).

**Requirements**: a causal (GPT-style) model for the language on Hugging Face, and the
language in [`wordfreq`](https://github.com/rspeer/wordfreq).

## 1. Register the code

`src/maze_automate/params.py`:

```python
LANGUAGES = {"en": "English", "de": "German", "ar": "Arabic", "fr": "French"}
```

The pipeline then expects, by name: `maze_automate.scoring.french.FrenchScorer`,
`candidates.wordfreq_French_zipf_dict` and `candidates.get_thresholds_fr`.

## 2. Language model

`src/maze_automate/scoring/french.py`:

```python
from maze_automate.scoring.hf_scorer import HFCausalScorer


class FrenchScorer(HFCausalScorer):
    LANG_NAME = "French"                  # must equal the name in LANGUAGES
    DEFAULT_MODEL = "asi/gpt-fr-cased-small"
```

## 3. Candidates

In `src/maze_automate/candidates.py`, add a `wordfreq_French_zipf_dict` class (copy the
English one) with `LANG = "fr"` and `LEXICON_PATH = lexicon_path("fr")`, and a
`get_thresholds_fr` function (the English one usually works:
`get_thresholds_fr = get_thresholds_en`).

Add the language's letters in two places:
- `_SCRIPT_LETTERS` in `candidates.py` (vowels and consonants, for the word-shape
  check; `None` to skip it);
- `_SCRIPT_RE` in `selection.py` (letters a distractor may consist of).

## 4. POS

- **Input tagging**: add the language to `_get_nlp_model` in `selection.py` (Stanza
  for most languages).
- **Candidate lexicon**: build `lexicons/fr.json` with `tools/build_lexicon.py`, which
  needs a loader for a French norms source in `lexicons/norms.py`. Until there is
  one, set `LEXICON_PATH = None` on the class and `pos_match: 0` in the params file.

## 5. Config

Copy `config/params_en.txt` to `config/params_fr.txt`, set `language: "fr"` and
`hf_model_name`, and create `config/exclude_fr.txt` (it may start empty).

## 6. Check

Add French sentences to `STIMULI` in `tests/test_end_to_end.py`, run `uv run pytest -q`,
then run the pipeline on real sentences and read the report.
