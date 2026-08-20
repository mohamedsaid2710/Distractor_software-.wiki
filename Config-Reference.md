This page explains every params key used by `distract.py` and `assess_output.py`.

Default params files:

- English: `params_en.txt`
- German: `params_de.txt`
- Arabic: `params_ar.txt`

## 1. Format and Parsing Rules

- One `key: value` per line.
- Comments start with `#`.
- Booleans: `True`/`False` (also `true`/`false`).
- Nulls: `None`/`null`.
- Strings can be quoted (`"..."`) or plain text.

Required keys (hard parser requirement in `set_params.py`):

- `min_delta`
- `min_abs`
- `num_to_test`

If any of the required keys is missing, generation and assessment fail at params load.

## 2. Selection Modes (How the core algorithm chooses words)

### Mode A: Threshold-First

`force_max_surprisal: False`

- Candidates are tested in order.
- The first candidate that passes threshold is selected.
- If none pass, fallback picks the best available word from tested/fallback pools.

```mermaid
flowchart TD
    A[Start choose_distractor] --> B[Calculate surprisal targets\napply early_position_boost if applicable]
    B --> B2[Build candidate pool via threshold_func + dictionary]
    B2 --> C{match_surprisal is True?}
    C -- Yes --> D[Score all candidates: find one whose\nmean surprisal is closest to target mean]
    D --> E{Candidate found?}
    E -- Yes --> R1[Apply casing and return]
    E -- No --> F
    C -- No --> F[Iterate candidates in order]
    F --> G{Passes all filters?\nlength / banned / avoid / propn / continuation}
    G -- No --> J{More candidates?}
    G -- Yes --> G2[Compute min surprisal across all contexts]
    G2 --> H[Update best_word if this candidate scores higher]
    H --> I{Meets all surprisal targets?}
    I -- Yes --> R2[Apply casing and return immediately]
    I -- No --> J
    J -- Yes --> F
    J -- No --> K{best_word found?}
    K -- Yes --> M[Use best_word]
    K -- No --> L[Run staged fallback pools, pick best available\nLog warning: could not meet threshold]
    L --> M
    M --> R3[Apply casing and return]
```

Threshold equations:

- If `absolute_threshold_only: False`  
  `target_threshold = max(min_abs, target_surprisal + min_delta)`
- If `absolute_threshold_only: True`  
  `target_threshold = min_abs`

### Mode B: Max-Implausibility

`force_max_surprisal: True`

- Candidates are scored and ranked by implausibility (worst-case surprisal across matched contexts).
- Highest-ranked candidate that **passes the `min_abs` & `min_delta` thresholds** is selected.
- If none pass, the six staged fallback pools are tried in order (see §4, `num_to_test`).

### Frequency vs Surprisal (Important)

- The system is frequency-aware when building candidate pools (length + frequency thresholds).
- If candidate count is below `num_to_test`, the search widens to both lower-frequency and higher-frequency bins.
- Final selection is surprisal-based (Mode A or Mode B logic), not "closest frequency" matching.
- In Zipf dictionary mode, `min_zipf` acts as a hard minimum-frequency floor before selection.

```mermaid
flowchart TD
    A[Start choose_distractor] --> B[Calculate surprisal targets\napply early_position_boost if applicable]
    B --> B2[Build candidate pool via threshold_func + dictionary]
    B2 --> C[force_max_surprisal=True: iterate all candidates\nmatch_surprisal always disabled in Mode B]
    C --> D[Iterate candidates]
    D --> E{Passes all filters?\nlength / banned / avoid / propn / continuation}
    E -- No --> G{More candidates?}
    E -- Yes --> E2[Compute min surprisal across all contexts]
    E2 --> F[Update best_word if this candidate scores higher]
    F --> F2[If is_early and early_boost > 0:\nalso update best_qualified_word if meets boosted target]
    F2 --> G
    G -- Yes --> D
    G -- No --> H1{best_qualified_word exists?}
    H1 -- Yes --> J1[Use best_qualified_word]
    H1 -- No --> H{best_word exists?}
    H -- Yes --> J[Use best_word]
    H -- No --> I[Run staged fallback pools and pick best available]
    I --> J
    J1 --> K[Apply casing and return]
    J --> K
```

## 3. Complete Parameter Catalog

### 3.1 Core Selection Keys

