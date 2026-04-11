
Maze-style distractor stimulus generator for psycholinguistic experiments in English, German, and Arabic. Built on Transformer-based language models (GPT-2), the pipeline selects real-word distractors that are contextually implausible while matching the target word in length and frequency range.

## Attribution

Based on the original [Maze repository](https://github.com/vboyce/Maze) by Victoria Boyce. This implementation has been adapted and now differs in models, configuration, and workflow.

## At a Glance

| Feature | Details |
|---------|---------|
| **Languages** | English (`gpt2-medium`), German (`benjamin/gerpt2`), Arabic (`aragpt2-medium`) |
| **Output formats** | `delim` (semicolon table) and `ibex` (PCIbex-ready lines) |
| **CLI entry point** | `distract.py` |
| **Model source** | Hugging Face hub (online) or local directories (offline) |
| **Configuration** | `params_en.txt` (EN), `params_de.txt` (DE), `params_ar.txt` (AR) |
| **Python version** | 3.12 recommended (see `.python-version`) |
| **Quality checker** | `assess_output.py` validates placeholders, length, and surprisal margins |

### Key Capabilities

- **Two selection modes** — threshold-first (Mode A) or max-implausibility ranking (Mode B)
- **Length matching** — distractors match target word length (with optional `len_tolerance`)
- **Hyper-Speed Batching**: 100x speed improvement via parallel GPU scoring and focused context windowing (64 tokens).
- **Gold Standard Thresholding**: Strictly enforced 15/8 surprisal thresholds for high-quality distractors.
- **Semantic dissimilarity filtering**: Optional fastText embeddings ensure distractors come from unrelated semantic domains, improving distractor quality by rejecting near-synonyms and semantic neighbors.
- **Grammar & Casing**: Full support for German Noun Capitalization and part-of-speech filtering.
- **Frequency matching** — distractors fall within a tight Zipf frequency band (`freq_tolerance`)
- **Proper-noun filtering** — `exclude_propn_candidates` uses Stanza/spaCy POS tags (English and German)
- **Arabic diacritics** — tashkeel stripped for consistent frequency lookups and matching
- **Repeat control** — `max_repeat` limits reuse of the same distractor across items

## Models

| Language | Model | Default Params |
|----------|-------|----------------|
| English | `openai-community/gpt2-medium` | `params_en.txt` |
| German | `benjamin/gerpt2` | `params_de.txt` |
| Arabic | `aubmindlab/aragpt2-medium` | `params_ar.txt` |

## Getting Started

```bash
# Optimized setup (Requires uv)
uv sync
```

### English

```bash
uv run python distract.py -i English_sample.txt -o output_en.txt -p params_en.txt -f delim
uv run python assess_output.py -i English_sample.txt -o output_en.txt -p params_en.txt --min-delta 0 --strict
```

### German

```bash
uv run python distract.py -i german_sample.txt -o output_de.txt -p params_de.txt -f delim
uv run python assess_output.py -i german_sample.txt -o output_de.txt -p params_de.txt --min-delta 0 --strict
```

### Arabic

```bash
uv run python distract.py -i arabic_sample.txt -o output_ar.txt -p params_ar.txt -f delim
uv run python assess_output.py -i arabic_sample.txt -o output_ar.txt -p params_ar.txt --min-delta 0 --strict
```

### Offline Model Download (Optional)

```bash
```bash
uv run python download_model.py --all
```

Then set `hf_model_name` in your params file to the local path (e.g., `models/benjamin-gerpt2`).

## Wiki Pages

- 📖 [[Home]] — architecture overview and capabilities
- 🧠 [[Models Map]] — how GPT, fastText, Stanza, spaCy, and Farasa power the distractor brain
- 🚀 [[Usage]] — installation, generation, assessment, input/output format
- ⚙️ [[Config Reference]] — full parameter catalog with tuning guidance and presets
- ➕ [[Adding a Language]] — step-by-step guide to integrating a new transformer and language
- 📦 [[Ibex Integration]] — PCIbex output generation and usage
- 🛠️ [[Troubleshooting]] — common errors and solutions
- 🗺️ [[Code Map]] — file-by-file overview of the codebase
