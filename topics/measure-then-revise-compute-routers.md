# Measure Then Revise

Sah et al. study automated changes to the harness around a frozen language model. On held-out τ-bench tasks, compute routers dynamically selected reasoning effort and often improved on their initial harness, but 109 of 180 exceeded the 2× output-token budget.

Measure-then-revise feeds measured token use at each reasoning level back into the router revision process. In the reported GLM-5.3 comparison, violations fell from 38/72 to 2/72, with mean held-out gains of 11.6 percentage points versus 5.4 for discard-and-resample. Compare against uniform reasoning effort as well as the initial harness when judging the trade-off.

- [Paper](https://arxiv.org/abs/2611.39968)
- [alphaXiv](https://www.alphaxiv.org/abs/2611.39968)