| Key | Type | Required | Default if Omitted | Used In | What It Controls |
|---|---|---|---|---|---|
| `min_delta` | float | yes | n/a | `sentence_set.py` | Margin added to target surprisal when `absolute_threshold_only=False`. Enforced in both Mode A and Mode B. |
| `min_abs` | float | yes | n/a | `sentence_set.py` | Absolute surprisal floor. Enforced in both Mode A and Mode B. |
| `num_to_test` | int | yes | n/a | `wordfreq_distractor.py` | Candidate count requested per token position before fallback widening. |
| `force_max_surprisal` | bool | no | `False` | `sentence_set.py` | Switches between Mode A and Mode B. **Both modes respect `min_abs` and `min_delta`.** |
| `absolute_threshold_only` | bool | no | `False` | `sentence_set.py` | Use `min_abs` alone for threshold. |
| `match_surprisal` | bool | no | `False` | `sentence_set.py` | Mode A only: choose candidate closest to target mean surprisal. |
| `max_repeat` | int | no | `0` | `main.py`, `limit_repeats.py` | Global reuse cap for distractor forms across all items (`0` disables the cap). **Words at or below `repeat_exempt_max_len` characters are exempt** — see that key. |
| `allow_banned_fallback` | bool | no | `False` | `sentence_set.py` | If `True`, final fallback may reuse words that already reached `max_repeat` (legacy behavior). |
| `early_position_boost` | float | no | `0` | `sentence_set.py` | Extra surprisal added to thresholds for early sentence positions (positions 1 through `early_position_count`). Addresses the known issue of plausible distractors at the start of sentences where the LM has little context. |
| `early_position_count` | int | no | `2` | `sentence_set.py` | Number of word positions (after the placeholder) that receive the `early_position_boost`. |

### 3.2 Placeholder and Length Keys

| Key | Type | Required | Default if Omitted | Used In | What It Controls |
|---|---|---|---|---|---|
| `first_token_placeholder` | bool | no | `True` | `sentence_set.py`, `assess_output.py` | If `True`, index `[0]` is an `x` placeholder with length matched to word 1. |
| `enforce_length_match` | bool | no | `True` | `sentence_set.py`, `assess_output.py` | Enforces same-length distractors during selection and QA checks. |

### 3.3 Lexical Pool Quality Keys

