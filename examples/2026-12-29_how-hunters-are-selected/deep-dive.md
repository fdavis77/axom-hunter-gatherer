# Deep Dive: How hunters are selected

**Hunt date:** 2026-12-29
**Task:** How does Hunter-Gatherer decide which hunters to spawn for a task?
**Intelligence pool:** 2 items

---

## Executive Summary

The Coordinator spawns hunters selectively. It reasons about the type of information a task needs and the sources likely to hold it, then deploys only those hunters. A lookup table gives default mappings from task type to hunters.

---

## Findings

### The rule

Before spawning anything the Coordinator asks what kind of information is required, which sources are likely to contain it, and which are clearly irrelevant. Hunters are spawned only for sources with a reasonable probability of relevant material. Spawning all of them is explicitly not the default.

### The default mapping

The Hunter selection guide pairs task types with hunters, such as technical research with Web and GitHub, and document analysis with Docs.

---

## Confidence Assessment

| Area | Confidence | Reason |
|---|---|---|
| Selection rule | High | Stated directly in the Coordinator skill |
| Task-to-hunter mapping | Medium | Only the first rows of the table were gathered |

---

## Gaps and Unknowns

- **Scout hand-off:** How the Scout's assessment feeds the Coordinator's choice was not gathered. Read `skills/scout.md`.

---

## Recommended Next Steps

Run a follow-up hunt on the Scout's role.

---

## Source Index

1. Coordinator skill — `skills/coordinator.md`
2. Coordinator skill, selection table — `skills/coordinator.md`
