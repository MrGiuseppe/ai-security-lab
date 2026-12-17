**Last updated:** 2026-12-16

## [2026-12-15] Module 1 — Subtopic 1.1: One-Hot Encoding vs. Dense Embeddings
- **Error description:** Assigned arbitrary numerical values to token vectors instead of binary vectors with a single `1` and zeros elsewhere.
- **Root cause:** Conceptual confusion between *one-hot encoding* (discrete orthogonal representation tied to vocabulary index) and *dense embeddings* (continuous learnable parameters).
- **Detection:** Self-review in notebook prior to submitting the exercise.

## [2026-12-15] Module 1 — Subtopic 1.1: Local sequence indexing instead of global vocabulary
- **Error description:** Encoded `<eos>` as `[0, 0, 1, 0]` (index 2) in Sequence 0 because `"c"` did not appear in that specific sequence, shifting the global vocabulary indices.
- **Root cause:** Defining *one-hot* vector positions based on local appearance order within a single sequence rather than fixed indices across the full vocabulary $V = \{\texttt{a}, \texttt{b}, \texttt{c}, \texttt{<eos>}\}$.
- **Detection:** Self-review in notebook while checking all corpus sequences.

## [2026-12-15] Module 1 — Subtopic 1.1: Bigram count matrix total ($N$)
- **Error description:** Reported the scalar $N = 16$ (total cell capacity of the $4 \times 4$ matrix) instead of the sum of observed transitions ($N = 4$).
- **Root cause:** Confusion between the structural size of the tensor ($\text{numel} = 4 \times 4 = 16$ parameters) and the accumulated count of real events in the corpus ($\sum C_{i,j} = 4$).
- **Detection:** Cell-by-cell manual verification of adjacent transitions across both sequences.

## [2026-12-15] Module 1 — Subtopic 1.1: Normalizing zero-sum rows
- **Error description:** Assumed dividing a zero row by its sum ($0 / 0$) yields `0` and has no impact on generation.
- **Root cause:** Confusion between $0 / k = 0$ (for $k \neq 0$) and the indeterminate form $0 / 0$, which produces `NaN` in floating-point arithmetic and breaks probabilistic sampling.
- **Detection:** Conceptual diagnostic on the `<eos>` row of matrix $\mathbf{C}$.
