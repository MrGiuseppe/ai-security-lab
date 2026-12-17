# ai-security-lab

Personal engineering log, labs, and evolutionary development focused on **Artificial Intelligence Engineering & Adversarial AI Security**. This repository documents a first-principles learning path: from mathematical foundations and tensor shape auditing to exploitation, interpretability, and defense of production language models.

## Core Philosophy
- **Zero Black Boxes:** Understand the exact tensor shapes, linear algebra, and calculus before using high-level libraries.
- **Paper-to-Code Verification:** Every mathematical mechanism is verified by hand on small matrices before being translated into `mini_model.py`.
- **Single Evolving Model:** One codebase grows across all 12 modules—from a 4-token Bigram model into a Micro-GPT with Causal Self-Attention, RAG, Function Calling, and Security Guardrails.
- **Radical Transparency:** Real debugging logs and conceptual mistakes are tracked openly in `ERRORS.md` and recycled into module exams.

## Repository Structure

- **`PROGRESS.md`**: Official 12-module roadmap and current study status.
- **`ERRORS.md`**: Historical log of confirmed bugs, calculation mistakes, and root causes for debugging and review.
- **`mini_model/`**: Cumulative source code for the Evolutionary Mini-Model in pure Python and PyTorch (no hidden abstractions).
- **`exams/`**: Practical end-of-module integration exams.
- **`papers/`**: 1-page technical notes on paper dissections and small-scale replications (starting at Module 5).
