# LLM From Scratch — Mission Log

---

## Mission 01 · Find the Signal

### Checkpoint Evidence
    Total characters: 1,115,394
    Train characters: 1,003,854
    Val characters:   111,540

    Mission 1 passed.

### Experiment
* **What I tested:** Printed three 120-character chunks from different spots in the Tiny Shakespeare file: the very beginning (`0.0`, index `0`), the middle (`0.5`, index `557697`), and right where the validation split starts (`0.9`, index `1003854`).
* **What I expected:** Regular play-script formatting all the way through, with character names, dialogue, and normal punctuation.
* **What actually happened:**
  * **Fraction 0.0:** `'First Citizen:\nBefore we proceed any further, hear me speak.\n\nAll:\nSpeak, speak.\n\nFirst Citizen:\nYou are all resolved ra'`
  * **Fraction 0.5:** `" flattering truth of sleep,\nMy dreams presage some joyful news at hand:\nMy bosom's lord sits lightly in his throne;\nAnd "`
  * **Fraction 0.9:** `'?\n\nGREMIO:\nGood morrow, neighbour Baptista.\n\nBAPTISTA:\nGood morrow, neighbour Gremio.\nGod save you, gentlemen!\n\nPETRUCHI'`
* **Takeaway:** Even in three short slices, there are clear patterns a character-level model can pick up on:
  * **Formatting:** Double line breaks (`\n\n`) separate different speakers, and speaker names end with a colon and a newline (`:\n`).
  * **Capitalization:** The formatting isn't 100% consistent across plays—at the start it's Title Case (`First Citizen:`), while near the end it switches to ALL CAPS (`GREMIO:`, `BAPTISTA:`). In the poetic section (`0.5`), every new line starts with a capital letter.
  * **Punctuation and repetition:** Lots of standard punctuation (`:`, `;`, `'`, `?`, `!`) and repeated phrases like `Speak, speak.` and `Good morrow, neighbour`.

### Comprehension Questions
1. **What is the model's training objective?**
   Next-character prediction. Given a string of characters that already happened, the model tries to guess the single character that comes right after.
2. **Which split changes the weights?**
   Only the training split (the first 90%, or `1,003,854` characters). That's the only data used to calculate gradients and update the weights.
3. **Why keep validation separate?**
   Holding out the last 10% (`111,540` characters) lets us test the model on text it has never seen. If training loss keeps dropping but validation loss stops improving, we know the model is just memorizing the training text instead of actually learning general patterns.

---

## Mission 02 · Invent an Alphabet

### Checkpoint Evidence
    Vocabulary size: 65
    Round-trip test: True
    'le. Think with thyself\nHow more unfortun'
    'e. Think with thyself\nHow more unfortuna'
    Mission 2 passed.

### Experiment
* **What I tested:** Changed `BLOCK_SIZE` from `8` to `64` (keeping `BATCH_SIZE = 32`) and checked the vocabulary size, batch tensor shapes, and the first decoded example (`x[0]` and `y[0]`).
* **What I expected:** Each training example would get longer (from 8 characters to 64), while the vocabulary size would stay the same.
* **What actually happened:**
  * **`BLOCK_SIZE = 8`:** `vocab_size: 65`, `xb shape: (32, 8)`
    * `x[0]: "ns.\nI'll"`
    * `y[0]: "s.\nI'll "`
  * **`BLOCK_SIZE = 64`:** `vocab_size: 65`, `xb shape: (32, 64)`
    * `x[0]: 'both are ready in their offices,\nAt any time, to grace my strata'`
    * `y[0]: 'oth are ready in their offices,\nAt any time, to grace my stratag'`
* **Takeaway:** `BLOCK_SIZE` only changes how much text the model sees at once—moving the batch shape from `(32, 8)` to `(32, 64)`. It doesn't touch `vocab_size` (`65`), because that only depends on how many unique characters exist in Tiny Shakespeare.

### Comprehension Questions
1. **Why do we use character tokens instead of words or subwords in this project?**
   Character tokens keep the vocabulary tiny (just 65 symbols) and make it easy to see how text gets turned into numbers. It also forces the model to learn spelling, spacing, and words from scratch.
2. **What does it mean if `encode -> decode` changes the phrase?**
   It means the conversion isn't reversible and we're losing or scrambling data before training even starts. If you can't get the exact original text back, the model's inputs and outputs won't match up properly.
3. **What does `BLOCK_SIZE` control, and what does `BATCH_SIZE` control?**
   `BLOCK_SIZE` is the context window—how many characters in a row are in each chunk. `BATCH_SIZE` is how many separate chunks we process at the same time in a single training step.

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
* **What I tested:** Trained one bigram model for `20` steps and another for `500` steps, then generated 150 characters from both using the same prompt (`"First Citizen:\n"`) and seed (`99`).
* **What I expected:** At 20 steps it should still be mostly garbage, while at 500 steps it should start picking up normal spacing, punctuation, and common letter pairs.
* **What actually happened:**
  * **20 steps (final loss: `4.4465`):** Pretty much random noise—strings of mixed-case letters and weird symbols (`R:g:.ykrgYNXuvWN.LBSBNYW:V&iv?jnQb.P`, `;;;`, `$`, `&`) with barely any spaces.
  * **500 steps (final loss: `2.5651`):** Loss dropped almost 2 full points. Normal spacing and line breaks showed up (`IZA:\n\n`, `A:\n`), punctuation landed at the ends of words (`rore!`, `An.`), and common English letter pairs appeared (`an`, `ber`, `winth`, `My`, `ethe`), though a few stray symbols like `$` and `&` still popped up.
