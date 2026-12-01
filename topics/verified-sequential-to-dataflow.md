# Formally verified compilation from sequential code to dataflow

Sebastian Ertel, Mohamed Elsheikh, and Carmine Abate implement a compiler from a stateful sequential language to concurrent dataflow graphs and verify it in Rocq. Channel chains preserve the order of updates to each state, and graph feedback carries tail-recursive arguments to the next iteration.

The proof uses interaction-tree semantics and weakest preconditions. Sequential guarantees carry over to graph executors that satisfy the execution contract, including ordering constraints and progress. The authors show that both a scheduled executor and one that fires nodes when their inputs are ready satisfy the contract. The arXiv page says the Rocq mechanization is available from the authors on request.

- [Paper](https://arxiv.org/abs/2611.40888)
