# Distributed ML Systems (DistML)

Yang Zhou announced DistML, a free, open-source course maintained by UCCL developers. It explains distributed LLM training and serving from the hardware up.

| Part | Examples |
| --- | --- |
| GPU communication | NVLink, RDMA, IBGDA |
| Collective communication | NCCL and DeepEP |
| ML parallelism | Data, tensor, expert, context, and pipeline parallelism |
| Kernel fusion | Why fusion helps and how fused kernels are built |
| Accelerator interconnects | TPU and Trainium connectivity |

At announcement, the first part was complete and the remaining parts were planned. The course is a reference for understanding where data moves in a distributed workload and how that movement affects performance.

- [Course](https://uccl-project.github.io/distml/)
- [Course source](https://github.com/uccl-project/uccl/tree/main/distml-course)
- [Yang Zhou’s announcement](https://x.com/yangzhouy/status/2127484755746902284)
