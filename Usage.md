
## 1. Install Dependencies

Recommended Python version: `3.12` (matches repo `.python-version`).

Linux/macOS:

```bash
python -m pip install -r requirements.txt
```

Windows (PowerShell/CMD):

```powershell
py -m pip install -r requirements.txt
```

## 2. Optional Offline Model Download

By default, models load from Hugging Face online. For offline use:

```bash
python download_model.py --english
python download_model.py --german
python download_model.py --arabic
# or
python download_model.py --all
```

Local model directories:

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`
- Arabic: `models/aubmindlab-aragpt2-medium`

Set `hf_model_name` in params to one of those local paths for offline runs.

## 3. Generate Distractors

Recommended workflow:

1. Copy the base params file.
2. Edit the copy.
3. Run `distract.py` with `-p` pointing to that copy.

Notes:

- Current `params_en.txt` is configured for `wordfreq_English_zipf_dict`.
- `params_de.txt` is configured for `wordfreq_German_zipf_dict`.
- `params_ar.txt` is configured for `wordfreq_Arabic_zipf_dict`.
- Keep `language` explicit in params (`"en"`/`"de"`/`"ar"`) when you rely on language-aware POS filtering (`exclude_propn_candidates`).

Linux/macOS example:

```bash
cp params_de.txt params_de_exp1.txt
# edit params_de_exp1.txt
python distract.py -i german_sample.txt -o german_exp1.txt -p params_de_exp1.txt -f delim
```

Windows example:

```powershell
Copy-Item params_de.txt params_de_exp1.txt
# edit params_de_exp1.txt
py distract.py -i german_sample.txt -o german_exp1.txt -p params_de_exp1.txt -f delim
```

Arabic example:

```bash
python distract.py -i arabic_sample.txt -o arabic_exp1.txt -p params_ar.txt -f delim
```

Output formats:

- `-f delim` (default): semicolon table.
- `-f ibex`: PCIbex-ready item lines.
- Output filenames can use `.txt` or `.csv`.
- If you see `Could not find enough distractors`, this is usually non-fatal; generation continues with a smaller pool (see [[Troubleshooting]]).

### 3.1 CLI Arguments for `distract.py`

Note: the generator script in this repo is `distract.py` (not `distractors.py`).

Usage shape:

```bash
python distract.py [-h] -i INPUT -o OUTPUT [-p PARAMETERS] [-f {ibex,delim}]
```

Arguments:

| Argument | Required | Meaning |
|---|---|---|
| `-h`, `--help` | no | Show help and exit. |
| `-i`, `--input` | yes | Input file path. |
| `-o`, `--output` | yes | Output file path. |
| `-p`, `--parameters` | no | Params file path. Default: `params_en.txt`. |
| `-f`, `--format` | no | Output format: `delim` or `ibex`. Default: `delim`. |

## 4. Assess Output Quality

Cross-language checker (recommended; picks model behavior from `--params`):

```bash
python assess_output.py -i English_sample.txt -o output_sample.txt --params params_en.txt --min-delta 0 --strict
python assess_output.py -i german_sample.txt -o output_sample.txt --params params_de.txt --min-delta 0 --strict
python assess_output.py -i arabic_sample.txt -o output_sample.txt --params params_ar.txt --min-delta 0 --strict
```

The checker does not generate distractors. It compares input and output position-by-position and verifies:

- first-token placeholder policy from params (`first_token_placeholder`)
- no placeholder tokens after position `[0]`
- word-like token form
- length matching if `enforce_length_match: True`
- plausibility margin `delta = surprisal(distractor) - surprisal(target) > min-delta`

Why both `-i` and `-o` are required:

- `-i` provides target words and contexts.
- `-o` provides generated distractors to score against those contexts.

Key output fields:

- `positions_total`
- `placeholder_errors`
- `nonword_errors`
- `length_errors`
- `plausible_or_bad_delta_errors`
- `plausible_error_rate_pct`

With `--strict`, exit code is non-zero if any error is found.

### 4.1 CLI Arguments for `assess_output.py`

Usage shape:

```bash
python assess_output.py [-h] -i INPUT -o OUTPUT [-p PARAMS] [--min-delta MIN_DELTA] [--max-examples MAX_EXAMPLES] [--strict]
```

Arguments:

| Argument | Required | Meaning |
|---|---|---|
| `-h`, `--help` | no | Show help and exit. |
| `-i`, `--input` | yes | Source input file used for generation contexts (`.txt` or `.csv`). |
| `-o`, `--output` | yes | Generated `delim` output file to evaluate (`.txt` or `.csv`). |
| `-p`, `--params` | no | Params file used to load the model adapter. Default: `params_en.txt`. |
| `--min-delta` | no | Minimum accepted delta. Default: `0.0`. |
| `--max-examples` | no | Maximum number of failure examples printed. Default: `12`. |
| `--strict` | no | Return non-zero exit code on any detected error. |

## 5. Input File Format

Accepted input is delimited text with:

1. `tag`
2. `id`
3. `sentence`
4. optional labels (`0 1 2 ...`)

Example:

```csv
sample;1;The cat sat on the mat.;0 1 2 3 4 5
sample;2;Maria bought flowers for Sunday.;0 1 2 3 4
sample;3;القطة جلست على السجادة
```

Notes:

- Delimiter and header are auto-detected.
- If labels are missing, token indices are auto-generated.
- Label count must match token count.

## 6. Output Columns

`delim` output columns:

1. tag
2. id
3. original sentence
4. distractor sequence
5. label sequence

`ibex` output: one Maze item line per sentence for direct PCIbex insertion.

## 7. Parameter Meanings

See [[Config Reference]] for full parameter-by-parameter behavior and tuning order.
