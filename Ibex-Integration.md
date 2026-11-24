## Generate PCIbex items

```bash
uv run python run_pipeline.py -i input.txt -o items.txt -p config/params_en.txt -f ibex
```

Or convert an existing `delim` output:

```bash
uv run python tools/ibexify.py -i output.txt -o items.txt
```

## Line format

```text
[["tag", id], "Maze", {s:"<sentence>", a:"<distractors>"}],
```

`tag` and `id` come from the first two input columns.

## Use

Paste the lines into the `items` array of your PCIbex script and keep the file UTF-8:

```javascript
var items = [
  // generated lines
];
```
