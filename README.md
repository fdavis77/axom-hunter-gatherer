# 🏹 Hunter-Gatherer

> *An open-source multi-agent research framework inspired by humanity's earliest and most effective intelligence system.*

---

## The Idea

Before libraries. Before the internet. Before search engines.

Humans survived and thrived by sending out skilled hunters in different directions, each returning with what they found, and then the tribe deciding together what was worth keeping.

**Hunter-Gatherer** brings that same intelligence to AI-powered research.

Instead of a single AI agent trying to do everything — it deploys a **coordinated team of specialist agents**, each hunting a different information source in parallel. They return with findings. Those findings get filtered. What survives the filter gets hunted deeper.

The result is research that is **wider, smarter, and more structured** than anything a single agent can produce.

---

## How It Works

```
TASK IN
   │
   ▼
COORDINATOR
Reads the task. Decides which hunters are needed.
   │
   ├──────────────────────────────────────┐
   ▼                                      ▼
SCOUT                               (reads task intel)
Analyses what types of information
the task actually requires.
   │
   ├─────────┬─────────┬─────────┬────────┐
   ▼         ▼         ▼         ▼        ▼
 Web       GitHub    Docs      API    [extensible]
Hunter    Hunter    Hunter   Hunter    Hunters
   │         │         │         │        │
   └────┬────┘         └────┬────┘        │
        └──────────┬─────────┘────────────┘
                   ▼
               GATHERER
         Pools all returned intel
                   │
                   ▼
         EVALUATOR AGENTS (3 gates)
         ├── Gate 1: Is this what we're looking for?
         ├── Gate 2: Is this useful?
         └── Gate 3: Do we need this?
                   │
                   ▼
            DEEP DIVE AGENT
         Works only on what passed
         all three evaluation gates
                   │
                   ▼
            RAW OUTPUT (.md)
         Clean structured markdown.
         Works standalone or as an
         Obsidian vault node.
```

---

## Output Format

Every completed hunt produces a folder of raw markdown files:

```
/hunts
  └── YYYY-MM-DD_task-name/
        ├── hunt-log.md       ← what was hunted, where, by which agent
        ├── gathered.md       ← everything collected before filtering
        ├── evaluated.md      ← what passed the 3 gates and why
        └── deep-dive.md      ← final synthesised research output
```

**No proprietary formats. No lock-in. Just markdown.**

Drop the `/hunts` folder into an Obsidian vault and you get a self-building knowledge graph. Use it standalone and you get clean research files. Pipe it into another tool and it just works.

---

## File Structure

```
hunter-gatherer/
│
├── README.md                          ← you are here
├── LICENSE                            ← MIT
│
├── /skills
│     ├── coordinator.md               ← orchestrates the whole hunt
│     ├── scout.md                     ← analyses the task, assigns hunters
│     ├── gatherer.md                  ← collects and pools all returns
│     ├── deep-dive.md                 ← final synthesis agent
│     │
│     ├── /hunters
│     │     ├── web-hunter.md          ← searches the open web
│     │     ├── github-hunter.md       ← searches GitHub repos and code
│     │     ├── docs-hunter.md         ← searches uploaded documents
│     │     └── api-hunter.md          ← queries structured APIs
│     │
│     └── /evaluators
│           ├── relevance-eval.md      ← Gate 1: Is this what we need?
│           ├── utility-eval.md        ← Gate 2: Is this useful?
│           └── necessity-eval.md      ← Gate 3: Do we need this?
│
├── /output-templates
│     ├── hunt-log.md
│     ├── gathered.md
│     ├── evaluated.md
│     └── deep-dive.md
│
├── /spec
│     └── contributing.md              ← build your own hunter
│
└── /examples
      └── 2026-12-29_how-hunters-are-selected/   ← a finished hunt (format example)
```

---

## Getting Started

### With Claude Code

1. Clone this repo into your Claude Code workspace
2. Point Claude at the `skills/coordinator.md` file
3. Give it a research task
4. Watch the hunt begin

### With Obsidian

1. Complete a hunt using Claude Code
2. Copy your `/hunts` output folder into your Obsidian vault
3. Every hunt becomes a linked node in your knowledge graph
4. Over time your vault becomes the AI's persistent memory

### Standalone

Run any individual skill file as a prompt file in any AI terminal. Each agent is fully self-contained.

---

## Design Principles

**1. Raw over proprietary**
Output is always clean markdown. No dependencies, no lock-in.

**2. Task-driven spawning**
Agents are only spawned when the task requires them. No wasted compute.

**3. Each hunter is a specialist**
A web hunter thinks differently from a GitHub hunter. Specialisation produces better results.

**4. Three gates, not one**
Information passes through three independent evaluation agents before it reaches the deep dive. Bad data dies early.

**5. Infinitely extensible**
The protocol is open. Add new hunters for Reddit, arXiv, YouTube transcripts, Notion, Slack — anything. See `/spec/contributing.md`.

---

## Extending Hunter-Gatherer

Want to build a new hunter? The community welcomes it.

Read `/spec/contributing.md` for the full protocol. A hunter is just a markdown skill file that follows the hunter interface contract. If it returns intel in the right format, the Coordinator can use it.

---

## Philosophy

Early humans didn't survive because one person was smarter than everything else in the forest.

They survived because they learned to **coordinate**, **specialise**, and **filter** — sending the right people in the right directions, and then making careful decisions about what they brought back.

That's what this framework does. It gives AI research the same distributed intelligence that kept our ancestors alive.

---

## License

MIT — free to use, fork, extend, and build on.

---

*Built by [Fabian / Axom AI](https://github.com/fdavis77)*
*Open-sourced for the community.*
