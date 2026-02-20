# Distractor Software Wiki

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
- Cross-language output quality can be checked with `assess_output.py`.
- German-specific checker remains available as `assess_de_output.py`.
- Full parameter semantics and tuning guidance are in [[Config Reference]].

## Models

| Language | Model | Default params file |
|---|---|---|
| English | `openai-community/gpt2-medium` | `params.txt` |
| German | `dbmdz/german-gpt2` | `params_de.txt` |

## Fast Start

```bash
python -m pip install -r requirements.txt
python distract.py -i English_sample.txt -o output_en.csv -p params.txt -f delim
python assess_output.py --input English_sample.txt --output output_en.csv --params params.txt --min-delta 0 --strict
python distract.py -i german_sample.txt -o german_ready.csv -p params_de.txt -f delim
python assess_output.py --input german_sample.txt --output german_ready.csv --params params_de.txt --min-delta 0 --strict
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
