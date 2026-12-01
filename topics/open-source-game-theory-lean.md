# Open-source game theory in Lean 4

Colomban Duclaux describes a Lean 4 formalization of games where each player can inspect the other's source code and condition its move on what it can prove about the other program. These proofs can become self-referential when both players reason about each other.

The thread reports a mechanized result for DUPOC versus CUPOD: DUPOC defects and CUPOD cooperates. DUPOC cooperates only if it can prove its opponent will cooperate. The author connects this setup to oversight between related AI models. The formal result concerns the specified programs.

- [Original thread](https://x.com/ColombanDx/status/2127795166329381073)
- [Related note on interactive proof tools](interpretable-proof-tooling.md)
