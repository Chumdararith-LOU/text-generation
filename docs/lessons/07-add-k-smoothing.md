# 07 · Add-k smoothing

[Previous · Backoff](06-backoff.md) · [Learning guide](README.md) · [Next · Interpolation](08-interpolation.md)

**Goal** — Calculate one smoothed term, explain the extra denominator and predict the effect of changing $k$. Start with the token and type distinction in Lesson 03, slide 2, and the count ratios in Lesson 05, slides 8–9.

## Why a zero appears

Imagine a toy vocabulary of just **cats**, **dogs** and **birds**. The history **I like** was followed by cats twice and dogs once. Birds belongs to the vocabulary but never followed this history. The count estimate for birds is zero. For LM2 the brief asks you to add a small positive amount to **each** possible continuation at **each** n-gram order.

$$
P_k(w\mid h)=\frac{C(h,w)+k}{N(h)+kV}.
$$

| Symbol | Meaning in the example |
|---|---|
| $h$ | The history “I like” |
| $w$ | A candidate next word |
| $C(h,w)$ | Observed count of that continuation |
| $N(h)$ | Total observed continuations, here 3 |
| $V$ | Number of allowed predicted token types, here 3 |
| $k$ | Positive amount added to every candidate count |

Adding one to three candidates creates three extra units in the denominator. With $k=1$ the new total is $3+3=6$.

| Word | Observed | Before | Adjusted count | After |
|---|---:|---:|---:|---:|
| cats | 2 | 2/3 | 3 | 3/6 |
| dogs | 1 | 1/3 | 2 | 2/6 |
| birds | 0 | 0 | 1 | 1/6 |
| **Total** | **3** | **1** | **6** | **1** |

## Try one row of counts

```python
counts = {"cats": 2, "dogs": 1, "birds": 0}
k = 1
total = sum(counts.values())
size = len(counts)
for word, count in counts.items():
    chance = (count + k) / (total + k * size)
    print(word, round(chance, 4))
```

**Expected output**

```text
cats 0.5
dogs 0.3333
birds 0.1667
```

The example lists every candidate explicitly. A real count table may omit zero-count words. Its number of stored entries for one history can therefore be smaller than the full vocabulary size. Get the latter from the shared training vocabulary. Keep displayed rounding out of subsequent calculations.

## What to check before implementation

1. Identify which tokens can be predicted. Agree on `<UNK>` and end markers. A context-only start marker should not be counted as a candidate.
2. Choose the history for the order being studied. The unigram has an empty history, so its total counts all eligible training predictions.
3. Use that order's counts and the same prediction vocabulary. When no continuation exists, the ratio becomes $k/(kV)=1/V$ for positive $k$ and a nonempty vocabulary.
4. Hand each smoothed term to the interpolation step. Smoothing only the final combined value misses the requirement on page 1.

**Debugging** — Adding $k$ only to the numerator makes the row sum too large. Counting only observed continuations as $V$ has a similar effect. If a word is already mapped to `<UNK>`, use that shared token rather than expanding the vocabulary at evaluation time.

**Practice** — With $k=0.5$, work out the three fractions by hand. Which word changes most compared with $k=1$? What happens as $k$ grows very large? Check the row total before interpreting the change.

**Experiment and writing** — Keep the weights fixed while investigating $k$ on validation data. Record the settings and actual validation perplexity. Explain the observed tradeoff between frequent and rare continuations. A positive probability alone does not prove better prediction.

**Sources** — `mini_project_1.pdf` p. 1, LM2. `03 Text Preprocessing.pdf` slide 2. `05 n-gram Model.pdf` slides 8–9. The smoothing derivation and toy counts are supplementary.
