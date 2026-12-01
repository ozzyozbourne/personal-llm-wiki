# SideQuestions for DSPy decision models

SideQuestions optimizes decision programs by asking auxiliary questions about the same input. A larger model proposes questions, regression weights the numerical answers and drops unhelpful questions, and GEPA iterates. Jev can reuse a cached state across questions, reducing the marginal cost.

Breunig reports an average accuracy gain of 26 across the tested benchmarks, with about 6 ms added latency and $0.02 per 1,000 calls.

[Original thread](https://x.com/dbreunig/status/2127796615297613967)