| Key | Type | Required | Default if Omitted | Used In | What It Controls |
|---|---|---|---|---|---|
| `exclude_words` | path string | no | `"exclude_en.txt"` | `wordfreq_distractor.py` | Denylist file containing tokens to be excluded from the candidate pool. |
| `include_words` | path string / `None` | no | `None` | `wordfreq_distractor.py`, `sentence_set.py` | **DEPRECATED (German).** Previously utilized for manual token whitelisting. Superseded by the verified linguistic database for German. |
| `pos_overrides` | path string | no | `"pos_overrides.txt"` | `wordfreq_distractor.py` | Path to the **Manual POS Overrides** file. Primary authority for grammatical categorization. |
| `json_min_zipf` | float | no | `params['min_zipf']` | `wordfreq_distractor.py` | Frequency floor for entries retrieved from the fallback linguistic database. |
| `min_zipf` | float | no | class-dependent | `wordfreq_distractor.py` | Minimum frequency threshold for the candidate dictionary. |
| `short_word_min_zipf` | float | no | `3.5` | `wordfreq_distractor.py` | Frequency floor enforced on tokens shorter than 5 characters. |
| `short_word_boost` | float | no | `0` | `sentence_set.py` | Extra surprisal added to the threshold when the *target* is shorter than `short_word_max_len`. |
| `short_word_max_len` | int | no | `3` | `sentence_set.py` | Target length at or below which `short_word_boost` applies. |
| `lowercase_only` | bool | no | `True` | `wordfreq_distractor.py` | Restricts candidate selection to lowercase-only forms in specific dictionaries. |
| `min_word_len` | int | no | `3` (EN/DE), `2` (AR) | `wordfreq_distractor.py` | Minimum character length for candidate tokens. |
| `exclude_propn_candidates` | bool | no | `False` | `sentence_set.py` | Filters candidates categorized as proper nouns (PROPN). |
| `match_noun_pos` | bool | no | `False` | `sentence_set.py` | Enforces grammatical category matching between target and distractor. |
| `len_tolerance` | int | no | `0` | `sentence_set.py` | Permissible character-length variance between target and distractor. |
| `freq_tolerance` | float | no | `1.0` | `wordfreq_distractor.py` | Half-width in Zipf units of the distractor frequency band, centred on the target. `null` restores the old fixed wide band (Zipf 1.30–4.78, extended to include the target). The default used to be "absent", and the absent branch computed a **zero-width** band for any target below Zipf 4.78 — most content words — which starved the tight-band search on every English and Arabic run. |
| `min_pool_size` | int | no | `60` | `wordfreq_distractor.py` | **The difficulty dial.** Retrieval stops relaxing (widening the band, extending the length window, falling back to emergency pools) once the pool reaches this size. It trades frequency matching against implausibility directly: a bigger pool can only be filled by leaving the frequency band, and the words outside it are rarer and so higher-surprisal. Each params file carries the measured curve. |
| `freq_widen_step` | float | no | `0.1` | `wordfreq_distractor.py` | Zipf units added to each side of the band per widening step. With `max_freq_widen: 9` the worst case is ±0.9 Zipf beyond `freq_tolerance`. |
| `pool_size_factor` | float | no | `2.0` with a POS filter, else `1.0` | `wordfreq_distractor.py` | How many candidates to gather relative to `num_to_test`, used only to size the neighbourhood requests. It no longer drives when the tiers fire; `min_pool_size` does. |
| `min_abs_short` | float | no | `min_abs` | `sentence_set.py` | Absolute surprisal floor for targets at or below `short_word_max_len`. A flat `min_abs` is unreachable for function words: English `min_abs: 25` asks for p ≤ 3e-8, which no function word achieves in a plausible slot. For these targets implausibility comes from syntactic category — the pool is already split NOUN / !NOUN — not from extreme surprisal. |
| `seed` | int/null | no | `12345` | `main.py` | Pins every RNG used in selection, so the same input and seed give byte-identical output. `null` restores the old nondeterministic behaviour. |
| `write_report` | bool | no | `True` | `main.py`, `output.py` | Write `<output>.report.csv` beside the stimuli, with per-position length, frequency band membership, achieved vs required surprisal, pool size, widening steps and which relaxation was used. The `delim`/`ibex` files are unaffected. |
| `context_window` | int/null | no | `null` (full) | `models/hf_scorer.py` | Left-context tokens used when scoring, for **both** targets and candidates. Targets previously got up to 1023 tokens while candidates were capped at a hardcoded 64, and the two numbers met in the threshold arithmetic. |
| `repeat_exempt_max_len` | int | no | `4` | `main.py`, `sentence_set.py` | Words this long or shorter are exempt from `max_repeat`. Set to `0` to enforce it at every length; short targets may then run out of admissible candidates. |
| `max_freq_widen` | int | no | `9` | `wordfreq_distractor.py` | Maximum widening steps when the band starves. Each step grows `[min_freq, max_freq]` symmetrically by `freq_widen_step` **Zipf** units. This used to be 1 natural-log unit (~0.43 Zipf) per step, so nine steps widened the band by ±3.9 Zipf — effectively unbounded. `0` disables widening. |
| `semantic_filter` | bool | no | `False` | `sentence_set.py` | Enables semantic dissimilarity filtering using vector embeddings (fastText). |
| `semantic_threshold` | float | no | `0.35` | `semantic_filter.py` | Maximum cosine similarity allowed between target and distractor. |

### 3.4 Pipeline Wiring Keys (Modules, classes, model source)

| Key | Type | Required | Default if Omitted | Used In | What It Controls |
|---|---|---|---|---|---|
| `dictionary_loc` | module string | no | `"wordfreq_distractor"` | `main.py` | Module path for dictionary implementation. |
| `dictionary_class` | class string | no | `"wordfreq_English_zipf_dict"` | `main.py` | Dictionary class inside `dictionary_loc`. |
| `threshold_loc` | module string | no | `"wordfreq_distractor"` | `main.py` | Module path for threshold function. |
| `threshold_name` | function string | no | `"get_thresholds_en"` | `main.py` | Threshold function name. |
| `model_loc` | module string | no | `"models.english_code.model"` | `main.py`, `assess_output.py` | Module path for model adapter class. |
| `model_class` | class string | no | `"EnglishScorer"` | `main.py`, `assess_output.py` | Model adapter class name. |
| `hf_model_name` | model ID or local path | no | class-specific | model adapters | Hugging Face model ID (online) or local directory path (offline). |
| `language` | string (`en`/`de`/`ar`) | no | auto-detected | `sentence_set.py` | Explicit language hint for casing behavior. See `device` in §3.6. |

