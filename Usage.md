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
python3 download_model.py --all
```

Set `hf_model_name` in your parameter file to the local path (e.g., `models/benjamin-gerpt2`).

### 2.1 FastText Semantic Filtering (Optional)
Requires `fasttext` and 16GB+ RAM. Models download automatically on the first run where `semantic_filter: True` is enabled.

---

## 3. Generate Distractors

The primary entry point is **`distract.py`**. 

### Standard Command
```bash
python3 distract.py -i input.txt -o output.txt -p params_en.txt -f delim
```

### CLI Arguments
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
python3 assess_output.py -i input.txt -o output.txt -p params_en.txt --min-delta 0 --strict
```

### What it checks:
- **Length Matching**: Confirms distractors match target character length.
*   **Surprisal Margin**: Ensures `delta = surprisal(distr) - surprisal(target)` meets your threshold.
- **Placeholder Policy**: Validates `x-x-x` at position 0.

---

## 5. Input File Format
Accepted input is a semicolon-delimited text file (e.g., `german_sample.txt`):

```csv
sample;1;The cat sat on the mat.;0 1 2 3 4 5
sample;2;Maria bought flowers for Sunday.;0 1 2 3 4
```

*   **Tag/ID**: Used for item identification in PCIbex.
*   **Sentence**: The target sentence.
*   **Labels** (Optional): If missing, token indices are auto-generated.

---

## 6. Output Formats
*   **`delim`** (Default): Semicolon table for easy analysis in Excel/R.
*   **`ibex`**: One PCIbex-ready item line per sentence for direct insertion into your experiment script.

---

> [!NOTE]
> For detailed technical specifications on how the verification pipeline works, or why German requires specific capitalization rules, consult the **[[Models Map]]**.
