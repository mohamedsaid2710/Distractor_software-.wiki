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

### Read the quality report first
Every run writes `<output>.report.csv` and prints a summary. Before changing any
parameter, look at which criterion is actually failing — they pull against each
other, so "fixing" the wrong one makes the output worse:

```
    all positions          n=47   length 44/47  frequency 29/47  surprisal 38/47  relaxed 9/47
    content (Zipf<=6)      n=31   length 31/31  frequency 29/31  surprisal 25/31  relaxed 7/31
    function (Zipf>6)      n=16   length 13/16  frequency  1/16  surprisal 16/16  relaxed 0/16
```

The two groups characteristically fail in opposite directions. Content words are
frequency-matched but can miss the surprisal floor. High-frequency function words
clear the floor easily and **cannot** be frequency-matched: there are very few
two- and three-letter words at Zipf 7, and they are all other function words.
That is a property of the language, not a misconfiguration.

The `relaxation` column names which constraint was loosened for each position, so a
borderline item can be found and replaced rather than silently shipped.

### Too many positions "relaxed"
Selection relaxes in named steps only when nothing admissible is left. In order of
preference:

1. **Lower `min_pool_size`** — the difficulty dial. Retrieval stops relaxing once
   the pool reaches this size, so a smaller value keeps the frequency band tight
   and a larger one buys higher-surprisal candidates. Each params file carries the
   measured curve.
2. Raise `len_tolerance` to `1`.
3. Lower `min_abs`, or `min_abs_short` for short targets specifically.
4. Lower `min_zipf` slightly.

If the target is very long (>14 characters) the dictionary may simply hold no
length match; English and Arabic clamp targets at 15 characters, German does not.

### "no candidate met the surprisal threshold"
- **Status**: non-fatal. The distractor came from the fallback cascade. The message
  names the item and label, and the report's `used_fallback` and `relaxation`
  columns mark the position.
- **Fix**: as above. `min_abs_short` exists because a flat absolute floor is
  unreachable for function words — English `min_abs: 25` asks for p ≤ 3e-8.

### "no admissible candidate at any relaxation"
- **Status**: this one needs attention. The position emitted the `x-x-x` placeholder
  because no real word survived even the loosest admissibility, and it is flagged
  `is_placeholder` in the report. Earlier versions emitted the literal string
  `"wort"`/`"word"` here, which reads as a genuine distractor and corrupted the item
  silently.
- **Fix**: usually an over-tight `len_tolerance` combined with a rare target length,
  or an exclude list that removed the whole pool.

### Missing or stale POS lexicon
POS tags come from `models/*_code/*_pos_lexicon.json`, built by `build_lexicon.py`.
Generation never writes them.

```bash
uv run python build_lexicon.py --lang de     # --dry-run to see what would change
```

If no artifact is present the loader falls back to the legacy `*_pos_cache.json` and
says so on stdout. That fallback keeps a machine with no taggers working, but the
legacy files were written append-only and cannot self-correct — rebuild when you
can. Deleting an artifact reverts to the legacy file.

---

## 4. Linguistic Quality

### Demonyms and geopolitical terms in the output

`italian`, `soviet`, `libyan`, `dresdner`, `عراقية` — these are adjectives, not proper
nouns, so no POS filter removes them, and they make poor Maze distractors for the same
reason a proper noun does.

For **English**, `build_lexicon.py --lang en` marks anything spaCy's NER labels `NORP`
(nationalities, religious and political groups) as PROPN, so `exclude_propn_candidates`
removes it. On the shipped sample that took such terms from 7 of 47 positions to 0, and
a probe of 14 demonyms against 9 ordinary words found 12 with no false positives.

**German and Arabic have no equivalent check** — `dresdner` and `erfurter` still appear.
`exclude_de.txt` / `exclude_ar.txt` are the mechanism there.

NER does not catch everything even in English (`isis` is tagged a common noun). Add
individual words to `exclude_{en,de,ar}.txt`; that is the intended fix, in every
language.

### Noun Casing Failures (German)
If nouns are lowercase or non-nouns are capitalized:
- **Use `match_casing_only: True`** (the default in `params_de.txt`). It mirrors the
  target's capitalisation, which is grammatical because the candidate pool is already
  split NOUN / !NOUN for the slot — and unlike the POS route it **cannot fail open on
  a lexicon miss**. Failing open is what produced lowercased nouns: an unknown word
  defaults to "not a noun", i.e. lowercase, even in a noun slot.
- **Stale lexicon tags**: with `match_casing_only: False` the casing logic trusts the
  POS lexicon, so a noun stored as VERB/ADJ is lowercased. Rebuild with
  `uv run python build_lexicon.py --lang de`. The build writes a new artifact and
  leaves the legacy cache untouched, so it is reversible by deleting one file.
- **Note on the target**: mirroring reproduces the *input's* casing. If a stimulus
  file writes a German noun in lowercase, its distractor will be lowercase too. That
  is deliberate — a casing mismatch between the two Maze alternatives is a visual
  giveaway — but it means input casing errors propagate.
- **Language not set**: ensure `language: "de"` is set in the params file.
- **Manual Overrides**: If a word categorization is persistently incorrect, add it to the manual-overrides file to bypass neural tagging. **This file is not shipped — create it yourself** at the path given by `pos_overrides` (default: `pos_overrides.txt` in the repo root), one `word POS` pair per line:
  ```txt
  # word  UPOS
  beheben VERB
  Liebe   NOUN
  ```
  A missing file is not an error; it is simply skipped.

### Nouns Over-Represented as Distractors (German)
- Usually the same stale-lexicon problem in the opposite direction: real verbs and adjectives stored as `X` are rejected as candidates, starving the non-noun pool. Rebuild with `uv run python build_lexicon.py --lang de`. This was a real defect until 2026-08-20: capitalising a German verb before tagging (necessary to detect proper nouns) makes HanTa return `NNI`, a nominalised infinitive, which was not in the STTS map and so became `X` — 3,064 words of the German lexicon, now 180.
- `PROPN`/`X` cache entries are automatically excluded from the emergency fallback pools, so junk fragments and proper names cannot fill the gap.

### Semantic Overlap (Synonyms)
- **Fix**: Enable `semantic_filter: True` (requires fastText).
- **Threshold**: Lower the `semantic_threshold` (e.g., `0.30`) to be more aggressive in rejecting synonyms.
