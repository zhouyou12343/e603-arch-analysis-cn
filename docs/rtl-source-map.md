# RTL 源码阅读索引

本文件用于快速定位 E603 架构分析中提到的关键 RTL 入口。行号基于当前源码树，后续源码变动后可能漂移，建议以模块名和信号名搜索为准。

## Core 侧

| 模块 | 文件 | 当前入口行 | 说明 |
| --- | --- | --- | --- |
| `e603_core_wrapper` | `design/core/e603_core_wrapper.v` | 2 | Core wrapper，对外暴露 JTAG、Trace、IRQ、AXI、Cache/TLB RAM |
| `e603_rst_ctrl` | 同上 | 734 | Reset 控制 |
| `e603_dbg_top` | 同上 | 1008 | Debug 顶层 |
| `e603_dtm_cdc` | 同上 | 4161 | Debug Transport 跨域 |
| `e603_dtm_tap` | 同上 | 4216 | JTAG TAP |
| `e603_dmi` | 同上 | 4525 | Debug Module Interface |
| `e603_core` | 同上 | 4592 | Core 集成层 |
| `e603_irq_sync` | 同上 | 5885 | 中断同步 |
| `e603_clk_ctrl` | 同上 | 5933 | 时钟门控控制 |
| `e603_dbg_csr` | 同上 | 6133 | Debug CSR |
| `e603_ucore` | 同上 | 6526 | 微架构核心，例化 IFU/EXU/LSU/FPU/MMU/BIU |
| `e603_ifu` | 同上 | 9003 | Instruction Fetch Unit |
| `e603_fpu` | 同上 | 21854 | Floating Point Unit |
| `e603_exu` | 同上 | 30189 | Execution Unit，含译码、派发、CSR、提交 |
| `e603_exu2lsu` | 同上 | 71272 | EXU 到 LSU 桥接 |
| `e603_lsu` | 同上 | 72542 | Load Store Unit |
| `e603_lsu2wb` | 同上 | 131782 | LSU 到写回桥接 |
| `e603_nc_biu` | 同上 | 132103 | Non-cacheable BIU |
| `e603_lbiu` | 同上 | 147755 | Local BIU |
| `e603_mmu` | 同上 | 149565 | MMU/TLB |
| `e603_plic_top` | 同上 | 152743 | PLIC |
| `e603_tmr_top` | 同上 | 153626 | Timer |
| `e603_clic_top` | 同上 | 177503 | CLIC |
| `e603_core_rams` | `design/core/e603_core_rams.v` | 7 | Core RAM top/wrapper |
| `e603_rams_wrapper` | `design/core/e603_core_rams.v` | 582 | RAM wrapper |

## `e603_ucore` 中的关键实例

| 实例 | 模块 | 当前位置 | 说明 |
| --- | --- | --- | --- |
| `u_ifu` | `e603_ifu` | `e603_core_wrapper.v:7194` | 取指 |
| `u_fpu` | `e603_fpu` | `e603_core_wrapper.v:7499` | 浮点 |
| `u_exu` | `e603_exu` | `e603_core_wrapper.v:7693` | 执行和提交 |
| `u_exu2lsu` | `e603_exu2lsu` | `e603_core_wrapper.v:8253` | EXU 到 LSU |
| `u_lsu` | `e603_lsu` | `e603_core_wrapper.v:8325` | 访存 |
| `u_lsu2wb` | `e603_lsu2wb` | `e603_core_wrapper.v:8620` | LSU 写回 |
| `u_nc_biu` | `e603_nc_biu` | `e603_core_wrapper.v:8662` | 非缓存总线接口 |
| `u_lbiu` | `e603_lbiu` | `e603_core_wrapper.v:8826` | 本地总线接口 |
| `u_mmu` | `e603_mmu` | `e603_core_wrapper.v:8915` | MMU |

## CSR 阅读锚点

| 目标 | 当前位置/信号 |
| --- | --- |
| CSR 译码信号声明 | `e603_core_wrapper.v:31064`, `dec_csr_op` |
| CSR 译码赋值 | `e603_core_wrapper.v:31178`, `assign dec_csr_op = ...` |
| OP_BF CSR 标志 | `e603_core_wrapper.v:34937`, `op_bf_csr_op` |
| EX1 CSR 标志 | `e603_core_wrapper.v:45096`, `ex1_buf_o_csr_op` |
| EX2 CSR 标志 | `e603_core_wrapper.v:50589`, `ex2_buf_o_csr_op` |
| CSR 执行使能 | `e603_core_wrapper.v:51929`, `csr_ena` |
| CSR 写使能 | `e603_core_wrapper.v:51931`, `csr_wr_en` |
| CSR 读使能 | `e603_core_wrapper.v:51933`, `csr_rd_en` |
| CSR 写数据 | `e603_core_wrapper.v:51947`, `wbck_csr_dat` |
| CSR 合法性汇聚 | `e603_core_wrapper.v:66192`, `csr_access_ilgl` |
| CSR 读数据 | `e603_core_wrapper.v:66200`, `read_csr_dat` |
| Debug CSR 模块 | `e603_core_wrapper.v:6133`, `e603_dbg_csr` |

