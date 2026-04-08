
## 1. Install Dependencies

Recommended Python version: `3.12` (matches repo `.python-version`).

Linux/macOS:

```bash
python -m pip install -r requirements.txt
```

Windows (PowerShell/CMD):

```powershell
py -m pip install -r requirements.txt
```

## 2. Optional Offline Model Download

By default, models load from Hugging Face online. For offline use:

```bash
python download_model.py --english
python download_model.py --german
python download_model.py --arabic
# or
python download_model.py --all
```

Local model directories:

- English: `models/openai-community-gpt2-medium`
- German: `models/benjamin-gerpt2`
- Arabic: `models/aubmindlab-aragpt2-medium`

Set `hf_model_name` in params to one of those local paths for offline runs.

## 2.1 Optional Semantic Filtering Setup

**Semantic filtering** uses fastText word embeddings to reject semantically similar candidates, improving distractor quality. This is **optional** and requires additional setup.

**Requirements:**
- 16GB+ RAM recommended (each language model is ~7GB)
- ~30-60 second model load time on first sentence
- Install fastText: `pip install fasttext`

**Enable in params file:**
```txt
semantic_filter: True
semantic_threshold: 0.35
```

**Model download (automatic):**
- Models download automatically from fastText on first run
- German: `cc.de.300.bin` (~7.2GB)
- English: `cc.en.300.bin` (~7GB)  
- Arabic: `cc.ar.300.bin` (~7GB)

**Colab usage tip:**
Process one language per runtime to avoid OOM errors. Restart between languages.

**When to use:**
- High-quality experiments requiring maximum semantic dissimilarity
- Colab Plus/Pro runtimes with T4 GPU + High-RAM
- When you notice semantic overlap in output (e.g., synonyms as distractors)

**When to skip:**
- Rapid prototyping or testing
- Limited RAM environments (<8GB)
- Surprisal-only filtering is sufficient for your use case

## 3. Generate Distractors

Recommended workflow:

1. Copy the base params file.
2. Edit the copy.
3. Run `distract.py` with `-p` pointing to that copy.

Notes:

- Current `params_en.txt` is configured for `wordfreq_English_zipf_dict`.
- `params_de.txt` is configured for `wordfreq_German_zipf_dict`.
- `params_ar.txt` is configured for `wordfreq_Arabic_zipf_dict`.
- Keep `language`: `"en"`, `"de"`, or `"ar"`.
*   **`batch_size`**: The system defaults batch-scoring sizes (like 1024) for parallel generation and NLP taggers (Stanza/spaCy/Farasa). Adjust up for high-VRAM environments.
*   **`MAX_CONTEXT`**: (Internal) The system uses a **64-token window** for "Hyper-Speed" performance.
) when you rely on language-aware POS filtering (`exclude_propn_candidates`).

Linux/macOS example:

```bash
cp params_de.txt params_de_exp1.txt
# edit params_de_exp1.txt
python distract.py german_sample.txt german_exp1.txt params_de_exp1.txt
```

Windows example:

```powershell
Copy-Item params_de.txt params_de_exp1.txt
# edit params_de_exp1.txt
py distract.py -i german_sample.txt -o german_exp1.txt -p params_de_exp1.txt -f delim
```

Arabic example:

```bash
python distract.py -i arabic_sample.txt -o arabic_exp1.txt -p params_ar.txt -f delim
```

Output formats:

- `-f delim` (default): semicolon table.
- `-f ibex`: PCIbex-ready item lines.
- Output filenames can use `.txt` or `.csv`.
- If you see `Could not find enough distractors`, this is usually non-fatal; generation continues with a smaller pool (see [[Troubleshooting]]).

### 3.1 CLI Arguments for `distract.py`

Note: the generator script in this repo is `distract.py` (not `distractors.py`).

Usage shape:

```bash
python distract.py [INPUT] [OUTPUT] [PARAMETERS] [-f {ibex,delim}]
```

Arguments:

| Argument | Required | Meaning |
|---|---|---|
| `-h`, `--help` | no | Show help and exit. |
| `INPUT` | yes | Input file path (or use `-i`). |
| `OUTPUT` | yes | Output file path (or use `-o`). |
| `PARAMETERS` | no | Params file path (or use `-p`). Default: `params_en.txt`. |
| `-f`, `--format` | no | Output format: `delim` or `ibex`. Default: `delim`. |

## 4. Assess Output Quality

Cross-language checker (recommended; picks model behavior from `--params`):

```bash
python assess_output.py -i English_sample.txt -o output_sample.txt --params params_en.txt --min-delta 0 --strict
python assess_output.py -i german_sample.txt -o output_sample.txt --params params_de.txt --min-delta 0 --strict
python assess_output.py -i arabic_sample.txt -o output_sample.txt --params params_ar.txt --min-delta 0 --strict
```

The checker does not generate distractors. It compares input and output position-by-position and verifies:

- first-token placeholder policy from params (`first_token_placeholder`)
- no placeholder tokens after position `[0]`
- word-like token form
- length matching if `enforce_length_match: True`
- plausibility margin `delta = surprisal(distractor) - surprisal(target) > min-delta`

Why both `-i` and `-o` are required:

- `-i` provides target words and contexts.
- `-o` provides generated distractors to score against those contexts.

Key output fields:

- `positions_total`
- `placeholder_errors`
- `nonword_errors`
- `length_errors`
- `plausible_or_bad_delta_errors`
- `plausible_error_rate_pct`

With `--strict`, exit code is non-zero if any error is found.

### 4.1 CLI Arguments for `assess_output.py`

Usage shape:

```bash
python assess_output.py [-h] -i INPUT -o OUTPUT [-p PARAMS] [--min-delta MIN_DELTA] [--max-examples MAX_EXAMPLES] [--strict]
```

