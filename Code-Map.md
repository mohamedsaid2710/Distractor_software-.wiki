
This page summarizes what each Python file does and whether it is core, optional, or removable.

## Core Pipeline Files

| File | Role | Keep? |
|---|---|---|
| `distract.py` | Main CLI entrypoint (`-i/-o/-p/-f`) and error handling. | Yes |
| `main.py` | Orchestrates the full generation pipeline end-to-end. | Yes |
| `input.py` | Reads and validates input rows, labels, and sentence tokenization. | Yes |
| `sentence_set.py` | Core distractor-selection logic, scoring loop integration, and casing normalization. | Yes |
| `wordfreq_distractor.py` | Dictionary backends and threshold helpers for EN/DE distractor candidates. | Yes |
| `output.py` | Writes `delim` and `ibex` outputs. | Yes |
| `set_params.py` | Loads parameter files and validates required keys. | Yes |
| `limit_repeats.py` | Prevents over-reuse of distractor words across items. | Yes |
| `utils.py` | Punctuation/case helper functions used by core logic. | Yes |
| `lang_model.py` | Interface/base class for model adapters. | Yes |
| `distractor.py` | Base classes used by dictionary implementations. | Yes |

## Model Adapter Files

| File | Role | Keep? |
|---|---|---|
| `models/english_code/model.py` | Hugging Face English scorer adapter (`openai-community/gpt2-medium`). | Yes |
| `models/german_code/model.py` | Hugging Face German scorer adapter (`dbmdz/german-gpt2`). | Yes |
| `models/english_code/__init__.py` | Exports `EnglishScorer` for clean imports. | Yes |
| `models/german_code/__init__.py` | Package marker for `german_code`. | Yes |
| `models/arabic_code/model.py` | Hugging Face Arabic scorer adapter (`aubmindlab/aragpt2-medium`). | Yes |
| `models/arabic_code/__init__.py` | Package marker for `arabic_code`. | Yes |
| `models/__init__.py` | Package marker for `models/`. | Yes |

## Support / Utility Scripts

| File | Role | Keep? |
|---|---|---|
| `assess_output.py` | Language-agnostic post-generation checker (works with English and German based on params model wiring). | Yes | 
| `scripts/smoke_test.py` | Quick validation for parser/config/module wiring sanity checks. | Yes |
| `download_model.py` | Downloads local model files needed by this repo. | Yes |
| `fix_output_casing.py` | Standalone post-processor for German noun/proper-noun casing. | Optional |
| `ibexify.py` | Converts existing `delim` output files to Ibex format. | Optional |
