# Code Map

This page explains what each Python file in the repository does and whether it is core, optional, or removable.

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
| `models/__init__.py` | Package marker for `models/`. | Yes |

## Support / Utility Scripts

| File | Role | Keep? |
|---|---|---|
| `download_model.py` | Downloads local model files needed by this repo. | Yes |
| `fix_output_casing.py` | Standalone post-processor for German noun/proper-noun casing. | Optional |
| `ibexify.py` | Converts existing `delim` output files to Ibex format. | Optional |

## Cleanup Applied

- Removed `set_up.py`.
- Reason: legacy setup path superseded by `download_model.py`; not used by current docs or pipeline.

- Removed tracked `output.txt`.
- Reason: generated output artifact; should not be versioned.

- Updated `.gitignore` to ignore generated text outputs (`output*.txt`, `test_output*.txt`).

## Maintenance Rule of Thumb

Keep files that are directly imported by `distract.py -> main.py` pipeline or by active model modules.
Remove files only when they are both unreferenced and replaced by a documented workflow.
