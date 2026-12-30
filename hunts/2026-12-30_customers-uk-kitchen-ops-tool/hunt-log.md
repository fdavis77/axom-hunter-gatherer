# Hunt Log (public edition)

**Hunt ID:** 2026-12-30_customers-uk-kitchen-ops-tool
**Status:** Complete
**How it ran:** every role below was a separate sub-agent, following the skill files in `/skills/`. Nobody was contacted.

## Hunters Deployed
| Hunter | Status | Items returned |
|---|---|---|
| Web Hunter H1 (pain points, tool prices) | Complete | 21 |
| Web Hunter H2 (where chefs gather, first-customer routes) | Complete | 17 |
| GitHub Hunter H3 (product repos) | Complete | 13 *(private)* |
| Docs Hunter | Not required | 0 |

## Loop-Back Rounds
| Round | Gap that triggered it | Hunters run | New items | Still open? |
|---|---|---|---|---|
| 1 | SQ1 (segments) and SQ4 (route to first customers) were Weak | Web, API (public FSA and NOMIS counts) | 14 + 3 | Both still Weak: no owner-run count, no UK first-10 case |

## Evaluation Pipeline
| Gate | Evaluator | Items in | Items out |
|---|---|---|---|
| Gatherer (round 1) | dedupe and cluster | 51 | 51 |
| 1 Relevance | round 1 | 51 | 47 |
| 2 Utility | round 1 | 47 | 47 (17 priority, 25 pass, 5 conditional) |
| 3 Necessity | round 1 | 47 | 41 (KEEP 32, DEFER 9) |
| 1 to 3 | round 2 | 17 | 13 |
| **Final pool** | | | 54 |
| Gate 4 | Challenge (on the draft) | n/a | STANDS WITH CHANGES (0 FATAL, 4 MAJOR, 6 MINOR) |

## Output Files (public edition)
- `scout.md`, `hunt-log.md`, `sources.md` (public sources only, plus the product's public website as W1), `deep-dive.md` (redacted)
- Not published, because they hold the owner's private material: hunter returns, `gathered.md`, `evaluated.md`, the draft.

## Coordinator Notes
- This hunt log was written after the run, from the agents' reports. The Coordinator had missed it during the run.
