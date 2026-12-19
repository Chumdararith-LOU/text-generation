# Mini Project 1 · Approved plan v1.3

**Natural Language Processing · I5GIC · December 21–30, 2026 · Asia/Phnom_Penh**

[Repository](https://github.com/Chumdararith-LOU/text-generation) · [Issues](https://github.com/Chumdararith-LOU/text-generation/issues) · [Project board](https://github.com/users/Chumdararith-LOU/projects/5) · [Milestones](https://github.com/Chumdararith-LOU/text-generation/milestones) · [First steps](../README.md) · [Lessons](lessons/README.md)

The assignment is `mini_project_1.pdf` p. 1. Deliver two four-gram models, test perplexity for each, two generation demonstrations and a one-to-two-page experimental report. The team chose English Wikipedia, Python `split()` and a small validation comparison. No separate grading weights were supplied.

## Members

| Member | GitHub | Responsibility | Lessons | Hours |
|---|---|---|---|---:|
| LOU Chumdararith | [Chumdararith-LOU](https://github.com/Chumdararith-LOU) | Perplexity evaluation and integration | 05, 10 | 7 |
| Sopheap Sothiphak | [Sothiphak](https://github.com/Sothiphak) | Corpus preparation and n-gram counts | 03, 05 | 7 |
| Pholl chanphayuk | [aYukine](https://github.com/aYukine) | LM1 · Unsmoothed backoff | 05, 06 | 7 |
| SOK KIMHENG | [Kimheng-SOK](https://github.com/Kimheng-SOK) | LM2 · Interpolation, add-k and validation | 05, 07, 08, 10 | 7.5 |
| Sreng Sopheakanha | [ROXYTINA](https://github.com/ROXYTINA) | Text generation and report compilation | 05, 09, 11 | 7 |

The **35.5 hours** include coordination, study, review and meeting time. Lessons 03 and 05 are course handouts. Lessons 06–11 are [supplementary notes](lessons/README.md). December 30 is the team’s finish target. Confirm any earlier instructor cutoff and submission instructions.

## Deliverables and evidence

L03 means `03 Text Preprocessing.pdf`. L05 means `05 n-gram Model.pdf`. S06–S11 refer to the team's supplementary lessons, not official slide numbers.

| Task | Owner → reviewer | Dec | Hours | Evidence for acceptance |
|---|---|---:|---:|---|
| [DATA-01](https://github.com/Chumdararith-LOU/text-generation/issues/5) | Sopheap Sothiphak → LOU Chumdararith | 22 | 3 | R01–R04 · Source, reproducible 70/10/20 split, tokenizer, training-only vocabulary cap and `<UNK>` mapping. Brief, L03 2–6, L05 11. |
| [NGRAM-01](https://github.com/Chumdararith-LOU/text-generation/issues/6) | Sopheap Sothiphak → Pholl chanphayuk | 23 | 2.5 | R05 · Verified order 1–4 training counts, respecting boundaries. L05 6–10. |
| [LM1-01](https://github.com/Chumdararith-LOU/text-generation/issues/7) | Pholl chanphayuk → SOK KIMHENG | 25 | 5 | R06 · Unsmoothed backoff, trigger and zero-event behavior demonstrated. Brief LM1, S06. |
| [LM2-01](https://github.com/Chumdararith-LOU/text-generation/issues/8) | SOK KIMHENG → Pholl chanphayuk | 25 | 4.5 | R07–R08 · Four interpolated terms, each add-k smoothed. Brief LM2, S07–08. |
| [LM2-02](https://github.com/Chumdararith-LOU/text-generation/issues/9) | SOK KIMHENG → LOU Chumdararith | 26 | 1.5 | R09 · Validation trial rows and frozen settings. Brief, S08, S10. |
| [EVAL-01](https://github.com/Chumdararith-LOU/text-generation/issues/10) | LOU Chumdararith → Sopheap Sothiphak | 27 | 2.5 | R10 · Paired test scores and identical event definition. L05 10–15, S10. |
| [GEN-01](https://github.com/Chumdararith-LOU/text-generation/issues/11) | Sreng Sopheakanha → Pholl chanphayuk | 27 | 3 | R11 · Actual LM1 and LM2 outputs with shared conditions. Brief II, L05 14, S09. |
| [INT-01](https://github.com/Chumdararith-LOU/text-generation/issues/12) | LOU Chumdararith → Sreng Sopheakanha | 28 | 1.5 | R13 · Reproducible student run, documentation, verification links. Team review. |
| [DOC-01](https://github.com/Chumdararith-LOU/text-generation/issues/13) | Sreng Sopheakanha → LOU Chumdararith | 29 | 2.5 | R12 · Reviewed student report with traceable results. Brief, S11. |

**Parent issues** — [P01 Corpus and n-gram preparation](https://github.com/Chumdararith-LOU/text-generation/issues/1) · [P02 Language model development](https://github.com/Chumdararith-LOU/text-generation/issues/2) · [P03 Evaluation and text generation](https://github.com/Chumdararith-LOU/text-generation/issues/3) · [P04 Integration and final report](https://github.com/Chumdararith-LOU/text-generation/issues/4)

LOU Chumdararith maintains the plan and templates. Each task owner maintains the corresponding module, tests or evidence named in the issue. Sreng Sopheakanha compiles contributions without concurrent edits to the report. Students own their code, checks, experiments, analysis and writing.

## Shared formats

- [Sample input](../data/README.md) — UTF-8 text with one sequence per line for practice. `prepare_corpus(text)` returns training, validation and test sequences (each a list of token lists) plus the shared prediction vocabulary. Record splitting units, vocabulary cap, ties and marker choices in the corpus record.
- `build_counts(training_data)` returns counts by integer order 1–4, keyed within each order by chronological token tuples. No count spans sequence boundaries.
- Each model module exposes `build_model`. Supply counts and vocabulary, plus weights in order 1–4 and `k` for LM2. Return a callable `model(word, context)` producing one numeric probability. Use a token tuple with up to three prior tokens, oldest first. Proposed candidate access for generation is `model.vocabulary`. Confirm this handoff with the model owners before integration.
- `perplexity(model, test_data)` accepts mapped validation or test sequences for the relevant phase. `generate(model, seed, max_tokens)` accepts seed tokens and a new-token limit, returning text. Use [result templates](../results/) and link the settings, revision and run evidence in the issue.
- Students may reorganize internals freely. Discuss changes affecting others in a linked issue before adoption. State the fallback condition, boundary handling, generation rule, ties and stop policy. Lessons 06 and 09 illustrate choices left open by the brief.

## December checkpoints

| Day | Decision or handoff |
|---|---|
| 21–23 · M1 | Start all five roles using sample inputs. Record the corpus by Dec 22 and share training counts by Dec 23. |
| Thursday 24 · [MEET-01](https://github.com/Chumdararith-LOU/text-generation/issues/14) | Five demos in [README](../README.md). Resolve shared conventions, blockers and weekend coverage. The team selects the time and location. |
| 25 · M2 | Verify both model interfaces. LOU Chumdararith hands the working evaluator to SOK KIMHENG for validation. |
| 26–27 · M3 | Freeze settings on Dec 26. On Dec 27 compare both models on identical unseen events and record generated examples. |
| 28–29 · M4 | Reproduce a full run on Dec 28. Complete the report and asynchronous peer review on Dec 29. |
| 30 · M5 | Recovery buffer and readiness check. LOU Chumdararith confirms packaging, destination and student submitter. |

**Longest sequence** — DATA-01 → NGRAM-01 → LM2-01 → LM2-02 → final EVAL-01 → INT-01 → DOC-01. The early evaluator handoff is a checklist step, separate from final scoring. LM1 and both generators must also be ready before integration. While waiting, use sample counts and blank records. Keep the test set closed until settings freeze.

**Record of work** — Use the GitHub Project *NLP — Mini Project 1* and progress from Backlog → To Do → In Progress → In Review → Done. Link reviewed evidence by stable ID. No calendar or invitations are planned.
