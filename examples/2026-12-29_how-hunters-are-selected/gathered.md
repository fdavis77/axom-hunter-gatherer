# Gathered Intelligence

**Hunt:** how-hunters-are-selected
**Date:** 2026-12-29
**Hunters deployed:** GitHub Hunter
**Total raw intel items received:** 3
**After deduplication:** 3

---

## Corroboration Log

- "Do not spawn every hunter by default" — stated in `skills/coordinator.md` and echoed in the README design principle "Task-driven spawning"

---

## Cluster 1: Hunter selection rules

### Item 1.1
**From:** GitHub Hunter
**Source:** S1 — `skills/coordinator.md`, "Coordinator Decision Logic"
**Flag:** ⭐ High signal

The Coordinator asks what type of information the task needs, which sources are likely to hold it, and which are clearly irrelevant. It spawns only hunters with a reasonable chance of finding relevant material.

**Relevance note:** Primary statement of the selection rule.

### Item 1.2
**From:** GitHub Hunter
**Source:** S2 — `skills/coordinator.md`, "Hunter selection guide"
**Flag:** none

A table maps task types to likely hunters, for example technical research to Web + GitHub, document analysis to Docs, and API behaviour to API + Web.

**Relevance note:** The concrete mapping the Coordinator uses.

### Item 1.3
**From:** GitHub Hunter
**Source:** S3 — `README.md`, "Design Principles"
**Flag:** none

Principle 2, "Task-driven spawning": agents are only spawned when the task requires them.

**Relevance note:** Same rule, restated at project level.

---

## Gatherer Notes

- **Total items after deduplication:** 3
- **Clusters identified:** 1
- **High-signal flags:** 1
- **Ready for evaluation:** Yes
