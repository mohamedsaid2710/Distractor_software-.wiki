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

These warnings can appear from backend library imports and are usually non-fatal for this pipeline.
The scoring path is PyTorch-based.

## German Post-Casing Does Not Apply

Install a German spaCy model:

```bash
python -m spacy download de_core_news_sm
```

Also ensure `apply_postcase` is enabled for your German run if desired.

## Push Rejected by GitHub (Large Files)

Do not commit model weights or large blobs.
Use `.gitignore` plus local model download via `download_model.py`.

If a large file was already committed, remove it from tracking/history before pushing.

## Distractor Quality Is Weak

Tune parameters in your selected config file:

- raise `min_delta`
- raise `min_abs`
- raise `num_to_test`
- tighten `exclude_words`
- provide a curated `include_words`

## Ibex Output Does Not Parse

Check:

- generation was run with `-f ibex`
- lines were pasted inside `var items = [ ... ]`
- commas between lines were preserved
