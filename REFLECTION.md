# Project Reflection — GPT From Scratch (Tiny Shakespeare)

## 1. What I Built
Over the seven missions, I built and trained a character-level Transformer (`GPTLanguageModel`, 816,705 parameters) from scratch in PyTorch on a Google Colab T4 GPU using Tiny Shakespeare (1,115,394 characters, 65-character vocabulary). Starting from a basic bigram model, I added token and positional embeddings, causal self-attention, multi-head attention, feed-forward layers, layer norm, and residual connections. By the end of 3,000 training steps, validation loss dropped from `4.3328` (random weights) and `~2.45` (bigram) down to `1.7712`, and the model was generating recognizable Shakespearean-style lines.

## 2. Biggest Takeaways
* **Just adding context isn't enough:** In Mission 04, averaging all previous characters equally (`loss: 3.1719`) actually did worse than using no context at all (`identity matrix, loss: 2.5232`), because it washed out the most recent character. Learned Query/Key/Value attention in Mission 05 fixed this by letting the model decide which earlier characters actually matter.
* **You can't trust loss alone:** When I turned off the causal mask in Mission 05, the code ran with zero errors while `7.3902` worth of attention weight leaked into future characters. Running sanity checks—like verifying the upper triangle sums to `0.000000`—is just as important as watching the loss go down.
* **How the model scales:** In Mission 06, going from 1 to 2 to 4 layers kept the embeddings (`16,512`) and output head (`8,641`) the same while adding exactly `197,888` parameters per block.
* **Temperature is a trade-off:** Lowering temperature to `0.5` gave cleaner English and real names like `Romeo`, but caused repetition. Raising it to `1.5` added variety, but quickly turned into made-up words and broken formatting.

## 3. Workflow & Security Lessons
* **Keeping tokens out of GitHub:** Using Colab Secrets (`GH_TOKEN`) with a fine-grained token scoped only to this repo—and making sure not to print the token in cell outputs—kept my credentials out of version control.
* **Testing step by step:** Running small shape checks and quick experiments at every mission made it much easier to catch issues early before running the full 3,000-step training loop.

## 4. What I Would Try Next
* Bump `BLOCK_SIZE` up from `64` to `256` and train longer so the model can hold a thought across full lines of dialogue.
* Swap out the character-level tokenizer for a subword tokenizer (like BPE) so the same context window can cover way more text.
