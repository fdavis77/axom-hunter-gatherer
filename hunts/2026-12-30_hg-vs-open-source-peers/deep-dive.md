# Deep Dive: Hunter-Gatherer vs open-source research frameworks

**Hunt date:** 2026-12-30
**Task:** How does Hunter-Gatherer compare with existing open-source multi-agent research frameworks, and what should be improved?
**Intelligence pool:** 10 items (final version, after one loop-back round and the Gate 4 challenge)

## Executive Summary
Hunter-Gatherer shares the standard shape of the field: plan, fan out to specialists, filter, synthesise [S1, S4]. Its distinctive idea is a three-gate filter before synthesis, with plain-markdown output [S9]. At the start of this hunt it lacked three things that the closest peer or recent research treat as central: re-hunting weak sub-questions, a mechanical check that citations trace to retrieved sources, and an agent that attacks the conclusion [S4, S5, S6]. Those three were added after this hunt. The evidence that they help is thin, and one finding warns that more search depth can reduce accuracy [S10].

## Findings

### Where it sits among peers
GPT Researcher is the dominant open project, with 31,402 stars and a push on 2026-12-27 [S1]. LangChain's open_deep_research (12,671 stars) is archived [S3]. The closest peer found is `pratikjain-tpm/deep-research-agents`, a one-star Claude Code project with nine agents over five phases, including fact-check and devil's-advocate phases [S4]. Hunter-Gatherer's niche is skill files with no code dependency plus Obsidian-friendly output [S9]. "Real but small" is a judgement from a handful of searches, not a market study.

### What it lacked, and what was done
1. **Loop-back.** Gate 3 reported gaps but nothing re-hunted them [S9]. Verifier designs in the literature send failed checks back for more research [S6]. *Added:* one targeted follow-up round.
2. **Citation checking.** NVIDIA's docs describe a registry of every retrieved URL, with citations checked against it [S5]. Measured error rates support the worry: 3–13% hallucinated URLs [S10], a split between fabricated references and statements that drift from their source [S11], and citation accuracy of 40–80% in one audit [S12]. *Added:* `sources.md`, depth-read tracking, and a rule that the deep dive cites only registered IDs.
3. **Adversarial review.** The closest peer has a devil's-advocate phase [S4]. *Added:* a Gate 4 Challenge Evaluator that attacks load-bearing claims and checks citations.

### What it does well
Its three gates ask distinct questions (relevant, useful, needed) and its gap-reporting principle is stronger than most peer READMEs checked [S9, S1].

## Key Data Points
| Data point | Value | Source |
|---|---|---|
| GPT Researcher stars / last push | 31,402 / 2026-12-27 | S1 |
| open_deep_research status | archived, 12,671 stars | S3 |
| Hallucinated URL rate | 3–13% | S10 |
| Deep-research citation accuracy | 40–80% | S12 |

## Contradictions and Contested Areas
- **Does more search help?** The verifier papers push for more research on failed checks [S6], while a finding relayed alongside S10 says increased search depth degraded factual accuracy as surface citation metrics stayed stable. That claim has no registered source of its own. This is why loop-back is capped at one round and paired with a citation check.
- The pool is mostly vendor docs and preprints, and the search summaries state the benefits are not independently validated.

## Confidence Assessment
| Area | Confidence | Reason |
|---|---|---|
| Peer star counts, dates, licences | High | Read from the GitHub API this session [S1, S3, S4] |
| Peer architectures | Medium | From README excerpts, not source code |
| Research supports loop-back and citation checks | Low–Medium | Seven of the twelve sources are snippet-depth preprints or docs |
| The three gaps existed in the baseline | Medium–High | Read coordinator, gatherer, scout, necessity-eval and github-hunter in full [S9] |

## Challenge Results
Verdict: STANDS WITH CHANGES (0 FATAL, 3 MAJOR, 2 MINOR).
- **MAJOR, counter-evidence on loop-back:** addressed above in Contradictions; confidence lowered, one-round cap kept.
- **MAJOR, thin support:** every web source is snippet-depth; confidence lowered to Low–Medium.
- **MAJOR, independence:** one agent played every role; recorded in Gaps.
- **MINOR, niche claim:** reworded to "closest peer found".
- **MINOR, stale baseline:** dated note added that the gaps were closed after this hunt.

## Gaps and Unknowns
- **Real-world quality:** nothing here measures whether Hunter-Gatherer's answers improved. Needs side-by-side hunts against GPT Researcher.
- **Primary reading:** not one cited paper was read in full. Read S6, S10 and S12 before relying on the numbers.
- **Independence:** rerun with each role as a separate sub-agent.
- **Unregistered claim:** the "search depth degrades accuracy" finding needs its own source.

## Recommended Next Steps
1. Run the same task through GPT Researcher and compare.
2. Read the three papers behind the data points.
3. Rerun this hunt with separate sub-agents to see whether Gate 4 changes anything.

## Source Index
1. S1 — https://github.com/assafelovic/gpt-researcher — excerpt
2. S3 — https://github.com/langchain-ai/open_deep_research — excerpt
3. S4 — https://github.com/pratikjain-tpm/deep-research-agents — excerpt
4. S5 — https://docs.nvidia.com/aiq-blueprint/2.2.1/architecture/agents/deep-researcher.html — snippet
5. S6 — https://arxiv.org/pdf/2611.17041 — snippet
6. S9 — https://github.com/fdavis77/axom-hunter-gatherer (baseline skill files) — full/excerpt
7. S10 — https://arxiv.org/pdf/2604.03173 — snippet (ID match inferred)
8. S11 — https://arxiv.org/pdf/2508.15804 — snippet
9. S12 — https://microsoft.com/en-us/research/publication/deeptrace-auditing-deep-research-ai-systems-for-tracking-reliability-across-citations-and-evidence — snippet
