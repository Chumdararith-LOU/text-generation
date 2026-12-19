# 06 · Backoff when a history is missing

[Learning guide](README.md) · [Next · Add-k](07-add-k-smoothing.md)

**Goal** — Trace a four-gram prediction, distinguish two kinds of zero and explain why a backoff choice matters for perplexity. First review counts and maximum likelihood in Lesson 05, slides 6–10.

## A prediction with too little evidence

Suppose you want the next word after **we drink hot**. You never saw those three words together. You did see **drink hot tea** twice and **drink hot milk** once. Keeping the most recent words lets you use that evidence.

The assignment asks for *unsmoothed backoff*. It leaves the trigger unspecified. This lesson illustrates **history backoff**. When no token ever followed a history, drop the oldest word and try the shorter suffix. Use the first history that has any continuation, with the same history for every candidate. If even the single-word history is missing, use the training unigram distribution. Empty training data cannot support this choice.

| Order | History | Times followed by any word | Decision |
|---|---|---:|---|
| 4 | we drink hot | 0 | Shorten the history |
| 3 | drink hot | 3 | Use these three events |
| 2 | hot | — | No further lookup needed |
| 1 | empty | — | No further lookup needed |

For the selected history, the unsmoothed estimate is

$$
P(w\mid h)=\frac{C(h,w)}{\sum_{v\in V} C(h,v)}.
$$

Here $h$ is the retained history, $w$ the proposed next word, $V$ the prediction vocabulary and $v$ any candidate in it. $C(h,w)$ counts training events in which $w$ followed $h$. The bottom counts all eligible continuations of $h$.

Tea gets $2/3$, milk gets $1/3$ and coffee gets $0/3$. No count has been added.

## Trace a single decision in Python

```python
long_history = ("we", "drink", "hot")
short_history = long_history[1:]
following = {"tea": 2, "milk": 1}
print("shorter history", short_history)
print("tea", round(following["tea"] / sum(following.values()), 3))
print("coffee count", following.get("coffee", 0))
```

**Expected output**

```text
shorter history ('drink', 'hot')
tea 0.667
coffee count 0
```

The slice keeps the last two tokens in their original order. The dictionary represents the counts after that shorter history. The final lookup shows an unseen continuation inside a history that *does* exist.

## Two zeros and a common mistake

- **Unknown history** means the denominator is zero. Shorten the history before dividing.
- **Unknown continuation** means the numerator is zero and the denominator is positive. In the illustrated convention the probability remains zero. A single such test event makes the full sequence probability zero and perplexity infinite. Record it honestly. Never silently smooth LM1 or omit the event.

A word-by-word fallback is a different convention. If tea and milk already take all the mass, giving coffee another 0.1 from a lower order produces a total of 1.1. Those scores cannot be used directly as a probability distribution. The brief does not specify a redistribution rule. Model owners should agree on the trigger and confirm any alternative before comparing perplexities.

## Implementation and testing questions

For LM1-01, sketch the input counts, ordered context and returned number. Trace the history used at each order. Check whether a tuple of one word is represented consistently. Dropping the newest word by accident changes the question.

On paper, create one example where all three history lengths are missing and one where only the continuation is missing. What should change between them? Sum probabilities over the shared prediction vocabulary before rounding. If the sum differs materially from one, inspect the denominators and whether all candidates used the same history.

**Experiment and writing** — During development, use a small training example to compare a known context with an unseen longer version. Explain which order supplied the evidence. In your report state the actual fallback trigger and how zeros affected evaluation. Avoid claiming backoff eliminates all zeros.

**Self-check** — When a new word maps to `<UNK>`, is there any guarantee that `<UNK>` followed this exact history in training? Explain why.

**Sources** — `mini_project_1.pdf` p. 1, LM1. `05 n-gram Model.pdf` slides 6–10, 13. The history rule and drink example are supplementary teaching choices.
