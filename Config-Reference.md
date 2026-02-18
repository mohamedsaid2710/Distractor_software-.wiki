
You can and should edit parameters for your experiment. This can be tricky and time-consuming, but it is needed to ensure high-quality distractors

Main parameter files:

- English: `params.txt`
- German: `params_de.txt`

Each file is a simple `key: value` config. The only required keys are:

- `min_delta`
- `min_abs`
- `num_to_test`

## Quality Criteria (Most Important)

These are the main criteria that control distractor quality.

| Parameter | What it controls | Practical effect |
|---|---|---|
| `min_delta` | Extra surprisal above the real target word | Higher values make distractors harder/more surprising |
| `min_abs` | Absolute surprisal floor | Prevents very predictable distractors |
| `num_to_test` | Number of candidates evaluated per label | Higher values improve search quality but increase runtime |
| `match_surprisal` | Candidate selection strategy | `True`: match the target's mean surprisal more closely; `False`: maximize worst-case surprisal with threshold checks |
| `max_repeat` | Reuse limit for distractor words | Lower values reduce repetition across items |
| `min_zipf` (German) | Minimum lexical frequency allowed | Higher values remove rare words and usually improve naturalness |

How thresholds are applied internally:

- For each label position, target surprisal is `max(min_abs, real_surprisal + min_delta)`.
- Candidate words are evaluated against this target across sentences in the same item set.

## Candidate Vocabulary Controls

| Parameter | Purpose |
|---|---|
| `dictionary_loc`, `dictionary_class` | Which distractor dictionary implementation to use |
| `threshold_loc`, `threshold_name` | Function used to set length/frequency candidate ranges |
| `exclude_words` | File of blocked words |
| `include_words` | Optional file to restrict/curate candidate vocabulary |
| `use_wordfreq` | German dictionary behavior flag (kept for compatibility) |

## Model Controls

| Parameter | Purpose |
|---|---|
| `model_loc`, `model_class` | Model adapter module/class loaded by the pipeline |
| `hf_model_name` | Hugging Face model ID (online) or local model directory (offline) |
| `apply_postcase` | Run post-casing pass on output tokens (`True`/`False`/unset auto-detect) |

Offline model paths (if you downloaded local files):

- English: `models/openai-community-gpt2-medium`
- German: `models/dbmdz-german-gpt2`

## Language Defaults

### English (`params.txt`)

- `model_loc`: `models.english_code.model`
- `model_class`: `EnglishScorer`
- `hf_model_name`: `openai-community/gpt2-medium`
- `dictionary_class`: `wordfreq_English_dict`
- `threshold_name`: `get_thresholds_en`
- `apply_postcase`: `False`

### German (`params_de.txt`)

- `model_loc`: `models.german_code.model`
- `model_class`: `GermanScorer`
- `hf_model_name`: `dbmdz/german-gpt2`
- `dictionary_class`: `wordfreq_German_zipf_dict`
- `threshold_name`: `get_thresholds`
- `include_words`: `data/german_data/vocab.txt`
- `min_zipf`: `2.5`
- `match_surprisal`: `False`

## Practical Tuning Recipes

Higher-quality (slower) run:

- increase `num_to_test` (for example `200 -> 400`)
- increase `min_delta` slightly (for example `10 -> 12`)
- keep `max_repeat` low (`1`)

Faster (draft) run:

- lower `num_to_test` (for example `200 -> 50`)
- keep `min_delta` and `min_abs` unchanged first

Cleaner vocabulary:

- add more entries to `exclude_words`
- provide a curated `include_words` file
- raise German `min_zipf` if many rare tokens appear
