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

## 2. Resource & Memory Errors

### CUDA Out of Memory (OOM)
If the script crashes with a "CUDA error: out of memory":
- **Reduce `batch_size`**: Set `batch_size: 64` or `32` in your parameters.
- **Clear VRAM**: Close other GPU-intensive applications (Chrome, 3D software).
- **Proactive Tagging**: High-speed batch tagging requires significant RAM. If on a limited machine, consider small batches.

---

## 3. Output Logic Issues

### "Wort" Fallback Injected
If you see the word `Wort` explicitly in your output:
- **The Cause**: The candidate dictionary dried up for a very long or very rare word (usually Length > 14).
- **The Fix**: Increase `max_freq_widen` (e.g., set it to `20`) or slightly increase `len_tolerance`.
- **Note**: If this appears for simple German words, your `german_pos_cache_v2.json` may be missing or corrupted. Re-run `download_model.py` or check the `models/german_code/` directory.

- **Fix**: Ensure `models/english_code/english_pos_cache.json` exists. The system uses this to avoid expensive runtime SpaCy tagging for every candidate.

### "Could not find enough distractors"
- **Status**: This is typically a non-fatal warning indicating that the retrieval stage had to relax constraints (length/frequency) to meet the `num_to_test` requirement. 
- **Recommendation**: Lower `num_to_test` or relax the frequency floor by decreasing `min_zipf`.

---

## 4. Linguistic Quality

### Noun Casing Failures (German)
If nouns are lowercase or non-nouns are capitalized:
- **Stale cache tags (most common cause)**: the casing logic trusts `german_pos_cache_v2.json`; a noun stored there as VERB/ADJ will be lowercased. Back the file up, then re-verify every entry against HanTa with `python3 scripts/maintenance_de.py`.
- **Stanza Frames**: Ensure your `language: "de"` is correctly set in params.
- **Cache Missing**: The software relies on `german_pos_cache_v2.json`. Ensure this file exists in `models/german_code/`.
- **Manual Overrides**: If a word categorization is persistently incorrect, manually add it to `pos_overrides.txt` to bypass neural tagging.

### Nouns Over-Represented as Distractors (German)
- Usually the same stale-cache problem in the opposite direction: real verbs/adjectives stored as `X` are rejected as candidates, starving the non-noun pool. Run `python3 scripts/maintenance_de.py`.
- `PROPN`/`X` cache entries are automatically excluded from the emergency fallback pools, so junk fragments and proper names cannot fill the gap.

### Semantic Overlap (Synonyms)
- **Fix**: Enable `semantic_filter: True` (requires fastText).
- **Threshold**: Lower the `semantic_threshold` (e.g., `0.30`) to be more aggressive in rejecting synonyms.
