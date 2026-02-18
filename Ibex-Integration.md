# Ibex Integration

This repository supports Ibex Maze output directly.

## Generate Ibex Items

```bash
python distract.py -i examples/input.txt -o output_ibex.txt -p config/params.txt -f ibex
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
