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

---

## Mission 03 · Make It Speak Badly

### Checkpoint Evidence
    === BEFORE TRAINING ===
    JFbHnk'afXXehDy'PnZ-gF$'uYGUddXRtRSqTEXSP!:xckJXu!BjZKImJXY-j$S3QKpRpOwisCbcIoITP,Sq-gGRpPsAUttu3WGJcoiy;iqKoTM

    === TRAINING LOSS ===
    Step    0 | loss: 4.7426
    Step  300 | loss: 2.6575
    Step  600 | loss: 2.4803
    Step  900 | loss: 2.4350
    Step 1200 | loss: 2.4552
    Step 1500 | loss: 2.4773

    === AFTER TRAINING (1500 steps) ===
    I
    O: asafete tis, te othut mod thand he, preckn,

    Henthim, achishelapinisers we s, oreanotstheluprt, o y;
    I adeve d tlat mang yofowhas

    Thind.
    UCESer

### Experiment
* **What I changed / tested:** Trained one bigram model for `20` steps and a second for `500` steps, then generated 150 characters from both using the same prompt (`"First Citizen:\n"`) and random seed (`99`).
* **What I expected:** At 20 steps the output should still look mostly random, while at 500 steps it should show more realistic spacing, punctuation, and common English character pairs.
* **What actually happened:**
  * **20 steps (final loss: `4.4465`):** Almost uniform noise—dense strings of mixed-case letters and rare symbols (`R:g:.ykrgYNXuvWN.LBSBNYW:V&iv?jnQb.P`, `;;;`, `$`, `&`) with almost no spaces or line breaks.
  * **500 steps (final loss: `2.5651`):** Loss dropped nearly 2 full points. Real word-like spacing and line breaks appeared (`IZA:\n\n`, `A:\n`), punctuation landed at the ends of phrases (`rore!`, `An.`), and common English letter combinations emerged (`an`, `ber`, `winth`, `My`, `ethe`, `hany`, `herertt`), though rare symbols like `$` and `&` still slipped in occasionally.
* **Interpretation:** Even a lookup table that only sees one character at a time can learn local transition probabilities (like vowels following consonants, spaces after short words, and colons followed by newlines), but it hits a ceiling around loss `~2.45` because it has no memory of earlier context.

### Comprehension Questions
1. **Why build a bigram model first when we know it will be bad?**
   It builds and verifies the entire training and generation pipeline—batches, logits, cross-entropy loss, backpropagation, optimizer updates, and autoregressive sampling—on the simplest possible architecture. It also exposes the exact limitation (lack of context) that the rest of the Transformer is designed to solve.
2. **What are logits?**
   Logits are the model's raw, unnormalized prediction scores for every token in the vocabulary. They can be negative or greater than 1; the largest logit corresponds to the character the model currently favors most before softmax converts them into probabilities.
3. **What are the five important actions in the training loop?**
   (1) Sample a batch of inputs and targets, (2) run the forward pass to compute logits and cross-entropy loss, (3) clear old gradients (`zero_grad`), (4) run the backward pass (`loss.backward()`) to compute gradients via the chain rule, and (5) update the model's parameters with the optimizer (`optimizer.step()`).

---

## Mission 04 · Give It a Memory

### Checkpoint Evidence
    token IDs:       torch.Size([32, 64])
    token vectors:   torch.Size([32, 64, 64])
    context vectors: torch.Size([32, 64, 64])
    logits:          torch.Size([32, 64, 65])
    Mission 4 checkpoint passed.

### Experiment
* **What I changed / tested:** Replaced the lower-triangular causal averaging matrix with an identity matrix (`torch.eye`), removing all communication between positions so only the current token vector moves forward, and trained both for 800 steps.
* **What I expected:** Causal averaging might help by providing earlier context, or it might dilute the current character because every past position receives an equal weight.
* **What actually happened:**
  * **Causal Averaging (final loss: `3.1719`):** Higher loss and noisier output (`ct aeafnte ti'hnTeg tdua md hhaanloek,eptecsn,uehe t mego-`).
  * **Identity Matrix / No Context (final loss: `2.5232`):** Significantly lower loss (~0.65 lower) and cleaner bigram-like output (`I\nO: as; nte tishere othutome tharnd he, preckn,`).
