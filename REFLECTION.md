# Project Reflection — GPT From Scratch (Tiny Shakespeare)

## 1. What I Built
Across seven missions, I built and trained a character-level decoder-only Transformer (`GPTLanguageModel`, 816,705 parameters) from scratch in PyTorch on a Google Colab T4 GPU using the Tiny Shakespeare dataset (1,115,394 characters; 65-character vocabulary). Starting from a simple bigram baseline, I incrementally added token and positional embeddings, causal self-attention, multi-head attention, feed-forward layers, layer normalization, and residual connections, bringing validation cross-entropy loss down from `4.3328` (random initialization) and `~2.45` (bigram ceiling) to `1.7712` after 3,000 training steps.

## 2. Biggest Technical Takeaways
* **Context alone isn't enough—selective attention is what matters:** In Mission 04, uniform causal averaging (`loss: 3.1719`) actually performed worse than no context at all (`identity matrix, loss: 2.5232`) because equal weights diluted the immediately preceding character. Learned Query/Key/Value attention in Mission 05 solved this by letting each position dynamically weight which past characters matter.
* **Low loss can hide bugs:** Removing the causal mask in Mission 05 let `7.3902` worth of attention weight leak into future positions without throwing a single shape error. Verifying architectural invariants (like asserting an upper-triangle sum of `0.000000`) is just as important as watching the loss curve drop.
* **Scaling is predictable:** In Mission 06, scaling from 1 to 2 to 4 layers kept embeddings (`16,512`) and the output head (`8,641`) constant while adding exactly `197,888` parameters per Transformer block.
* **Sampling controls the readability/creativity trade-off:** Lowering temperature to `0.5` produced cleaner Shakespearean English at the cost of repetition, while raising it to `1.5` produced inventive gibberish and broken formatting.

## 3. Workflow & Security Lessons
* **Credential hygiene:** Managing GitHub access through Colab Secrets (`GH_TOKEN`) with a fine-grained, repo-scoped token—and avoiding printing token variables in notebook outputs—kept credentials out of version control.
* **Incremental verification:** Running explicit shape assertions, checkpoint tests, and small controlled experiments at every mission made debugging straightforward before committing to the full 3,000-step GPU training run.

## 4. What I Would Try Next
* Increase `BLOCK_SIZE` (e.g., from `64` to `256`) and train for more steps with a learning-rate schedule so the model can maintain coherence across full lines of dialogue.
* Replace the character-level tokenizer with a subword tokenizer (like BPE) to pack much more semantic context into the same sequence length.
