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

By default, models load online from Hugging Face.
If you prefer local/offline model files:

```bash
python download_model.py --english
python download_model.py --german
# or
python download_model.py --all
```

Local model directories:

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`

For offline use, set `hf_model_name` in your params file to the local path.

## 3. Run Distractor Generation

Recommended workflow:

1. Copy the params file for your experiment.
2. Edit your copy.
3. Run generation with `-p` pointing to that file.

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

Formats:

- `-f delim` (default): table output
- `-f ibex`: PCIbex-style output

More on config behavior: [[Config Reference]]

## 4. Assess Output Quality (New)

Use the checker script after generation:

```bash
python scripts/assess_de_output.py --input german_sample.txt --output german_ready.csv --params params_de.txt --min-delta 0 --strict
```

What it does:

- It does not generate distractors.
- It compares source input and generated output position-by-position.
- It checks:
  - first token is `x-x-x`
  - no later token is `x-x-x`
  - distractors are word-like
  - `delta = surprisal(distractor) - surprisal(target) > min-delta`

Key outputs:

- `placeholder_errors`
- `nonword_errors`
- `plausible_or_bad_delta_errors`
- `plausible_error_rate_pct`

`--strict` makes the command fail (non-zero exit code) if any errors are found.

## 5. Input File Format

Accepted input is semicolon-delimited text with:

1. `tag`
2. `id`
3. `sentence`
4. optional label sequence (`0 1 2 ...`)

Example:

```csv
sample;1;The cat sat on the mat.;0 1 2 3 4 5
sample;2;Maria bought flowers for Sunday.;0 1 2 3 4
```

Notes:

- Header detection is automatic.
- If labels are omitted, token indices are auto-generated.
- Label count must match tokenized word count.

## 6. Output Formats

`delim` output columns:

1. tag
2. id
3. original sentence
4. distractor sequence
5. label sequence

`ibex` output writes one Maze item line per sentence for direct inclusion in Ibex experiments.
