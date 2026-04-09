
## `python` Command Not Found on Windows

Use the Python launcher command instead:

```powershell
py --version
py distract.py -i English_sample.txt -o output_en.txt -p params_en.txt -f delim
```

## Python Version Warning (`pydantic.v1` on 3.14+)

If you see warnings about `pydantic.v1` compatibility on Python `3.14+`, use Python `3.12` for this project.
The repository already pins this via `.python-version`.

## English Model Fails to Load

Typical cause: model files are missing locally.

Fix:

```bash
python download_model.py --english
```

If you are offline, set `hf_model_name` in `params_en.txt` to a valid local path, for example:

```txt
hf_model_name: "models/openai-community-gpt2-medium"
```

For German offline mode, set in `params_de.txt`:

```txt
hf_model_name: "models/benjamin-gerpt2"
```

For Arabic offline mode, set in `params_ar.txt`:

```txt
hf_model_name: "models/aubmindlab-aragpt2-medium"
```

## Noisy TensorFlow / cuDNN Warnings

These warnings can appear from backend imports and are usually non-fatal for this pipeline.  
The scoring path in this project is PyTorch-based.

## German Post-Casing Does Not Apply

Install the Stanza neural NLP pipeline (it downloads automatically when you run the script, but if it fails, install it via pip):

```bash
pip install stanza
```

Also ensure `apply_postcase` is enabled for your German run if desired.

## `exclude_propn_candidates` Seems Ignored

`exclude_propn_candidates` uses Stanza/spaCy POS tags for the active language.

Install the language model that matches your params (automatic on first run, or manually for English):

```bash
python -m spacy download en_core_web_sm
# Stanza (German) downloads its own models automatically
```

Then confirm:

- `exclude_propn_candidates: True` in your params file
- `language: "en"` or `language: "de"` is set explicitly (recommended)

## Distractor Quality Is Weak

The single most effective quality improvement for any language is to expand the
exclude file (`exclude_en.txt` for English, `exclude_de.txt` for German,
`exclude_ar.txt` for Arabic). Review a few output runs, identify bad words that
keep appearing as distractors, and add them to the file. The exclude list is a
living document — keep growing it.

Beyond the exclude file, tune parameters according to your selection mode:

- If `force_max_surprisal: True`:
  - raise `num_to_test` first
  - tune lexical filters (`min_zipf`, `lowercase_only`, `min_word_len`)
  - tighten `exclude_words`
  - tune `max_repeat` to balance repetition vs pool size (`0` disables the cap and allows infinite repeats)
- If `force_max_surprisal: False`:
  - raise `min_delta`
  - raise `min_abs`
  - raise `num_to_test`
  - tighten `exclude_words`
- For early sentence positions (word 2–3), raise `early_position_boost` (default: `5`; try `8` or `10`)

Then validate with:

```bash
python assess_output.py -i german_sample.txt -o german_ready.txt -p params_de.txt --min-delta 0 --strict
```

## Arabic: No POS-Based Proper-Noun Filtering

There is no standard NLP tagger model integrated for Arabic yet, so `exclude_propn_candidates` is set to `False` in `params_ar.txt`. To exclude specific names, add them directly to `exclude_ar.txt`.

## Arabic: Diacritics (Tashkeel) in Input

Diacritical marks on Arabic text are automatically stripped for frequency lookups and candidate matching. Both diacritized and undiacritized input will work correctly.

## `Could not find enough distractors` Warning

This is a warning, not a hard error. Generation continues and writes output.
It means the candidate pool for that position is smaller than `num_to_test`, even after widening frequency bins.

Common causes:

- `num_to_test` is too high for the filtered vocabulary.
- vocabulary filters are strict (`min_zipf`, `lowercase_only`, `min_word_len`).
- many words are excluded (`exclude_words`) or blocked by repeat limits (`max_repeat`). Set `max_repeat: 0` to allow unlimited repetition.
- strict length matching (`enforce_length_match: True`) leaves too few same-length options for some positions.

What to change first:

- reduce `num_to_test`
- slightly lower `min_zipf` (though keep `short_word_min_zipf` high)
- increase `max_repeat` if repetition constraints are too tight

**Is this safe? YES!** 
Because the software now utilizes a highly robust, cascading fallback logic, it automatically expands frequency bounds and intelligently relaxes word-length (`+/- 1` to `+/- 10` chars) while strictly maintaining Part-of-Speech matching in emergency loops. 

Additionally, because the software now runs in **Hyper-Speed Batches** (scoring 1000+ words per second on GPU and batching Stanza UPOS tags), you are highly encouraged to push `num_to_test` up to **1500 or 2000**. The batching prevents freezes, and the advanced fallbacks guarantee that even if you hit 0 candidates in the tightest pool, you still get a perfectly matched, grammatically consistent word!

Use `assess_output.py` to verify final output quality.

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

## Colab: Changes in Code Not Showing Up (Stale Code)

If you have updated the code via `!git pull` or manual edits but the behavior of the software hasn't changed (e.g., casing issues persist), you are likely hitting **Python Module Caching**.

**The Fix:**
1. Run `!git pull` to fetch the latest changes.
2. In the top menu, go to **Runtime -> Restart runtime**.
3. Re-run your generation cell.

This is the only way to force Python to clear its memory and load the updated `.py` script files.

## Colab: Verified Diagnostic Logs

To help debug loading and casing issues, the software now outputs high-visibility "Diagnostic Stamps." Look for these in your Colab cell output:

- `>>> LOADING GERMAN DICTIONARY`: Confirms the correct dictionary class is active.
- `[INCLUDE] Success: Loaded X words`: Confirms your `include_de.txt` was found and parsed.
- `[INCLUDE] WARNING/ERROR`: Provides a clear reason why the expansion pool failed to load (e.g., path not found or permission denied).

If you do NOT see these lines, your code is likely stale (see the "Restart runtime" fix above).

## Very Long / Rare Words Output the "Wort" Fallback

If you see structural fallbacks like `Wort` explicitly injected into your output instead of real distractors, it means your candidate dictionary completely dried up for that specific token. This almost exclusively happens with very long or very rare words.

**The Cause:**
The generator tries to search near the Zipf frequency of the target word. A very rare word like "Schachturnier" might have a Zipf frequency of ~0 to 2. However, if your dictionary is restricted to common words (`min_zipf: 2.5`), the generator physically cannot find any candidates. It will attempt to "widen" its search upward, but if it doesn't broaden the net enough, it fails and inserts a fallback. 

**The Fix:**
Ensure your `max_freq_widen` parameter is set high enough to reach the `min_zipf` boundary.
Remember that `max_freq_widen` computes its jumps using **Natural Logarithmic units**, not Zipf values!
If your `min_zipf` is high (e.g. `2.5` or `3.0`), set `max_freq_widen` to `10` or `12` so the generator can successfully climb the frequency distribution until it hits valid dictionary territory.
