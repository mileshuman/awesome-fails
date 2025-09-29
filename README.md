# Awesome FAILs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> **FAIL = Frontier AI Limitations**  
> A living, evidence‑based map of **interesting things AI can’t (yet) do** — beyond trivial bugs.  
> Each FAIL is a markdown page with failures, counterexamples (successes), evidence, and status.  
> We distinguish **General‑Purpose** AIs (LLMs/multimodal FMs) from **Special‑Purpose** AIs (domain systems like AlphaFold, AlphaZero).

---

## Quick Start
- Browse open FAILs below (by category).  
- See **Vanquished** for items that have been overcome.  
- Want to add something? Read [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Status Matrix (at a glance)

| Category | General‑Purpose AI | Special‑Purpose AI |
|---|---|---|
| **Vanquished** | ✅ Translation (NMT/LLMs) | ✅ Protein folding (AlphaFold); ✅ Board games (AlphaZero); ✅ ImageNet |
| **Partially Vanquished** | 🟨 Code generation; 🟨 Speech-to-text | 🟨 Scene captioning; 🟨 Path planning in constrained sims |
| **Open FAILs** | ❌ Self‑checking & re‑generation; ❌ Deep analogy; ❌ Long‑horizon plans; ❌ Robust diagrammatics | ❌ Generalize beyond training domain; ❌ True OOD robustness |

> Legend: ✅ Vanquished · 🟨 Partial · ❌ Open. See individual pages for evidence.
>
> **Note:** A FAIL can be *vanquished by special‑purpose systems* while still *open for general‑purpose* models.

---

## Categories (Index)

### Reasoning & Explanation
- [Explanatory diagrams of mechanical systems](fails/explanatory-diagrams.md)
- [Complex causal reasoning](fails/causal-reasoning.md)

### Self‑Evaluation & Meta‑Cognition
- [Prompt satisfaction checking](fails/prompt-satisfaction.md)
- [Iterative self‑correction loops](fails/self-correction.md)

### Embodied & Tacit Knowledge
- [Polanyi’s Paradox](fails/polanyi-paradox.md)
- [Moravec’s Paradox](fails/moravecs-paradox.md)

### Planning & Abstraction
- [Long‑horizon contingent planning](fails/long-horizon-planning.md)
- [Deep analogy‑making](fails/analogy-making.md)

### Open‑World Robustness
- [Unknown unknowns](fails/unknown-unknowns.md)
- [Time / calendar / spatial reasoning](fails/time-calendar-reasoning.md)

---

## Vanquished FAILs

### Vanquished by **General‑Purpose** AI
- [Machine translation (multi‑language)](vanquished/translation.md) — mostly solved for high‑resource language pairs; still gaps for low‑resource and domain‑specific jargon.

### Vanquished by **Special‑Purpose** AI
- [Protein structure prediction](vanquished/protein-structure.md) — AlphaFold (2021) and successors.
- [Chess & Go mastery](vanquished/games.md) — AlphaZero/Leela et al.
- [ImageNet object recognition](vanquished/imagenet.md) — top‑1/5 error near/better than human benchmarks.

---

## Scope & Philosophy
- We document **capability frontiers**, not superficial “gotchas.”
- Each entry has **success criteria**, **evidence level**, **replicability**, and a **status**: Open · Partial · Vanquished.
- We aim to be **model‑agnostic and evidence‑driven**; both failures and successes are welcome.

---

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). For quick edits, open an Issue with links; a maintainer can curate.