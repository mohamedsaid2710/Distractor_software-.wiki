## Errors

Errors are printed as one labelled line, e.g. `ERROR [params file]: ...`, and the run
stops with an exit code:

| Code | Label | Usual cause |
|---|---|---|
| 3 | params file | unknown key, wrong value type, removed key; the message names the line |
| 4 | input file | file not found, or a malformed line |
| 5 | items failed | some items could not be generated; their ids are listed, the rest was written |
| 6 | missing package / model loading / POS lexicon / semantic filter / sentence tagger | run `uv sync`; download the models (see [[Usage]]); restore the lexicon from git |
| 7 | output file | the output folder does not exist or is not writable |

**`ModuleNotFoundError`**: run `uv sync`. Python 3.12+ is required.

**No GPU**: with `device: "cuda"` and no GPU the run continues on CPU with a warning.
On CPU use the profile commented at the end of each params file (smaller batch sizes).

**CUDA out of memory**: lower `model_batch_size` (e.g. `256`, then `64`) and
`chunk_size` (`512`).

**`ERROR [semantic filter]`**: the fastText vectors could not be loaded. Download them
with `tools/download_models.py`, or set `semantic_filter: False`.

**`ERROR [POS lexicon]`**: a lexicon in `src/maze_automate/lexicons/` is missing or
unreadable. Restore it with `git checkout`. In a terminal the run asks whether to tag
candidates with a tagger instead; a non-interactive run needs `--allow-tagger-fallback`
for that.

## Weak output

Start with the report (`<output>.report.csv`, see [[Usage]]): it shows which criterion
failed at each position.

**Many positions with a `relaxation`**: no candidate reached the threshold. In order:
1. lower `min_pool_size` or raise `len_tolerance` to `1`;
2. lower `min_abs`, or `min_abs_short` for short targets;
3. lower `min_zipf` slightly.

**`x-x-x` in the middle of a sentence** (`none-admissible`): no word survived the rules,
usually a very long target (no word that long exists) or a strict `len_tolerance`.
Replace that distractor by hand or loosen the setting.

**Short function words are hard to match in frequency**: nothing else is as frequent as
*the* or *der*. With `short_word_freq_match: False` (the default) those targets are
matched in length only, above the frequency floor `short_word_band_floor`.

**A distractor you don't want** (offensive word, name, abbreviation, odd form): add it
to `config/exclude_<lang>.txt`. That is the intended fix in every language.

**Distractors too close in meaning**: set `semantic_filter: True`, or lower
`semantic_threshold`.

**Proper nouns appear**: set `exclude_propn_candidates: True`. German and Arabic
demonyms (*dresdner*, عراقية) are adjectives in the lexicons; add them to the exclude
list.

**German casing looks wrong**: casing follows the lexicon's POS for the distractor.
Keep `pos_match` at `1` or `2` so that untagged words are not used; exclude any word
whose tag is wrong.

**Output differs between runs**: keep `seed` set. Different library versions can also
change surprisal values; `uv sync` installs the versions pinned in `uv.lock`.
