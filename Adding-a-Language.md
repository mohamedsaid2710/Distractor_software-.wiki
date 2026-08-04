# Language Integration Guide

Follow these steps to integrate a new language into the distractor pipeline. Every code block is refined to use the **Optimized Inheritance Architecture**.

## Prerequisites

| Requirement | How to check |
|---|---|
| A **causal (GPT-2 style)** model | Masked models (BERT, RoBERTa) will **not** work |
| Language in [`wordfreq`](https://github.com/rspeer/wordfreq) | `uv run python -c "import wordfreq; print(list(wordfreq.available_languages()))"` |

---

## Step 1 — Model Adapter

Create the folder and files. Example for **French** (`fr`):

### `models/french_code/__init__.py`
```python
from .model import FrenchScorer
__all__ = ["FrenchScorer"]
```

### `models/french_code/model.py`
All scoring logic lives in the shared `models/hf_scorer.py` base class — a new
language adapter only declares its defaults:
```python
"""Hugging Face French causal-LM adapter for the Maze pipeline."""

from models.hf_scorer import HFCausalScorer


class FrenchScorer(HFCausalScorer):
    LANG_NAME = "French"
    DOWNLOAD_FLAG = "--french"
    DEFAULT_MODEL = "asi/gpt-fr-cased-small"


__all__ = ["FrenchScorer"]
```
Override a method (e.g. `get_surprisal_from_hidden`) only if your language needs
scoring behavior different from the shared multi-token summation — see
`models/german_code/model.py` for an example.

The three class attributes are all the base class needs:

| Attribute | Used for |
|---|---|
| `LANG_NAME` | Log and error messages ("Initializing French Scorer…"). |
| `DOWNLOAD_FLAG` | The `download_model.py` flag suggested in offline-load errors. Declaring it here does **not** create the flag — add the model to the `MODELS` dict and an `--french` argument in `download_model.py` if you want offline download to work. |
| `DEFAULT_MODEL` | Hugging Face model ID used when params omit `hf_model_name`. |

---

## Step 2 — Standardized Dictionary Backend

Open `wordfreq_distractor.py`. Scroll to the bottom and paste this **Inheritance Implementation**. It inherits from the base class, ensuring access to **Optimized Candidate Retrieval** and **Secondary Fallback Logic**.

```python
# ---- French Support ----

class wordfreq_French_zipf_dict(wordfreq_dict):
    def __init__(self, params={}):
        super().__init__(params)
        self.lang = "fr"                 
        min_zipf = float(params.get("min_zipf", 3.0))
        min_word_len = int(params.get("min_word_len", 3))

        # 1. Fetch source frequencies
        freq_dict = wordfreq.get_frequency_dict(self.lang)
        
        # 2. Filter & Build (Optimized)
        self.words = []
        seen = set()
        for token, freq in freq_dict.items():
            t_low = token.lower()
            if t_low in seen or len(t_low) < min_word_len:
                continue
            if not re.match(r"^[a-zàâçéèêëîïôûùüÿñæœ]+$", t_low): # ✏️ Language regex
                continue
            
            z = wordfreq.zipf_frequency(t_low, self.lang)
            if z >= min_zipf:
                # Store natural-log frequency for scoring
                self.words.append(distractor(t_low, z * math.log(10)))
                seen.add(t_low)

        # 3. Finalize
        self._build_length_index()

    def canonical_case(self, token):
        return token # French lowercase default

def get_thresholds_fr(words, params=None):
    """Standardized French windowing."""
    return get_thresholds_en(words, params) # Reuse English logic for length/freq windows
```

---

## Step 3 — Infrastructure Registration

For high-quality results (POS tagging, proper noun filtering, and language-specific casing), you **must** register your new language code in `sentence_set.py`.

### 1. Update `_detect_language(params)`
Add your language code so the software identifies it correctly:
```python
# sentence_set.py
def _detect_language(params):
    lang = (params.get('language', '') or '').strip().lower()
    if lang.startswith('fr'): return 'fr' # 👈 Add this
    # ... existing de/ar/en checks ...
```

### 2. Update `_get_nlp_model(lang, params)`
This enables the **Stanza/SpaCy** pipeline for your language:
```python
# sentence_set.py
def _get_nlp_model(lang='de', params=None):
    # ...
    if lang_lower.startswith('fr'): # 👈 Add this
        key = 'fr'
    # ...
    
    # If using Stanza (Standard for most new languages):
    if key in ('de', 'ar', 'fr'): # 👈 Add 'fr' here
        # ... logic to load stanza pipeline ...
```

---

## Step 4 — Parameters File

Create `params_fr.txt` **in the project root directory**. Ensure `dictionary_class` and `threshold_name` match your new code.

```txt
min_delta: 10
min_abs: 24
num_to_test: 200

# Wiring
dictionary_loc: "wordfreq_distractor"
dictionary_class: "wordfreq_French_zipf_dict"
threshold_loc: "wordfreq_distractor"
threshold_name: "get_thresholds_fr"
model_loc: "models.french_code.model"
model_class: "FrenchScorer"
language: "fr"

# Quality
max_repeat: 2
min_zipf: 3.0
exclude_propn_candidates: False
enforce_length_match: True
```

---

## Step 5 — Optional: High-Precision Casing

If your language has unique rules (like German noun capitalization), add a branch to `_normalize_distractor_token` in `sentence_set.py`:

```python
def _normalize_distractor_token(token, dict_obj, lang='de', ...):
    if lang == 'fr':
        # Add custom French casing logic here
        pass
```

---

## Step 6 — Exclude List

Create `exclude_fr.txt` in the project root and point `exclude_words` at it. It may
start empty, but it is the intended place for every bad distractor you find:

```txt
# one word per line, matched case-insensitively; # starts a comment
```

Generated distractors can contain offensive terms. The fix is always to add them
here, never to filter in code.

---

## Step 7 — Verification

Run the smoke test first — it byte-compiles your new module and parses your new
params file, catching wiring mistakes without loading a model:

```bash
bash scripts/smoke_test.sh
```

Add `params_fr.txt` and `french_sample.txt` to `PARAM_FILES` / `SAMPLE_FILES` in
`scripts/smoke_test.py` so CI covers them.

Then run the pipeline:
```bash
uv run python distract.py -i french_sample.txt -o output_fr.txt -p params_fr.txt
```

And assess the result:
```bash
uv run python assess_output.py -i french_sample.txt -o output_fr.txt -p params_fr.txt --min-delta 0 --strict
```
