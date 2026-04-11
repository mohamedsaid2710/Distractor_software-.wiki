# Troubleshooting & Common Issues

Technical solutions for common errors in the distractor generation pipeline.

---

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

### "Could not find enough distractors"
- **Warning**: This is usually a non-fatal warning.
- **Fix**: Lower `num_to_test` or relax the Zipf frequency band by lowering `min_zipf`.

---

## 4. Linguistic Quality

### Noun Casing Failures (German)
If nouns are lowercase or non-nouns are capitalized:
- **Stanza Frames**: Ensure your `language: "de"` is correctly set in params.
- **Cache Missing**: The software relies on `german_pos_cache_v2.json`. Ensure this file exists in `models/german_code/`.
- **Supreme Shield**: If a word is persistently wrong, manually add it to `pos_overrides.txt`.

### Semantic Overlap (Synonyms)
- **Fix**: Enable `semantic_filter: True` (requires fastText).
- **Threshold**: Lower the `semantic_threshold` (e.g., `0.30`) to be more aggressive in rejecting synonyms.
