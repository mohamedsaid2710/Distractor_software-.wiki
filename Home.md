Distractor Software generates distractors for the **Maze task** in English, German and
Arabic. For every word of a sentence it chooses a real word of similar length and
frequency that a language model finds very unlikely in that context.

| Language | Language model | Input tagging | Candidate POS |
|---|---|---|---|
| English | `openai-community/gpt2-medium` | spaCy | SUBTLEX-US |
| German | `benjamin/gerpt2` | Stanza | dlexDB |
| Arabic | `aubmindlab/aragpt2-medium` | Stanza | CAMeL Tools |

```bash
uv sync
uv run python run_pipeline.py -i examples/german_sample.txt -o output_de.txt -p config/params_de.txt
```

## Pages

- [[Usage]]: install, run, input and output, the quality report
- [[Config Reference]]: every setting in the params files
- [[Models Map]]: language models, lexicons and language-specific rules
- [[Troubleshooting]]: errors and weak output
- [[Ibex Integration]]: PCIbex output
- [[Code Map]]: where things are in the code
- [[Adding a Language]]: what a new language needs
