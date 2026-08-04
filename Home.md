
Maze-style distractor stimulus generator for psycholinguistic experiments in English, German, and Arabic. Built on Transformer-based language models (GPT-2), the pipeline selects real-word distractors that are contextually implausible while matching the target word in length and frequency range.

## At a Glance

| Feature | Details |
|---------|---------|
| **Languages** | English (`gpt2-medium` + spaCy `en_core_web_lg`), German (`benjamin/gerpt2` + HanTa & Stanza), Arabic (`aragpt2-medium` + Farasa & Stanza) |
| **Output formats** | `delim` (semicolon table) and `ibex` (PCIbex-ready lines) |
| **CLI entry point** | `distract.py` |
| **Model source** | Hugging Face hub (online) or local directories (offline) |
| **Configuration** | `params_en.txt` (EN), `params_de.txt` (DE), `params_ar.txt` (AR) |
| **Python version** | 3.12 recommended (see `.python-version`) |
| **Quality checker** | `assess_output.py` validates placeholders, length, and surprisal margins |

### Core Capabilities

- **Two selection modes** — threshold-first (Mode A) or max-implausibility ranking (Mode B)
- **Length matching** — distractors match target word length (with optional `len_tolerance`)
- **Batch processing**: Parallel GPU scoring and focused context windowing (64 tokens).
- **Surprisal thresholds**: Enforced thresholds for distractor quality.
- **Semantic dissimilarity filtering**: Optional fastText embeddings ensure distractors come from unrelated semantic domains, rejecting near-synonyms and semantic neighbors.
- **Grammar & Casing**: Support for German Noun Capitalization and part-of-speech filtering.
- **Frequency matching** — distractors fall within a tight Zipf frequency band (`freq_tolerance`)
- **Proper-noun filtering** — `exclude_propn_candidates` uses the per-language POS tagger (spaCy for English, HanTa/Stanza for German, Farasa/Stanza for Arabic)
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
# Optimized setup
uv sync
source .venv/bin/activate  # (Optional) Activate for cleaner commands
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
uv run python download_model.py --all
```

Then set `hf_model_name` in your params file to the local path (e.g., `models/benjamin-gerpt2`).

> [!NOTE]
> For detailed technical specifications on the verification pipeline or language-specific grammatical rules, consult the **[[Models Map]]**.

## Wiki Pages

- 📖 [[Home]] — architecture overview and capabilities
- 🧠 [[Models Map]] — how GPT, fastText, Stanza, spaCy, and Farasa power the system
- 🚀 [[Usage]] — installation, generation, assessment, input/output format
- ⚙️ [[Config Reference]] — full parameter catalog with tuning guidance and presets
- ➕ [[Adding a Language]] — step-by-step guide to integrating a new transformer and language
- 📦 [[Ibex Integration]] — PCIbex output generation and usage
- 🛠️ [[Troubleshooting]] — common errors and solutions
- 🗺️ [[Code Map]] — file-by-file overview of the codebase
