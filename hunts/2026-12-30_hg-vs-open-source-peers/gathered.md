# Gathered Intelligence

**Hunt:** hg-vs-open-source-peers | **Date:** 2026-12-30
**Hunters deployed:** GitHub Hunter, Web Hunter (round 1); Web Hunter (round 2, loop-back)

## Corroboration Log
- "Plan, then fan out, then verify before release" — GPT Researcher (planner/execution/publisher), pratikjain-tpm/deep-research-agents (5 phases), and the NVIDIA, arXiv 2611.17041 and 2603.28376 results.

## Cluster 1: Peer repositories (GitHub Hunter)
- **1.1** assafelovic/gpt-researcher — 31,402 stars, pushed 2026-12-27, Apache-2.0, active. Planner generates questions, crawler agents gather per question, sources are summarised and tracked, then filtered and aggregated. Also installable as a Claude Skill. Source: README. [S1]
- **1.2** stanford-oval/storm — 32,106 stars, pushed 2025-09-30, MIT, not archived but no push in ~15 months. Perspective-guided question asking and simulated expert conversation; two stages (pre-writing research and outline, then writing). Source: README. [S2]
- **1.3** langchain-ai/open_deep_research — 12,671 stars, pushed 2026-08-10, MIT, **archived**. Ranked #6 on Deep Research Bench with 0.4344 as of Aug 2025 per its README. Source: README, repo metadata. [S3]
- **1.4** pratikjain-tpm/deep-research-agents — 1 star, pushed 2026-04-21. Closest peer: Claude Code agents, nine of them, five phases including a QA phase (fact-check, evidence scoring) and an adversarial "devil's advocate" phase before synthesis. Source: README. [S4]
- **1.5** (no source; empty result) GitHub searches for "claude code skills research agents" and "multi-agent research evaluator gates" returned no repositories. Query phrasing may matter; this is a weak negative.

## Cluster 2: Research on what works (Web Hunter)
- **2.1** NVIDIA AI-Q deep researcher docs: planner drafts 4–6 queries; a registry records URLs returned by every search call; citations are checked deterministically against that registry. Flag: ⚠️ vendor docs. [S5]
- **2.2** arXiv 2611.17041: a local verifier checks each candidate report for coverage and evidence; a global verifier checks the final answer; failures send control back for more research. Flag: ⚠️ preprint, read via search summary. [S6]
- **2.3** arXiv 2603.28376 (Marco DeepResearch): main agent, search sub-agent and independent verifier sub-agent that re-checks with web tools. Flag: ⚠️ preprint. [S7]
- **2.4** LiveResearchBench (arXiv 2510.14240): scores coverage, citation accuracy and association, consistency, depth; reports naive LLM-as-judge setups are inconsistent. Flag: ⚠️ preprint. [S8]

## Cluster 3: This repo as baseline (read directly)
- **3.1** Hunter-Gatherer has three sequential gates but, after reading `coordinator.md`, `gatherer.md`, `necessity-eval.md` and part of `deep-dive.md`: gaps found at Gate 3 are reported in the deep dive, and nothing sends the hunt back for another round. [S9]

## Round 2 (loop-back): sub-question 3 "what research says works" was Weak at Gate 3

### Cluster 4: Citation reliability in deep-research agents (Web Hunter, snippet depth)
- **4.1** [S10] Hallucinated URL rates of 3–13% (5–18% non-resolving) across 10 models and agents; deep research agents showed the highest hallucination rates despite generating far more citations. Releases a URL-checking tool. The same summary notes another 2026 paper finding that increased search depth degraded factual accuracy while surface citation metrics stayed stable (this second claim has no registered source of its own). Flag: ⚠️ preprint, snippet.
- **4.2** [S11] ReportBench separates statement hallucination (content deviates from the cited source) from citation hallucination (the reference itself is fabricated). Flag: ⚠️ preprint, snippet.
- **4.3** [S12] DeepTRACE audit: citation accuracy of 40–80% for deep-research configurations, and many statements unsupported by their own listed sources. Flag: ⚠️ snippet.

## Gatherer Notes
Raw items 13, after dedup 13, clusters 4. Unverified flags: 7 (all snippet-depth).
