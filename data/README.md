# Corpus record · DATA-01

Sopheap Sothiphak fills this record. Keep raw and prepared data local. Give teammates enough detail to retrieve the same material.

| Decision | Student record |
|---|---|
| English Wikipedia article titles, source URLs and revision IDs | |
| Retrieval date, attribution and reuse terms | |
| Text included and excluded, order and local file layout | |
| Unit used for splitting, rounding and duplicate handling | |
| Tokenizer | Python `split()` after partitioning |
| Casing, punctuation and sentence boundaries | |
| Training-derived vocabulary limit and tie handling | |
| Treatment of `<UNK>`, `<s>` and `</s>` | |
| Reproduction steps and verification evidence | |

| Partition | Target | Actual units | Tokens | Mapped to `<UNK>` |
|---|---:|---:|---:|---:|
| Training | 70% | | | |
| Validation | 10% | | | |
| Test | 20% | | | |

Keep test text isolated from vocabulary selection and tuning. Record test statistics when settings are fixed. Explain any rounding difference. Check for duplicate text across partitions. Keep separate sequences separate during counting.

## Example input for interface work

```text
I am Sam
Sam I am
I do like ham
```

Adapted from `05 n-gram Model.pdf`, slide 8. Each line represents one sequence. This small example illustrates formatting only.
