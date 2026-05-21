# E603 架构总览

## 目标定位

Hummingbird E603 是一个面向教育、研究和 FPGA 原型验证的 64 位 RISC-V CPU IP。仓库顶层 README 给出的主要能力包括:

| 能力 | 说明 |
| --- | --- |
| ISA | `RV64IMAFDC`，支持整数、乘除、原子、浮点、双精度浮点和压缩指令 |
| Linux 能力 | 支持 MMU，具备运行 Linux 的基础条件 |
| Cache | 32KB ICache、32KB DCache |
| FPU | 双精度 FPU |
| 扩展 | NICE, 即 Nuclei Instruction Co-unit Extension |
| FPGA | 提供 DDR200T 等板卡工程和预构建 bitstream/boot 材料 |
| 软件 | 集成定制版 `nuclei-sdk`、riscv-tests 和仿真 Makefile |

从 RTL 组织看，E603 并不是只有一个纯 CPU Core 文件。仓库同时给了 Core、SoC 子系统、外设、FPGA、仿真和综合参考流。阅读时建议把它分为三层:

| 层级 | 主要目录/文件 | 职责 |
| --- | --- | --- |
| Core RTL | `design/core/e603_core_wrapper.v`、`e603_core_rams.v` | CPU 核、流水线、Cache/TLB RAM 接口、Debug、中断、Timer、通用总线组件 |
| SoC RTL | `design/soc/*.v` | EvalSoC 集成、总线 Fabric、SRAM、QSPI、UART、SDIO、UDMA、DDR wrapper、NICE 示例 |
| 工程流 | `vsim/`、`fpga/`、`syn/`、`riscv-tests/`、`nuclei-sdk/` | 仿真、SDK 用例、FPGA bit/mcs、综合脚本和软件测试 |

## 顶层层级

```mermaid
flowchart TD
    A["e603_subsys_top<br/>SoC IO 顶层"] --> B["e603_subsys_main<br/>SoC 主集成层"]
    B --> C["e603_core_wrapper<br/>Core wrapper"]
    B --> D["e603_subsys_bus_fab<br/>SoC 总线 Fabric"]
    B --> E["e603_subsys_ram / srams<br/>片上存储与 Cache/TLB SRAM"]
    B --> F["e603_subsys_perips<br/>外设子系统"]
    B --> G["e603_subsys_nice_core<br/>NICE 示例协处理器"]
    B --> H["DDR3/DDR4 Wrapper<br/>或 AXI2SRAM 仿真内存"]

    C --> I["e603_core<br/>CPU Core 集成层"]
    I --> J["e603_ucore<br/>流水线核心"]
    I --> K["e603_dbg_top / e603_dbg_csr<br/>JTAG Debug 与 Debug CSR"]
    I --> L["e603_clic_top / e603_plic_top / e603_tmr_top<br/>中断与 Timer"]
    I --> M["e603_clk_ctrl / e603_irq_sync<br/>时钟与中断同步"]

    J --> N["e603_ifu<br/>取指与分支预测"]
    J --> O["e603_exu<br/>译码、派发、执行、CSR、提交"]
    J --> P["e603_lsu<br/>Load/Store 与 DCache"]
    J --> Q["e603_fpu<br/>浮点执行"]
    J --> R["e603_mmu<br/>地址转换与 TLB"]
    J --> S["e603_nc_biu / e603_lbiu<br/>总线接口"]
```

## Core 内部职责划分

| 模块 | 入口位置 | 职责 |
| --- | --- | --- |
| `e603_core_wrapper` | `design/core/e603_core_wrapper.v` | Core 封装层，对外暴露 JTAG、Trace、IRQ、AXI、Cache RAM、TLB RAM 等接口 |
| `e603_core` | 同文件 | 连接 Debug、Reset、Clock、Interrupt、Timer、UCore 和外部总线 |
| `e603_ucore` | 同文件 | 真正的微架构核心，例化 IFU、EXU、FPU、LSU、MMU、BIU 等模块 |
| `e603_ifu` | 同文件 | PC 产生、取指、分支预测、ICache/ILM 访问、取指异常上报 |
| `e603_exu` | 同文件 | 译码、派发、寄存器读、旁路、ALU/BJU/CSR/MULDIV/NICE/FPU 派发、异常与提交 |
| `e603_lsu` | 同文件 | AGU 后续访存、DCache、DLM、非缓存访问、LSU 异常 |
| `e603_lsu2wb` | 同文件 | LSU 到写回/提交路径的桥接 |
| `e603_fpu` | 同文件 | 浮点执行单元和浮点寄存器相关路径 |
| `e603_mmu` | 同文件 | I/D TLB、页表相关响应、SFENCE/TLB 刷新 |
| `e603_nc_biu`、`e603_lbiu` | 同文件 | 非缓存访问、本地总线、对外存储访问汇聚 |

## SoC 内部职责划分

