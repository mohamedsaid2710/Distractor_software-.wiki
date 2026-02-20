# Troubleshooting

## `python` Command Not Found on Windows

Use the Python launcher command instead:

```powershell
py --version
py distract.py -i English_sample.txt -o output_en.csv -p params.txt -f delim
```

## English Model Fails to Load

Typical cause: model files are missing locally.

Fix:

```bash
python download_model.py --english
```

If you are offline, set `hf_model_name` in `params.txt` to a valid local path, for example:

```txt
hf_model_name: "models/openai-community-gpt2-medium"
```

For German offline mode, set in `params_de.txt`:

```txt
hf_model_name: "models/dbmdz-german-gpt2"
```

## Noisy TensorFlow / cuDNN Warnings

These warnings can appear from backend imports and are usually non-fatal for this pipeline.  
The scoring path in this project is PyTorch-based.

## German Post-Casing Does Not Apply

Install a German spaCy model:

```bash
python -m spacy download de_core_news_sm
```

Also ensure `apply_postcase` is enabled for your German run if desired.

## Distractor Quality Is Weak

Tune parameters according to your selection mode:

- If `force_max_surprisal: True`:
  - raise `num_to_test` first
  - tune lexical filters (`min_zipf`, `lowercase_only`, `min_word_len`)
  - tighten `exclude_words`
  - tune `max_repeat` to balance repetition vs pool size
- If `force_max_surprisal: False`:
  - raise `min_delta`
  - raise `min_abs`
  - raise `num_to_test`
  - tighten `exclude_words`

Then validate with:

```bash
python assess_output.py --input german_sample.txt --output german_ready.csv --params params_de.txt --min-delta 0 --strict
python assess_de_output.py --input german_sample.txt --output german_ready.csv --params params_de.txt --min-delta 0 --strict
```

## `Could not find enough distractors` Warning

This warning means the candidate pool for that position is smaller than `num_to_test`, even after widening frequency bins.

Common causes:

- `num_to_test` is too high for the filtered vocabulary.
- vocabulary filters are strict (`min_zipf`, `lowercase_only`, `min_word_len`).
- many words are excluded (`exclude_words`) or blocked by repeat limits (`max_repeat`).
- strict length matching (`enforce_length_match: True`) leaves too few same-length options for some positions.

What to change first:

- reduce `num_to_test`
- slightly lower `min_zipf`
- increase `max_repeat` if repetition constraints are too tight
- if short-word coverage is poor, lower `min_word_len` or adjust `include_words`

This warning does not stop generation; the system continues with whatever candidates it found.

Use `assess_output.py` (or `assess_de_output.py` for German-only) to verify final output quality.

## Ibex Output Does Not Parse

Check:

- generation was run with `-f ibex`
- lines were pasted inside `var items = [ ... ]`
- commas between lines were preserved

## Contact 

If you run into issues not covered here, open a repository issue with:

- command used
- params file used
- full error output