### 3.5 Casing / Post-Processing Keys

| Key | Type | Required | Default if Omitted | Used In | What It Controls |
|---|---|---|---|---|---|
| `apply_postcase` | bool | no | auto (on for German-like configs) | `sentence_set.py` | Applies language-specific casing normalization to the chosen distractor. For German this is the noun-capitalization pass driven by the distractor's own POS tag. |
| `match_casing_only` | bool | no | `False` | `sentence_set.py`, `wordfreq_distractor.py`, `assess_output.py` | Copies the *target's* casing onto the distractor instead of deriving casing from the distractor's POS. Set in `params_de.txt`. See the detailed note in §4. |

### 3.6 Hardware / Batching Keys

| Key | Type | Required | Default if Omitted | Used In | What It Controls |
|---|---|---|---|---|---|
| `device` | string | no | auto (`cuda` if available, else `cpu`) | `models/hf_scorer.py` | Compute device for the language model. An unavailable device logs a warning and falls back to CPU rather than crashing (since v1.0.1). |
| `model_batch_size` | int | no | `256` (falls back to legacy `batch_size`) | `models/hf_scorer.py`, `sentence_set.py` | Candidates scored per language-model forward pass. |
| `chunk_size` | int | no | `512` | `sentence_set.py` | Size of the internal candidate-processing batches during filtering. |
| `nlp_batch_size` | int | no | `256` | `wordfreq_distractor.py` | Batch size for POS tagging. |
| `use_gpu` | bool | no | `True` | `sentence_set.py` | Whether Stanza may use the GPU. Independent of `device`. |
| `proactive_tagging` | bool | no | `True` | `main.py` | Pre-tags every likely candidate in one batch at startup instead of tagging lazily during selection. Leave on — turning it off makes runs much slower. |

### 3.7 Legacy Aliases and Cosmetic Keys

These are accepted but should not be used in new params files.

| Key | Status |
|---|---|
| `batch_size` | Legacy alias for `model_batch_size`, honoured only if `model_batch_size` is absent. Use `model_batch_size`. |
| `spacy_batch_size` | Legacy alias for `nlp_batch_size`. Use `nlp_batch_size`. |
| `model_name`, `spacy_model` | Read **only** to fill in the startup splash banner in `distract.py`. They do not select a model — `hf_model_name` does. |

> [!WARNING]
> `target_zipf`, `target_is_noun`, `target_exact_length`, and `target_is_capitalized`
> also appear as params keys, but they are **written into the params dict at runtime**
> by `sentence_set.py` to pass state to the threshold function. Do not set them in a
> params file; any value you supply is overwritten per token.

## 4. Detailed Parameter Notes (tuning behavior)

### `min_delta`

- Meaning: required surprisal margin over target in Mode A.
- Higher value: stricter implausibility target, usually better separation, more failures/warnings.
- Lower value: easier acceptance, faster/more stable generation, weaker separation.
- In Mode B: mostly not decision-driving.

### `min_abs`

- Meaning: absolute surprisal floor in Mode A.
- Higher value: pushes distractors toward lower model probability.
- Lower value: increases chance of quick acceptance.
- In Mode B: mostly not decision-driving.

### `num_to_test`

- Meaning: size of candidate pool evaluated per token position.
- Higher value: improved distractor quality, increased processing time.
- Lower value: reduced runtime, higher probability of fallback selection.
- **If the pool dries up:** selection drops through six named fallback stages
  (visible in the log as `FALLBACK Stage 1` … `Stage 6`). Stage 5 samples at most
  800 random words from an emergency pool; Stage 6 accepts any word at all. Seeing
  Stage 5 or 6 in a run is a signal to relax `len_tolerance` or `min_zipf`.

### `force_max_surprisal`

- **Boolean** | Default: `False`
- `False`: threshold-first (Mode A), closer to original “first pass above threshold” behavior.
- `True`: ranking mode (Mode B), picks strongest tested implausibility signal.

### `absolute_threshold_only`

- Mode A only.
- `True`: ignore `min_delta`, use only `min_abs`.
- `False`: use combined threshold `max(min_abs, target + min_delta)`.

### `match_surprisal`

