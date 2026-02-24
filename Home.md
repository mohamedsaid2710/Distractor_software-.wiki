
## Distractor Software Wiki  

Distractor Software generates Maze-style distractors for psycholinguistic experiments in English and German.

## Attribution

This project is based on the original Maze repository by [Victoria Boyce](https://github.com/vboyce/Maze).  
This codebase has been adapted and differs from the original implementation.

## At a Glance 

- English and German pipelines are Transformer-based.
- Output formats: `delim` (semicolon table) and `ibex` (PCIbex-ready lines).
- Generator CLI script is `distract.py`.
- Models run online by default via Hugging Face IDs; local offline paths are optional.
- Run behavior is controlled by `params.txt` and `params_de.txt`.
- English can use `wordfreq_English_zipf_dict` with `min_zipf`, `min_word_len`, and `lowercase_only` controls.
- `exclude_propn_candidates` is language-aware and uses spaCy for English/German when installed.
- Cross-language output quality can be checked with `assess_output.py`.
- `WARNING:root:Could not find enough distractors` is a non-fatal pool-size warning, not a crash (details in [[Troubleshooting]]).
- Input/output filenames may use `.txt` or `.csv` (extension does not change parsing logic).
- Full parameter semantics and tuning guidance are in [[Config Reference]].

## Models

| Language | Model | Default params file |
|---|---|---|
| English | `openai-community/gpt2-medium` | `params.txt` |
| German | `dbmdz/german-gpt2` | `params_de.txt` |

## How to Start 📍 

```bash 
python -m pip install -r requirements.txt 
``` 

### For English:  
```bash
python distract.py -i English_sample.txt -o output_en.txt -p params.txt -f delim
```
```bash 
python assess_output.py -i English_sample.txt -o output_en.txt -p params.txt --min-delta 0 --strict
``` 

### For German: 

```bash 
python distract.py -i german_sample.txt -o output_de.txt -p params_de.txt -f delim
``` 

```bash 
python assess_output.py -i german_sample.txt -o output_de.txt -p params_de.txt --min-delta 0 --strict
```

Optional offline model download 👇:

```bash
python download_model.py --all
```

## Documentation

- [[Usage]]
- [[Config Reference]]
- [[Ibex Integration]]
- [[Troubleshooting]]
- [[Code Map]]

