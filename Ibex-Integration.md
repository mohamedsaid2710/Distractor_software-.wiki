
This repository supports direct generation of PCIbex-ready Maze items.

## 1. Generate Ibex Items

```bash
uv run python distract.py -i English_sample.txt -o output_ibex.txt -p params_en.txt -f ibex
```

Or convert an existing `delim` file with `ibexify.py`:

```bash
uv run python ibexify.py -i output_en.txt -o output_ibex.txt
```

Windows (PowerShell/CMD) — `uv` works the same way:

```powershell
uv run python ibexify.py -i output_en.txt -o output_ibex.txt
```

## 2. Output Shape

Each output line has this shape:

```text
[["tag", id], "Maze", {s:"<sentence>", a:"<distractor sequence>"}],
```

Field meanings:

- `tag`: condition label from input column 1.
- `id`: item number from input column 2.
- `s`: source sentence.
- `a`: distractor sequence for Maze.

## 3. Use in an Ibex Script

```javascript
var items = [
  // paste generated lines here
];
```

## 4. Validation Checklist

- Use `-f ibex` in `distract.py`.
- Keep each generated line comma-terminated.
- Paste lines inside the `items` array.
- Keep file encoding as UTF-8.
