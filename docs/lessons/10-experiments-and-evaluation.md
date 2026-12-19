# 10 · A fair experiment and a perplexity score

[Previous · Generation](09-text-generation.md) · [Learning guide](README.md) · [Next · Analysis](11-analysis-and-report-writing.md)

**Goal** — Plan a fair comparison, calculate perplexity by hand and recognize a misleading result. Review Lesson 05, slides 10–11 and 13–15.

## Three partitions answer different questions

| Partition | Example with 100 units | What you may learn |
|---|---:|---|
| Training | 70 | Vocabulary, unknown-token mapping and n-gram counts |
| Validation | 10 | Which trial settings to keep |
| Test | 20 | How frozen models predict unseen text |

If units vary in length, token proportions can differ. Split first as required by the brief. Avoid duplicate text across partitions. Build the vocabulary from training and apply it unchanged. Choosing words or parameters after inspecting test scores leaks information into the comparison.

## What perplexity asks

Imagine two events. The model assigned probability $1/2$ to the first word that really occurred and $1/8$ to the second. Their product is $1/16$. The inverse is 16. Taking the square root for two predictions gives **4**. A model giving each correct token probability $1/4$ would have the same score.

$$
\mathrm{PP}=\left(\prod_{t=1}^{N}p_t\right)^{-1/N}
=\exp\left(-\frac{1}{N}\sum_{t=1}^{N}\log p_t\right).
$$

$N$ counts scored predictions, $t$ is their position and $p_t$ is the probability assigned to the **observed** token given its history. Here log is the natural logarithm and exp undoes it. Logs avoid multiplying a long list of tiny numbers. Lower perplexity means the observed tokens received a higher geometric mean probability on the same events.

## Check the arithmetic in Python

```python
from math import exp, log

first = 0.5
second = 0.125
print("joint", first * second)
mean_log = (log(first) + log(second)) / 2
print("perplexity", round(exp(-mean_log), 3))
```

**Expected output**

```text
joint 0.0625
perplexity 4.0
```

The negative sign takes the inverse in log space. Dividing by two accounts for two predictions. This example assumes positive probabilities. Never pass zero to Python's `log`. A genuine zero event gives infinite perplexity. Distinguish that from a crash, a missing score and a partition with no predictions, where the average is undefined.

## Plan student verification

| Question | Reason to ask it |
|---|---|
| Which positions count? | Scoring a start symbol on one side changes the comparison. |
| Are histories inside the same sentence? | Crossing a boundary can supply unintended context. |
| What if all observed probabilities equal one? | The product is one and perplexity is one. |
| What if the same two events are repeated? | Doubling both log sum and count preserves the average. |
| What if sentences differ in length? | Averaging sentence perplexities generally differs from pooling log sums and event counts. |
| What if the result is below one? | Check the sign, denominators and whether any probability exceeds one. |

Choose your own examples. Compare a short hand calculation with the log calculation. Check that both models see exactly the same events. Round only for presentation.

## From trials to the report

1. **December 25** — LOU Chumdararith makes the evaluator available for validation. SOK KIMHENG records an ID, four weights, $k$ and validation perplexity per row in [validation.csv](../../results/validation.csv).
2. **December 26** — Select settings using validation evidence. Record the reason and freeze them. Keep the test set unused.
3. **December 27** — Score both finalized models on the shared test events. Save model ID, event count and perplexity in [perplexity.csv](../../results/perplexity.csv). Link the run, settings and revision in EVAL-01. Explain a genuine infinite score explicitly.
4. **December 28** — Ask a reviewer to reproduce the run. Record any defect and correction. Preserve earlier evidence and avoid selecting new settings using test results.

**Practice** — If validation improves while test perplexity worsens, which observation describes final generalization? Does that comparison alone explain why it happened?

**Sources** — `mini_project_1.pdf` p. 1, split, validation and part I. `05 n-gram Model.pdf` slides 10–11, 13–15. The example and experiment workflow are supplementary.
