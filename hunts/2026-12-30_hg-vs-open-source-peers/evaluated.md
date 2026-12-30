# Evaluation Record

**Hunt:** hg-vs-open-source-peers | **Date:** 2026-12-30

# Round 1

## Gate 1 — Relevance
Failed: 1.5 (an empty search result is not intel about peers). 10 in, 9 out.

## Gate 2 — Utility (Substance / Verifiability / Recency / Depth)
| Item | S | V | R | D | /12 | Decision |
|---|---|---|---|---|---|---|
| 1.1 | 3 | 3 | 3 | 2 | 11 | PASS (priority) |
| 1.2 | 3 | 3 | 1 | 3 | 10 | PASS (recency flag: no push in ~15 months) |
| 1.3 | 3 | 3 | 2 | 2 | 10 | PASS (archived) |
| 1.4 | 3 | 3 | 3 | 3 | 12 | PASS (priority) |
| 2.1 | 3 | 2 | 3 | 2 | 10 | PASS |
| 2.2 | 2 | 1 | 3 | 2 | 8 | PASS (snippet) |
| 2.3 | 2 | 1 | 3 | 2 | 8 | PASS (snippet) |
| 2.4 | 2 | 1 | 3 | 2 | 8 | PASS (snippet) |
| 3.1 | 3 | 3 | 3 | 2 | 11 | PASS |
9 in, 9 out.

## Gate 3 — Necessity
| Item | Decision | Reason |
|---|---|---|
| 1.1 | KEEP | Most-used peer; the planner/executor baseline |
| 1.2 | DROP | Different goal (article writing); adds little to the comparison |
| 1.3 | KEEP | Archived status is a fact about the landscape |
| 1.4 | KEEP | Closest peer; has the phases this repo lacked |
| 2.1 | KEEP | Only source on mechanical citation checking |
| 2.2 | KEEP (corroboration) | Corroborated by 2.3; carries the loop-back finding |
| 2.3 | DROP | Same finding as 2.2 |
| 2.4 | DEFER | Evaluating the framework itself is out of scope, kept at low priority |
| 3.1 | KEEP | Baseline |

9 in: KEEP 6, DROP 2, DEFER 1. Final pool = KEEP + DEFER = 7.

## Gap Analysis (round 1)
| Sub-question | Covered by | Quality |
|---|---|---|
| Peers and activity | 1.1, 1.3, 1.4 | Strong |
| Architecture differences | 1.1, 1.4, 3.1 | Adequate |
| What research says works | 2.1, 2.2 | **Weak** (snippet-depth only) |
| What Hunter-Gatherer lacks | 3.1, 1.4, 2.1, 2.2 | Adequate |

**Follow-up hunt request:** sub-question 3 — already covered: planner/verifier designs; missing: evidence on how reliable citations actually are. Hunter: Web.

# Round 2 (loop-back, one round)
Gate 1: 3 in, 3 out. Gate 2: 4.1 /12=8, 4.2 =8, 4.3 =8, all PASS (snippet depth, preprints). Gate 3 against the existing pool:
| Item | Decision | Reason |
|---|---|---|
| 4.1 | KEEP | Gives the first number on how often cited URLs are wrong |
| 4.2 | KEEP | Adds the statement-vs-citation hallucination split the pool lacked |
| 4.3 | KEEP (perspective) | A different measure (claim support) from 4.1 |
Round 2: 3 in, 3 kept. **Final pool: 10 items.** Sub-question 3 is now Adequate, still snippet-depth only. No further loop-back.

# Gate 4 — Challenge Evaluation
**Draft reviewed:** deep-dive.md (draft)

## Load-bearing claims
1. Hunter-Gatherer lacked loop-back, citation checking and an adversarial phase, unlike the closest peer [S4, S9].
2. Recent research supports verifier-gated loop-back and mechanical citation checks [S5, S6, S10–S12].
3. The framework's niche is real but small [S1, S3, S4].

## Objections
| # | Severity | Claim | Attack | Objection | Resolved by |
|---|---|---|---|---|---|
| 1 | MAJOR | 2 | counter-evidence | The round-2 snippet for S10 says more search depth degraded factual accuracy while citation metrics stayed stable. That undercuts "more rounds help", and it has no registered source of its own. | Lowered confidence; kept the loop-back cap at one round; added the citation check as the mitigation; flagged the unregistered claim |
| 2 | MAJOR | 2 | thin support | Every web source is snippet-depth. Not one preprint was read. | Confidence set to Low–Medium; named as the main gap |
| 3 | MAJOR | all | selection bias | One agent ran every role, so Gate 4 is not independent of the draft. | Disclosed in Gaps; rerun with separate sub-agents is the fix |
| 4 | MINOR | 3 | overreach | "Niche is real" rests on one 1-star peer found by a handful of searches. | Reworded as "the closest peer found" |
| 5 | MINOR | 1 | staleness | The baseline is the repo as it was before this commit. | Added a dated note that the three gaps were then closed |

## Citation Check
All 12 cited IDs exist in `sources.md`. S10: the arXiv ID was matched to "Rao and Wong" by inference, noted in the registry. 7 of 12 sources are snippet-depth. No fabricated or unregistered citations except the one noted in objection 1.

## Gate 4 Summary
Load-bearing claims attacked: 3. FATAL 0, MAJOR 3, MINOR 2. Citation failures: 1 (unregistered claim, objection 1).
**Verdict: STANDS WITH CHANGES**
