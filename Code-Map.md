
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
| `download_model.py` | Downloads the three GPT-2 models into `models/` for offline use (`--english`, `--german`, `--arabic`, `--all`). | Yes |
| `scripts/smoke_test.py` | The only test CI runs: byte-compiles the whole tree (including `models/`) and checks that every params and sample file parses. | Yes |
| `scripts/smoke_test.sh` | Shell wrapper; prefers `.venv/bin/python`, honours `$PYTHON`. | Yes |
| `ibexify.py` | Converts an existing `delim` output file to Ibex format (`-i`, `-o`). | Optional |

## POS Cache Maintenance Scripts

The POS caches are the persisted "absolute truth" for tagged words. These scripts
re-verify them against the taggers and rewrite them in place.

| File | Role | Keep? |
|---|---|---|
| `scripts/maintenance_de.py` | Re-verifies every entry in `german_pos_cache_v2.json` against HanTa. Unresolvable words are written back as `X` (a rejection marker), not deleted. | Yes |
| `scripts/maintenance_en.py` | Same for `english_pos_cache.json` via spaCy `en_core_web_lg`. | Yes |
| `scripts/maintenance_ar.py` | Same for `arabic_pos_cache.json` via Farasa. | Yes |

## Data Files

| File | Role |
|---|---|
| `models/german_code/german_pos_cache_v2.json` | ~35k verified German POS tags. Tracked in git since v1.0.1. |
| `models/english_code/english_pos_cache.json` | Pre-tagged English vocabulary. |
| `models/arabic_code/arabic_pos_cache.json` | Pre-tagged Arabic vocabulary. |
| `exclude_en.txt`, `exclude_de.txt`, `exclude_ar.txt` | Per-language banned-word lists. Expanding these is the intended fix for bad distractors. |
| `pos_overrides.txt` | Optional manual POS overrides. **Not shipped** — create it if you need it. |
| `params_en.txt`, `params_de.txt`, `params_ar.txt` | Per-language configuration; this is what wires a language together. |

## Plotting / Analysis Helpers

| File | Role | Keep? |
|---|---|---|
| `scripts/plot_frequency_scatter.py` | Target vs. distractor Zipf frequency scatter. | Optional |
| `scripts/plot_length_scatter.py` | Target vs. distractor length scatter. | Optional |
| `scripts/plot_semantic_histogram.py` | Distribution of target–distractor cosine similarities. | Optional |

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
    DM --> DS["do_surprisals\ncompute per-token surprisal for real words"]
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