* **Takeaway:** A simple lookup table that only looks at one character at a time can learn basic letter-to-letter habits (like spaces, newlines after colons, and common vowel/consonant pairs), but it hits a wall around loss `~2.45` because it has zero memory of anything before the last character.

### Comprehension Questions
1. **Why build a bigram model first when we know it will be bad?**
   It lets us build and test the whole training and generation pipeline—batches, logits, loss, backprop, optimizer, and sampling—on the simplest model possible. It also gives us a clear baseline so we can see why adding context matters later.
2. **What are logits?**
   Logits are the raw scores the model outputs for every character in the vocabulary before we convert them into probabilities with softmax. They can be positive or negative, and the highest logit is the model's top guess.
3. **What are the five important actions in the training loop?**
   (1) Grab a batch of inputs and targets, (2) run the forward pass to get logits and loss, (3) clear out old gradients with `zero_grad`, (4) run `loss.backward()` to calculate new gradients, and (5) update the weights with `optimizer.step()`.

---

## Mission 04 · Give It a Memory

### Checkpoint Evidence
    token IDs:       torch.Size([32, 64])
    token vectors:   torch.Size([32, 64, 64])
    context vectors: torch.Size([32, 64, 64])
    logits:          torch.Size([32, 64, 65])
    Mission 4 checkpoint passed.

### Experiment
* **What I tested:** Swapped out the lower-triangular causal averaging matrix for an identity matrix (`torch.eye`), which stops positions from talking to each other, and trained both versions for 800 steps.
* **What I expected:** Causal averaging might help because it gives the model past context, or it might hurt by blurring everything together since every past character gets the exact same weight.
* **What actually happened:**
  * **Causal Averaging (final loss: `3.1719`):** Worse loss and messier text (`ct aeafnte ti'hnTeg tdua md hhaanloek,eptecsn,uehe t mego-`).
  * **Identity Matrix / No Context (final loss: `2.5232`):** Much lower loss (about 0.65 better) and cleaner bigram-style text (`I\nO: as; nte tishere othutome tharnd he, preckn,`).
* **Takeaway:** Averaging all previous characters equally actually drowns out the most important character—the one right before the prediction. The identity matrix leaves the current character untouched (basically acting like a bigram model). This shows why we need attention in Mission 05: the model needs to learn *which* past characters to pay attention to instead of treating them all the same.

### Comprehension Questions
1. **Why is a token ID not enough—why do we need embeddings?**
   Token IDs are just arbitrary numbers; character 20 isn't "twice as big" as character 10. Embeddings turn each ID into a list of learnable numbers (a vector) that the model can adjust during training to capture how characters relate to each other.
2. **Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**
   Without positional embeddings, a character gets the exact same vector no matter where it shows up in the sequence. The model wouldn't know the order of the letters, so "was" and "saw" (or "dog bites man" and "man bites dog") would look the same.
3. **What does the lower-triangular matrix enforce?**
   It keeps the model from cheating. Each position can only look at itself and earlier positions, while everything in the future is zeroed out.

---

## Mission 05 · Teach It What Matters

### Checkpoint Evidence
    Output shape: torch.Size([2, 16, 32]) | Weights shape: torch.Size([2, 16, 16])
    Upper-triangle weight sum (should be 0.0): 0.000000
    (Heatmap rendered strictly lower-triangular, confirming no future leakage.)

### Experiment
* **What I tested:** Turned off the causal mask (`causal=False`) in the self-attention head and checked both the heatmap and the sum of the weights in the upper triangle.
* **What I expected:** The code would still run without throwing an error, but attention weights would spill into the upper half of the grid (future positions).
* **What actually happened:** It ran with no errors, the heatmap filled in the whole 16x16 square, and the upper-triangle weight sum jumped from `0.000000` to `7.3902`.
* **Takeaway:** Without the mask, every character can look ahead at the exact answers it's supposed to predict. During training, the loss would look great because the model is cheating, and then it would completely fall apart during generation when there are no future characters to peek at. A low loss by itself doesn't mean the setup is actually working.

### Comprehension Questions
1. **What are query, key, and value in one sentence each?**
   * **Query:** What the current position is looking for.
   * **Key:** What each position advertises that it contains, so queries can match against it.
   * **Value:** The actual information a position passes along once it gets selected.
2. **Why do we scale the dot products by `head_size ** -0.5`?**
   Dividing by the square root of `head_size` keeps the dot-product scores from getting too huge as the vectors get larger. If the scores get too extreme, softmax turns into near-1s and near-0s, which kills the gradients and makes training unstable.
