# Distractor Software Wiki

Distractor Software generates Maze-style distractor stimuli for psycholinguistic experiments.

This wiki contains the full operational documentation. The main repository README stays concise.

## Attribution

This project is based on the original Maze repository by Victoria Boyce:

- https://github.com/vboyce/Maze

This codebase has been adapted and differs from the original implementation.

## At a Glance

- English and German pipelines are both Transformer-based.
- Outputs are available as `delim` tables or `ibex` Maze items.
- Model files are downloaded locally and excluded from git.

## Models

| Language | Model | Default param file |
|---|---|---|
| English | `openai-community/gpt2-medium` | `config/params.txt` |
| German | `dbmdz/german-gpt2` | `config/params_de.txt` |

## Fast Start

```bash
pip install -r requirements.txt
python download_model.py --all
python distract.py -i examples/input.txt -o output_en.csv -p config/params.txt -f delim
```

## Documentation Map

- [[Usage]]
- [[Config Reference]]
- [[Ibex Integration]]
- [[Troubleshooting]]
- [[Code Map]]
