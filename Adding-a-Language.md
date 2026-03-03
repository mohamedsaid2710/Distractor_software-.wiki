
This page walks through adding a new language to the Maze distractor pipeline. The process involves five files and one exclusion list.

## Prerequisites

- A **causal (autoregressive) language model** on Hugging Face — GPT-2 architecture or similar. Masked models (BERT, RoBERTa) will **not** work because the pipeline needs left-to-right surprisal scores.
- The language must be supported by the [`wordfreq`](https://github.com/rspeer/wordfreq) Python library (provides frequency dictionaries). Run `wordfreq.available_languages()` to check.
- (Optional) A [spaCy](https://spacy.io/models) model for your language, if you want POS-based proper-noun filtering (`exclude_propn_candidates`) or noun casing (`apply_postcase`).

## Step-by-Step

### 1. Model Adapter — `models/<lang>_code/model.py`

Create a directory `models/<lang>_code/` and add `model.py`. Copy any existing adapter (e.g., `models/english_code/model.py`) and change two things:

1. **Docstring** — update the language name.
2. **Default model ID** — set `hf_model_name` to your Hugging Face model:

```python
model_name_param = params.get("hf_model_name", "org/your-model-name")
```

The rest of the adapter (tokenizer loading, model loading, `do_model`, `get_surprisal`, etc.) is generic GPT-2 boilerplate and should not need changes.

### 2. Package Init — `models/<lang>_code/__init__.py`

Export your scorer class so `importlib` can find it:

```python
from .model import <Lang>Scorer

__all__ = ["<Lang>Scorer"]
```

### 3. Dictionary Class and Helpers — `wordfreq_distractor.py`

Add three items at the bottom of `wordfreq_distractor.py`:

#### 3a. Dictionary class

Subclass `wordfreq_dict` and follow the pattern of the existing Zipf dictionaries. Key decisions:

| Decision | What to set |
|----------|-------------|
| Language code | `self.lang = "<iso>"` (the two-letter code `wordfreq` uses) |
| Character regex | Only accept tokens that match your script (e.g., `r"^[a-zéèê]+$"` for French) |
| Vowel regex | Used to reject non-word-like strings (adapt to your script's vowels) |
| Minimum word length | Language-dependent; Arabic uses `2`, Latin-script languages use `3` |
| Casing | If the language has no casing distinction (like Arabic), `canonical_case` returns the token as-is and `get_titlecase_variant` returns `None`. If it has casing that needs post-processing (like German nouns), delegate to `apply_postcase`. |

Minimal skeleton:

```python
class wordfreq_<Lang>_zipf_dict(wordfreq_dict):
    """Zipf-based <Lang> dictionary built from the wordfreq library."""

    def __init__(self, params={}):
        self.lang = "<iso>"
        exclude = params.get("exclude_words", "exclude_<iso>.txt")
        include = params.get("include_words", None)
        min_word_len = int(params.get("min_word_len", 3))
        min_zipf = float(params.get("min_zipf", 3.0))

        # Load exclusions
        exclusions_lower = set()
        if exclude is not None:
            try:
                with open(exclude, "r", encoding="utf-8") as f:
                    for line in f:
                        w = line.strip()
                        if w and not w.startswith("#"):
                            exclusions_lower.add(w.lower())
            except Exception:
                exclusions_lower = set()

        # Build word pool from wordfreq
        freq_dict = wordfreq.get_frequency_dict("<iso>")
        self.words = []
        seen = set()
        for raw in freq_dict.keys():
            token = raw.lower()
            if token in seen or token in exclusions_lower:
                continue
            if not re.match(r"^[<your-char-class>]+$", token):
                continue
            if len(token) < min_word_len:
                continue
            z = wordfreq.zipf_frequency(token, "<iso>")
            if z < min_zipf:
                continue
            freq_val = z * math.log(10)
            self.words.append(distractor(token, freq_val))
            seen.add(token)

    def canonical_case(self, token):
        return token

    def get_titlecase_variant(self, token):
        return None
```

#### 3b. Frequency function

```python
def get_frequency_<iso>(word):
    """Returns <Lang> Zipf frequency converted to natural-log units."""
    return wordfreq.zipf_frequency(word, '<iso>') * math.log(10)
```

#### 3c. Threshold function

```python
def get_thresholds_<iso>(words):
    """<Lang> thresholds based on <Lang> frequency."""
    lengths = []
    freqs = []
    for word in words:
        stripped = utils.strip_punct(word)
        lengths.append(max(3, min(len(stripped), 15)))
        freqs.append(get_frequency_<iso>(stripped))
    min_length = min(lengths)
    max_length = max(lengths)
    min_freq = min(min(freqs), 11)
    max_freq = max(max(freqs), 3)
    return min_length, max_length, min_freq, max_freq
```

### 4. Params File — `params_<iso>.txt`

Create `params_<iso>.txt`. Copy an existing preset and adjust the wiring keys:

```txt
# required
min_delta: 10
min_abs: 24
num_to_test: 200

# wiring
dictionary_loc: "wordfreq_distractor"
dictionary_class: "wordfreq_<Lang>_zipf_dict"
threshold_loc: "wordfreq_distractor"
threshold_name: "get_thresholds_<iso>"
model_loc: "models.<lang>_code.model"
model_class: "<Lang>Scorer"
hf_model_name: "org/your-model-name"
device: "cuda"
language: "<iso>"

# selection mode
force_max_surprisal: True
absolute_threshold_only: False
match_surprisal: False
max_repeat: 2

# lexical quality
exclude_words: "exclude_<iso>.txt"
include_words: None
min_zipf: 3.0
lowercase_only: True
min_word_len: 3
exclude_propn_candidates: False

# form constraints
first_token_placeholder: True
enforce_length_match: True
apply_postcase: False
```

### 5. Exclude File — `exclude_<iso>.txt`

Create `exclude_<iso>.txt` with one word per line. Lines starting with `#` are comments.

Start with the obvious categories for your language:

- **Function words** — determiners, pronouns, prepositions, conjunctions, auxiliaries, modals, particles
- **Profanity / offensive words**
- **Common abbreviations** that pass the alphabetic filter
- **Proper names** that appear in the `wordfreq` dictionary

> **Quality tip:** For any language, the single most effective way to improve
> distractor quality is to manually review a few output runs, identify bad words
> that keep appearing, and add them to the language's exclude file. The exclude
> list is a living document — expand it as you spot problems. This applies to
> all languages, not just new ones: check `exclude_en.txt` (English),
> `exclude_de.txt` (German), and `exclude_ar.txt` (Arabic) for examples.

### 6. Sample Input and Smoke Test

Create a small `<lang>_sample.txt` with 3–5 sentences:

```
sample;1;Your example sentence here.
sample;2;Another example sentence.
```

Run:

```bash
python distract.py -i <lang>_sample.txt -o output_<lang>.txt -p params_<iso>.txt -f delim
python assess_output.py -i <lang>_sample.txt -o output_<lang>.txt -p params_<iso>.txt --min-delta 0 --strict
```

Check the output for:

- **Non-word noise** — if abbreviation-like tokens slip through, tighten the character regex or add them to the exclude file.
- **Function words as distractors** — add them to the exclude file.
- **Pool-size warnings** — if `Could not find enough distractors` appears frequently, lower `min_zipf` or reduce `num_to_test`.
- **Plausibility errors** — increase `early_position_boost` if early positions are weak.

## Checklist

- [ ] `models/<lang>_code/model.py` — scorer adapter class
- [ ] `models/<lang>_code/__init__.py` — exports scorer
- [ ] `wordfreq_distractor.py` — dictionary class + `get_frequency_<iso>` + `get_thresholds_<iso>`
- [ ] `params_<iso>.txt` — wiring and tuning parameters
- [ ] `exclude_<iso>.txt` — function words, profanity, noise
- [ ] `<lang>_sample.txt` — sample input for testing
- [ ] Smoke test passes: `distract.py` runs, `assess_output.py --strict` has zero errors

## Common Pitfalls

| Problem | Fix |
|---------|-----|
| Model is BERT/RoBERTa (masked LM) | Pipeline requires **autoregressive** (causal) models. Use a GPT-2-style model. |
| `wordfreq` has no dictionary for your language | Check `wordfreq.available_languages()`. If unsupported, you will need to supply a custom frequency source. |
| Too many junk distractors | Expand the exclude file. This is the fastest improvement lever. |
| German-like noun casing needed | Set `apply_postcase: True` in params and install the spaCy model for your language. |
| `Could not find enough distractors` everywhere | Lower `min_zipf`, lower `min_word_len`, or widen the character regex. |
