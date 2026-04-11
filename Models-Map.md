# Models Map: The Distractor Brain

![Conceptual Brain Illustration](file:///mnt/c/Users/moham/Desktop/maze_automate/wiki/images/conceptual_brain_illustration.png)

When generating Maze distractors, relying on a single statistical model is no longer enough. The system operates as a unified **"Split-Brain"** architecture: the **Logic Brain** (Grammar/Syntax) acts as a shield, while the **Probability Brain** (LLM/Surprisal) acts as the final scorer.

---

## 🗺️ High-Level Architecture
The following diagram illustrates how the models interact as a unified pipeline:

```mermaid
graph TD
    subgraph "The Librarian (Recall)"
        A[wordfreq] -->|Filter Length/Frequency| B[Candidate Pool]
    end

    subgraph "The Logic Brain (Grammar Shield)"
        B --> C{Stanza / NACIG}
        C -->|Wrong POS / Case| D[REJECT]
        C -->|Validated| E[Grammar-Safe Pool]
        E --> F{FastText Filter}
        F -->|Too Similar| G[REJECT]
        F -->|Distinct| H[Semantic-Safe Pool]
    end

    subgraph "The Probability Brain (Context Scorer)"
        H --> I[GerGPT-2 Surprisal Scorer]
        I -->|High Surprisal| J[Ultimate Distractor]
    end
```

---

## 🧬 The Core Engine: "Probability Brain"
**Technology:** Autoregressive Transformers (GPT-2 variants)
*   **English:** `openai-community/gpt2-medium`
*   **German:** `benjamin/gerpt2`
*   **Arabic:** `aubmindlab/aragpt2-medium`

**Role:** The "intuition" lobe. It reads the context of the sentence and calculates **Surprisal Scores**.
> [!TIP]
> **Surprisal** measures how "surprising" a word is to the AI. A high surprisal distractor (e.g., *"The cat ate the... bicycle"*) makes for a strong maze choice because it is grammatically valid but contextually ridiculous.

---

## 🛡️ The Grammar Brain: "Logic Shield"
A distractor must fit visually as a standalone token. Because GPT-2 only cares about sequence probabilities, we use native NLP libraries to strictly enforce rules.

### 🇩🇪 German: The Stanza Enforcer
**Technology:** `german_pos_cache_v2.json` + Stanza Neural Tagger
*   **Layer 1 (The Cache):** Checks 634k words in $O(1)$ time. 
*   **Layer 2 (The Shield):** Enforces NACIG casing. If the candidate is a noun, it **must** be capitalized. If not, it **must** be lowercase.

### 🇸🇦 Arabic: The Farasa Clitic Separator
**Technology:** QCRI's `farasapy`
*   **Task:** Physically strips out and bans functional prefixes (like `و+`, `ف+`, `ب+`) to ensure the distractor isn't accidentally serving as an unintended conjunction.

---

## ⚙️ The Execution Lifecycle
How a single target word results in the final psychological distractor:

```mermaid
sequenceDiagram
    participant User as Target Word
    participant Lib as wordfreq (Zipf/Length)
    participant Guard as Stanza/NACIG (Grammar)
    participant Scout as FastText (Meaning)
    participant Scorer as GerGPT-2 (Context)

    User->>Lib: Find 500 neighbors
    Lib-->>Guard: Raw List
    Guard->>Guard: Enforce Casing & POS
    Guard-->>Scout: Vetted List
    Scout->>Scout: Prune Synonyms
    Scout-->>Scorer: Final Candidates
    Scorer->>Scorer: Rank by Surprisal
    Scorer-->>User: Pick the "Best" Distractor
```

---

## ⚠️ Key Software Restrictions
> [!WARNING]
> **No Case Bias**: Never use `{}` placeholders for distractors in a way that biases the model. The **Neutral Framing** ("Das ist ein...") is mandatory for German accuracy.

> [!CAUTION]
> **The X-Purge**: During the upcoming Audit, any token marked as `X` in the cache is permanently silenced to prevent "Lexical Ghosts" from leaking into the stimuli.