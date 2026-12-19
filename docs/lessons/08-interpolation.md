# 08 · Interpolation across four orders

[Previous · Add-k](07-add-k-smoothing.md) · [Learning guide](README.md) · [Next · Generation](09-text-generation.md)

**Goal** — Combine four smoothed predictions and explain the role of each weight. Read Lesson 07 first. Lesson 05, slides 6–7, explains why different history lengths are useful.

## One word, four views

For **we drink hot …**, suppose the proposed word is **tea**. The orders look back different distances. A shorter history has more opportunities to occur. A longer history can be more specific but may have few observations.

The following probabilities are invented for arithmetic practice. Each number is already smoothed.

| Order $i$ | History | $p_i$ for tea | Weight $\lambda_i$ | Contribution |
|---|---|---:|---:|---:|
| 1 | empty | 0.10 | 0.10 | 0.010 |
| 2 | hot | 0.20 | 0.20 | 0.040 |
| 3 | drink hot | 0.40 | 0.30 | 0.120 |
| 4 | we drink hot | 0.50 | 0.40 | 0.200 |

$$
P(w\mid h)=\sum_{i=1}^{4}\lambda_i p_i,\qquad
\lambda_i\geq 0,\qquad \sum_{i=1}^{4}\lambda_i=1.
$$

Here $w$ is the candidate token, $h$ the full available history, $i$ the order, $p_i$ the add-k probability for the corresponding suffix and $\lambda_i$ its share of the mixture. The four contributions total **0.37**. Each order participates according to its weight. In the backoff example only one order supplied the estimate.

## Inspect the contributions

```python
terms = [0.10, 0.20, 0.40, 0.50]
weights = [0.10, 0.20, 0.30, 0.40]
parts = [p * weight for p, weight in zip(terms, weights)]
print("parts", [round(x, 3) for x in parts])
print("combined", round(sum(parts), 3))
```

**Expected output**

```text
parts [0.01, 0.04, 0.12, 0.2]
combined 0.37
```

The lists run from unigram to four-gram. Pairing in a different order changes the answer. Python's `zip` stops at the shorter list, so a missing weight could silently omit a term. Check lengths and order before relying on a printed result.

## From a row to a model

For each order, decide which suffix of the same history it needs. Use the matching training counts and the prediction vocabulary from Sopheap Sothiphak. Calculate add-k at each order before applying weights. Use the same weights for every candidate in a given comparison. Decide how the first few words of a sequence obtain their histories before scoring.

Why does normalization work? Across all candidates, each smoothed distribution totals one. A weighted sum of those totals is exactly the sum of the weights, also one.

**Reason about tests** — A weighted average with valid weights must lie between the smallest and largest component for that candidate. If one weight is one and the rest are zero, which value should survive? What should happen if the weights total 1.2? Explain what your student implementation will report rather than silently accepting invalid settings.

## Choose parameters fairly

For LM2-02, give each trial a distinct ID in [validation.csv](../../results/validation.csv). Record weights in order 1–4 and record $k$ separately. For a small experiment, vary one setting at a time, hold the training counts and validation events fixed and compare unrounded validation perplexity. Decide how to break a tie before looking at test results. Freeze the chosen settings.

**Practice** — Move 0.1 weight from order 4 to order 1 in the toy example. Predict the direction of the change before calculating it. Would this single word tell you which model performs better on an entire corpus?

**Writing** — State which settings you actually compared and how you chose one. If multiple parameters changed together, a score change alone cannot identify which one caused it.

**Sources** — `mini_project_1.pdf` p. 1, LM2 and validation permission. `05 n-gram Model.pdf` slides 6–9 and 11. The interpolation calculation and teaching values are supplementary.
