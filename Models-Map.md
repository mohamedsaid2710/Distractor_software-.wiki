# Pipeline Architecture: Technical Overview

When generating Maze distractors, the system utilizes a **Dual-Stage Verification Architecture**. This approach combines deterministic grammatical validation (Logic) with probabilistic surprisal scoring (Context) to ensure both linguistic accuracy and psycholinguistic validity.

---

## 🗺️ High-Level Architecture
The following diagram illustrates how the models interact as a unified pipeline:

```mermaid
flowchart TD
    subgraph Inputs ["1. Input & Loading"]
        direction LR
        InText["Target Word"]
        LangHub{"Language Selection"}
        Params["Parameters: min_delta, min_abs, match_noun_pos"]
        
        InText --> LangHub
        LangHub --> Params
    end

    subgraph Selection ["2. Tiered Retrieval Strategy"]
        direction TB
        T1["Tier 1: Zipf & Length Match"]
        T2["Tier 2: Frequency Neighborhood Search"]
        T3["Tier 3: Emergency Fallback to Cache Pools"]
        
        Params --> T1
        T1 -- "Pool < Threshold" --> T2
        T2 -- "Still Under-filled?" --> T3
    end

    subgraph Verification ["3. Linguistic Quality Gates"]
        direction TB
        Cache{"Linguistic Cache Check"}
        
        subgraph NLP_Gates ["Neural & Morphological Verification"]
            direction LR
            DE_Gate["HanTa + Stanza\n(German)"]
            EN_Gate["SpaCy\n(English)"]
            AR_Gate["Farasa + Stanza\n(Arabic)"]
        end

        Filters["PROPN Filter\nNoise Rejection\nGerman Noun Guard"]
        
        T1 & T2 & T3 --> Cache
        Cache -- "Found" --> Filters
        Cache -- "Not Found (DE)" --> DE_Gate
        Cache -- "Not Found (EN)" --> EN_Gate
        Cache -- "Not Found (AR)" --> AR_Gate
        
        DE_Gate & EN_Gate & AR_Gate --> Filters
        DE_Gate & EN_Gate -.-> |"Verified New Tags"| Cache
    end

    subgraph Context ["4. Scorer"]
        direction TB
        GPT2["GPT-2 Contextual Surprisal Scorer\nBatch GPU processing"]
        Rank["Rank by Implausibility\nMode A vs Mode B"]
        
        Filters --> GPT2 --> Rank
    end

    subgraph Finalize ["5. Post-Processing & Output"]
        direction TB
        Sem["fastText Semantic Dissimilarity Engine"]
        Normalize["Casing Normalization\nGerman Orthography Rules"]
        Export["Export: PCIbex or CSV"]
        
        Rank --> Sem --> Normalize --> Export
    end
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
*   **Layer 1 (Linguistic Database):** Checks ~35k verified tokens in $O(1)$ time (the cache grows append-only with every run).
*   **Layer 2 (Hybrid Verification Pipeline):** At load time, Input sentences are analyzed by Stanza. If a new word is found, the context-based POS tag from Stanza is cross-verified against HanTa's strict morphological dictionary. If both AI layers agree unconditionally, the word is permanently added to the cache. Distractor generation strictly relies on HanTa.
*   **Pool hygiene:** entries tagged `PROPN` (proper-noun giveaways) or `X` (junk/unknown) are kept in the cache as rejection markers but are excluded from the emergency fallback pools — they can never be served as distractors.
*   **Scheduled audit:** run `uv run python scripts/maintenance_de.py` periodically to re-verify every cached tag against HanTa (a July 2026 audit corrected ~15% of stale tags — 5,278 of 34,754 entries — that caused lowercased-noun output and noun over-representation). The script rewrites the cache in place. The cache is **tracked in git** as of v1.0.1, so `git diff` shows exactly what the audit changed and `git checkout --` reverts it; no manual backup needed.

> [!IMPORTANT]
> The audit changes distractor selection. German output generated before and after
> a cache audit is not comparable — record which release produced your stimuli.

### 🇸🇦 Arabic: Morphological Segmentation
**Technology:** QCRI's `farasapy` (candidate tagging) + Stanza (input-sentence context)
*   **Function:** Identifies functional clitics (e.g., `و+`, `ف+`, `ب+`) so the distractor base reflects the target's morphological structure.
*   **Division of labour:** Stanza tags the *input sentences* in context, exactly as it does for German; Farasa tags the *candidate pool* in isolation. Farasa tags are mapped to Universal POS, and anything unmappable becomes `X` and is rejected.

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
> **Database Maintenance**: The scheduled audit *retags* every entry rather than deleting any. Words HanTa cannot resolve are written back as `X`, which acts as a permanent rejection marker: `X` and `PROPN` entries stay in the cache but are never served as distractors. This is why the cache size stays roughly constant across audits even when thousands of tags change.

---

## 3. English & Arabic Pipeline Details

While German is orthographically demanding, the English and Arabic pipelines include their own distinct quality gates.

### English (SpaCy + GPT2-Medium)
- **Pre-loaded POS Cache**: The software ships with `english_pos_cache.json` which pre-tags thousands of common English words to ensure `match_noun_pos: True` works at high speed.
- **Acronym Whitelist**: Prevents over-casing common technical terms (AI, GPS, CPU) while maintaining lowercase for standard distractors.

### Arabic (Farasa + AraGPT2-Medium)
- **Clitic Stripping**: Arabic is an agglutinative language. The software uses **Farasa** to identify and strip clitic prefixes (`and`, `then`, `with`) from potential candidates. This ensures that distractors are clean stems, preventing obvious morphological cues for participants.
- **Diacritic Normalization**: All surprisal scores are calculated on diacritic-stripped (plain) forms to ensure 100% dictionary match rates.