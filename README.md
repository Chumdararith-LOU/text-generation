# Mini Project 1 · Text generation

**Natural Language Processing · I5GIC**

Compare two four-gram models on the same unseen text, generate from each and explain the experiments in one to two pages.

[Team plan v1.3](docs/PROJECT_PLAN.md) · [Project board](https://github.com/users/Chumdararith-LOU/projects/5) · [Six short lessons](docs/lessons/README.md) · [Corpus record](data/README.md) · [Report outline](report/report.md) · [GitHub issues](https://github.com/Chumdararith-LOU/text-generation/issues)

## Start here · December 21–30, 2026

| Member | First independent step | Before the [Thursday, December 24 review](https://github.com/Chumdararith-LOU/text-generation/issues/14) |
|---|---|---|
| LOU Chumdararith | [Read 10](docs/lessons/10-experiments-and-evaluation.md) and define the scoring inputs | Bring a token-count convention and an example of a perplexity check |
| Sopheap Sothiphak | [Record a source](data/README.md) and sketch three partitions | Show the vocabulary, partition sizes and shared counts |
| Pholl chanphayuk | [Read 06](docs/lessons/06-backoff.md) and trace a missing context | Show how LM1 handles a known and an unknown history |
| SOK KIMHENG | [Read 07](docs/lessons/07-add-k-smoothing.md) and [08](docs/lessons/08-interpolation.md) | Show one smoothed term and how weights affect a prediction |
| Sreng Sopheakanha | [Read 09](docs/lessons/09-text-generation.md) and list generation inputs | Bring a context trace and a [report plan](docs/lessons/11-analysis-and-report-writing.md) |

Each student owns the implementation, checks, evidence and explanation for their part. Use Python 3. No package installation is needed for the lesson examples. Each fenced Python block runs independently.

## What the team will build

1. Split the English Wikipedia corpus by complete text units into **70% training, 10% validation and 20% testing**. Apply Python `split()`. Build the limited vocabulary on training text and map excluded words to `<UNK>` everywhere.
2. Share counts from training. LM1 uses unsmoothed backoff. LM2 interpolates terms with add-k smoothing at every order.
3. Use validation for parameter decisions. Freeze the settings. Score both models on the same test events and demonstrate generation with a shared prompt.
4. Link verified evidence in the issues and write a one-to-two-page report. The assignment is `mini_project_1.pdf`, page 1.

## Running and verifying

The files in [src](src/) describe interfaces. They intentionally raise `NotImplementedError` until students implement them. The [test files](tests/) are empty and the [result templates](results/) contain no measurements. The [lesson examples](docs/lessons/) use separate invented data.

**INT-01 · LOU Chumdararith** — Document the verified Python version, exact corpus preparation, run and test commands, their expected files and the commit a second student reproduced. Record any limitations. Do not present an empty test suite as verification.

## Working together

Use one short-lived branch per independent task and link its stable ID in the pull request. Agree on shared format changes in the issue before adopting them. The [plan](docs/PROJECT_PLAN.md) records decisions. GitHub issues track live progress. Keep private meeting links, personal availability, unapproved data and the course handouts out of commits.
