# Contributing to Awesome FAILs

Thanks for helping map **Frontier AI Limitations (FAILs)**. We accept **new FAILs**, **evidence updates**, and **Vanquished** moves.

## What belongs here?
- **Interesting, structural limitations** (not typos or one‑off bugs)
- Clear **success criteria** (what counts as “done”)
- **Evidence**: papers, benchmarks, demos, replications. Screenshots are fine when they show concrete behavior.

## How to add a FAIL
1. Create a new file under `/fails/your-slug.md` using the template below.
2. Add it to the category index in `README.md`.
3. Open a Pull Request (PR) with a descriptive title.

## How to propose Vanquishing
1. Provide strong evidence of success **meeting the success criteria** (peer‑reviewed paper, leaderboard, public demo, multiple independent replications preferred).
2. Change the card’s `status:` to `vanquished`, move the file to `/vanquished/`, and update `README.md`:
   - Remove from active category
   - Add under **Vanquished** with a short note
3. In the PR body, summarize the evidence and why it satisfies the criteria.

## Metadata & Evidence
Each FAIL page starts with YAML front matter:

```yaml
---
title: Explanatory diagrams of mechanical systems
slug: explanatory-diagrams
category: Reasoning & Explanation
ai_types: [general-purpose, special-purpose]  # which AI types are in scope
status: open  # open | partial | vanquished
success_criteria:
  - "Given a natural-language prompt describing a mechanism, produce a diagram that is geometrically consistent, functionally correct, and labeled, with automatic self-checking."
evidence_level: C  # A (peer-reviewed & replicated), B (preprint/strong demo), C (anecdotal)
replicability: mixed  # open-source | proprietary | mixed | lab-only
first_noted: 2025-09-29
last_reviewed: 2025-09-29
---
```

### Sections (use this outline)
- **Definition** — What the task is; why it matters.
- **Why it’s hard** — Brief intuition / theory.
- **Success criteria** — Copy from front matter and optionally elaborate.
- **Failures** — ❌ links/screenshots with one‑line context.
- **Successes / Counterexamples** — ✅ links with short notes (and limitations).
- **Datasets / Benchmarks** — If any.
- **References** — Papers, posts, repos.
- **Changelog** — Dates/versions, notable updates.

## PR Checklist
- [ ] Added/updated FAIL page with YAML front matter
- [ ] Linked from `README.md`
- [ ] Included at least one **failure** and (if available) one **success** link
- [ ] Stated **success criteria** clearly
- [ ] Set **status** and **evidence_level**

## Issues instead of PRs
Not comfortable with PRs? Open an Issue using the provided template with:
- Proposed title & category
- Why it’s interesting
- Success criteria
- Links (failures/successes)
- Suggested status

## Style
- Keep entries concise and empirical.
- Prefer neutral tone: “current models struggle with…”
- Credit sources clearly; respect content licenses for images.

Thanks! ✨