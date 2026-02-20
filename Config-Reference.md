# Config Reference

This page documents what each params key does in the current code.

Default files:

- English: `params.txt`
- German: `params_de.txt`

Format:

- one `key: value` per line
- booleans can be `True` / `False`

Required keys (parser-level):

- `min_delta`
- `min_abs`
- `num_to_test`

## 1. Selection Modes (Core Behavior)

`force_max_surprisal` controls candidate selection logic.

### Mode A: Threshold-First

`force_max_surprisal: False`

Behavior:

- candidates are checked in sequence
- first candidate that passes threshold is selected
- if no candidate passes, fallback chooses the best available candidate

Threshold target:

- if `absolute_threshold_only: False`: `target = max(min_abs, target_surprisal + min_delta)`
- if `absolute_threshold_only: True`: `target = min_abs`

Main drivers in this mode:

- `min_abs`
- `min_delta`
- `absolute_threshold_only`
- `num_to_test`
- `max_repeat`
- `match_surprisal`

### Mode B: Max-Implausibility

`force_max_surprisal: True`

Behavior:

- tested candidates are ranked by implausibility in context
- best-ranked candidate is selected

Main drivers in this mode:

- `num_to_test` (most important)
- lexical filters (`min_zipf`, `lowercase_only`, `min_word_len`, `exclude_words`, `exclude_propn_candidates`)
- `max_repeat`

Less decision-driving in this mode:

- `min_abs`
- `min_delta`
- `absolute_threshold_only`
- `match_surprisal`

## 2. Placeholder and Length Policy

| Parameter | Meaning | Default if omitted |
|---|---|---|
| `first_token_placeholder` | If `True`, position `[0]` is an x-placeholder token; if `False`, position `[0]` is a real distractor word. | `True` |
| `enforce_length_match` | Enforces distractor length matching target length during selection. | `True` |

When `first_token_placeholder: True`, the first token is length-matched placeholder form (`x`, `x-x`, `x-x-x`, ...), not always fixed `x-x-x`.

## 3. Lexical Quality Controls

| Parameter | Meaning |
|---|---|
| `min_zipf` | Minimum frequency floor (higher value removes rarer words). |
| `lowercase_only` | Restrict dictionary candidates to lowercase forms where supported. |
| `min_word_len` | Minimum candidate word length kept in dictionary filtering. |
| `exclude_words` | Path to denylist file (one token per line). |
| `include_words` | Optional path used as an extra exact-length fallback pool during selection; in English dictionary mode it also acts as a whitelist. |
| `exclude_propn_candidates` | Optional POS-based proper-noun filtering during candidate selection (requires German spaCy model). |

## 4. Pool Size and Reuse

| Parameter | Meaning |
|---|---|
| `num_to_test` | Number of candidate distractors evaluated per position. |
| `max_repeat` | Maximum reuse count for the same distractor across items (`0` means no repeat limit). |

If you frequently see `Could not find enough distractors`, pool constraints are too tight for the requested `num_to_test`.

## 5. Model and Pipeline Wiring

| Parameter | Meaning |
|---|---|
| `dictionary_loc`, `dictionary_class` | Module/class used to build distractor dictionary. |
| `threshold_loc`, `threshold_name` | Module/function returning length/frequency target windows. |
| `model_loc`, `model_class` | Model adapter module/class. |
| `hf_model_name` | Hugging Face model ID (online) or local model path (offline). |
| `device` | Preferred device string for model scoring (`"cuda"` or `"cpu"`). |
| `apply_postcase` | Output post-casing pass (`True` / `False` / omitted for auto-detect). |
| `use_wordfreq` | Legacy key; currently not decision-driving in the active code path. |

Offline model paths:

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`

## 6. Practical Tuning Order (German)

For stronger non-continuation behavior:

1. Increase `num_to_test`.
2. Optionally switch to `force_max_surprisal: True`.
3. Tune `max_repeat`.

For cleaner familiar words:

1. Raise `min_zipf`.
2. Keep `lowercase_only: True`.
3. Keep `min_word_len >= 3`.
4. Expand `exclude_words`.

For stricter thresholding (Mode A):

1. Raise `min_abs`.
2. Raise `min_delta`.
