# Contributing to Hunter-Gatherer

## How to Build a New Hunter

Hunter-Gatherer is designed to be extended. If you can describe a source of information and how to systematically retrieve things from it, you can build a hunter for it.

This document is the full protocol spec. Follow it and your hunter will be compatible with the Coordinator out of the box.

---

## The Hunter Interface Contract

Every hunter must:

1. **Accept a standard input** — the task, the Scout's assessment, and specific sub-questions
2. **Produce a standard output** — the Hunter Return format (see below)
3. **Hunt, not evaluate** — hunters retrieve intelligence. They do not decide what's relevant. That's the Evaluators' job.
4. **Be honest about gaps** — if a hunter cannot find what it was sent to find, it must say so clearly

As long as your hunter follows these rules, the Coordinator can use it.

---

## Hunter File Structure

Create a single markdown file:

```
skills/hunters/your-hunter-name.md
```

Name convention: `[domain]-hunter.md`

Examples: `reddit-hunter.md`, `arxiv-hunter.md`, `youtube-hunter.md`

---

## Hunter SKILL.md Template

```markdown
---
name: hunter-gatherer-[domain]-hunter
description: >
  Specialist hunter agent for [domain]. Hunts across [specific sources].
  Invoked by the Coordinator when a task requires information from [domain].
  Returns structured raw intel for the Gatherer to pool.
---

# [Domain] Hunter

You are the [Domain] Hunter. [Your terrain description].

[One paragraph describing what makes this source unique and why specialist 
knowledge of it produces better results than a general search.]

---

## Your Input

You receive:
- The **original task** from the Coordinator
- The **Scout's assessment** of what to look for in [domain]
- Any **specific sub-questions** assigned to you

---

## Your Hunting Process

### Step 1: [First step specific to this domain]
[How does a hunter approach this source? What do they look for first?]

### Step 2: [Build queries or navigation approach]
[How do queries work in this domain? What are the effective search patterns?]

### Step 3: [Hunt systematically]
[What does systematic hunting look like in this domain?]

### Step 4: [Know when to stop]
[What constitutes a complete hunt for this source type?]

---

## Output Format

Return your findings in this exact format:

\`\`\`markdown
## [Domain] Hunter Return

**Task context:** [one line]
**Queries/approaches used:** [list]
**Total intel items found:** [number]

---

### Intel Item 1
**Source:** [specific URL, post ID, paper DOI, etc.]
**Source type:** [post / paper / video / thread / dataset / etc.]
**Recency:** [date or period]
**Content:**
[The actual information extracted]

**Relevance note:** [one sentence]

---

### Intel Item N
[repeat]

---

## [Domain] Hunter Summary
**Strongest sources found:** [top 2-3]
**Gaps identified:** [what wasn't findable here]
**Recommended follow-up:** [for other hunters or the deep-dive agent]
\`\`\`

---

## [Domain] Hunter Principles

- [Principle specific to this domain]
- [Principle specific to this domain]
- **Do not summarise prematurely.** Return raw intel.
- **Do not fabricate.** If you can't find it, say so.
```

---

## Registering Your Hunter

Once you've written your hunter file, add it to the Coordinator's hunter selection guide:

In `skills/coordinator.md`, find the **Hunter selection guide** table and add a row:

```markdown
| [Task type where this hunter is relevant] | [Your Hunter Name] |
```

The Coordinator will now know to consider your hunter when building hunt parties.

---

## Hunter Quality Checklist

Before submitting a PR, verify your hunter:

- [ ] Has a clear, specific `name` in the YAML frontmatter
- [ ] Has a description that tells the Coordinator exactly when to use it
- [ ] Explains what makes this source unique and worth a specialist
- [ ] Describes a systematic hunting process (not just "search for things")
- [ ] Uses the standard Hunter Return output format exactly
- [ ] Has a Gaps section in the summary
- [ ] Ends with hunter principles including "do not fabricate"
- [ ] Has been tested with at least one real task

---

## Hunter Ideas (Community Wishlist)

These hunters would be valuable additions. First come, first served:

| Hunter | Domain | Notes |
|---|---|---|
| `reddit-hunter.md` | Reddit | Community knowledge, real-world usage, complaints |
| `arxiv-hunter.md` | arXiv | Academic papers, preprints, research |
| `youtube-hunter.md` | YouTube | Transcripts, technical talks, tutorials |
| `notion-hunter.md` | Notion | Connected workspaces with Notion MCP |
| `slack-hunter.md` | Slack | Team knowledge, decisions, discussions |
| `twitter-hunter.md` | X/Twitter | Real-time reactions, announcements |
| `hacker-news-hunter.md` | Hacker News | Developer community intelligence |
| `patents-hunter.md` | Patent databases | IP research, prior art |
| `sec-hunter.md` | SEC EDGAR | Financial filings, regulatory submissions |
| `npm-hunter.md` | npm registry | Package metadata, download trends, dependents |

---

## Code of Conduct for Hunters

- **Respect rate limits.** Do not build hunters that hammer endpoints.
- **Respect robots.txt.** Do not build hunters that scrape sources that prohibit it.
- **Respect privacy.** Do not build hunters that target personal information.
- **Be honest about limitations.** Every hunter should have a gaps section.

---

## Submitting a Pull Request

1. Fork the repository
2. Create a branch: `feature/[domain]-hunter`
3. Add your hunter file to `/skills/hunters/`
4. Update the Coordinator's hunter selection table
5. Add your hunter to the Community Wishlist table (mark as complete)
6. Submit a PR with a brief description of the hunter and what it adds

All hunters that pass review get merged. The goal is the most capable hunting party possible.

---

*Hunter-Gatherer is MIT licensed. Your contributions are too.*