* **Interpretation:** Equal-weight causal averaging dilutes the immediately preceding character with every earlier character in the 64-character window. The identity matrix preserves the current character undiluted (acting like a bigram model). This demonstrates that simply sharing past information isn't enough—the model needs data-dependent weights (attention) to decide *which* earlier characters actually matter.

### Comprehension Questions
1. **Why is a token ID not enough—why do we need embeddings?**
   Token IDs are arbitrary integer addresses; character 20 is not "twice as meaningful" as character 10. Embeddings map each ID to a learnable vector of continuous numbers so the model can adjust coordinates during training to represent meaningful relationships between characters.
2. **Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**
   Token embeddings give every occurrence of a character the exact same vector regardless of where it appears. Without positional embeddings, the model has no way to distinguish word order—sequences with the same characters in different orders ("was" vs. "saw", or "dog bites man" vs. "man bites dog") would look identical.
3. **What does the lower-triangular matrix enforce?**
   It enforces causality: each position can only gather information from itself and earlier positions, while all future positions are zeroed out so the model cannot cheat by peeking at upcoming characters.

---

## Mission 05 · Teach It What Matters

### Checkpoint Evidence
    Output shape: torch.Size([2, 16, 32]) | Weights shape: torch.Size([2, 16, 16])
    Upper-triangle weight sum (should be 0.0): 0.000000
    (Heatmap rendered strictly lower-triangular, confirming no future leakage.)

### Experiment
* **What I changed / tested:** Temporarily removed the lower-triangular causal mask (`causal=False`) from the self-attention head and inspected the resulting attention heatmap and upper-triangle weight sum.
* **What I expected:** The code would still run without shape errors, but attention weights would spread across the entire grid—including future positions above the diagonal.
* **What actually happened:** The code ran cleanly, the heatmap filled across the entire 16x16 grid, and the upper-triangle weight sum jumped from `0.000000` to `7.3902`.
* **Interpretation:** Removing the mask lets every token attend directly to future tokens—the exact answers it is supposed to predict. During training, a model with future leakage would achieve an artificially low loss by cheating, then fail completely during generation when future characters don't exist yet. This proves that a low loss alone does not validate a language-model setup.

### Comprehension Questions
1. **What are query, key, and value in one sentence each?**
   * **Query:** A learned vector representing what the current position is looking for from other positions.
   * **Key:** A learned vector representing what each source position contains so it can be matched against queries.
   * **Value:** A learned vector carrying the actual information a source position contributes once it is selected by the attention weights.
2. **Why do we scale the dot products by `head_size ** -0.5`?**
   Dividing by the square root of the head size keeps the variance of the dot-product scores stable as the vectors get wider; without scaling, large scores push softmax into extreme saturation where gradients vanish and training becomes unstable.
3. **Why must the mask be applied before softmax?**
   Replacing future scores with `-inf` before softmax guarantees that `exp(-inf) = 0`, so forbidden future positions receive strictly zero weight and all remaining probability mass is normalized to sum to 1 across only the permitted past and current positions.

---

## Mission 06 · Assemble the Transformer

### Checkpoint Evidence
    Logits shape: torch.Size([32, 64, 65])
    Initial loss: 4.34304141998291
    Parameters: 816,705
    Mission 6 checkpoint passed.

### Experiment
* **What I changed / tested:** Instantiated `GPTLanguageModel` with `1`, `2`, and `4` Transformer layers (keeping `n_embd=128`, `num_heads=4`, `BLOCK_SIZE=64`) and broke down the parameter counts by component without training.
* **What I expected:** Only the stacked Transformer blocks would grow with depth, while the embedding tables and final output head would stay constant.
* **What actually happened:**
  * **1 Layer:** Total `223,041` | Embeddings `16,512` | Blocks `197,888` | Final LN+Head `8,641`
  * **2 Layers:** Total `420,929` | Embeddings `16,512` | Blocks `395,776` | Final LN+Head `8,641`
  * **4 Layers:** Total `816,705` | Embeddings `16,512` | Blocks `791,552` | Final LN+Head `8,641`
* **Interpretation:** Only the `Blocks` parameter count scales with depth, adding exactly `197,888` parameters per layer (`1x -> 2x -> 4x`), while the embeddings and final projection head remain fixed. The **4-layer model will train the most slowly** because each forward and backward pass must run sequentially through 4x as many attention and feed-forward layers, requiring nearly 4x the matrix multiplications and storing 4x the intermediate activations for backpropagation.

