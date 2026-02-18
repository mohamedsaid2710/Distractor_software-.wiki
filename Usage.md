## 1. Install Dependencies

Linux/macOS:

```bash
python -m pip install -r requirements.txt
```

Windows (PowerShell/CMD):

```powershell
py -m pip install -r requirements.txt
```


## 2. Model Loading Mode, offline optional

By default, both English and German run online using Hugging Face model IDs.
You can run the generation commands directly after installing dependencies.
*However*, if you prefer a local version, just run: 

```bash
python download_model.py --english
python download_model.py --german
# or 
python download_model.py --all
```

If you download locally, model directories are:

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`

For offline mode, set `hf_model_name` in `params.txt` and/or `paramas_de.txt` files to local paths.

## 4. Run Distractor Generation

You can change behavior by editing params files.

Recommended workflow:

1. Keep baseline files unchanged: `params.txt`, `params_de.txt`.
2. Create experiment-specific copies (for example `params_en_exp1.txt`).
3. Run with `-p` pointing to your custom file.

Example (Linux/macOS):

```bash
cp params.txt params_en_exp1.txt
# edit params_en_exp1.txt
python distract.py -i English_sample.txt -o output_en.csv -p params_en_exp1.txt -f delim
```

Example (Windows PowerShell):

```powershell
Copy-Item params.txt params_en_exp1.txt
# edit params_en_exp1.txt
py distract.py -i English_sample.txt -o output_en.csv -p params_en_exp1.txt -f delim
```

Most important quality criteria:

- `min_delta`
- `min_abs`
- `num_to_test`

Detailed explanation of each criterion and all config keys: [[Config Reference]]

Platform note:

- All command examples use `python`; on Windows you can replace it with `py`.
- Note that delim is the default form, if you do not specify it, it would work fine
- it can also work with CSV files, just keep the format consistent

English to semicolon-delimited output:

```bash
python distract.py -i English_sample.txt -o output_en.txt -p params.txt -f delim
```

German to semicolon-delimited output:

```bash
python distract.py -i german_sample.txt -o output_de.txt -p params_de.txt -f delim
```

English to Ibex format:

```bash
python distract.py -i English_sample.txt -o output_ibex.txt -p params.txt -f ibex
```

German to Ibex format

```bash
python distract.py -i german_sample.txt -o output_de.txt -p params_de.txt -f ibex
```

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
