# Hunt Log

**Hunt ID:** 2026-12-30_hg-vs-open-source-peers
**Task:** How does Hunter-Gatherer compare with existing open-source multi-agent research frameworks, and what should be improved?
**Initiated:** 2026-12-30
**Status:** Complete

## Scout Assessment
Task summary: benchmark Hunter-Gatherer against comparable open-source research frameworks and name improvements.
Required: Web Hunter, GitHub Hunter, plus a read of this repo's own skill files as baseline.
Not required: Docs Hunter (no uploaded documents), API Hunter (no live structured endpoint beyond GitHub search).
Sub-questions: (1) Who are the peers and how active are they? (2) How do their architectures differ? (3) What does recent research say works? (4) What does Hunter-Gatherer lack?

## Hunters Deployed
| Hunter | Status | Items returned |
|---|---|---|
| Web Hunter | Complete, 2 rounds (2 searches) | 4 + 3 |
| GitHub Hunter | Complete (4 repo searches, 4 READMEs read) | 5 |
| Baseline read of this repo | Complete | 1 |
| Docs Hunter / API Hunter | Not required | 0 |

## Loop-Back Rounds
| Round | Gap that triggered it | Hunters run | New items | Still open? |
|---|---|---|---|---|
| 1 | Sub-question 3 "what research says works" was Weak | Web | 3 | Partly: still snippet-depth only |

## Gatherer Summary
Raw items 13, after dedup 13 (overlaps logged as corroboration), clusters 4, sources registered 12.

## Evaluation Pipeline
| Gate | Evaluator | Items in | Items out |
|---|---|---|---|
| 1 (round 1) | Relevance | 10 | 9 |
| 2 (round 1) | Utility | 9 | 9 |
| 3 (round 1) | Necessity | 9 | 7 (6 KEEP + 1 DEFER) |
| 1–3 (round 2) | all | 3 | 3 |
| **Final pool** | | | 10 |
| Gate 4 | Challenge (on the draft) | n/a | Verdict: STANDS WITH CHANGES (3 MAJOR, 2 MINOR, 0 FATAL) |

## Output Files
- [x] `hunt-log.md`  - [x] `gathered.md`  - [x] `sources.md`  - [x] `evaluated.md`  - [x] `deep-dive.md`

## Coordinator Notes
- Run inline by one agent playing every role, not as isolated sub-agents. The gates, and especially Gate 4, were therefore not independent of the draft.
- Web coverage is two searches. Paper claims were read from search-result summaries, never from the papers.
- This hunt's first version ran before the loop-back, registry and challenge changes existed and miscounted DEFER (the framework includes DEFER items in the pool). Both were corrected here.
