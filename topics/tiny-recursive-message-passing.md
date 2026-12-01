# Tiny Recursive Message Passing

Tommaso Salvatori and coauthors apply recursive reasoning techniques to graph neural networks (GNNs). The graph encodes which variables and constraints interact. The GNN reuses message-passing weights as it iteratively refines a solution, and nested loops, deep supervision, and truncated gradients let it train without backpropagating through every iteration.

## Results reported by the authors

- Near-perfect scores on Sudoku-Extreme and maze tasks with models of about 16,000 parameters, roughly 50× fewer than their prior best comparison.
- Zero-shot size transfer from 10-queens to boards up to 23×23 and from 30×30 unique-solution mazes to boards up to 120×120.
- More connected graphs tolerated gradient truncation better in the authors’ tests, while modular graphs helped with transfer to larger instances.

## Why it matters

Providing a problem’s constraint graph lets the model reuse the same local computations on larger instances. The open question is whether the same benefits carry over when the graph must be learned from data.

## Sources

- [Salvatori’s X thread](https://x.com/TommSalvatori/status/2127453886973939861)
- [Preprint](https://arxiv.org/abs/2610.18649)
- [Reproduction code](https://github.com/rel-int/TRMP)
