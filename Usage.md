# Usage

## 1. Install Dependencies

```bash
pip install -r requirements.txt
```

Optional for German post-casing (recommended):

```bash
python -m spacy download de_core_news_sm
```

## 2. Download Models

```bash
python download_model.py --english
python download_model.py --german
# or
python download_model.py --all
```

Local model locations:

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`

## 3. Run Distractor Generation

English to semicolon-delimited output:

```bash
python distract.py -i examples/input.txt -o output_en.csv -p config/params.txt -f delim
```

German to semicolon-delimited output:

```bash
python distract.py -i examples/sample.csv -o output_de.csv -p config/params_de.txt -f delim
```

English to Ibex format:

```bash
python distract.py -i examples/input.txt -o output_ibex.txt -p config/params.txt -f ibex
```

## 4. Input File Format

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

## 5. Output Formats

`delim` output columns:

1. tag
2. id
3. original sentence
4. distractor sequence
5. label sequence

`ibex` output writes one Maze item line per sentence for direct inclusion in Ibex experiments.
