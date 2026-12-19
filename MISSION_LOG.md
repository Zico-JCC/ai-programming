# LLM From Scratch — Mission Log

---

## Mission 01 · Find the Signal

### Checkpoint Evidence
    Total characters: 1,115,394
    Train characters: 1,003,854
    Val characters:   111,540

    Mission 1 passed.

### Experiment
* **What I changed / tested:** Sampled three 120-character slices from different positions in Tiny Shakespeare—start (`0.0`, index `0`), middle (`0.5`, index `557697`), and the validation boundary (`0.9`, index `1003854`).
* **What I expected:** Consistent play-script formatting throughout the file with dialogue, speaker labels, and punctuation.
* **What actually happened:**
  * **Fraction 0.0:** `'First Citizen:\nBefore we proceed any further, hear me speak.\n\nAll:\nSpeak, speak.\n\nFirst Citizen:\nYou are all resolved ra'`
  * **Fraction 0.5:** `" flattering truth of sleep,\nMy dreams presage some joyful news at hand:\nMy bosom's lord sits lightly in his throne;\nAnd "`
  * **Fraction 0.9:** `'?

GREMIO:
Good morrow, neighbour Baptista.

BAPTISTA:
Good morrow, neighbour Gremio.
God save you, gentlemen!

PETRUCHI'`
* **Interpretation:** Several structural patterns stand out that a character-level model can learn:
  * **Speaker labels & line breaks:** Dialogue turns are separated by double newlines (`\n\n`), and speaker names end with a colon followed by a single newline (`:\n`).
  * **Capitalization shifts:** Speaker names are Title Case at `0.0` (`First Citizen:`) but ALL CAPS at `0.9` (`GREMIO:`, `BAPTISTA:`), showing slight formatting inconsistency across plays. In the verse section (`0.5`), every new line begins with a capital letter.
  * **Punctuation & repetition:** The text contains colons, semicolons, apostrophes, question marks, exclamation marks, and repeated phrases (`Speak, speak.`, `Good morrow, neighbour...`).

### Comprehension Questions
1. **What is the model's training objective?**
   The model's objective is next-character prediction: given the sequence of characters that has already appeared, it learns to predict the single character that comes immediately next.
2. **Which split changes the weights?**
   Only the training split (the first 90% of the dataset, `1,003,854` characters) is used to compute gradients and update the model's weights.
3. **Why keep validation separate?**
   Keeping the final 10% (`111,540` characters) held out lets us evaluate how well the model predicts unseen text. Comparing training loss against validation loss warns us if the model is memorizing or becoming too specialized to its training passages rather than generalizing.

---

## Mission 02 · Invent an Alphabet

### Checkpoint Evidence
    Vocabulary size: 65
    Round-trip test: True
    'le. Think with thyself\nHow more unfortun'
    'e. Think with thyself\nHow more unfortuna'
    Mission 2 passed.

### Experiment
* **What I changed / tested:** Changed `BLOCK_SIZE` from `8` to `64` while keeping `BATCH_SIZE = 32` and inspected the vocabulary size, tensor shapes, and decoded first row (`x[0]` and `y[0]`).
* **What I expected:** The sequence length in each batch would grow from 8 characters to 64 characters, while the vocabulary size would remain unchanged.
* **What actually happened:**
  * **`BLOCK_SIZE = 8`:** `vocab_size: 65`, `xb shape: (32, 8)`
    * `x[0]: "ns.\nI'll"`
    * `y[0]: "s.\nI'll "`
  * **`BLOCK_SIZE = 64`:** `vocab_size: 65`, `xb shape: (32, 64)`
    * `x[0]: 'both are ready in their offices,\nAt any time, to grace my strata'`
    * `y[0]: 'oth are ready in their offices,\nAt any time, to grace my stratag'`
* **Interpretation:** `BLOCK_SIZE` controls the maximum context window the model is allowed to see for each example, shifting the tensor shape from `(32, 8)` to `(32, 64)`. It has no effect on the vocabulary (`65` unique characters), because the vocabulary is determined solely by the distinct symbols present in Tiny Shakespeare.

### Comprehension Questions
1. **Why do we use character tokens instead of words or subwords in this project?**
   Using one character per token keeps the vocabulary very small (65 symbols) and makes the text-to-number translation transparent. It also forces the model to learn spelling, spacing, and words from scratch rather than being handed complete words upfront.
2. **What does it mean if `encode -> decode` changes the phrase?**
   It means the translation is not reversible and information has been lost before training has even started. Any mismatch breaks the mapping between the model's numerical world and readable text.
3. **What does `BLOCK_SIZE` control, and what does `BATCH_SIZE` control?**
   `BLOCK_SIZE` controls the context length—how many consecutive characters are in each training sequence. `BATCH_SIZE` controls how many independent sequences are stacked together and processed in parallel during a single forward and backward pass.
