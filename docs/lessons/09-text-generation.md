# 09 · From one prediction to a sentence

[Previous · Interpolation](08-interpolation.md) · [Learning guide](README.md) · [Next · Evaluation](10-experiments-and-evaluation.md)

**Goal** — Explain how a model that scores words can produce a sequence. First try the next-word questions in Lesson 05, slide 14.

## A moving window

The **seed** is the starting text. A **context** is the part of that text the model can see for this prediction. A four-gram uses the last three tokens. The output keeps earlier words after they leave the context.

Imagine starting with “the red kite”. These invented probabilities sum to one.

| Candidate | Probability |
|---|---:|
| flies | 0.60 |
| falls | 0.30 |
| `</s>` | 0.10 |

Slide 14 asks for the most probable next word. Repeating this choice is called **greedy generation**. The assignment leaves the selection rule open. Agree on a rule, a stable way to break ties and a stopping condition.

$$
w^*=\mathop{\mathrm{argmax}}_{w\in V} P(w\mid h).
$$

Here $V$ is the prediction vocabulary, $h$ the current context and $w^*$ a candidate with the highest probability. The answer is **flies** with probability 0.60. The next history becomes **red kite flies**.

## One step in Python

```python
seed = ["the", "red", "kite"]
scores = {"flies": 0.6, "falls": 0.3, "</s>": 0.1}
choice = max(scores, key=scores.get)
extended = seed + [choice]
print("text", " ".join(extended))
print("next history", extended[-3:])
```

**Expected output**

```text
text the red kite flies
next history ['red', 'kite', 'flies']
```

The dictionary represents one model query across candidates. The `key` argument makes Python compare the values. The slice preserves the last three words. A generator needs fresh predictions for the new context. Reusing the original table would repeatedly answer the same question.

## Reason through the whole process

1. Prepare the seed with the shared tokenizer and unknown-word convention. For a short seed, follow the same start convention used in training.
2. Score all permitted next tokens using one model and the current context. An all-zero row needs investigation.
3. Apply the agreed selection rule. If an end marker wins, follow the documented stop rule. Otherwise append the new word and update the context.
4. Stop at the new-token limit even if no end marker appears. This prevents a repeating sequence from running forever.

Model owners should expose the same candidate vocabulary. Record any display rule for `<UNK>` or boundary tokens separately from model scoring.

## Verification and interpretation

Draw two columns labelled **whole output** and **last three tokens**. What goes in each after “high” is appended? What happens when the end marker wins immediately? Explain how a zero new-token limit differs from an empty seed.

For GEN-01, give both models identical starting tokens, limits and selection settings. Record both actual outputs in [generated_text.txt](../../results/generated_text.txt). If one repeats a phrase, check that the context changed before attributing it to the model. A single fluent example cannot establish performance on the whole test set.

**Practice** — What happens if flies and falls each receive 0.45? Choose a reproducible tie rule. In the report distinguish a selected output example from a measured test score.

**Sources** — `mini_project_1.pdf` p. 1, part II. `05 n-gram Model.pdf` slides 3, 6–8 and 14. Repeating the next-word exercise and the stop rules are supplementary examples.