| 模块 | 作用 |
| --- | --- |
| `e603_subsys_top` | EvalSoC 子系统最外层，承接板级 IO，例如 DDR、QSPI、UART、以太网、JTAG、事件和 NMI |
| `e603_subsys_main` | SoC 主体，例化 Core、总线 Fabric、片上 RAM、外设、NICE 示例和 DDR/AXI2SRAM |
| `e603_subsys_bus_fab` | 多主多从互连，连接 Core AXI、UDMA、以太网、IRAM/DRAM、外设和 DDR |
| `e603_subsys_perips` | 外设子系统，包含 misc 控制、UART、UDMA、QSPI、SDIO 和以太网相关接口 |
| `e603_subsys_ram` | Core 外的 SoC RAM 和 IRAM/DRAM ICB 到 SRAM 桥接 |
| `e603_subsys_srams` | Cache、TLB、BHT、BTB 等 SRAM 宏或仿真 RAM 的集中例化 |
| `e603_subsys_nice_core` | NICE 自定义指令示例，实现请求/响应和可选 ICB 访存 |

## 主数据流

### 指令路径

```mermaid
sequenceDiagram
    participant IFU as IFU
    participant ICache as ICache/ILM
    participant EXU as EXU
    participant CMT as Commit
    IFU->>ICache: 发起取指访问
    ICache-->>IFU: 返回指令或取指异常
    IFU->>EXU: ifu_o_valid/ir/pc/priv/exception
    EXU->>EXU: Decode -> Dispatch -> EX1 -> EX2
    EXU->>CMT: 提交、写回、异常或重定向
    CMT-->>IFU: 分支失败、异常、中断、FENCE.I/SFENCE 刷新 PC
```

### 数据访存路径

```mermaid
flowchart LR
    EXU["EXU/AGU<br/>产生访存请求"] --> EXU2LSU["e603_exu2lsu"]
    EXU2LSU --> LSU["e603_lsu<br/>DCache/DLM/异常处理"]
    LSU --> LSU2WB["e603_lsu2wb"]
    LSU2WB --> WB["写回与提交"]
    LSU --> MMU["e603_mmu / DTLB"]
    LSU --> BIU["nc_biu/lbiu"]
    BIU --> SOCBUS["SoC Bus Fabric"]
    SOCBUS --> DDR["DDR/AXI2SRAM"]
    SOCBUS --> PERIP["外设"]
    SOCBUS --> SRAM["IRAM/DRAM/SRAM"]
```

### 控制路径

CSR、异常、中断、Debug 和低功耗控制主要集中在 EXU 的提交段与 Core 集成层:

- CSR 操作在 EXU 中从 Decode 识别，在 ALU/CSR 段计算，在 Commit/WBCK 段更新寄存器。
- 异常和中断在提交点统一改变 `mepc/sepc`、`mcause/scause`、`mstatus/sstatus` 等状态。
- CLIC、PLIC、Timer 在 `e603_core` 层例化，最终通过 EXU/CSR 状态参与取中断和跳转。
- Debug 由 `e603_dbg_top`、`e603_dbg_csr` 与 UCore 的 halt/resume/step 信号协作完成。

## 设计特征

| 特征 | 说明 |
| --- | --- |
| 有序双发射 | EXU 中存在双发射/多执行单元调度痕迹，通过 itag 跟踪顺序与相关性 |
| 保序提交 | 虽有 ALU、LSU、MULDIV、FPU、NICE 等并行路径，体系结构状态在提交点统一更新 |
| 强 CSR 中心 | MMU、Cache、FPU、Debug、异常中断、低功耗控制均由 CSR 状态驱动 |
| ICB/FICB 内部互连 | Core 与 SoC 内部大量使用 ICB/FICB 协议，再通过桥接器转换到 AXI/APB/AHB-Lite |
| RAM 外置端口化 | Wrapper 暴露 ICache、DCache、TLB RAM 端口，便于替换 SRAM 宏或 FPGA RAM |
| 可配置工程流 | FPGA 流程通过 `global.v` 注入宏控制 DDR、板卡和 FPGA_SOURCE 等选项 |

## 阅读建议

1. 看 Core 时，先定位 `e603_ucore` 的实例化，再沿 `u_ifu -> u_exu -> u_lsu -> u_mmu -> u_nc_biu/u_lbiu` 看数据路径。
2. 看 CSR/异常时，直接从 `e603_exu` 内的 `dec_csr_op`、`csr_ena`、`read_csr_dat`、`wbck_csr_dat`、`csr_access_ilgl` 搜索。
3. 看 SoC 时，以 `e603_subsys_main` 为中心，按实例名 `u_bus_fab`、`u_subsys_ram`、`u_subsys_perips`、`u_subsys_nice_core`、`u_ddr*_wrapper` 展开。
4. 看 SRAM 宏时，优先读 `e603_subsys_srams` 和 `e603_soc_misc`，它们把 Cache/TLB/BHT/BTB 的逻辑端口落到 RAM 实例。