3. **Why must the mask be applied before softmax?**
   Setting future scores to `-inf` before softmax makes `exp(-inf) = 0`, so future positions get strictly zero weight and the remaining valid positions still add up to 1.

---

## Mission 06 · Assemble the Transformer

### Checkpoint Evidence
    Logits shape: torch.Size([32, 64, 65])
    Initial loss: 4.34304141998291
    Parameters: 816,705
    Mission 6 checkpoint passed.

### Experiment
* **What I tested:** Created `GPTLanguageModel` with `1`, `2`, and `4` Transformer layers (keeping `n_embd=128`, `num_heads=4`, `BLOCK_SIZE=64`) and compared the parameter counts for each part of the model.
* **What I expected:** Only the Transformer blocks would grow as I added layers, while the embeddings and final output head would stay the same.
* **What actually happened:**
  * **1 Layer:** Total `223,041` | Embeddings `16,512` | Blocks `197,888` | Final LN+Head `8,641`
  * **2 Layers:** Total `420,929` | Embeddings `16,512` | Blocks `395,776` | Final LN+Head `8,641`
  * **4 Layers:** Total `816,705` | Embeddings `16,512` | Blocks `791,552` | Final LN+Head `8,641`
* **Takeaway:** Only the `Blocks` section scales with depth—each extra layer adds exactly `197,888` parameters, while embeddings (`16,512`) and the final layer norm + head (`8,641`) never change. The **4-layer model will train the slowest** because every forward and backward pass has to run through 4x as many attention and feed-forward layers in sequence, which means a lot more matrix math and more activations stored in GPU memory.

### Comprehension Questions
1. **Why does one attention head need multiple heads (multi-head attention)?**
   One head can only focus on one weighted average of past characters at a time. Having multiple heads lets the model look for different patterns at the same time—like local spelling in one head and speaker formatting or punctuation in another—and then combine what they found.
2. **What is the role of the feed-forward layer compared to attention?**
   Attention lets different positions talk to each other and share information. The feed-forward layer works on each position individually, running it through a small MLP with ReLU so the model can actually process what it just gathered.
3. **What is the purpose of residual connections?**
   Residual connections (`x = x + layer(x)`) add a layer's output back to its input instead of overwriting it. That helps preserve earlier information and gives gradients a clean path straight back through the network so deeper models can actually train.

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
* **Temperature `0.5` (Lower / Safer):** Gave cleaner spelling, real words, and actual Shakespeare names (`"the grace of"`, `"Romeo"`, `"the rest"`), but it got a little repetitive (`"of do the do"`, `"to for"`).
* **Temperature `1.5` (Higher / Chaotic):** Spread out the probabilities so the model took more risks, which led to made-up words (`"nobalk'd"`, `"lapfiish"`, `"Twilt'durors"`), weird capitalization (`"IfI"`, `"notHer"`), and sudden speaker jumps (`"TAUNTIO:"`).

### Experiment (3-Stage Comparison)
* **What I tested:** Generated 200 characters from the same prompt (`"First Citizen:\n"`) and seed (`42`) using three models: (1) an untrained Transformer with random weights, (2) the trained Bigram model, and (3) the trained 4-layer Transformer (3,000 steps, temperature `0.8`).
* **What I expected:** A clear jump in quality at each step—from total gibberish, to rough letter pairs, to recognizable words and play formatting.
* **What actually happened:**
  * **1. Random Transformer:** Total character noise (`dF3u C3aRnXbaDk'CnTmSFT'uaGmddXRaDnq3CkSbY...`).
  * **2. Trained Bigram:** Picked up spaces, line breaks, and common two-letter pairs (`asafete tis, te othut mod thand he`), but couldn't put together real words or sentences.
  * **3. Trained Transformer:** Generated real English words, Shakespearean style (`York`, `thee`, `resort`, `great`), capitalized verse lines, and punctuation at the ends of lines (`I conse for any them of upon distrike,\nSeep is to her for of York lapt is be well,`).
* **Takeaway:** Moving from the bigram lookup table to the full Transformer dropped validation loss from `~2.45` down to `1.7712`. Being able to attend to up to 64 characters of context let the model learn real spelling, rhythm, and script layout from scratch.

### Comprehension Questions
1. **Why do we track both training loss and validation loss during training?**
   Training loss only tells you how well the model fits the data it's training on. Validation loss tests it on held-out text so you can tell if it's actually generalizing or just starting to overfit.
2. **How does temperature affect text generation?**
   Temperature divides the logits before softmax. Lower temperatures (`< 1.0`) make the model stick closely to its top guesses (cleaner but more repetitive), while higher temperatures (`> 1.0`) flatten the probabilities so rarer characters get picked more often (more variety, but spelling and grammar break down).
3. **What is the biggest remaining limitation of this character-level Transformer?**
   With a 64-character context window (`BLOCK_SIZE = 64`) and `816,705` parameters, the model can handle local spelling, rhythm, and short phrases, but it can't keep track of a plot, who is speaking, or coherent meaning over multiple sentences.
