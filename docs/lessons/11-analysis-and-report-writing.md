# 11 · Turn evidence into a short report

[Previous · Evaluation](10-experiments-and-evaluation.md) · [Learning guide](README.md) · [Blank report](../../report/report.md)

**Goal** — Make a comparison another student can check, keep claims within the evidence and fit the report into one to two pages. Read Lesson 10 first.

## Start with evidence

| Claim | Find the evidence first |
|---|---|
| Both models saw the same data | Corpus revision, partitions, vocabulary, scored positions and count |
| A setting was chosen on validation | Trial ID, four weights, k and validation scores |
| A model predicted held-out text better | Both final test scores and matching run settings |
| A sample repeated words | Original seed, complete output, selection rule and stop condition |
| One particular method caused a difference | A controlled comparison isolating that change |

LM1 and LM2 differ in more than one way. Comparing the complete models alone cannot isolate the effect of smoothing from the effect of interpolation.

## Arithmetic practice with fictional numbers

Imagine **practice rows A and B** scored on the same 50 events. A has perplexity 12 and B has 9. The absolute decrease is 3 perplexity units. The relative decrease uses A as its baseline.

**Relative decrease in percent** = 100 × (A − B) / A

A is a positive finite reference score and B is the comparison score. This optional calculation helps interpret a table. The required metric remains perplexity. Never substitute these invented numbers for your own results.

```python
reference = 12.0
comparison = 9.0
decrease = reference - comparison
print("absolute decrease", decrease)
print("relative decrease", f"{100 * decrease / reference:.1f}%")
```

**Expected output**

```text
absolute decrease 3.0
relative decrease 25.0%
```

The first print shows the difference. The second converts it to a percentage of the reference. A 25% decrease in perplexity does not mean 25% more correct words. Reversing the reference changes the denominator. An infinite score makes this comparison unsuitable. Explain the underlying zero event instead.

**Check your reasoning** — Can you reproduce the difference from unrounded rows? Were the events identical? Does your wording name the baseline? If the printed values agree after rounding, inspect the original measurements before claiming a difference.

## A writing exercise

A weak claim would be “B understands language.” The toy evidence supports the narrower observation “On these 50 practice events, B had lower perplexity than A.” Neither sentence explains a cause. To investigate a cause, identify a concrete event and compare the probabilities assigned to its observed token. Ask whether another changed setting could explain the difference.

Make four notes before drafting.

1. **Observation** — Which measured values or exact words are you describing?
2. **Interpretation** — What does the metric mean for these events?
3. **Evidence** — Can you trace one example to training counts, a fallback decision or a weighted term?
4. **Limitation** — Which alternative explanation remains possible?

## A two-page layout

| Space | Reader's question | Contributor |
|---|---|---|
| First half of page 1 | What corpus, split, tokenizer and vocabulary were used? | LOU Chumdararith and Sopheap Sothiphak |
| Second half of page 1 | How do the models differ? Which settings were selected and why? | Pholl chanphayuk and SOK KIMHENG |
| First half of page 2 | What did the final comparison and two generated examples show? | LOU Chumdararith and Sreng Sopheakanha |
| Remaining space | What is supported, uncertain or limited? Which sources were used? | Everyone, compiled by Sreng Sopheakanha |

For one page, shorten background and examples first. Keep the settings, score table, comparison and limitations readable. Check the actual rendered length. The brief supplies no submission format or grading weights.

## Review before handoff

- [ ] Every number points to a real run or corpus record.
- [ ] Validation choices and final test results are clearly separated.
- [ ] The examples preserve what the models produced.
- [ ] Each student can explain their own contribution.
- [ ] The report is one to two pages and credits sources and assistance according to course rules.

**Practice** — If a model produces a pleasing example but has higher test perplexity, what does each observation tell you? Draft one sentence about each without claiming the example represents the whole corpus.

**Sources** — `mini_project_1.pdf` p. 1, parts I–II and report instruction. `05 n-gram Model.pdf` slides 11–15. The practice scores and layout are supplementary.