## SoC 侧

| 模块 | 文件 | 当前入口行 | 说明 |
| --- | --- | --- | --- |
| `e603_subsys_top` | `design/soc/e603_subsys_top.v` | 6 | SoC 子系统顶层 |
| `e603_subsys_main` | `design/soc/e603_subsys_main.v` | 6 | SoC 主集成 |
| `e603_subsys_irq_alloc` | `design/soc/e603_subsys_irq_alloc.v` | 6 | IRQ 分配 |
| `e603_subsys_bus_fab` | `design/soc/e603_subsys_bus_fab.v` | 5 | SoC 总线 Fabric |
| `e603_subsys_ram` | `design/soc/e603_subsys_ram.v` | 6 | 子系统 RAM |
| `e603_subsys_perips` | `design/soc/e603_subsys_perips.v` | 7 | 外设子系统 |
| `e603_subsys_srams` | `design/soc/e603_subsys_srams.v` | 6 | SRAM 实例集合 |
| `e603_subsys_nice_core` | `design/soc/e603_subsys_nice_core.v` | 6 | NICE 示例 |
| `e603_exu_nice_decode` | `design/soc/e603_common_nice_decode.v` | 6 | NICE 指令译码 |
| `e603_ddr3_wrapper` | `design/soc/e603_ddr3_top.v` | 9 | DDR3 wrapper |
| `e603_vcu118_ddr4_wrapper` | `design/soc/e603_ddr4_top.v` | 9 | VCU118 DDR4 wrapper |
| `e603_ku060_ddr4_wrapper` | `design/soc/e603_ddr4_top.v` | 486 | KU060 DDR4 wrapper |
| `e603_vu440_s2c_ddr4_wrapper` | `design/soc/e603_ddr4_top.v` | 967 | VU440 S2C DDR4 wrapper |
| `e603_uart_top` | `design/soc/e603_uart_top.v` | 5 | UART |
| `e603_flash_qspi_top` | `design/soc/e603_flash_qspi_top.v` | 5 | QSPI |
| `nuclei_udma_top` | `design/soc/nuclei_udma_top.v` | 5 | UDMA |
| `nuclei_sdio_top` | `design/soc/nuclei_sdio_top.v` | 5 | SDIO |

## `e603_subsys_main` 中的关键实例

| 实例 | 模块 | 当前位置 | 说明 |
| --- | --- | --- | --- |
| `u_irq_alloc` | `e603_subsys_irq_alloc` | `e603_subsys_main.v:353` | 中断分配 |
| `u_bus_fab` | `e603_subsys_bus_fab` | `e603_subsys_main.v:654` | 总线互连 |
| `u_subsys_ram` | `e603_subsys_ram` | `e603_subsys_main.v:1249` | 子系统 RAM |
| `u_subsys_perips` | `e603_subsys_perips` | `e603_subsys_main.v:1275` | 外设 |
| `u_subsys_nice_core` | `e603_subsys_nice_core` | `e603_subsys_main.v:1563` | NICE 示例 |
| `u_subsys_axi2sram` | `e603_subsys_axi2sram` | `e603_subsys_main.v:1596` | 非 DDR 仿真内存 |
| `u_ddr3_wrapper` | `e603_ddr3_wrapper` | `e603_subsys_main.v:1654` | DDR3 |
| `u_ddr4_wrapper` | DDR4 wrapper | `e603_subsys_main.v:1716` 附近 | DDR4 |

## 工程脚本

| 文件 | 说明 |
| --- | --- |
| `design/rtl.vf` | 总 RTL filelist，包含 core/soc/tech |
| `design/core/rtl.vf` | Core filelist |
| `design/soc/rtl.vf` | SoC filelist |
| `design/tech/rtl.vf` | tech wrapper filelist |
| `vsim/Makefile` | 仿真主入口 |
| `vsim/cpufeature.mk` | SDK/Core feature 变量 |
| `fpga/Makefile` | FPGA 主入口 |
| `fpga/common.mk` | FPGA RTL 安装和宏生成逻辑 |
| `syn/Makefile` | 综合主入口 |
| `syn/constraints/e603_core_rams_func.sdc` | Core RAM top 功能约束 |

## 高效搜索命令

```sh
rg -n "^module\\s+" design/core/e603_core_wrapper.v design/soc/*.v
rg -n "dec_csr_op|csr_ena|wbck_csr_dat|csr_access_ilgl" design/core/e603_core_wrapper.v
rg -n "u_ifu|u_exu|u_lsu|u_mmu|u_bus_fab|u_subsys_perips" design
rg -n "p1_flush_req|p2_flush_req|trace_ivalid|core_wfi" design/core/e603_core_wrapper.v
```
