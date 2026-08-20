# Usage Guide: Generation & Assessment

This guide covers the standard workflow for installing dependencies, generating distractors, and validating output quality.

## 1. Install Dependencies (Standard)

We use **`uv`** for extremely fast and reproducible environment management.

```bash
# Install uv if you haven't already: https://github.com/astral-sh/uv
uv sync
source .venv/bin/activate  # (Optional) Activate for cleaner commands
```

---

## 2. Optional Offline Model Download

By default, models load from Hugging Face online. For air-gapped or offline use:

```bash
uv run python download_model.py --all
```

Set `hf_model_name` in your parameter file to the local path (e.g., `models/benjamin-gerpt2`).

### 2.1 FastText Semantic Filtering (Optional)
Requires `fasttext` and 16GB+ RAM. Models download automatically on the first run where `semantic_filter: True` is enabled.

---

## 3. Generate Distractors

The primary entry point is **`distract.py`**. 

### Standard Command
```bash
uv run python distract.py -i input.txt -o output.txt -p params_en.txt -f delim
```

### CLI Arguments (`distract.py`)
| Argument | Required | Meaning |
|---|---|---|
| `-i`, `--input` | yes | Input file path. |
| `-o`, `--output` | yes | Output file path. |
| `-p`, `--parameters`| no | Params file path. Default: `params_en.txt`. |
| `-f`, `--format` | no | Output format: `delim` or `ibex`. Default: `delim`. |

---

## 4. Assess Output Quality

Use the validator to catch any linguistic giveaways or model errors before deploying to participants.

```bash
uv run python assess_output.py -i English_sample.txt -o output_en.txt -p params_en.txt --min-delta 0 --strict
```

> [!IMPORTANT]
> `assess_output.py` **reads both files and writes neither.** The flags do not mean
> what they mean in `distract.py`:
>
> | Flag | In `distract.py` | In `assess_output.py` |
> |---|---|---|
> | `-i` | input sentences | input sentences (same file) |
> | `-o` | file to write | the **already-generated** output file to check |
>
> So you pass the *same* `-i` you used for generation, and the `-o` you generated.
> Results are printed to the terminal.

### CLI Arguments (`assess_output.py`)
| Argument | Required | Meaning |
|---|---|---|
| `-i`, `--input` | yes | Original input sentence file. |
| `-o`, `--output` | yes | Generated `delim` file to assess. |
| `-p`, `--params` | no | Params file used for generation. Default: `params_en.txt`. Note: `--params`, not `--parameters`. |
| `--min-delta` | no | Required minimum `surprisal(distractor) − surprisal(target)`. Defaults to the params value. |
| `--min-abs` | no | Required minimum absolute surprisal. Defaults to the params value. |
| `--max-examples` | no | How many failing examples to print. Default: `12`. |
| `--strict` | no | Exit non-zero if any failure is found (useful in scripts). |

### What it checks:
- **Length Matching**: Confirms distractors match target character length (honours `len_tolerance`).
- **Surprisal Margin**: Ensures `delta = surprisal(distractor) − surprisal(target)` meets your threshold.
- **Absolute Surprisal**: Ensures each distractor clears `min_abs`.
- **Placeholder Policy**: Validates the fixed `x-x-x` at position 0 when `first_token_placeholder: True`. A placeholder at any *other* position means that slot could not be filled with a real word; it is flagged `is_placeholder` in the quality report and needs attention.

### The quality report

Every run writes `<output>.report.csv` beside the stimuli (`write_report: True`) and
prints a summary. One row per position: target and distractor with their lengths and
Zipf frequencies, the declared frequency band and whether the distractor is inside it,
the achieved surprisal against the threshold it had to clear, the pool size, how far
the band was widened, and which relaxation (if any) produced the word.

This is what lets a methods section state how many items met the criteria, and what
lets a borderline item be found and replaced. Without it a distractor that came out of
the fallback cascade is indistinguishable from one that met every constraint.
- **Casing**: Checks `match_casing_only` compliance where enabled.
- **Banned words**: Flags distractors that appear in the `exclude_*.txt` list.
- **Frequency**: Checks the Zipf band when `freq_tolerance` is set.

> [!NOTE]
> Assessment re-runs the language model over your input sentences to recompute
> target surprisals, so it needs the same model and roughly the same runtime
> profile as generation.

---

## 5. Input File Format

Columns are `tag;id;sentence[;labels]`. Semicolon is the normal delimiter; commas
are also auto-detected, and a header row is skipped if one is present.

The shipped samples omit the labels column entirely:

```csv
sample;1;Das ist ein Test.
sample;2;Die Katze saß auf der Matte.
```

With explicit labels:

```csv
sample;1;The cat sat on the mat.;0 1 2 3 4 5
sample;2;Maria bought flowers for Sunday.;0 1 2 3 4
```

*   **Tag**: condition label; becomes column 1 of the PCIbex item.
*   **ID**: item number. **Rows sharing an ID form one `Sentence_Set`.**
*   **Sentence**: the target sentence. Tokenization is Unicode-aware, so punctuation
    does not produce extra tokens.
*   **Labels** (optional): one integer per token, space-separated. If omitted, token
    indices are generated automatically.

> [!IMPORTANT]
> **Why labels matter for counterbalanced designs.** Within one item ID, a distractor
> is chosen **once per label** and then reused across every condition row sharing that
> label. This is what keeps a Latin-square design comparable: the four condition
> variants of an item show the same distractor sequence, so distractor identity is not
> confounded with condition. Give matching positions the same label across conditions.

---

## 6. Output Formats
*   **`delim`** (Default): Semicolon table for easy analysis in Excel/R.
*   **`ibex`**: One PCIbex-ready item line per sentence for direct insertion into your experiment script.

---

> [!NOTE]
> For detailed technical specifications on how the verification pipeline works, or why German requires specific capitalization rules, consult the **[[Models Map]]**.
