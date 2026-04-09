# Models Map: The Distractor Brain

When generating Maze distractors, relying on a single statistical model is no longer enough. The system operates as a unified **"Solid Brain"** made of highly specialized neural networks: predicting contextual surprisal, matching grammatical syntax, and filtering out accidental synonyms.

Here is how the main GPT engine interacts with auxiliary NLP models (fastText, Stanza, spaCy, Farasa) to guarantee ultimate distractor quality.

## The Cognitive Architecture

### 🧠 The Core Engine (Contextual Implausibility)
**Technology:** Autoregressive Transformers (GPT-2 variants)
*   **English:** `openai-community/gpt2-medium`
*   **German:** `benjamin/gerpt2`
*   **Arabic:** `aubmindlab/aragpt2-medium`

**Role:** The "intuition" lobe. It reads the context of the sentence up to the current word and calculates how likely a candidate word naturally follows it (Surprisal Score).
*   **Task:** Reject words that make sense. Pass words that are highly unpredictable (high surprisal `min_abs`) but still valid vocabulary items.

---

### 🛡️ The Semantic Filter (Meaning Separation)
**Technology:** fastText Embeddings (`cc.en.300.bin`, `cc.de.300.bin`, `cc.ar.300.bin`)

**Role:** The "anti-synonym" lobe. Even if a word is contextually unlikely, it might still share the exact semantic domain as the target word (e.g., target: "Apple", candidate: "Orange"). 
*   **Task:** Computes the cosine similarity between the target and candidate. If they are too similar (exceeding `semantic_threshold`), the candidate is immediately rejected.

---

## The Morphosyntactic Brain (Language-Specific Grammar)

A distractor must fit visually and grammatically as a standalone token. Because GPT-2 only cares about sequence probabilities, we use native NLP libraries to strictly enforce language-specific grammatical rules.

### 🇬🇧 English: The spaCy Tagger
**Technology:** `en_core_web_lg` (spaCy)

**Role:** Rapid POS tagging for baseline grammatical hygiene.
*   **Task:** Instantly identifies Proper Nouns (`PROPN`) so that the pipeline doesn't confusingly substitute common nouns with random human names, keeping the distractor pool clean and uniform.

### 🇩🇪 German: The Dual-Layer Stanza Enforcer
**Technology:** `german_pos_cache_v2.json` (634k Offline Words) + `Stanza` Neural Sequence Tagger

**Role:** The strict orthography and capitalization enforcer. German grammar ruthlessly dictates that Nouns *must* be capitalized, and non-nouns *must* be lowercase, regardless of the target word.
*   **Layer 1 (The Cache):** Instantly checks a massive pre-computed dictionary of 634,000 words in $O(1)$ time. If the candidate is grammatically a noun, it forces TitleCase capitalization. If it's a verb/adverb/adjective, it forces lowercase.
*   **Layer 2 (The Neural Fallback):** If the word is entirely novel and misses the cache, the script completely bypasses standard lookup and batches the sentence natively to Stanza's deep-learning model (`bulk_process`) to compute the POS on the fly, saving the result to memory.

### 🇸🇦 Arabic: The Farasa Morphological Analyzer
**Technology:** QCRI's `farasapy`

**Role:** The clitic separator. Arabic deeply agglutinates words (e.g., attaching "and/و" or "the/ال" seamlessly to nouns).
*   **Task:** Farasa breaks down candidates into their grammatical prefix-stem-suffix components. The system physically strips out and bans functional prefixes (like `و+`, `ف+`, `ب+`) to ensure the distractor isn't accidentally serving as an unintended conjunction.

---

## ⚙️ The Execution Pipeline: How a Word is Selected

Every time the software needs to generate a distractor, the "Solid Brain" executes this sequence:

1. **Vocabulary Recall:** The script grabs candidates matching exact character length & Zipf frequency from `wordfreq` dictionaries.
2. **Grammar Shield (Stanza/spaCy/Farasa):** The morphosyntax lobe checks POS tags (Is it improperly capitalized in German? Does it have a banned Arabic clitic?). Invalid words are purged.
3. **Semantic Shield (fastText):** Is the candidate too conceptually related to the real target word? Yes = purged. No = passed to scoring.
4. **Contextual Implausibility (GPT-2):** The surviving candidates are fed in parallel batches to the GPU. The model scores them based on their surprisal within the sentence up to that exact word.
5. **Selection:** The system identifies the absolute worst fit for the actual sentence, returning it as the ultimate psycholinguistic distractor.