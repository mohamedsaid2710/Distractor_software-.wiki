# Usage

## 1. Install Dependencies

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
# or
python download_model.py --all
```

Local model directories:

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`

Set `hf_model_name` in params to one of those local paths for offline runs.

## 3. Generate Distractors

Recommended workflow:

1. Copy the base params file.
2. Edit the copy.
3. Run `distract.py` with `-p` pointing to that copy.

Linux/macOS example:

```bash
cp params_de.txt params_de_exp1.txt
# edit params_de_exp1.txt
python distract.py -i german_sample.txt -o german_ready.csv -p params_de_exp1.txt -f delim
```

Windows example:

```powershell
Copy-Item params_de.txt params_de_exp1.txt
# edit params_de_exp1.txt
py distract.py -i german_sample.txt -o german_ready.csv -p params_de_exp1.txt -f delim
```

Output formats:

- `-f delim` (default): semicolon table.
- `-f ibex`: PCIbex-ready item lines.

### 3.1 CLI Arguments for `distract.py`

Note: the generator script in this repo is `distract.py` (not `distractors.py`).

Usage shape:

```bash
python distract.py [-h] [-i INPUT] [-o OUTPUT] [-p PARAMETERS] [-f {ibex,delim}] [pos_input] [pos_output]
```

Arguments:

| Argument | Required | Meaning |
|---|---|---|
| `-h`, `--help` | no | Show help and exit. |
| `-i`, `--input` | no* | Input file path. |
| `-o`, `--output` | no* | Output file path. |
| `-p`, `--parameters` | no | Params file path. Default: `params.txt`. |
| `-f`, `--format` | no | Output format: `delim` or `ibex`. Default: `delim`. |
| `pos_input` | no* | Positional input path (legacy compatibility). |
| `pos_output` | no* | Positional output path (legacy compatibility). |

\*You must provide input and output either as named args (`-i/-o`) or positional args (`pos_input pos_output`).

## 4. Assess Output Quality

Cross-language checker (recommended; picks model behavior from `--params`):

```bash
python assess_output.py --input English_sample.txt --output output_en.csv --params params.txt --min-delta 0 --strict
python assess_output.py --input german_sample.txt --output german_ready.csv --params params_de_exp1.txt --min-delta 0 --strict
```

German-specific checker (legacy/compatible):

Run after generation:

```bash
python assess_de_output.py --input german_sample.txt --output german_ready.csv --params params_de_exp1.txt --min-delta 0 --strict
```

The checker does not generate distractors. It compares input and output position-by-position and verifies:

- first-token placeholder policy from params (`first_token_placeholder`)
- no placeholder tokens after position `[0]`
- word-like token form
- length matching if `enforce_length_match: True`
- plausibility margin `delta = surprisal(distractor) - surprisal(target) > min-delta`

Why both `--input` and `--output` are required:

- `--input` provides target words and contexts.
- `--output` provides generated distractors to score against those contexts.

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
python assess_output.py [-h] --input INPUT --output OUTPUT [--params PARAMS] [--min-delta MIN_DELTA] [--max-examples MAX_EXAMPLES] [--strict]
```

Arguments:

| Argument | Required | Meaning |
|---|---|---|
| `-h`, `--help` | no | Show help and exit. |
| `--input` | yes | Source input file used for generation contexts. |
| `--output` | yes | Generated `delim` output file to evaluate. |
| `--params` | no | Params file used to load the model adapter. Default: `params.txt`. |
| `--min-delta` | no | Minimum accepted delta. Default: `0.0`. |
| `--max-examples` | no | Maximum number of failure examples printed. Default: `12`. |
| `--strict` | no | Return non-zero exit code on any detected error. |

### 4.2 CLI Arguments for `assess_de_output.py` (German-specific)

Usage shape:

```bash
python assess_de_output.py [-h] --input INPUT --output OUTPUT [--params PARAMS] [--min-delta MIN_DELTA] [--max-examples MAX_EXAMPLES] [--strict]
```

Arguments:

| Argument | Required | Meaning |
|---|---|---|
| `-h`, `--help` | no | Show help and exit. |
| `--input` | yes | Source input file (German contexts). |
| `--output` | yes | Generated `delim` output file to evaluate. |
| `--params` | no | Params file used to load German model. Default: `params_de.txt`. |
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
