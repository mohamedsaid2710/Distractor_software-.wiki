# Distractor Software Wiki

Distractor Software generates distractors for the maze task for psycholinguistic experiments.

## Attribution

This project is based on the original Maze repository by **[Victoria Boyce](https://github.com/vboyce/Maze)**


- This codebase has been adapted and differs from the original implementation.

## At a Glance

- English and German pipelines are both **Transformer-based**.
- Outputs are available as *delim* tables or *ibex* ready-to-use format.
- Models run online by default (Hugging Face IDs). Local offline files are optional.
- All run criteria are configurable through `params.txt` / `params_de.txt` (see [[Config Reference]]).
- Output quality can be validated with `scripts/assess_de_output.py` (see [[Usage]]).
- Documentation includes Linux, macOS, and Windows command examples.

## Models

| Language | Model | Default param file |
|---|---|---|
| English | `openai-community/gpt2-medium` | `params.txt` |
| German | `dbmdz/german-gpt2` | `params_de.txt` |

## Fast Start
After downloading or cloning the repo, do the following to run the software:

```bash
python -m pip install -r requirements.txt
```

Then to create distractors, see [[Usage]] for more details:

```bash 
python distract.py -i English_sample.txt -o output_en.csv -p params.txt -f delim 
```

Optional offline setup, only if you prefer to run locally:

```bash
python download_model.py --all
```

## Documentation Map

- [[Usage]]
- [[Config Reference]]
- [[Ibex Integration]]
- [[Troubleshooting]]
- [[Code Map]]
