# Hummingbird E603 中文架构分析

本仓库是对 Hummingbird E603 RISC-V CPU 的中文源码阅读与架构分析文档，内容覆盖 Core 层级结构、流水线、CSR、存储/总线、SoC 集成、Debug/中断/时钟以及构建仿真流程。

本仓库不包含原始 RTL 修改，主要用于学习、阅读和后续自研 CPU 项目参考。

> 适用范围: 本分析聚焦 E603 CPU Core、EvalSoC 子系统、流水线、CSR、存储/总线、调试中断和工程验证流程。若要查接口电气规范、商业授权或完整 ISA 细节，请继续参考仓库 `doc/` 下的官方 PDF。

## 文档目录

| 文档 | 内容 |
| --- | --- |
| [docs/README.md](docs/README.md) | 分篇文档索引，适合从 `docs/` 目录进入阅读 |
| [01-architecture-overview.md](docs/01-architecture-overview.md) | 顶层结构、核心特性、模块层级和数据流总览 |
| [02-pipeline.md](docs/02-pipeline.md) | IFU、EXU、LSU、FPU、MULDIV、NICE 和提交路径 |
| [03-csr.md](docs/03-csr.md) | CSR 在流水线中的位置、读写路径、合法性检查和 MMU/Cache/Debug 关系 |
| [04-memory-and-bus.md](docs/04-memory-and-bus.md) | ICache、DCache、TLB、PMP、ICB/FICB、AXI、外设访问路径 |
| [05-soc-integration.md](docs/05-soc-integration.md) | `e603_subsys_top/main`、外设、DDR、NICE 和 EvalSoC 集成关系 |
| [06-debug-interrupt-clock.md](docs/06-debug-interrupt-clock.md) | JTAG Debug、CLIC/PLIC/Timer、中断异常、时钟门控和低功耗 |
| [07-build-simulation.md](docs/07-build-simulation.md) | 仿真、SDK 用例、FPGA、综合和验证检查建议 |
| [08-own-cpu-design-guide.md](docs/08-own-cpu-design-guide.md) | 参考 E603 思路设计教学/研究型 CPU |
| [rtl-source-map.md](docs/rtl-source-map.md) | 关键 RTL 文件、模块入口和阅读索引 |

## 一句话总览

E603 是 Nuclei Hummingbird 系列中的 64 位 RISC-V Core，仓库 README 标注其支持 `RV64IMAFDC`、MMU、双精度 FPU、32KB ICache、32KB DCache、NICE 自定义扩展接口和 FPGA 原型。RTL 中 CPU Core 主要收敛在 `design/core/e603_core_wrapper.v`，SoC 集成主要收敛在 `design/soc/`。

```mermaid
flowchart TB
    subgraph SoC["EvalSoC 层"]
        TOP["e603_subsys_top"]
        MAIN["e603_subsys_main"]
        BUS["e603_subsys_bus_fab"]
        PERIP["e603_subsys_perips"]
        RAM["e603_subsys_ram / e603_subsys_srams"]
        DDR["DDR3/DDR4 Wrapper 或 AXI2SRAM"]
        NICE_SOC["e603_subsys_nice_core"]
    end

    subgraph Core["CPU Core 层"]
        WRAP["e603_core_wrapper"]
        CORE["e603_core"]
        UCORE["e603_ucore"]
        IFU["e603_ifu"]
        EXU["e603_exu"]
        LSU["e603_lsu"]
        FPU["e603_fpu"]
        MMU["e603_mmu"]
        BIU["e603_nc_biu / e603_lbiu"]
        DBG["e603_dbg_top / e603_dbg_csr"]
        IRQ["e603_clic_top / e603_plic_top / e603_tmr_top"]
    end

    TOP --> MAIN
    MAIN --> WRAP
    MAIN --> BUS
    MAIN --> PERIP
    MAIN --> RAM
    MAIN --> DDR
    MAIN --> NICE_SOC

    WRAP --> CORE
    CORE --> UCORE
    CORE --> DBG
    CORE --> IRQ
    UCORE --> IFU
    UCORE --> EXU
    UCORE --> LSU
    UCORE --> FPU
    UCORE --> MMU
    UCORE --> BIU
```

## 推荐阅读顺序

1. 先读 [架构总览](docs/01-architecture-overview.md)，建立 `SoC -> Core -> UCore -> 执行单元` 的层级感。
2. 再读 [流水线分析](docs/02-pipeline.md)，理解指令如何从 IFU 进入 EXU、如何派发、执行和提交。
3. 如果要看特权态、异常、中断或 MMU，请读 [CSR 分析](docs/03-csr.md) 和 [调试/中断/时钟](docs/06-debug-interrupt-clock.md)。
4. 如果要接外设、DDR、NICE 或修改地址空间，请读 [存储与总线](docs/04-memory-and-bus.md) 和 [SoC 集成](docs/05-soc-integration.md)。
5. 准备运行或验证时，参考 [构建与仿真](docs/07-build-simulation.md)。
6. 如果目标是参考 E603 设计 CPU，请读 [自研 CPU 设计指导](docs/08-own-cpu-design-guide.md)。

## 代码阅读入口

| 入口 | 作用 |
| --- | --- |
| `design/core/e603_core_wrapper.v` | Core 侧主 RTL，包含 wrapper、debug、clock、interrupt、ucore、IFU、EXU、LSU、MMU、通用总线模块 |
| `design/core/e603_core_rams.v` | Core RAM 包装层，作为仿真/综合常用 top |
| `design/soc/e603_subsys_top.v` | EvalSoC 最外层子系统入口 |
| `design/soc/e603_subsys_main.v` | SoC 主集成层，连接 Core、Bus Fabric、SRAM、外设、NICE、DDR |
| `design/soc/e603_subsys_bus_fab.v` | SoC 主总线 Fabric，连接 Core/UDMA/外设/DDR/本地存储 |
| `vsim/Makefile` | RTL 仿真、riscv-tests、SDK 用例入口 |
| `fpga/Makefile` | FPGA 工程生成与 bit/mcs 构建入口 |
| `syn/Makefile` | ASIC 综合参考入口 |

## 分析边界和注意事项

- 仓库中的 Core RTL 有明显的自动生成或混淆信号名，例如 `bomzkmk2tqs09ocqwb_347`。本文优先使用源码中保留的可读别名，例如 `dec_csr_op`、`op_bf_csr_op`、`ex2_buf_o_csr_op`。
- 流水线阶段中的 `_335`、`_347`、`_648`、`_950` 等后缀不是传统手写模块名，而是当前 RTL 中用于定位逻辑块的信号后缀。它们对读代码很有用。
- `global.v` 默认较空，FPGA 流程会在生成目录中写入 `FPGA_SOURCE`、`DDR_CONTROLLER`、`DDR3_CONTROLLER`、`DDR4_CONTROLLER`、板卡宏等编译开关。

## 许可说明

本目录是基于当前仓库 RTL 和文档结构整理的中文分析材料，不包含对 RTL 的修改。使用本目录材料时仍应遵守原仓库关于 Hummingbird E603 仅限学术或教育用途、商业使用需获得 Nuclei 授权的说明。

最后更新: 2026-05-21