- **Boolean** | Default: `False`
- If `True`, the engine attempts to find a distractor with a surprisal value *closest* to the target's value (within the `min_delta` window), rather than simply maximizing it.
- **Note**: Only active if `force_max_surprisal` is `False`. Use this when you want distractors that are plausible but distinct, rather than extremely context-defying.

### `short_word_boost`

- **Float** | Default: `0.0`
- An extra surprisal penalty added only to words shorter than `short_word_max_len`. 
- **Reasoning**: Very short words (like "the", "in") are often easily guessed. This parameter forces the AI to find even more "surprising" distractors for short targets to prevent giveaways.

### `short_word_max_len`

- **Integer** | Default: `3`
- The length threshold at which `short_word_boost` kicks in.

### `model_batch_size`

- **Integer** | Default: `256`
- The number of candidates scored per pass by the LLM (GPT-2). Increase if you have high VRAM (e.g., `1024` for 24GB+ GPUs).

### `chunk_size`

- **Integer** | Default: `512`
- The size of candidate internal processing batches. Controls memory usage during filtering loops.

### `device`

- **String** | Default: auto — `"cuda"` if a working CUDA device is present, else `"cpu"`.
- Accepts `"cuda"`, `"cpu"`, or `"mps"`.
- Since v1.0.1 an explicit value is *probed* before use: if the requested device is
  unavailable (e.g. a CUDA-tuned params file run on a machine with no NVIDIA driver),
  the run logs a warning and continues on CPU instead of aborting.
- Omit the line entirely to auto-detect. Each shipped params file carries a commented
  CPU profile with smaller batch sizes — GPU-tuned batches run on CPU but are slow
  and memory-hungry.

### `max_repeat`

- Global repeat cap across full run.
- `0`: unlimited reuse (no cap).
- `1`: a distractor is banned after first use.
- Higher values: allow more reuse and reduce pool pressure.
- Enforced strictly by default, including fallback stages.

### `allow_banned_fallback`

- `False` (default): fallback stages still respect `max_repeat`.
- `True`: fallback may reuse banned distractors as a last resort.
- Use only if strict repeat caps make generation fail too often.

### `early_position_boost`

- Meaning: extra surprisal added to the threshold for early sentence positions (positions 1 through `early_position_count`).
- Why: the language model has very little context at the start of a sentence, so distractors at position 2 tend to look plausible. The boost forces the algorithm to pick more clearly-implausible candidates for those positions.
- **Mode A** (`force_max_surprisal: False`): raises the threshold a candidate must exceed to be accepted immediately.
- **Mode B** (`force_max_surprisal: True`): only candidates that meet the boosted threshold qualify for the "best" ranking. If none qualify, falls back to the highest-surprisal candidate regardless.
- `0`: disabled (default); no extra threshold.
- `5`: moderate boost; recommended starting value.
- Higher values: stricter, may increase fallback rate for early positions.

### `early_position_count`

- Meaning: how many word positions (after the placeholder) receive the boost.
- `2` (default): boosts positions 1 and 2 (second and third words).
- `1`: boosts only position 1 (second word only).
- Higher values: extends the boost further into the sentence.

### `first_token_placeholder`

- `True`: the first token is a fixed `x-x-x` placeholder, the standard Maze convention. It safely bypasses all capitalization and part-of-speech logic. It is **not** length-matched: it used to emit one `x` per character joined by hyphens, which renders at 2n-1 characters — 19 for a 10-letter target.
- `False`: First position gets a real distractor word.

### `enforce_length_match`

- `True`: enforce same stripped length for distractor and target.
- `False`: allow length mismatch (larger pool, weaker form matching).

### `exclude_words`

- Manual cleanup list; fastest way to remove bad lexical items.
- One word per line, compared case-insensitively in dictionary build.
- **Quality tip:** For all languages, the most effective quality improvement is to
  review output runs, identify recurring bad distractors, and add them to the
  exclude file. The exclude list is a living document — keep expanding it.
  See `exclude_en.txt` (English), `exclude_de.txt` (German), and `exclude_ar.txt`
  (Arabic) for examples.

### `include_words` (DEPRECATED for German)

- **DEPRECATED & SUPERSEDED** for German.
- Previously a whitelist parameter utilized to provide short verbs/adverbs to the distractor pool. 
- In the latest German pipeline, the **Manual POS Overrides** (shield logic) and the verified `german_pos_cache_v2.json` (~35k entries, growing append-only) make manual whitelisting unnecessary. The engine algorithmically searches across tens of thousands of pre-cached, appropriately cased tokens.
- **Note:** Remains functional for English and Arabic but is usually unnecessary.

