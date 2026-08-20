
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
| `output.py` | Writes `delim` and `ibex` outputs (one shared `ibex_line` formatter, JSON-escaped), plus the `<output>.report.csv` quality sidecar and its end-of-run summary. | Yes |
| `set_params.py` | Loads parameter files and validates required keys. | Yes |
| `limit_repeats.py` | Prevents over-reuse of distractor words across items, above `repeat_exempt_max_len` characters. | Yes |
| `utils.py` | Punctuation helpers (`strip_punct`, `copy_punct` — combining-mark aware, so Arabic harakat are not treated as punctuation), `ordered_unique` for hash-stable de-duplication, and `resolve_repo_path` so bare filenames from a params file resolve from any working directory. | Yes |
| `build_lexicon.py` | Builds the read-only POS lexicon artifact for one language (`--lang {en,de,ar}`, `--dry-run`). Generation never writes POS tags; this is the only thing that does. | Yes |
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
| `tests/` | 138 unit tests, none of which need model weights: frequency band and neighbourhood search, input delimiter and tokenization, German casing, the Farasa tag parser, Arabic diacritics, path resolution, repeat limits, the lexicon artifact, the report sidecar. Run with `uv run python -m pytest -q`. | Yes |
| `scripts/smoke_test.py` | Byte-compiles the whole tree (including `models/`) and checks that every params and sample file parses. | Yes |
| `scripts/smoke_test.sh` | Shell wrapper; prefers `.venv/bin/python`, honours `$PYTHON`. | Yes |
| `ibexify.py` | Converts an existing `delim` output file to Ibex format (`-i`, `-o`). | Optional |

## The POS Lexicon

POS tags are a **read-only input** to generation, held in a versioned artifact per
language and rebuilt only by an explicit command:

```bash
python build_lexicon.py --lang de            # --dry-run reports without writing
```

Each artifact carries a `_meta` stamp (tagger, tagger version, build date, word count)
so an output file can be traced to the lexicon that produced it.

This replaced a cache that generation wrote to itself — at the end of every run and
twice more mid-run — **append-only**, so a wrong tag could never be corrected and each
run's tagging fed the next run's candidate pools. Of 17 proper nouns that leaked into a
sample German run, 14 were recorded there as ADV/VERB/NUM/ADJ while the current tagger
calls every one of them PROPN.

`load_pos_lexicon()` prefers the artifact and falls back to the legacy cache when it is
absent, which keeps a machine with no taggers installed (cluster, Colab) working.
Deleting an artifact reverts to the legacy file, so a rebuild is always reversible.

The `scripts/maintenance_{en,de,ar}.py` scripts and the legacy `*_pos_cache.json` files
still exist but are no longer part of the run path; `build_lexicon.py` supersedes them.

## Data Files

| File | Role |
|---|---|
| `models/german_code/german_pos_lexicon.json` | German POS lexicon artifact (~35k tags, HanTa + a Stanza cross-check on proper nouns). |
| `models/english_code/english_pos_lexicon.json` | English POS lexicon artifact (~28k tags, spaCy). |
| `models/arabic_code/arabic_pos_lexicon.json` | Arabic POS lexicon artifact (~44k tags, Farasa). |
| `models/*_code/*_pos_cache.json` | Legacy caches. Fallback only, when no artifact is present. |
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
