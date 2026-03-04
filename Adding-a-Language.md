
# Adding a Language

Five files, one exclusion list. Follow the steps below — every code block is copy-paste ready. Lines marked **✏️** are the only things you need to change.

## Prerequisites

| Requirement | How to check |
|---|---|
| A **causal (GPT-2 style)** model on Hugging Face | Masked models (BERT, RoBERTa) will **not** work |
| Language supported by [`wordfreq`](https://github.com/rspeer/wordfreq) | `python -c "import wordfreq; print(list(wordfreq.available_languages()))"` |

---

## Step 1 — Model adapter

Create the folder and two files. Example below uses **French** (`fr`) — replace with your language.

### `models/french_code/__init__.py`

```python
from .model import FrenchScorer        # ✏️ Change class name

__all__ = ["FrenchScorer"]             # ✏️ Change class name
```

### `models/french_code/model.py`

Copy any existing adapter (e.g., `models/english_code/model.py`) **as-is**, then change only these 3 lines:

```python
# Line 1 — docstring
"""Hugging Face French causal-LM adapter for the Maze pipeline."""  # ✏️ Change language name

# Line 16 — class name
class FrenchScorer(lang_model):                                      # ✏️ Change class name

# Line 21 — default Hugging Face model
model_name_param = params.get("hf_model_name", "asi/gpt-fr-cased-small")  # ✏️ Change model ID
```

Everything else in the file is generic boilerplate — **do not change it**.

---

## Step 2 — Dictionary, frequency & thresholds

Open `wordfreq_distractor.py` and **paste** the following block at the bottom of the file (before any `if __name__` block, or just at the very end).

Change only the lines marked **✏️**:

```python
# ---- French support ----                                    # ✏️ Change language name

class wordfreq_French_zipf_dict(wordfreq_dict):               # ✏️ Change class name
    """Zipf-based French dictionary."""                        # ✏️ Change language name

    def __init__(self, params={}):
        self.lang = "fr"                                       # ✏️ ISO code
        exclude = params.get("exclude_words", "exclude_fr.txt")# ✏️ Exclude filename
        include = params.get("include_words", None)
        min_word_len = int(params.get("min_word_len", 3))      # ✏️ Min word length (use 2 for Arabic-script languages)
        min_zipf = float(params.get("min_zipf", 3.0))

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

        include_words = None
        if include is not None and os.path.exists(include):
            try:
                with open(include, "r", encoding="utf-8") as f:
                    include_words = [line.strip() for line in f if line.strip()]
            except Exception:
                include_words = None

        freq_dict = wordfreq.get_frequency_dict("fr")          # ✏️ ISO code
        source_words = include_words if include_words is not None else freq_dict.keys()

        self.words = []
        seen = set()
        for raw in source_words:
            token = raw.lower()
            if token in seen or token in exclusions_lower:
                continue
            if not re.match(r"^[a-zàâçéèêëîïôûùüÿñæœ]+$", token):  # ✏️ Allowed characters for your language
                continue
            if len(token) < min_word_len:
                continue
            if not re.search(r"[aeiouyàâéèêëîïôûùü]", token):      # ✏️ Vowels in your language
                continue
            try:
                z = wordfreq.zipf_frequency(token, "fr")       # ✏️ ISO code
            except Exception:
                continue
            if z < min_zipf:
                continue
            freq_val = z * math.log(10)
            self.words.append(distractor(token, freq_val))
            seen.add(token)

        self.case_map = {}

    def canonical_case(self, token):
        return token

    def get_titlecase_variant(self, token):
        return None


def get_frequency_fr(word):                                    # ✏️ Function name suffix
    """Returns French Zipf frequency in natural-log units."""  # ✏️ Change language name
    return wordfreq.zipf_frequency(word, 'fr') * math.log(10) # ✏️ ISO code


def get_thresholds_fr(words):                                  # ✏️ Function name suffix
    """French thresholds."""                                    # ✏️ Change language name
    lengths = []
    freqs = []
    for word in words:
        stripped = utils.strip_punct(word)
        lengths.append(max(3, min(len(stripped), 15)))
        freqs.append(get_frequency_fr(stripped))               # ✏️ Must match function name above
    min_length = min(lengths)
    max_length = max(lengths)
    min_freq = min(min(freqs), 11)
    max_freq = max(max(freqs), 3)
    return min_length, max_length, min_freq, max_freq
```

---

## Step 3 — Params file

Create `params_fr.txt` in the project root. Copy-paste, change the **✏️** lines:

```
min_delta: 10
min_abs: 24
num_to_test: 200

dictionary_loc: "wordfreq_distractor"
dictionary_class: "wordfreq_French_zipf_dict"            # ✏️ Must match class name from Step 2
threshold_loc: "wordfreq_distractor"
threshold_name: "get_thresholds_fr"                      # ✏️ Must match function name from Step 2
model_loc: "models.french_code.model"                    # ✏️ Must match folder name from Step 1
model_class: "FrenchScorer"                              # ✏️ Must match class name from Step 1
hf_model_name: "asi/gpt-fr-cased-small"                  # ✏️ Hugging Face model ID
language: "fr"                                           # ✏️ ISO code
exclude_words: "exclude_fr.txt"                          # ✏️ Exclude filename

max_repeat: 2
min_zipf: 3.0
min_word_len: 3
lowercase_only: True
force_max_surprisal: True
absolute_threshold_only: False
match_surprisal: False
exclude_propn_candidates: False
enforce_length_match: True
first_token_placeholder: True
apply_postcase: False
```

---

## Step 4 — Exclude file

Create `exclude_fr.txt` (one word per line, `#` for comments). Start with:

- Function words (determiners, pronouns, prepositions, conjunctions)
- Profanity
- Common abbreviations
- Proper names in the `wordfreq` dictionary

> **Tip:** Run it once, review the output, and add any bad distractors to the exclude file. Repeat. This is the fastest way to improve quality.

---

## Step 5 — Test

Create `french_sample.txt`:

```
sample;1;Le chat est sur le tapis.
sample;2;Elle a mangé une pomme rouge.
```

Run:

```bash
python distract.py -i french_sample.txt -o output_fr.txt -p params_fr.txt -f delim
```

---

## Summary — what to change

| Step | File | What to change |
|---|---|---|
| 1 | `models/XX_code/__init__.py` | Class name |
| 1 | `models/XX_code/model.py` | Docstring, class name, default HF model |
| 2 | `wordfreq_distractor.py` | Class name, ISO code, character regex, vowel regex |
| 3 | `params_XX.txt` | All wiring keys (class names, function names, model ID, ISO code) |
| 4 | `exclude_XX.txt` | Language-specific function words and junk |

## Common Pitfalls

| Problem | Fix |
|---|---|
| Model is BERT/RoBERTa (masked LM) | Use a **causal** (GPT-2 style) model |
| `wordfreq` has no dictionary for your language | Check `wordfreq.available_languages()` |
| Too many junk distractors | Expand the exclude file |
| `Could not find enough distractors` | Lower `min_zipf` or `min_word_len` |