> **German Casing Note:** Although `wordfreq` provides frequency scores, it does not provide grammatical POS tags. German token casing (*Haus*, *Tisch*, *Liebe*) is handled by `apply_postcase` in `sentence_set.py`. The system first cross-references the **Manual POS Overrides** (`pos_overrides.txt`) and then the prebuilt POS lexicon (`models/german_code/german_pos_lexicon.json`, rebuilt with `build_lexicon.py --lang de`; the legacy `german_pos_cache_v2.json` is the fallback when no artifact is present). If the token is entirely unknown, the system utilizes the strict **HanTa** (Hannover Tagger) morphological dictionary to rapidly compute the linguistic category.


### `min_zipf`

- Frequency floor for Zipf-based dictionaries (English, German, and Arabic).
- Higher: cleaner/familiar words, smaller pool.
- Lower: larger pool, more rare words.

### `lowercase_only`

- Candidate form restriction for Zipf-based dictionaries.
- `True` reduces casing/proper-name artifacts.
- Can reduce pool size for some words.

### `min_word_len`

- Minimum token length in Zipf-based dictionary creation.
- Raising it removes short tokens and shrinks the pool.
- Lowering it helps short-word coverage but may admit noisier forms.

### `exclude_propn_candidates`

- Filters `PROPN` candidates during scoring when Stanza/spaCy model is installed for the current language.
- Improves quality by reducing names/places as distractors.
- Slight runtime cost from POS checks.

### `dictionary_loc`, `dictionary_class`

- Choose candidate dictionary backend.
- Normally:
  - English: `wordfreq_English_zipf_dict`
  - German: `wordfreq_German_zipf_dict`
  - Arabic: `wordfreq_Arabic_zipf_dict`

### `threshold_loc`, `threshold_name`

- Choose threshold function for length/frequency windowing.
- Normally:
  - English: `get_thresholds_en`
  - German: `get_thresholds_de`
  - Arabic: `get_thresholds_ar`

### `model_loc`, `model_class`

- Choose scoring adapter class.
- Must match language pipeline expectations.

### `hf_model_name`

- Hugging Face hub ID or local model path.
- **Tip: You can easily swap models** without changing any Python code by simply updating this value! For example, you can switch from a social media model to a Wikipedia-based one.
- Online ID example: `benjamin/gerpt2`.
- Offline path example: `models/benjamin-gerpt2`.

### `language`

- Optional explicit hint (`en`/`de`) for casing path in distractor assembly.
- Usually safe to omit; auto-detection uses model/dictionary names.

### `apply_postcase`

- Controls in-memory casing normalization during distractor assembly in `sentence_set.py`.
- **In German**: When enabled, it uses HanTa's morphologically-aware dictionary lookups, capitalizing the candidate before evaluation — capitalisation is the signal HanTa needs to recognise a proper noun. Note that capitalising a *verb* yields a nominalised infinitive (`NNI`), so the lowercase reading is consulted for exactly those two tags; see `hanta_upos()`.
- If omitted, auto-detection enables it for German-like configs.
- Set explicitly to lock behavior:
  - `True`: always apply.
  - `False`: never apply.

### `match_casing_only`

- **Boolean** | Default: `False`
- If `True`, each distractor's casing is copied from its corresponding target word:
  - Target is ALL CAPS → distractor becomes ALL CAPS.
  - Target starts with Uppercase (Titlecase) → distractor becomes Titlecase.
  - Target is lowercase → distractor becomes lowercase.
- When enabled, `apply_postcase` Stanza noun logic is skipped entirely — casing is driven by the target, not the distractor's POS.
- Also disables the noun-based Titlecasing applied inside `choose_distractor` when returning early.
- **Use case:** German Maze experiments where you want participants to have no capitalization cue about which word is the target vs the distractor. Every distractor will match its target's visual casing.
- Default is `False`; original behavior (POS-based German noun capitalization) is preserved.

### `match_noun_pos`

- **Global toggle**: Active for any language where POS taggers are enabled (`en`, `de`, `ar`).
- `True`: Ensures that target nouns are matched with noun distractors, adjectives to adjectives, etc. Forms a POS fallback cascade if an exact match is missing.
- **Accuracy**: German candidate tagging uses **HanTa** morphological analysis (Stanza is used for input-sentence context, and as a cross-check on proper nouns when the lexicon is built). Tags come from the prebuilt lexicon artifact; see `build_lexicon.py`.
- Requires `stanza` to be installed (declared in `pyproject.toml`, installed by `uv sync`). This will automatically download the heavy neural models required for German upon first run.