### Comprehension Questions
1. **Why does one attention head need multiple heads (multi-head attention)?**
   A single attention head computes only one weighted average of past positions per step. Multiple independent heads let the model look for several different kinds of relationships at the same position simultaneously (for example, local spelling patterns in one head and speaker formatting or punctuation in another) before mixing their outputs together.
2. **What is the role of the feed-forward layer compared to attention?**
   Attention is for **communication**—moving and mixing information *between* different positions in the sequence. The feed-forward layer is for **computation**—applying non-linear transformations (via ReLU) *within* each individual position so the model can process what it gathered from attention.
3. **What is the purpose of residual connections?**
   Residual connections (`x = x + layer(x)`) add each sub-layer's update back onto its original input rather than replacing it. This lets each position preserve existing information across deep stacks and gives gradients a direct, unobstructed highway during backpropagation so deeper networks train reliably.

---

## Mission 07 · Bring It to Life

### Checkpoint Evidence
    Step    0 | train loss: 4.3329 | val loss: 4.3328
    Step  500 | train loss: 2.2164 | val loss: 2.2327
    Step 1000 | train loss: 1.9594 | val loss: 2.0247
    Step 1500 | train loss: 1.8142 | val loss: 1.9258
    Step 2000 | train loss: 1.7187 | val loss: 1.8575
    Step 2500 | train loss: 1.6524 | val loss: 1.8158
    Step 3000 | train loss: 1.6108 | val loss: 1.7712
    Checkpoint saved to tiny_shakespeare_gpt.pt

### Temperature Comparison
* **Temperature `0.5` (Conservative):** Produced cleaner spelling, recognizable Shakespearean phrasing, and real names (`"the grace of"`, `"Romeo"`, `"the rest"`), though it leaned toward repetitive loops (`"of do the do"`, `"to for"`).
* **Temperature `1.5` (Chaotic):** Flattened the probability distribution, introducing creative/invented words (`"nobalk'd"`, `"lapfiish"`, `"Twilt'durors"`), erratic capitalization (`"IfI"`, `"notHer"`), and sudden formatting shifts (`"TAUNTIO:"`).

### Experiment (3-Stage Comparison)
* **What I changed / tested:** Generated 200 characters from the same prompt (`"First Citizen:\n"`) and seed (`42`) across three models: (1) untrained random Transformer weights, (2) the trained Bigram model, and (3) the trained 4-layer Transformer (3,000 steps, temperature `0.8`).
* **What I expected:** A clear jump in coherence at each stage—from pure noise, to local character pairs, to recognizable words and play-script structure.
* **What actually happened:**
  * **1. Random Transformer:** Pure uniform character noise (`dF3u C3aRnXbaDk'CnTmSFT'uaGmddXRaDnq3CkSbY...`).
  * **2. Trained Bigram:** Learned spacing, line breaks, and common two-letter pairs (`asafete tis, te othut mod thand he`), but could not form multi-word phrases or consistent spelling.
  * **3. Trained Transformer:** Produced recognizable English words, Shakespearean tone (`York`, `thee`, `resort`, `great`), capitalized verse lines, and punctuation at line endings (`I conse for any them of upon distrike,\nSeep is to her for of York lapt is be well,`).
* **Interpretation:** Adding positional embeddings, multi-head causal self-attention, feed-forward layers, and residual connections dropped validation loss from `~2.45` (bigram ceiling) down to `1.7712`, enabling the model to track multi-character context and learn spelling, cadence, and script structure from scratch.

### Comprehension Questions
1. **Why do we track both training loss and validation loss during training?**
   Training loss only measures how well the model fits the passages it is actively updating on. Tracking validation loss on held-out text shows whether the model is genuinely generalizing; if validation loss stops dropping or starts rising while training loss keeps falling, the model is overfitting.
2. **How does temperature affect text generation?**
   Temperature divides the raw logits before softmax. A low temperature (`< 1.0`) sharpens the distribution so the model heavily favors high-probability characters (safer, cleaner, more repetitive), while a high temperature (`> 1.0`) flattens the distribution so unlikely characters get sampled more often (more varied, but prone to spelling and grammar breakdowns).
3. **What is the biggest remaining limitation of this character-level Transformer?**
   With a small context window (`BLOCK_SIZE = 64` characters) and `816,705` parameters, the model can capture local spelling, rhythm, and short phrases, but it cannot track long-range plot, character identity, or coherent meaning across multiple sentences.
