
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
| `models/english_code/model.py` | Hugging Face English scorer adapter (`openai-community/gpt2-medium`). | Yes |
| `models/german_code/model.py` | Hugging Face German scorer adapter (`benjamin/gerpt2`). | Yes |
| `models/english_code/__init__.py` | Exports `EnglishScorer` for clean imports. | Yes |
| `models/german_code/__init__.py` | Package marker for `german_code`. | Yes |
| `models/arabic_code/model.py` | Hugging Face Arabic scorer adapter (`aubmindlab/aragpt2-medium`). | Yes |
| `models/arabic_code/__init__.py` | Package marker for `arabic_code`. | Yes |
| `models/__init__.py` | Package marker for `models/`. | Yes |

## Support / Utility Scripts

| File | Role | Keep? |
|---|---|---|
| `assess_output.py` | Language-agnostic post-generation checker. | Yes | 
| `final_validator.py` | Advanced audit tool for verifying linguistic categories in bulk. | Yes | 
| `download_model.py` | Downloads local model files needed by this repo. | Yes |
| `scripts/smoke_test.py` | Quick validation for parser/config/module wiring sanity checks. | Yes |
| `scripts/ibexify.py` | Converts existing `delim` output files to Ibex format. | Optional |
| `scripts/inspect_pos.py` | Database query tool to inspect linguistic tags for specific tokens. | Optional |
| `scripts/rerun_item.py` | Developer tool to rerun the generation for a single item ID. | Optional |
| `scripts/plot_*.py` | Visualization tools for frequency, length, and semantic distributions. | Optional |

## Pipeline Overview

End-to-end flow from CLI invocation through distractor generation to output.

```mermaid
flowchart TD
    CLI[distract.py\nparse CLI args -i -o -p -f] --> SP[set_params.py\nload and validate params\nrequired: min_delta  min_abs  num_to_test]
    SP --> RI[input.py  read_input\nparse CSV, tokenize, build Sentence_Set objects]
    RI --> BD[main.py\nbuild dictionary object\ndictionary_loc.dictionary_class]
    BD --> BM[main.py\nbuild model object\nmodel_loc.model_class]
    BM --> LOOP[Loop over each Sentence_Set]
    LOOP --> DM[do_model\nLM forward pass, store hidden states and probs]
    DM --> DS[do_surprisals\ncompute per-token surprisal for real words]
    DS --> ML[make_labels\ngroup tokens by label ID, run Stanza/spaCy POS if available]
    ML --> DD[do_distractors\nposition 0: placeholder x or real word\npositions 1-N: choose_distractor per label]
    DD --> CL[clean_up\nfree prob distributions and label objects]
    CL --> MORE{More Sentence_Sets?}
    MORE -- Yes --> LOOP
    MORE -- No --> FMT{outformat?}
    FMT -- delim --> SD[output.py  save_delim\nwrite semicolon-delimited CSV]
    FMT -- ibex --> SI[output.py  save_ibex\nwrite Ibex Maze JS tuples]
    SD --> DONE[Done]
    SI --> DONE
```

### Note On Repeated Distractors Within An Item Set

Within a single item ID, distractors are selected per label and then reused across all sentence variants in that set:

- Labels are built once per set in `Sentence_Set.make_labels`.
- Distractors are chosen once per label in `Sentence_Set.do_distractors`.
- The chosen distractor is copied to each sentence sharing that label.

This is why the 4 condition rows for the same item ID usually show the same distractor sequence.
