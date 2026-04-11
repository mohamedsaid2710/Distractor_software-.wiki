# Language Integration Guide

Follow these steps to integrate a new language into the distractor pipeline. Every code block is refined to use the **Optimized Inheritance Architecture**.

## Prerequisites

| Requirement | How to check |
|---|---|
| A **causal (GPT-2 style)** model | Masked models (BERT, RoBERTa) will **not** work |
| Language in [`wordfreq`](https://github.com/rspeer/wordfreq) | `python -c "import wordfreq; print(list(wordfreq.available_languages()))"` |

---

## Step 1 — Model Adapter

Create the folder and files. Example for **French** (`fr`):

### `models/french_code/__init__.py`
```python
from .model import FrenchScorer
__all__ = ["FrenchScorer"]
```

### `models/french_code/model.py`
Copy `models/english_code/model.py` and change only these lines:
```python
class FrenchScorer(lang_model):
    # Set default HF ID if none provided in params
    model_name_param = params.get("hf_model_name", "asi/gpt-fr-cased-small")
```

---

## Step 2 — Standardized Dictionary Backend

Open `wordfreq_distractor.py`. Scroll to the bottom and paste this **Inheritance Implementation**. It inherits from the base class, ensuring access to **Optimized Candidate Retrieval** and **Secondary Fallback Logic**.

```python
# ---- French Support ----

class wordfreq_French_zipf_dict(wordfreq_dict):
    def __init__(self, params={}):
        super().__init__(params)
        self.lang = "fr"                 # ✏️ ISO code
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

## Step 3 — Parameters File

Create `params_fr.txt` **in the project root directory** (where `distract.py` is located). Ensure `dictionary_class` and `threshold_name` match your new code.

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

## Step 4 — Optional: Adding a Linguistic Cache

To enable **Automated Proper Noun Filtering** or **Grammatical Category Matching** for your new language:
1. Generate/Download a JSON file mapping `word -> UPOS_TAG`.
2. Save to `models/french_code/french_pos_cache.json`.
3. The software will auto-detect and use it if it follows the `wordfreq_English_zipf_dict` loading pattern.

---

## Step 5 — Verification

```bash
python distract.py -i french_sample.txt -o output_fr.txt -p params_fr.txt
```
