# Config Reference

Main parameter files:

- English: `params.txt`
- German: `params_de.txt`

## Core Parameters

- `min_delta`: minimum surprisal increase target.
- `min_abs`: minimum absolute surprisal target.
- `num_to_test`: number of candidate distractors evaluated.
- `dictionary_loc`, `dictionary_class`: candidate dictionary module/class.
- `threshold_loc`, `threshold_name`: threshold function module/name.
- `model_loc`, `model_class`: model adapter module/class.
- `hf_model_name`: Hugging Face model ID or local model path.
- `exclude_words`: blacklist file path.
- `include_words`: optional allow-list path.
- `max_repeat`: max distractor reuse count.
- `apply_postcase`: run language-specific post-casing pass after writing output.

## English Defaults (`params.txt`)

- `model_loc`: `models.english_code.model`
- `model_class`: `EnglishScorer`
- `hf_model_name`: `openai-community/gpt2-medium`
- `dictionary_class`: `wordfreq_English_dict`
- `threshold_name`: `get_thresholds_en`
- `apply_postcase`: `False`

## German Defaults (`params_de.txt`)

- `model_loc`: `models.german_code.model`
- `model_class`: `GermanScorer`
- `hf_model_name`: `dbmdz/german-gpt2`
- `dictionary_class`: `wordfreq_German_zipf_dict`
- `threshold_name`: `get_thresholds`
- `use_wordfreq`: `True`
- `include_words`: `data/german_data/vocab.txt`
- `match_surprisal`: `False`

Offline option:

- English local path: `models/openai-community-gpt2-medium`
- German local path: `models/dbmdz-german-gpt2`

## Practical Tuning

For stricter distractors:

- increase `min_delta`
- increase `min_abs`
- increase `num_to_test`

For cleaner lexical control:

- expand `exclude_words`
- provide curated `include_words`
- keep `max_repeat` low (for example `1`)
