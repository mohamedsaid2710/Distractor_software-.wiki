# Config Reference

Parameter files are experiment-specific. The same keys can behave differently depending on selection mode.

Default files:

- English: `params.txt`
- German: `params_de.txt`

Format:

- one `key: value` pair per line

Required parser-level keys:

- `min_delta`
- `min_abs`
- `num_to_test`

## 1. Selection Modes (Most Important)

`force_max_surprisal` controls how candidates are chosen and which parameters drive quality.

### Mode A: Threshold-First

`force_max_surprisal: False`

Behavior:

- candidates are tested in sequence
- first candidate that satisfies threshold is selected
- if none satisfies, a fallback candidate is used

Primary quality keys:

- `min_abs`
- `min_delta`
- `absolute_threshold_only`
- `num_to_test`
- `match_surprisal`
- `max_repeat`

Threshold equations:

- default: `target_threshold = max(min_abs, target_surprisal + min_delta)`
- if `absolute_threshold_only: True`: `target_threshold = min_abs`

### Mode B: Max-Implausibility

`force_max_surprisal: True`

Behavior:

- tested candidates are ranked by implausibility in context
- highest-ranked tested candidate is selected

Primary quality keys:

- `num_to_test` (most important)
- `max_repeat`
- lexical filters: `min_zipf`, `lowercase_only`, `min_word_len`, `exclude_words`

Keys that are mostly not decision-driving in this mode:

- `min_abs`
- `min_delta`
- `absolute_threshold_only`
- `match_surprisal`

## 2. Lexical Quality Controls

| Parameter | Purpose | Notes |
|---|---|---|
| `min_zipf` | Minimum frequency floor | Higher value removes rare words but shrinks the pool |
| `lowercase_only` | Restrict candidate forms to lowercase | Reduces proper-name and casing artifacts |
| `min_word_len` | Minimum candidate length | Helps avoid short non-word-like tokens |
| `exclude_words` | Manual denylist file | Preferred for experiment-specific removals |
| `exclude_propn_candidates` | Optional POS proper-noun filter | Requires German spaCy model |
| `include_words` | Optional whitelist path | Used by English dictionary; not enforced by current German Zipf path |

## 3. Candidate Pool and Reuse

| Parameter | Purpose | Practical effect |
|---|---|---|
| `num_to_test` | Number of candidates scored per token position | Higher quality potential, higher runtime |
| `max_repeat` | Max allowed reuse of a distractor | Lower values reduce repetition but may force weaker choices |

If you repeatedly see `Could not find enough distractors`, the candidate pool is too tight for current settings. Reduce `num_to_test` or relax lexical filters.

## 4. Pipeline Wiring Keys

| Parameter | Purpose |
|---|---|
| `dictionary_loc`, `dictionary_class` | Distractor dictionary backend |
| `threshold_loc`, `threshold_name` | Length/frequency threshold function |
| `model_loc`, `model_class` | Language model adapter |
| `hf_model_name` | Hugging Face model ID (online) or local path (offline) |
| `apply_postcase` | Post-casing pass on output tokens (`True` / `False` / unset auto) |

Offline model paths:

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`

## 5. Practical Tuning Order (German)

For stronger non-continuation behavior:

1. Increase `num_to_test`.
2. Use `force_max_surprisal: True`.
3. Tune `max_repeat` (often `2` to `4`).

For cleaner, familiar-looking words:

1. Raise `min_zipf` (for example `3.0 -> 3.5`).
2. Keep `lowercase_only: True`.
3. Keep `min_word_len >= 3`.
4. Expand `exclude_words`.

For stricter thresholding (Mode A only):

1. Raise `min_abs`.
2. Raise `min_delta`.
