# Distractor Software Wiki

Distractor Software generates Maze-style distractors for psycholinguistic experiments in English and German.

## Attribution

This project is based on the original Maze repository by [Victoria Boyce](https://github.com/vboyce/Maze).  
This codebase has been adapted and differs from the original implementation.

## At a Glance

- English and German pipelines are Transformer-based.
- Output formats: `delim` (semicolon table) and `ibex` (PCIbex-ready lines).
- Models run online by default via Hugging Face IDs; local offline paths are optional.
- Run behavior is controlled by `params.txt` and `params_de.txt`.
- German output quality can be checked with `scripts/assess_de_output.py`.

## Models

| Language | Model | Default params file |
|---|---|---|
| English | `openai-community/gpt2-medium` | `params.txt` |
| German | `dbmdz/german-gpt2` | `params_de.txt` |

## Fast Start

```bash
python -m pip install -r requirements.txt
python distract.py -i English_sample.txt -o output_en.csv -p params.txt -f delim
```

Optional offline model download:

```bash
python download_model.py --all
```

## Documentation

- [[Usage]]
- [[Config Reference]]
- [[Ibex Integration]]
- [[Troubleshooting]]
- [[Code Map]]
