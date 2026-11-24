Each language has one params file in `config/` (`params_en.txt`, `params_de.txt`,
`params_ar.txt`). The shipped files are the recommended starting point; their comments
say what each line does. To make your own, copy one and change values.

## Format

- One `key: value` per line; `#` starts a comment.
- `True`/`False` unquoted, numbers with a dot (`1.0`), `null` for "none".
- Required: `language` (`en`, `de` or `ar`), `min_delta`, `min_abs`, `num_to_test`.
- The run stops on an unknown key (with a "did you mean" hint), a key set twice, a
  value of the wrong type, or a removed key.
- A file name in `exclude_words` is looked up relative to the folder you run from,
  then next to the params file, then in `config/`.

## How a distractor is chosen

1. **Candidates.** Real words of the target's length (± `len_tolerance`) within a
   frequency band of ± `freq_tolerance` Zipf around the target. The band is widened in
   steps of `freq_widen_step` until there are `min_pool_size` words, at most
   `max_freq_widen` times.
2. **Rules.** A candidate is dropped if it is the target, contains the target, is on
   the exclude list, was used `max_repeat` times, is a proper noun
   (`exclude_propn_candidates`), has the wrong POS (`pos_match`), is too similar in
   meaning (`semantic_filter`), or uses letters outside the language's alphabet.
3. **Threshold.** Each position must reach
   `max(min_abs, target surprisal + min_delta)` bits, plus `early_position_boost` and
   `short_word_boost` where they apply. A candidate's surprisal is its lowest across
   all sentences of the item.
4. **Choice.** The most surprising candidate that reaches the threshold. For targets
   of 4 letters or fewer, one of the 150 best is drawn at random (reproducible with
   `seed`), so the same few short words do not repeat.
5. **Fallback**, if none reaches the threshold. The same steps in every language, each
   keeping all rules from step 2 and taking the most surprising word:
   `below-threshold` (best of the pool) → `nearest-frequency` (only if the pool had no
   usable word) → `repeats-allowed` (if `allow_banned_fallback`, or for short targets)
   → `none-admissible` (`x-x-x`). The report's `relaxation` column names the step.

## Keys

Defaults apply when a key is left out.

### Surprisal thresholds

| Key | Default | Meaning |
|---|---|---|
| `min_delta` | required | bits the distractor must exceed the target's surprisal by |
| `min_abs` | required | minimum surprisal in bits |
| `min_abs_short` | `min_abs` | `min_abs` for short targets (≤ `short_word_max_len` letters); a high flat floor is unreachable for function words |
| `short_word_max_len` | `3` | targets this short count as short words |
| `short_word_boost` | `0` | extra bits required for short targets |
| `early_position_boost` | `0` | extra bits required at the first positions, where the model has little context |
| `early_position_count` | `2` | how many positions after the first word get that boost |

### Candidates

| Key | Default | Meaning |
|---|---|---|
| `num_to_test` | required | candidates scored per position |
| `min_pool_size` | `60` | widen the band until the pool has this many words. Smaller keeps frequency matching tight; larger allows rarer, more surprising words |
| `freq_tolerance` | `1.0` | band half-width in Zipf around the target |
| `freq_widen_step` | `0.1` | Zipf added to each side per widening step |
| `max_freq_widen` | `9` | maximum widening steps (`0` = none) |
| `short_word_freq_match` | `False` | `False`: short function-word targets (*the*, *der*, *في*) get no band, only the floor below; no other word is that frequent. Length is still matched |
| `short_word_band_floor` | `4.0` | lowest Zipf for those targets |
| `min_zipf` | `3.0` | lowest candidate frequency |
| `short_word_min_zipf` | `3.5` | lowest frequency for candidates under 5 letters |
| `min_word_len` | `3` (en, de), `2` (ar) | shortest candidate |
| `len_tolerance` | `0` | allowed length difference |
| `enforce_length_match` | `True` | require the length match |
| `exclude_propn_candidates` | `False` | never use proper nouns; independent of `pos_match` |
| `exclude_words` | `exclude_<lang>.txt` | words never used; one per line. This is the fix for any bad distractor |
| `lowercase_only` | `True` | English only: use only words wordfreq lists in lowercase |
| `include_words` | `null` | English only: a word list to use as candidates instead of wordfreq's list |

### Part of speech

| Key | Default | Meaning |
|---|---|---|
| `pos_match` | `0` | `0` off; `1` noun with noun, non-noun with non-noun; `2` same class (PROPN = NOUN, AUX = VERB, SCONJ = CCONJ) |
| `pos_min_share` | `0` | use a candidate only if its main POS covers at least this share of its uses (`0.8` in the shipped files); keeps ambiguous words out |

The target's POS comes from the input sentence (spaCy for English, Stanza for German
and Arabic), or the lexicon if the tagger gives none. A candidate's POS comes from the
lexicon (see [[Models Map]]). With `pos_match` ≥ 1, a candidate without a tag is not
used. If the target has no tag either, the position is not constrained and the report
says `unknown`.

### Semantic filter

| Key | Default | Meaning |
|---|---|---|
| `semantic_filter` | `False` | reject candidates similar in meaning to the target (fastText; ~7 GB per language, 16 GB RAM) |
| `semantic_threshold` | `0.35` | highest cosine similarity allowed; lower is stricter |

The threshold is applied exactly as set. If the vectors cannot be loaded, the run stops.

### Repeats and placeholder

| Key | Default | Meaning |
|---|---|---|
| `max_repeat` | `0` | how often one distractor may be used in the whole run (`0` = no limit) |
| `repeat_exempt_max_len` | `4` | words this short may repeat freely (`0` = limit all) |
| `allow_banned_fallback` | `False` | last resort: allow repeated words |
| `first_token_placeholder` | `True` | the first word gets `x-x-x`; `False` gives it a random admissible word (it cannot be scored) |

### Output

| Key | Default | Meaning |
|---|---|---|
| `seed` | `12345` | same input and seed give the same output; `null` = random |
| `write_report` | `True` | write `<output>.report.csv` |

### Model and hardware

| Key | Default | Meaning |
|---|---|---|
| `language` | required | `en`, `de` or `ar` |
| `hf_model_name` | per language | Hugging Face model id or a local folder |
| `context_window` | `null` | left-context tokens used for scoring (`null` = all) |
| `device` | auto | `cuda`, `cpu` or `mps`; an unavailable device falls back to CPU with a warning |
| `model_batch_size` | `256` | candidates per model pass; lower on CPU (`32`) or if out of memory |
| `chunk_size` | `512` | candidates processed per batch |
| `nlp_batch_size` | `256` | sentences per tagger batch |
| `use_gpu` | `True` | let Stanza use the GPU |

### Advanced: replacing components

`dictionary_loc`/`dictionary_class`, `model_loc`/`model_class` and
`threshold_loc`/`threshold_name` replace the class or function the pipeline uses for
the language. They are not needed normally; the pipeline picks them from `language`.

### Removed keys

These stop the run with a message saying what to do: `force_max_surprisal`,
`match_surprisal`, `absolute_threshold_only`, `pool_size_factor`, `proactive_tagging`,
`json_min_zipf`, `match_noun_pos`, `match_casing_only`, `pos_overrides`,
`apply_postcase`, `batch_size` (now `model_batch_size`), `spacy_batch_size` (now
`nlp_batch_size`).
