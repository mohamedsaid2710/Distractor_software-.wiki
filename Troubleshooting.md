# Troubleshooting & Common Issues

Technical solutions for common errors in the distractor generation pipeline.

---

## 🛠️ General Issues

## 1. Environment & Dependencies (uv)

### "ModuleNotFoundError"
If you see missing modules (e.g., `stanza`, `fasttext`), ensuring your environment is synced:
```bash
uv sync
```

### "Python Version Mismatch"
This project requires **Python 3.12+**. Verify with:
```bash
uv run python --version
```

---

## 2. Hardware & Memory Errors

### "Found no NVIDIA driver on your system"
The params files ship with `device: "cuda"` because generation is far faster on a
GPU. Since **v1.0.1** this no longer aborts the run on a CPU-only machine: the
device is probed at load time, and an unavailable one logs

```
WARNING  CUDA requested but unavailable on this machine; falling back to CPU.
```

before continuing on CPU. If you are on an older version, set `device: "cpu"`
manually or delete the `device` line to auto-detect.

For CPU runs also lower the batch sizes — each params file carries a commented
CPU profile (`model_batch_size: 32`, `nlp_batch_size: 200`, `chunk_size: 512`).
The GPU-tuned values do run on CPU, but they are memory-hungry and slow.

### CUDA Out of Memory (OOM)
If the run crashes with "CUDA error: out of memory":
- **Reduce `model_batch_size`**: try `256`, then `64`. (The legacy key `batch_size`
  is still accepted as a fallback, but `model_batch_size` is the current name.)
- **Reduce `chunk_size`** (e.g. `512`) to shrink the filtering-loop batches.
- **Clear VRAM**: close other GPU-intensive applications.
- **Reduce `nlp_batch_size`**: batch POS tagging is RAM-hungry on limited machines.

---

## 3. Output Logic Issues

### `FALLBACK Stage N` warnings in the log
Selection drops through six named stages when the candidate pool cannot satisfy
the thresholds. Stages 1–4 are routine; **Stages 5 and 6 are worth acting on**:

| Stage | Meaning |
|---|---|
| 1 | Relaxed pool (surprisal threshold dropped) |
| 2 | Full-dictionary exact-length search |
| 3 | Relaxed length matching |
| 4 | Extended frequency & length search |
| 5 | Emergency pool — up to 800 random words |
| 6 | Desperation mode — any word from the pool |

**Fixes**, in order of preference: raise `len_tolerance` to `1`, lower `min_zipf`
slightly, raise `max_freq_widen`, or lower `num_to_test`. If the target is very
long (>14 characters) the dictionary simply may not hold a length match.

### "Could not find a word to meet threshold for item …"
- **Status**: non-fatal. The chosen distractor is the best available candidate, but
  it did not clear `min_abs` / `min_delta`. The logged surprisal tells you by how
  much it missed.
- **Recommendation**: lower `min_abs`/`min_delta`, raise `num_to_test`, or relax
  `min_zipf`. Then re-check with `assess_output.py`.

### Missing POS caches
- English: ensure `models/english_code/english_pos_cache.json` exists — it avoids
  expensive runtime spaCy tagging of every candidate.
- German: ensure `models/german_code/german_pos_cache_v2.json` exists. It is
  **tracked in the repository** as of v1.0.1, so a clean clone always has it; if it
  is missing, restore it with `git checkout -- models/german_code/`.
- Arabic: `models/arabic_code/arabic_pos_cache.json`.

---

## 4. Linguistic Quality

### Noun Casing Failures (German)
If nouns are lowercase or non-nouns are capitalized:
- **Stale cache tags (most common cause)**: the casing logic trusts `german_pos_cache_v2.json`; a noun stored there as VERB/ADJ will be lowercased. Re-verify every entry against HanTa with `uv run python scripts/maintenance_de.py`. The script rewrites the cache in place; since the file is tracked, `git diff` shows exactly what changed and `git checkout --` undoes it.
- **Stanza Frames**: Ensure your `language: "de"` is correctly set in params.
- **Cache Missing**: The software relies on `german_pos_cache_v2.json` in `models/german_code/`.
- **Manual Overrides**: If a word categorization is persistently incorrect, add it to the manual-overrides file to bypass neural tagging. **This file is not shipped — create it yourself** at the path given by `pos_overrides` (default: `pos_overrides.txt` in the repo root), one `word POS` pair per line:
  ```txt
  # word  UPOS
  beheben VERB
  Liebe   NOUN
  ```
  A missing file is not an error; it is simply skipped.

### Nouns Over-Represented as Distractors (German)
- Usually the same stale-cache problem in the opposite direction: real verbs/adjectives stored as `X` are rejected as candidates, starving the non-noun pool. Run `uv run python scripts/maintenance_de.py`.
- `PROPN`/`X` cache entries are automatically excluded from the emergency fallback pools, so junk fragments and proper names cannot fill the gap.

### Semantic Overlap (Synonyms)
- **Fix**: Enable `semantic_filter: True` (requires fastText).
- **Threshold**: Lower the `semantic_threshold` (e.g., `0.30`) to be more aggressive in rejecting synonyms.