Arguments:

| Argument | Required | Meaning |
|---|---|---|
| `-h`, `--help` | no | Show help and exit. |
| `-i`, `--input` | yes | Source input file used for generation contexts (`.txt` or `.csv`). |
| `-o`, `--output` | yes | Generated `delim` output file to evaluate (`.txt` or `.csv`). |
| `-p`, `--params` | no | Params file used to load the model adapter. Default: `params_en.txt`. |
| `--min-delta` | no | Minimum accepted delta. Default: `0.0`. |
| `--max-examples` | no | Maximum number of failure examples printed. Default: `12`. |
| `--strict` | no | Return non-zero exit code on any detected error. |

## 5. Input File Format

Accepted input is delimited text with:

1. `tag`
2. `id`
3. `sentence`
4. optional labels (`0 1 2 ...`)

Example:

```csv
sample;1;The cat sat on the mat.;0 1 2 3 4 5
sample;2;Maria bought flowers for Sunday.;0 1 2 3 4
sample;3;القطة جلست على السجادة
```

Notes:

- Delimiter and header are auto-detected.
- If labels are missing, token indices are auto-generated.
- Label count must match token count.

## 6. Output Columns

`delim` output columns:

1. tag
2. id
3. original sentence
4. distractor sequence
5. label sequence

`ibex` output: one Maze item line per sentence for direct PCIbex insertion.

## 7. Parameter Meanings

See [[Config Reference]] for full parameter-by-parameter behavior and tuning order.

## 8. Performance Tuning (Hyper-Speed)

The latest version includes a **Parallel Batch Engine** that provides a ~100x speedup on modern hardware.

*   **Parallel Batching (v3)**: The system uses **KV-Caching** (The "Master Key" strategy). It calculates the linguistic context of the sentence once and reuses that memory for all 1,500 candidates. This eliminates 90% of redundant GPU work.
*   **Selective Slicing**: The forward pass only calculates the probabilities for the target token, reducing the VRAM "scratchpad" from 3.2 GB to 50 MB.
*   **Batch Tagging (CPU)**: The system uses `nlp.pipe` to tag 1,500 candidates at once, eliminating the CPU bottleneck.
*   **Focused Memory**: Uses a sliding window for context to maintain constant speed.

### Performance Comparison (for 1,500 candidates):
*   **Legacy Model**: ~6 seconds per word.
*   **Hyper-Speed v1**: ~0.5 seconds per word.
*   **Hyper-Speed v3 (Cache Master)**: ~0.04 seconds per word (Current).

## 9. High-End Machine Optimization

If you are running on a machine with a high-end GPU (e.g., RTX 3090, 4090, A100, or H100), you can push the system even further:

### Proposed Enhancements for Workstations:
1. ## Very Long / Rare Words Output the "Wort" Fallback

If you see structural fallbacks like `Wort` explicitly injected into your output instead of real distractors, it means your candidate dictionary completely dried up for that specific token. This almost exclusively happens with very long or very rare words ($len > 14$).

**The Cause:**
The generator tries to search near the Zipf frequency of the target word. A very rare word (e.g. Zipf < 2.0) might have no exact matches in the dictionary. 

**The Fix:**
1. **Linguistic Relaxation**: The system now automatically relaxes Part-of-Speech matching if no candidates are found. For example, if "Berlin" (PROPN) finds 0 candidates, it will now automatically look for `NOUN` distractors instead of failing.
2. **Frequency Widening**: Ensure your `max_freq_widen` parameter is set high enough (e.g. `12` or `15`).

## CUDA Out of Memory (OOM) or "Collapse"

If the script crashes with a "CUDA error: out of memory" or slows down significantly, you are likely hitting memory fragmentation.

**The Stability Fix (Hyper-Speed v3):**
The latest engine uses **KV-Caching** and **Selective Slicing**. 
- **Context Caching**: Instead of recalculating the context for every distractor, the system caches the "Master Key" (hidden states) for the preceding sentence.
- **Slicing**: Only the target token's logits are materialized, saving 98% of VRAM compared to the legacy approach.
- **Batching**: You can comfortably use `batch_size: 256` or more on any modern GPU.

If you still hit OOM:
1. Reduce the `batch_size` in your parameter file to `128` or `64`.
2. Ensure no other GPU-heavy apps (like Chrome or 3D software) are running.

## 10. German Casing & Orthography Perfection

The German pipeline includes specific features to handle orthography-driven Maze experiments (where you want to eliminate casing "giveaways").

### 10.1 Target-Based Casing Proxy
When `language: "de"` is active, the system uses the target word's casing as a selection proxy:
- **Titlecase Target**: The software searches for **Nouns** (`NOUN`/`PROPN`).
- **Lowercase Target**: The software prioritizes **Non-Nouns** (`VERB`, `ADJ`, etc.).

This ensures that the distractor matches the visual casing of the target, provided a grammatically correct candidate exists for that length/frequency.

### 10.2 Curated Expansion Pool (`include_de.txt`)
German is naturally noun-heavy (~85% of dictionaries). To ensure a healthy supply of lowercase distractors for verbs and adjectives, a curated list `include_de.txt` is provided.
- **VIP Status**: Words in this file bypass all frequency and Zipf filters.
- **Priority**: The generator always checks this pool first when searching for lowercase candidates.

### 10.3 Contextual Tagging (Stanza Frames)
To resolve noun misclassification (e.g., a capitalized verb at the start of a sentence), the software tags candidates inside a **Neutral Sentence Frame**:
`"Das ist ein {word}."`
This forces the Stanza neural engine to see the word in a syntactic position where nouns are expected, resulting in ~99% accuracy for German orthography.
