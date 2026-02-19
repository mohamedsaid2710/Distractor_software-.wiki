You should edit parameters for each experiment. The same file can behave differently depending on selection mode.

Main parameter files:

- English: `params.txt`
- German: `params_de.txt`

Each file is `key: value`.

Required keys (parser-level):

- `min_delta`
- `min_abs`
- `num_to_test`

## Selection Modes (Most Important)

The key `force_max_surprisal` changes which other parameters matter most.

### Mode A: Threshold-first

`force_max_surprisal: False`

Behavior:

- candidates are tested in order
- first candidate meeting threshold is accepted
- if none meet threshold, best fallback is used

Main active quality keys:

- `min_abs`
- `min_delta`
- `absolute_threshold_only`
- `num_to_test`
- `match_surprisal`
- `max_repeat`

Threshold formulas:

- default: `target_threshold = max(min_abs, target_surprisal + min_delta)`
- with `absolute_threshold_only: True`: `target_threshold = min_abs`

### Mode B: Max-implausibility

`force_max_surprisal: True`

Behavior:

- candidates are ranked by contextual implausibility (higher surprisal is better)
- strongest tested candidate is selected

Main active quality keys:

- `num_to_test` (most important)
- `max_repeat`
- vocabulary filters (`min_zipf`, `lowercase_only`, `min_word_len`, `exclude_words`)

Keys that are mostly not driving selection in this mode:

- `min_abs`
- `min_delta`
- `absolute_threshold_only`
- `match_surprisal`

## Vocabulary and Word-Quality Controls

| Parameter | Purpose | Notes |
|---|---|---|
| `min_zipf` | Minimum frequency allowed | Higher value removes rare words, but reduces candidate pool |
| `lowercase_only` | Prefer lowercase lexical entries | Helps avoid proper-name artifacts |
| `min_word_len` | Minimum distractor length | Filters short non-word-like tokens |
| `exclude_words` | Manual denylist file | Best place for experiment-specific removals |
| `exclude_propn_candidates` | Optional POS-based proper noun filter | Requires spaCy German model |
| `include_words` | Optional vocabulary restriction | Used by English dictionary; currently not enforced by German Zipf dictionary path |

## Candidate Pool / Reuse Controls

| Parameter | Purpose | Practical effect |
|---|---|---|
| `num_to_test` | Number of candidates scored per position | More quality, more runtime |
| `max_repeat` | Max reuse count for same distractor | Lower value reduces repetition but can force weaker later choices |

If you see repeated warnings `Could not find enough distractors`, the pool is too tight for current settings. Reduce `num_to_test` or relax vocabulary filters.

## Pipeline Wiring Keys

| Parameter | Purpose |
|---|---|
| `dictionary_loc`, `dictionary_class` | Distractor dictionary implementation |
| `threshold_loc`, `threshold_name` | Length/frequency threshold function |
| `model_loc`, `model_class` | Language model adapter |
| `hf_model_name` | HF model ID (online) or local path (offline) |
| `apply_postcase` | Post-casing pass for output tokens (`True`/`False`/unset auto) |

Offline model paths:

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`

## Practical Tuning Order (German)

For better non-continuation quality:

1. increase `num_to_test`
2. set `force_max_surprisal: True`
3. tune `max_repeat` (usually `2` or `3`)

For cleaner word-like distractors:

1. raise `min_zipf` (for example `3.0 -> 3.5`)
2. keep `lowercase_only: True`
3. keep `min_word_len >= 3`
4. expand `exclude_words`

For stricter threshold behavior (only in Mode A):

1. increase `min_abs` (absolute threshold)
2. or increase `min_delta` (relative threshold)
