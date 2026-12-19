# Mini Project 1 · Approved plan v1.4

**Natural Language Processing · I5GIC · December 21–30, 2026 · Asia/Phnom_Penh**

[Repository](https://github.com/Chumdararith-LOU/text-generation) · [Project board](https://github.com/users/Chumdararith-LOU/projects/5) · [First steps](../README.md) · [Lessons](lessons/README.md)

The assignment is `mini_project_1.pdf` p. 1. Deliver two four-gram models, test perplexity for each, two generation demonstrations and a one-to-two-page experimental report. The team chose English Wikipedia, Python `split()` and a small validation comparison. No separate grading weights were supplied.

## Members

| Member | GitHub | Responsibility | Lessons | Hours |
|---|---|---|---|---:|
| Rith | [Chumdararith-LOU](https://github.com/Chumdararith-LOU) | Perplexity evaluation and integration | 05, 10 | 7 |
| Phak | [Sothiphak](https://github.com/Sothiphak) | Corpus preparation and n-gram counts | 03, 05 | 7 |
| Phayuk | [aYukine](https://github.com/aYukine) | LM1 · Unsmoothed backoff | 05, 06 | 7 |
| Kimheng | [Kimheng-SOK](https://github.com/Kimheng-SOK) | LM2 · Interpolation, add-k and validation | 05, 07, 08, 10 | 7.5 |
| Kanha | [ROXYTINA](https://github.com/ROXYTINA) | Text generation and report compilation | 05, 09, 11 | 7 |

The **35.5 hours** include coordination, study, review and meeting time. Lessons 03 and 05 are course handouts. Lessons 06–11 are [supplementary notes](lessons/README.md). December 30 is the team’s finish target. Confirm any earlier instructor cutoff and submission instructions.

## Deliverables and evidence

L03 means `03 Text Preprocessing.pdf`. L05 means `05 n-gram Model.pdf`. S06–S11 refer to the team's supplementary lessons, not official slide numbers.

| Task | Member → reviewer | Dec | Hours | Evidence for acceptance |
|---|---|---:|---:|---|
| DATA-01 | Phak → Rith | 22 | 3 | R01–R04 · Source, reproducible 70/10/20 split, tokenizer, training-only vocabulary cap and `<UNK>` mapping. Brief, L03 2–6, L05 11. |
| NGRAM-01 | Phak → Phayuk | 23 | 2.5 | R05 · Verified order 1–4 training counts, respecting boundaries. L05 6–10. |
| MEET-01 | Everyone | 24 | 0.5 each | Show the five demos, resolve shared formats and record owners and due dates on the card. |
| LM1-01 | Phayuk → Kimheng | 25 | 5 | R06 · Unsmoothed backoff, trigger and zero-event behavior demonstrated. Brief LM1, S06. |
| LM2-01 | Kimheng → Phayuk | 25 | 4.5 | R07–R08 · Four interpolated terms, each add-k smoothed. Brief LM2, S07–08. |
| LM2-02 | Kimheng → Rith | 26 | 1.5 | R09 · Validation trial rows and frozen settings. Brief, S08, S10. |
| EVAL-01 | Rith → Phak | 27 | 2.5 | R10 · Paired test scores and identical event definition. L05 10–15, S10. |
| GEN-01 | Kanha → Phayuk | 27 | 3 | R11 · Actual LM1 and LM2 outputs with shared conditions. Brief II, L05 14, S09. |
| INT-01 | Rith → Kanha | 28 | 1.5 | R13 · Reproducible student run, documentation, verification links. Team review. |
| DOC-01 | Kanha → Rith | 29 | 2.5 | R12 · Reviewed student report with traceable results. Brief, S11. |
| READY-01 | Rith → Everyone | 30 | 0.5 | Confirm reproducibility, report length, packaging and remaining blockers. Submission stays with a student. |

The meeting and readiness check come from the existing coordination allowance. Rith maintains the plan and templates. Each task owner maintains the corresponding module, tests or evidence named in the project card. Kanha compiles contributions without concurrent edits to the report. Students own their code, checks, experiments, analysis and writing.

## Shared formats

- [Sample input](../data/README.md) — UTF-8 text with one sequence per line for practice. `prepare_corpus(text)` returns training, validation and test sequences (each a list of token lists) plus the shared prediction vocabulary. Record splitting units, vocabulary cap, ties and marker choices in the corpus record.
- `build_counts(training_data)` returns counts by integer order 1–4, keyed within each order by chronological token tuples. No count spans sequence boundaries.
- Each model module exposes `build_model`. Supply counts and vocabulary, plus weights in order 1–4 and `k` for LM2. Return a callable `model(word, context)` producing one numeric probability. Use a token tuple with up to three prior tokens, oldest first. Proposed candidate access for generation is `model.vocabulary`. Confirm this handoff with the model owners before integration.
- `perplexity(model, test_data)` accepts mapped validation or test sequences for the relevant phase. `generate(model, seed, max_tokens)` accepts seed tokens and a new-token limit, returning text. Use [result templates](../results/) and link the settings, revision and run evidence in the project card.
- Students may reorganize internals freely. Discuss changes affecting others in the relevant project card before adoption. State the fallback condition, boundary handling, generation rule, ties and stop policy. Lessons 06 and 09 illustrate choices left open by the brief.

## December checkpoints

| Day | Decision or handoff |
|---|---|
| 21–23 · M1 | All five members start with sample inputs. Record the corpus by Dec 22 and share training counts by Dec 23. |
| Thursday 24 · MEET-01 | Five demos in [README](../README.md). Resolve shared conventions, blockers and weekend coverage. The team selects the time and location. |
| 25 · M2 | Verify both model interfaces. Rith hands the working evaluator to Kimheng for validation. |
| 26–27 · M3 | Freeze settings on Dec 26. On Dec 27 compare both models on identical unseen events and record generated examples. |
| 28–29 · M4 | Reproduce a full run on Dec 28. Complete the report and asynchronous peer review on Dec 29. |
| 30 · M5 | Recovery buffer and readiness check. Rith confirms packaging, destination and student submitter. |

**Longest sequence** — DATA-01 → NGRAM-01 → LM2-01 → LM2-02 → final EVAL-01 → INT-01 → DOC-01. The early evaluator handoff is a checklist step, separate from final scoring. LM1 and both generators must also be ready before integration. While waiting, use sample counts and blank records. Keep the test set closed until settings freeze.

**Record of work** — Use the **Team tasks** view of [GitHub Project #5](https://github.com/users/Chumdararith-LOU/projects/5) and progress from Backlog → To Do → In Progress → In Review → Done. Each of the 11 standalone cards has a stable ID. Keep the member, reviewer, dates, estimated hours, difficulty, milestone and review evidence on the card. Use the [card template](PROJECT_TASK.md) for future work. No calendar or invitations are planned.
