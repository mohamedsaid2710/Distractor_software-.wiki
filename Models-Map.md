# Pipeline Architecture: Technical Overview

When generating Maze distractors, the system utilizes a **Dual-Stage Verification Architecture**. This approach combines deterministic grammatical validation (Logic) with probabilistic surprisal scoring (Context) to ensure both linguistic accuracy and psycholinguistic validity.

---

## 🗺️ High-Level Architecture
The following diagram illustrates how the models interact as a unified pipeline:

```mermaid
flowchart TD
    %% 1. Selection Layer
    subgraph S1 [Retrieval & Selection Logic]
        direction TB
        Input[distract.py\nTarget Word] --> SH[Manual Overrides\nCheck pos_overrides.txt\nLinguistic Corrections]
        SH -- Found --> Lock[Lock POS & Case]
        SH -- Not Found --> Cache[Linguistic Database\n634k German words\nPOS Verification]
    end

    %% 2. Neural Verification Layer
    subgraph S2 [Grammatical Validation]
        direction TB
        Cache -- Found --> Finish[Final Distractor]
        Cache -- Not Found --> HanTa[HanTa Morphological Tagger\nHigh-Speed POS Check]
        HanTa -- Tagged & Verified --> Update[Update Cache v2 (Append-Only)]
        Update --> Finish
    end

    %% 3. Language Diversity Layer
    subgraph S3 [Cross-Language Pipelines]
        direction LR
        EN[English\nSpaCy + gpt2-medium\nPre-loaded EN POS Database]
        DE[German\nHybrid Stanza/HanTa + gerpt2\nLinguistic Database v2]
        AR[Arabic\nFarasa + aragpt2-medium\nStem/Clitic Filtering]
    end

    Finish --> Ibex[PCI-Ibex Ready]
    DE --> S1
    S3 -.-> Input
```

---

## 🧬 Primary Scorer: Contextual Surprisal Layer
**Technology:** Autoregressive Transformers (GPT-2 variants)
*   **English:** `openai-community/gpt2-medium`
*   **German:** `benjamin/gerpt2`
*   **Arabic:** `aubmindlab/aragpt2-medium`

**Function:** The primary contextual evaluator. It processes the preceding sentential context to calculate **Surprisal Scores**.
> [!TIP]
> **Surprisal** measures how "surprising" a word is to the AI. A high surprisal distractor (e.g., *"The cat ate the... bicycle"*) makes for a strong maze choice because it is grammatically valid but contextually ridiculous.

---

## 🛡️ Grammatical Validation Layer
A distractor must fit visually as a standalone token. Because GPT-2 only cares about sequence probabilities, we use native NLP libraries to strictly enforce rules.

### 🇩🇪 German: Neural POS Validation
**Technology:** `german_pos_cache_v2.json` + HanoverTagger (HanTa) + Stanza Context Tagger
*   **Layer 1 (Linguistic Database):** Checks over 634k verified tokens in $O(1)$ time. 
*   **Layer 2 (Hybrid Verification Pipeline):** At load time, Input sentences are analyzed by Stanza. If a new word is found, the context-based POS tag from Stanza is cross-verified against HanTa's strict morphological dictionary. If both AI layers agree unconditionally, the word is permanently added to the cache. Distractor generation strictly relies on HanTa.

### 🇸🇦 Arabic: Morphological Segmentation
**Technology:** QCRI's `farasapy`
*   **Function:** Identifies and identifies functional clitics (e.g., `و+`, `ف+`, `ب+`) to ensure the distractor base reflects the target's morphological structure.

---

## ⚙️ The Execution Lifecycle
How a single target word results in the final psychological distractor:

```mermaid
sequenceDiagram
    participant User as Target Word
    participant Lib as Retrieval (Zipf/Length)
    participant Guard as Validation (Grammar)
    participant Scout as Semantic Analysis
    participant Scorer as Surprisal Scorer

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
> **Append-Only Caching**: The German linguistic database (`german_pos_cache_v2.json`) operates strictly on an append-only basis during runtime to maximize performance and avoid writing unstable neural hallucination over verified offline data.

> [!CAUTION]
> **Database Maintenance**: During the scheduled audit, entries marked with low-confidence tags (e.g., `X`) are removed to prevent erroneous content from affecting experimental results.

---

## 3. English & Arabic Pipeline Details

While German is orthographically demanding, the English and Arabic pipelines include their own distinct quality gates.

### English (SpaCy + GPT2-Medium)
- **Pre-loaded POS Cache**: The software ships with `english_pos_cache.json` which pre-tags thousands of common English words to ensure `match_noun_pos: True` works at high speed.
- **Acronym Whitelist**: Prevents over-casing common technical terms (AI, GPS, CPU) while maintaining lowercase for standard distractors.

### Arabic (Farasa + AraGPT2-Medium)
- **Clitic Stripping**: Arabic is an agglutinative language. The software uses **Farasa** to identify and strip clitic prefixes (`and`, `then`, `with`) from potential candidates. This ensures that distractors are clean stems, preventing obvious morphological cues for participants.
- **Diacritic Normalization**: All surprisal scores are calculated on diacritic-stripped (plain) forms to ensure 100% dictionary match rates.