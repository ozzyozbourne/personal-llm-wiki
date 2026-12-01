# Correctness for modern systems software

Marc Brooker uses a distributed lock client to illustrate a layered correctness workflow: specify protocol assumptions, isolate the pure Rust core, prove properties in Lean via Aeneas, model-check concurrency with Veil, and link the abstract model to the implementation with a refinement proof. Deterministic simulation and mutation testing exercise failure cases and check that the tests catch meaningful changes.

[Original source](https://brooker.co.za/blog/2026/11/30/correctness.html)
