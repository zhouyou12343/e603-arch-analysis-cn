# E603 中文架构分析分篇索引

本目录收录 E603 中文架构分析的分篇文档。建议从上到下阅读；如果只查某个主题，也可以直接进入对应章节。

| 顺序 | 文档 | 适合解决的问题 |
| --- | --- | --- |
| 1 | [架构总览](01-architecture-overview.md) | E603 的 Core/SoC 层级、模块边界和主数据流 |
| 2 | [流水线分析](02-pipeline.md) | 指令从取指、译码、派发、执行到提交的过程 |
| 3 | [CSR 分析](03-csr.md) | CSR 指令路径、合法性检查、异常、MMU/Cache/Debug 控制 |
| 4 | [存储与总线](04-memory-and-bus.md) | ICache、DCache、TLB、PMP、ICB/FICB、AXI、DDR 和外设访问 |
| 5 | [SoC 集成](05-soc-integration.md) | `e603_subsys_top/main`、外设、NICE、DDR 和 EvalSoC 组织方式 |
| 6 | [Debug/中断/时钟](06-debug-interrupt-clock.md) | JTAG Debug、CLIC/PLIC/Timer、异常中断和低功耗 |
| 7 | [构建与仿真](07-build-simulation.md) | 如何理解 `vsim/`、`fpga/`、`syn/` 工程入口和提交前检查 |
| 8 | [自研 CPU 设计指导](08-own-cpu-design-guide.md) | 参考 E603 架构思想，从零规划和实现教学/研究型 CPU |
| 9 | [RTL 源码索引](rtl-source-map.md) | 快速定位关键模块、实例、信号和脚本入口 |

## 快速入口

- 看整体架构: [01-architecture-overview.md](01-architecture-overview.md)
- 看流水线和 CSR: [02-pipeline.md](02-pipeline.md)、[03-csr.md](03-csr.md)
- 看 SoC/外设/总线: [04-memory-and-bus.md](04-memory-and-bus.md)、[05-soc-integration.md](05-soc-integration.md)
- 准备提交或跑仿真: [07-build-simulation.md](07-build-simulation.md)
- CPU 设计路线: [08-own-cpu-design-guide.md](08-own-cpu-design-guide.md)

返回上级: [../README.md](../README.md)
