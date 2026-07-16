
This page summarizes what each Python file does and whether it is core, optional, or removable.

## Core Pipeline Files

| File | Role | Keep? |
|---|---|---|
| `distract.py` | Main CLI entrypoint (`-i/-o/-p/-f`) and error handling. | Yes |
| `main.py` | Orchestrates the full pipeline; manages the high-speed batch loops. | Yes |
| `input.py` | Reads and validates input rows, labels, and sentence tokenization. | Yes |
| `sentence_set.py` | Core distractor-selection logic, scoring loop integration, and casing normalization. | Yes |
| `wordfreq_distractor.py` | Dictionary backends; manages linguistic database lookups and manual overrides. | Yes |
| `semantic_filter.py` | fastText vector similarity engine for semantic dissimilarity checks. | Yes |
| `output.py` | Writes `delim` and `ibex` outputs. | Yes |
| `set_params.py` | Loads parameter files and validates required keys. | Yes |
| `limit_repeats.py` | Prevents over-reuse of distractor words across items. | Yes |
| `utils.py` | Punctuation/case helpers; manages absolute path resolution for models/caches. | Yes |
| `lang_model.py` | Interface/base class for model adapters. | Yes |
| `distractor.py` | Base classes used by dictionary implementations. | Yes |

## Model Adapter Files

| File | Role | Keep? |
|---|---|---|
| `models/hf_scorer.py` | `HFCausalScorer` — ALL shared Hugging Face scoring logic (loading, surprisal, batch scoring). The language adapters below are thin subclasses of it. | Yes |
| `models/english_code/model.py` | English adapter: defaults only (`openai-community/gpt2-medium`). | Yes |
| `models/german_code/model.py` | German adapter: gerpt2 defaults, `HF_TOKEN` support, legacy `batch_size` key, and a German-specific first-subtoken `get_surprisal_from_hidden`. | Yes |
| `models/arabic_code/model.py` | Arabic adapter: defaults only (`aubmindlab/aragpt2-medium`). | Yes |
| `models/english_code/__init__.py` | Exports `EnglishScorer` for clean imports. | Yes |
| `models/german_code/__init__.py` | Exports `GermanScorer`. | Yes |
| `models/arabic_code/__init__.py` | Exports `ArabicScorer`. | Yes |
| `models/__init__.py` | Package marker for `models/`. | Yes |

## Support / Utility Scripts

| File | Role | Keep? |
|---|---|---|
| `assess_output.py` | Language-agnostic post-generation checker. | Yes | 
| `download_model.py` | Downloads local model files needed by this repo. | Yes |
| `scripts/smoke_test.py` | Quick validation for parser/config/module wiring sanity checks. | Yes |
| `scripts/smoke_test.sh` | Shell wrapper for quick smoke validation. | Optional |
| `ibexify.py` | Converts existing `delim` output files to Ibex format. | Optional |

## Pipeline Overview

End-to-end flow from CLI invocation through distractor generation to output.

```mermaid
flowchart TD
    CLI["distract.py\nparse CLI args -i -o -p -f"] --> SP["set_params.py\nload and validate params\nrequired: min_delta  min_abs  num_to_test"]
    SP --> RI["input.py  read_input\nparse CSV, tokenize, build Sentence_Set objects"]
    RI --> BD["main.py\nbuild dictionary object\ndictionary_loc.dictionary_class"]
    BD --> BM["main.py\nbuild model object\nmodel_loc.model_class"]
    BM --> LOOP["Loop over each Sentence_Set"]
    LOOP --> DM["do_model\nLM forward pass, store hidden states and probs"]
    DM --> DS["do_surprisal\ncompute per-token surprisal for real words"]
    DS --> ML["make_labels\ngroup tokens by label ID, run Stanza/spaCy POS if available"]
    ML --> DD["do_distractors\nposition 0: placeholder x or real word\npositions 1-N: choose_distractor per label"]
    DD --> SAVE["output.py  append_results\nincremental save of this item\n(delim CSV row or Ibex JS tuple)"]
    SAVE --> CL["clean_up\nfree prob distributions and label objects"]
    CL --> MORE{More Sentence_Sets?}
    MORE -- Yes --> LOOP
    MORE -- No --> DONE[Done\noutput was written incrementally,\nso a crash loses at most one item]
```

### Note On Repeated Distractors Within An Item Set

Within a single item ID, distractors are selected per label and then reused across all sentence variants in that set:

- Labels are built once per set in `Sentence_Set.make_labels`.
- Distractors are chosen once per label in `Sentence_Set.do_distractors`.
- The chosen distractor is copied to each sentence sharing that label.

This is why the 4 condition rows for the same item ID usually show the same distractor sequence.
