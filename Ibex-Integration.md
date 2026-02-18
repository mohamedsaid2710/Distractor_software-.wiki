This repository supports ready-to-use Ibex files.

## Generate Ibex Items

```bash
python distract.py -i English_sample.txt -o output_ibex.txt -p params.txt -f ibex
```

Or convert an existing `delim` output file with `ibexify.py`:

```bash
python ibexify.py -i output_en.csv -o output_ibex.txt
```

Windows (PowerShell/CMD):

```powershell
py ibexify.py -i output_en.csv -o output_ibex.txt
```

## Output Shape

Each line is emitted as:

```text
[["tag", id], "Maze", {s:"<sentence>", a:"<distractor sequence>"}],
```

Field meanings:

- `tag`: condition label from input column 1.
- `id`: item number from input column 2.
- `s`: source sentence.
- `a`: distractor sequence for Maze.

## Use in an Ibex Script

```javascript
var items = [
  // paste generated lines here
];
```

## Validation Checklist

- Use `-f ibex` in `distract.py`.
- Keep each generated line comma-terminated.
- Paste lines inside the `items` array.
- Keep file encoding as UTF-8.
