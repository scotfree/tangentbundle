# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Tangent Bundle** is a mathematics education project: a podcast series with accompanying Jupyter Notebooks that guides learners from foundational set theory to tangent bundles in information geometry. The intended audience has some calculus background but is meeting these topics fresh.

The driving philosophy is **pragmatism over completeness** — cover only what's needed to reach the endpoint, favor intuition-building approaches (e.g., hyperreals over epsilon-delta for derivatives), and treat measure theory as a shared foundation for both calculus and probability.

The ultimate destination is **information geometry**: probability distributions as geometric objects, estimation algorithms as gradient descent, information-theoretic quantities as geometric properties.

## Current State

This repository is at the **blueprint stage**. There is no runnable code, no notebooks, and no build infrastructure yet. Key planning artifacts:

- **`diagrams/math_roadmap.mermaid`** — The primary artifact: a Mermaid flowchart of 18 mathematical topics with dependency arrows. Color-coded by domain (foundation, measure, calculus, probability, geometry). This is the canonical learning path.
- **`chats/charting_a_path.md`** — The detailed design conversation capturing the pedagogy, topic selection rationale, and unresolved questions. Read this before proposing changes to the roadmap.
- **`chats/initial_session_context.md`** — Handoff document from the Claude.ai session that produced the roadmap.

## Intended Tech Stack

When implementation begins, expected additions include:
- **Jupyter Notebooks** (`.ipynb`) — one per episode/topic
- **Python** — for notebooks and visualizations (Matplotlib, Plotly, SymPy likely)
- **LaTeX** — for mathematical typesetting within notebooks
- **uv or similar** — Python environment management (`.gitignore` includes uv, poetry, pipenv, pdm, pixi)

No `requirements.txt`, `pyproject.toml`, or virtual environment exists yet. When setting one up, ask about preferred tool before creating.

## Mathematical Roadmap Summary

The dependency graph flows roughly:

1. **Set Theory** → **Functions & Mappings** + **Topology** (foundations)
2. Two parallel tracks converging later:
   - *Calculus track*: Hyperreal Numbers → Smoothness & Continuity → Differentiation → Multivariable Calculus
   - *Measure/Probability track*: Measure Theory → Lebesgue Integration + Probability Spaces
3. **Physics Examples** + **Parameterized Families** draw from both tracks
4. **Smooth Manifolds** → **Tangent Spaces & Tangent Bundle** ★ (primary destination)
5. **Riemannian Geometry** + **Dynamics on Manifolds** → **Information Geometry** (capstone application)

Real Numbers are intentionally treated as assumed background (grey dashed node), not constructed.

## Key Design Decisions

- **Hyperreals over epsilon-delta**: More intuitive; turns differentiation into algebra.
- **Measure theory as shared foundation**: Used for both Lebesgue integration and probability — pedagogical reuse is a feature, not redundancy.
- **Topology before calculus**: Gives a way to talk about closeness/limits without needing the full machinery upfront.
- **Information geometry as capstone**: Motivates the whole path; distributions become points on a manifold, Fisher information becomes a Riemannian metric.