### `len_tolerance`

- Meaning: the allowed difference in character count between a target word and its distractor.
- `0` (default): strictly identical length (same as `enforce_length_match: True`).
- `1` or `2`: allows distractors within ±1 or ±2 characters of the target.
- **Advantage**: Greatly reduces `FALLBACK Stage …` / `Could not find a word to meet threshold` warnings for very short words or rare length-frequency combinations.

### `freq_tolerance`

- Meaning: the Zipf frequency band within which a distractor must fall relative to the target's frequency.
- `0.5` (example): if the target has a Zipf of `4.5`, distractors must be between `4.0` and `5.0`.
- **Advantage**: Ensures that distractors are not only semantically implausible but also "similar" in familiarity/commonality to the target.

### `semantic_filter`

- **Experimental feature** using fastText word embeddings to improve distractor quality
- `True`: Enables semantic dissimilarity filtering — rejects candidates that are semantically similar to the target word
- `False` (default): Disabled — relies only on surprisal scoring
- **How it works**: Computes cosine similarity between target and candidate word vectors; filters out candidates above `semantic_threshold`
- **Example**: For German target "Musikerin" (musician), blocks near-synonyms like "Sängerin" (singer) but allows "Stoffwechsel" (metabolism)
- **Requirements**: 
  - Requires `fasttext` package (`pip install fasttext`)
  - Downloads ~7GB language model per language on first use (cc.de.300.bin, cc.en.300.bin, cc.ar.300.bin)
  - Recommended: 16GB+ RAM, run one language per session
- **Performance impact**: 
  - Model loads in ~30-60 seconds on first sentence
  - Adds ~10-30% processing time per sentence
  - Uses batch vectorization for efficiency (size configurable via `batch_size`)
- **When to use**: When you want the highest-quality distractors and have sufficient compute resources (e.g., Colab Plus T4 runtime)
- **When to skip**: For rapid prototyping, limited RAM (<8GB), or when surprisal-only distractors are sufficient

### `semantic_threshold`

- Only active when `semantic_filter: True`
- Meaning: maximum cosine similarity allowed between target and distractor word embeddings (-1 to 1 scale)
- `0.35` (default): balanced strictness — blocks obvious semantic neighbors while maintaining reasonable candidate pools
- Lower values (e.g., `0.25`): stricter filtering, higher quality distractors, smaller candidate pools
- Higher values (e.g., `0.50`): relaxed filtering, may allow some semantic overlap
- **Negative Values (Seeking Opposites):** You can set `semantic_threshold: -0.2` to try and hunt for true antonyms/opposites. However, note that true negative similarities are rare in high-dimensional space (opposites like "Hot" and "Cold" often share similar grammatical contexts and actually have positive cosine similarities).
- **Auto-relaxation**: If filtering removes >90% of candidates (which is highly likely if using extreme negative bounds), the script's safety logic will artificially start raising the threshold back up (+0.15 per cycle) to prevent the candidate pool from drying up entirely.
- **Tuning guidance**: 
  - Start with `0.35` for most experiments
  - Lower to `0.30` if you notice semantic similarity issues in output
  - Raise to `0.40` if you see frequent "could not find enough distractors" warnings

## 5. Practical Tuning Order

For stronger non-continuation behavior:

1. Increase `num_to_test`.
2. Use `force_max_surprisal: True` if runtime allows.
3. Validate with `assess_output.py --min-delta 0 --strict`.

For cleaner participant-facing words:

1. Raise `min_zipf`.
2. Keep `lowercase_only: True`.
3. Keep `min_word_len >= 3`.
4. Expand `exclude_words`.
5. Keep `exclude_propn_candidates: True` (for the active language if an NLP model is installed).
6. Enable `semantic_filter: True` for highest-quality semantic dissimilarity (requires fastText and 16GB+ RAM).

For repeated `FALLBACK Stage 5/6` or `Could not find a word to meet threshold` warnings:

1. Lower `num_to_test`.
2. Slightly lower `min_zipf`.
3. Increase `max_repeat` if repeat cap is too strict (set to `0` for unlimited repeats).
4. If short tokens fail, lower `min_word_len`.

