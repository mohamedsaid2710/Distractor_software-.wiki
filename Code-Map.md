## Layout

```
run_pipeline.py          the command users run
config/                  params_<lang>.txt and exclude_<lang>.txt
examples/                sample input files
tools/
  download_models.py     fetch the models one params file needs
  assess_output.py       re-check a generated file
  ibexify.py             convert delim output to PCIbex lines
  build_lexicon.py       rebuild a POS lexicon from lexical norms (maintainers)
src/maze_automate/
  cli.py                 command-line options, error messages, exit codes
  pipeline.py            the run: load everything, loop over items, write output
  params.py              read and validate a params file
  input.py               read the input file, tokenize
  selection.py           choose a distractor: rules, thresholds, fallback, casing, repeats
  candidates.py          candidate pools: length/frequency bands, POS lexicon, exclusions
  semantic_filter.py     optional fastText similarity filter
  output.py              delim / ibex output and the quality report
  utils.py               punctuation, Arabic diacritics, file paths
  scoring/               language models: hf_scorer.py (shared), english.py, german.py, arabic.py
  lexicons/              en.json, de.json, ar.json and norms.py (the norms loaders)
tests/                   unit tests and an end-to-end test of all three languages
```

## One run

1. `cli.py` checks the options; `params.py` reads the params file.
2. `pipeline.py` loads the dictionary (`candidates.py`) and the language model
   (`scoring/`) for the `language`, and stops early if the lexicon or the fastText
   vectors are missing.
3. For each item: score the sentences, tag them, then choose one distractor per label
   (`selection.py`). Rows of the same item share their distractors.
4. Each item is written as soon as it is done (`output.py`), with its report rows, so
   a crash loses at most one item.

## Tests

```bash
uv run pytest -q
```

No model weights or network needed. `tests/test_end_to_end.py` runs the whole pipeline
in English, German and Arabic on awkward input (quotes, numbers, compounds, vowelled
Arabic) with a stand-in language model. CI runs the tests on every push.
