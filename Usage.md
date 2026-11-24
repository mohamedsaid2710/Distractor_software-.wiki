## 1. Install

```bash
uv sync
```

This installs everything for all three languages. PyTorch comes from the CUDA 11.8
index, which has wheels for **x86-64 Linux and Windows only**; on a Mac install
PyTorch for your platform first. The CUDA build also runs without a GPU.

## 2. Download the models (optional)

Models download on the first run. To fetch them beforehand (before a Colab or cluster
job), give the params file you will use; only what it needs is downloaded:

```bash
uv run python tools/download_models.py -p config/params_de.txt --dry-run   # list with sizes
uv run python tools/download_models.py -p config/params_de.txt             # download
```

That is the language model, Stanza (German, Arabic) and, if `semantic_filter: True`,
the fastText vectors (~7 GB per language, into `~/.fasttext/`).

## 3. Run

```bash
uv run python run_pipeline.py -i input.txt -o output.txt -p config/params_en.txt
```

| Option | Meaning |
|---|---|
| `-i` | input file (required) |
| `-o` | output file (required) |
| `-p` | params file; it sets the language (required) |
| `-f` | `delim` (default) or `ibex` |
| `--allow-tagger-fallback` | if a POS lexicon is missing, continue with the tagger without asking |

The run stops with a labelled error (`ERROR [params file]: ...`) when a setting, the
input, a model or the lexicon is wrong. If single items fail, the others are still
written and the run exits with code 5, listing the missing item ids.

## 4. Input

One sentence per line, semicolon-separated:

```
tag;item_id;sentence[;labels]
```

```
exp_a;1;The lawyer who called the judge left early.
exp_b;1;The lawyer who the judge called left early.
```

- **tag**: condition; becomes column 1 of the PCIbex item.
- **item_id**: rows with the same id share their distractors, so the conditions of
  an item show the same distractor sequence.
- **labels** (optional): one number per word. Within an item, a distractor is chosen
  once per label. Give corresponding positions in different conditions the same label.
  Without labels, words are numbered by position.
- A header line is skipped only if its 2nd column is `id` and its 3rd starts with
  `sentence`.

## 5. Output

- **`delim`**: `tag;item_id;sentence;distractors;labels`.
- **`ibex`**: one PCIbex line per sentence (see [[Ibex Integration]]).
- The first word always gets `x-x-x` (`first_token_placeholder: True`), because it
  has no context to score against.

### The quality report

Every run also writes `<output>.report.csv`, one row per word:

| Column | Meaning |
|---|---|
| `item_id`, `label`, `position` | where the word is |
| `target`, `distractor` | the word and its distractor |
| `target_len`, `distractor_len`, `len_delta`, `len_ok` | lengths, and whether they match within `len_tolerance` |
| `target_zipf`, `distractor_zipf`, `zipf_delta` | frequencies (Zipf) |
| `band_min_zipf`, `band_max_zipf`, `in_band` | the frequency band the distractor had to fall in |
| `target_surprisal`, `achieved_surprisal`, `threshold`, `meets_threshold` | surprisal in bits, and whether the distractor reached its threshold |
| `pool_size`, `freq_widen_steps` | how many candidates there were, and how often the band was widened |
| `pos_filter` | the POS rule applied (`unknown` if the target had no tag) |
| `used_fallback`, `relaxation` | empty if every criterion was met; otherwise the fallback step used |
| `is_placeholder` | `x-x-x` because no admissible word existed |

A summary is printed at the end of the run. Check rows with a `relaxation` before
using the stimuli.

## 6. Check an output file

```bash
uv run python tools/assess_output.py -i input.txt -o output.txt -p config/params_en.txt
```

`-i` is the input you generated from and `-o` the generated file; nothing is written.
It rescores the distractors with the language model and reports length, frequency,
surprisal, placeholder, German casing and exclude-list problems. `--strict` exits non-zero on any
problem; `--min-delta` and `--min-abs` override the params values.
