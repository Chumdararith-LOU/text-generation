# Learning guide · From a missing word to a defensible comparison

These six **supplementary team lessons** continue the numbering after `05 n-gram Model.pdf`. They are original study notes, separate from the lecturer's slides. The assignment names backoff, interpolation and add-k on page 1. The slides cover their foundations and stop at next-word prediction and perplexity. Where a choice is left open, the notes show a teaching convention and identify the decision the team must make.

**First try** — Predict the printed values on paper. Run the Python 3 block on its own, compare the output and explain any difference. Then change one input. None of the printed values are measurements from the project.

| Read | Question to answer | Useful for |
|---|---|---|
| [06 · Backoff](06-backoff.md) | What happens when the history is missing? | Pholl chanphayuk, Sopheap Sothiphak |
| [07 · Add-k](07-add-k-smoothing.md) | Where does the probability for an unseen word come from? | SOK KIMHENG |
| [08 · Interpolation](08-interpolation.md) | How can several orders contribute together? | SOK KIMHENG, LOU Chumdararith |
| [09 · Generation](09-text-generation.md) | What changes each time a word is chosen? | Sreng Sopheakanha, model owners |
| [10 · Experiments and evaluation](10-experiments-and-evaluation.md) | Which data can inform a decision and what does perplexity measure? | LOU Chumdararith, SOK KIMHENG and reviewers |
| [11 · Analysis and report writing](11-analysis-and-report-writing.md) | Which claims can the evidence support? | All five students |

## Five words to know first

- A **token** is one occurrence of a word or symbol. A **type** is a distinct token value.
- A **history** or context is the sequence immediately before the next token. A four-gram uses up to three previous tokens.
- An **order** is the length of an n-gram including the word being predicted. Order 1 has an empty history.
- A **count** records how many eligible times a sequence occurred in training. A history at the end of a sequence contributes no next word unless an end marker is counted.
- A **distribution** gives the possible next words probabilities that are nonnegative and sum to one.

## Before coding

Revisit `03 Text Preprocessing.pdf`, slides 2–6, and `05 n-gram Model.pdf`, slides 3–11 and 13–15. Use the [class example](../../data/README.md) to discuss token boundaries. Decide the history fallback condition, marker counts, prediction vocabulary and generation rule together. Write down what your team actually selected. If the lecturer gives a different convention, record the change in the linked issue before revising shared behavior.

Write your own implementation, tests and analysis. The examples intentionally isolate one idea at a time. The [team plan](../PROJECT_PLAN.md) connects these ideas to deliverables.