## 6. Recommended Presets

These are practical starting presets you can copy, run, and then tune.

### 6.1 German Optimized Preset (Validated Accuracy)

**`params_de.txt` in the repository IS this preset — read it there.**

It used to be reproduced in full here, and the two drifted apart exactly as you
would expect: `CLAUDE.md` says not to restate German's values outside the file,
while this page held a stale copy of all of them. A reader could not tell which
was current. The file is the source of truth; nothing is duplicated below.

```bash
# See the current values, with the reasoning in the comments:
cat params_de.txt
```

What makes it the German reference setup, in prose rather than values: Mode B
selection (`force_max_surprisal: True`) so the most implausible admissible
candidate wins rather than the first passing one; `match_casing_only: True` so
casing mirrors the target and cannot fail open on a lexicon miss; a length
tolerance of one character, because German compounds make exact matching too
restrictive; and a large `num_to_test`, which is tuned for a GPU — on CPU, lower
it and the three batch sizes or a single run will take hours (see the commented
CPU profile inside the file).


### 6.2 German Mode A (faster, threshold-first)

Use when you want lower runtime and straightforward threshold behavior.

```txt
# required
min_delta: 10
min_abs: 24
num_to_test: 120

# wiring
dictionary_loc: "wordfreq_distractor"
dictionary_class: "wordfreq_German_zipf_dict"
threshold_loc: "wordfreq_distractor"
threshold_name: "get_thresholds_de"
model_loc: "models.german_code.model"
model_class: "GermanScorer"
hf_model_name: "benjamin/gerpt2"
device: "cuda"
language: "de"

# selection mode
force_max_surprisal: False
absolute_threshold_only: False
match_surprisal: False
max_repeat: 2
early_position_boost: 5
early_position_count: 5

# lexical quality
exclude_words: "exclude_de.txt"
include_words: None # DEPRECATED
min_zipf: 3.0
lowercase_only: True
min_word_len: 3
exclude_propn_candidates: True

# form constraints
first_token_placeholder: True
enforce_length_match: True
apply_postcase: True
```

### 6.3 English Baseline (stable default)

Use as a clean baseline for English runs.

```txt
# required
min_delta: 10
min_abs: 25
num_to_test: 200

# wiring
dictionary_loc: "wordfreq_distractor"
dictionary_class: "wordfreq_English_zipf_dict"
threshold_loc: "wordfreq_distractor"
threshold_name: "get_thresholds_en"
model_loc: "models.english_code.model"
model_class: "EnglishScorer"
hf_model_name: "openai-community/gpt2-medium"
device: "cuda"
language: "en"

# selection mode
force_max_surprisal: True
absolute_threshold_only: False
match_surprisal: False
max_repeat: 1
early_position_boost: 5
early_position_count: 2

# lexical quality
exclude_words: "exclude_en.txt"
include_words: None # DEPRECATED
min_zipf: 3.0
lowercase_only: True
min_word_len: 3
exclude_propn_candidates: True

# form constraints
first_token_placeholder: True
enforce_length_match: True
apply_postcase: False
```

### 6.4 Arabic Baseline (stable default)

Use as a clean baseline for Arabic runs. Arabic has no casing, so `apply_postcase` is off.

```txt
# required
min_delta: 10
min_abs: 24
num_to_test: 200

# wiring
dictionary_loc: "wordfreq_distractor"
dictionary_class: "wordfreq_Arabic_zipf_dict"
threshold_loc: "wordfreq_distractor"
threshold_name: "get_thresholds_ar"
model_loc: "models.arabic_code.model"
model_class: "ArabicScorer"
hf_model_name: "aubmindlab/aragpt2-medium"
device: "cuda"
language: "ar"

# selection mode
force_max_surprisal: True
absolute_threshold_only: False
match_surprisal: False
max_repeat: 2
early_position_boost: 5
early_position_count: 2

# lexical quality
exclude_words: "exclude_ar.txt"
include_words: None # DEPRECATED
min_zipf: 3.0
lowercase_only: False
min_word_len: 2
exclude_propn_candidates: False

# form constraints
first_token_placeholder: True
enforce_length_match: True
apply_postcase: False
```

### 6.5 Validation Command (for all presets)

```bash
uv run python assess_output.py -i <input.txt> -o <output.txt> -p <params.txt> --min-delta 0 --strict
```
