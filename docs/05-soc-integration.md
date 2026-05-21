# E603 SoC 集成分析

## EvalSoC 结构

仓库中的 SoC 不是一个最小裸 Core，而是一个面向 FPGA 和软件验证的 EvalSoC。`e603_subsys_top` 是对外 IO 顶层，`e603_subsys_main` 是真正的主集成层。

```mermaid
flowchart TB
    TOP["e603_subsys_top"] --> MAIN["e603_subsys_main"]
    MAIN --> CORE["e603_core_wrapper"]
    MAIN --> IRQ["e603_subsys_irq_alloc"]
    MAIN --> BUS["e603_subsys_bus_fab"]
    MAIN --> RAM["e603_subsys_ram"]
    MAIN --> PERIP["e603_subsys_perips"]
    MAIN --> NICE["e603_subsys_nice_core"]
    MAIN --> MEM["DDR3/DDR4 Wrapper 或 AXI2SRAM"]

    PERIP --> UART["UART0"]
    PERIP --> UDMA["UDMA"]
    PERIP --> QSPI["QSPI"]
    PERIP --> SDIO["SDIO"]
    PERIP --> ETH["Ethernet/APB/AXI"]
    PERIP --> MISC["Misc 控制寄存器"]
```

## `e603_subsys_top`

`e603_subsys_top` 是板级接口封装，主要职责:

- 承接 `por_rst_n`、`sys_rst_n`、`sys_clk`、`aon_clk` 等复位和时钟。
- 暴露 DDR3/DDR4 板级 IO。
- 暴露 QSPI、UART、以太网、MDIO、NEX、事件和 NMI 等外设 IO。
- 例化 `e603_subsys_main`，把板级信号交给 SoC 主体。

这一层的逻辑相对薄，重点是 IO 声明和条件编译。

## `e603_subsys_main`

`e603_subsys_main` 是 SoC 的集成中心。它将 Core 的 AXI/ICB/IRQ/Debug/NICE 等接口连接到 SoC 资源。

主要实例:

| 实例 | 模块 | 职责 |
| --- | --- | --- |
| `u_irq_alloc` | `e603_subsys_irq_alloc` | 将外设中断分配到 Core IRQ 输入 |
| `u_bus_fab` | `e603_subsys_bus_fab` | SoC 主互连 |
| `u_subsys_ram` | `e603_subsys_ram` | SoC 内部 SRAM/IRAM/DRAM |
| `u_subsys_perips` | `e603_subsys_perips` | 外设子系统 |
| `u_subsys_nice_core` | `e603_subsys_nice_core` | NICE 示例协处理器 |
| `u_subsys_axi2sram` | `e603_subsys_axi2sram` | 无 DDR 控制器时的 AXI SRAM 模型 |
| `u_ddr3_wrapper` | `e603_ddr3_wrapper` | DDR3 板卡集成 |
| `u_ddr4_wrapper` | DDR4 wrapper | DDR4 板卡集成 |

## Core 对 SoC 的接口

`e603_core_wrapper` 对 SoC 暴露的接口可以按功能分组:

| 接口组 | 说明 |
| --- | --- |
| JTAG/Debug | `jtag_TCK/TMS/TDI/TDO`、halt/resume、`sysrstreq` |
| Trace | `trace_ivalid`、`trace_instr`、`trace_iaddr`、`trace_priv`、`trace_cause` |
| 中断 | `nmi`、`irq_i[63:0]` |
| 外部存储 AXI | `mem_ar*`、`mem_aw*`、`mem_w*`、`mem_r*`、`mem_b*` |
| Cache/TLB RAM | ICache、DCache、TLB tag/data 端口 |
| 时钟/复位/低功耗 | `core_wfi_mode`、`core_sleep_value`、`mtime_toggle_a`、`dbg_toggle_a` |
| Cache 初始控制 | `dcache_disable_init`、`icache_disable_init`、`mmu_tlb_disable_init` |

这种端口化方式便于 SoC 替换 SRAM 宏、连接不同 DDR 控制器，也方便仿真时使用行为 RAM。

## 总线 Fabric

`e603_subsys_bus_fab` 是 SoC 的互连中心。它连接:

- Core 发出的 AXI 主访问。
- UDMA 读写主端口。
- 以太网 AXI 主端口。
- Dummy/默认从设备。
- IRAM/DRAM/SRAM/MROM。
- 外设寄存器空间。
- QSPI 只读窗口。
- DDR AXI 从通路。

Bus Fabric 内部大量使用 ICB/FICB 转换、仲裁、拆分和宽度转换模块。读代码时，应优先跟随端口名前缀，例如 `biu2iram_*`、`biu2dram_*`、`qspi0_ro_*`、`udma_r_*`、`udma_w_*`、`ddr_axi_*`。

## 外设子系统

`e603_subsys_perips` 将外设 MMIO 和中断/事件接到 SoC:

| 外设/功能 | 说明 |
| --- | --- |
| Misc | NMI、事件、Debug 安全/隔离、stop at boot、memory delay select 等控制 |
| UART0 | 串口 IO |
| UDMA | SoC DMA，带独立读写 ICB 主端口 |
| QSPI | Flash/QSPI 控制，含只读映射窗口 |
| SDIO | SD 卡或 SDIO 控制 |
| Ethernet | 以太网相关 AXI/APB/GMII/MDIO 接口 |

中断会通过 `e603_subsys_irq_alloc` 汇聚到 Core 的 `irq_i[63:0]` 或对应 CLIC/PLIC 路径。

## NICE 集成

NICE 是 E603 的一个重要扩展点。Core 内部 EXU 识别 NICE 指令后，会通过 `nice_req_*` 发出请求；SoC 侧 `e603_subsys_nice_core` 处理请求。

接口可以分成三组:

| 接口 | 作用 |
| --- | --- |
| `nice_req_valid/ready/instr/rs1/rs2/mmode/smode` | Core 向 NICE 发送指令和源操作数 |
| `nice_rsp_1cyc_*`、`nice_rsp_multicyc_*` | NICE 返回单周期或多周期结果 |
| `nice_icb_cmd/rsp_*` | NICE 发起访存请求 |

NICE 对软件的意义是可以通过自定义指令加速特定计算。对硬件集成而言，重点是确保请求/响应握手、异常返回和可选 ICB 访存不会破坏 Core 的保序提交语义。

## DDR/AXI2SRAM 选择

`e603_subsys_main` 中 DDR 选择由宏控制:

| 宏条件 | 存储后端 |
| --- | --- |
| 未启用 DDR | `e603_subsys_axi2sram` |
| `DDR3_CONTROLLER` | `e603_ddr3_wrapper` |
| `DDR4_CONTROLLER + BOARD_VCU118` | `e603_vcu118_ddr4_wrapper` |
| `DDR4_CONTROLLER + BOARD_VU440_S2C` | `e603_vu440_s2c_ddr4_wrapper` |
| 其他 DDR4 板卡 | `e603_ku060_ddr4_wrapper` |

FPGA `install` 流程会复制 RTL 到生成目录，并按 `BOARD_NAME`、`DDR3_EN`、`DDR4_EN`、`ETH_EN` 等变量写入 `global.v`。

## Reset、Boot 与低功耗

SoC 对 Core 提供:

- `reset_vector`: Core 复位后取指地址。
- `stop_on_reset`: Debug stop at boot。
- `mtime_toggle_a`、`dbg_toggle_a`: AON 或跨域事件输入。
- `evt_i`、`nmi_i`: 外部事件和 NMI。
- `core_wfi_mode`、`core_sleep_value`: Core 低功耗状态输出。

Boot 路径通常依赖 reset vector、MROM/QSPI/DDR 和 prebuilt boot 材料。实际板卡启动还要看 FPGA bitstream、freeloader 和 Linux boot image。

## 集成修改建议

| 修改目标 | 优先位置 |
| --- | --- |
| 增加外设 | `e603_subsys_perips`、`e603_subsys_perips_icb1to16_bus`、`e603_subsys_irq_alloc` |
| 改地址映射 | `e603_subsys_bus_fab` 和相关 ICB split/decoder |
| 换 DDR 控制器 | `e603_subsys_main` DDR wrapper 区域和 `fpga/common.mk` 宏生成 |
| 增加 NICE 指令 | `e603_common_nice_decode`、`e603_subsys_nice_core`、软件 intrinsic/SDK |
| 替换 SRAM 宏 | `e603_subsys_srams`、`e603_soc_misc`、`syn/memgen` |
| 接入新板卡 | `fpga/boards/<board>`、`fpga/Makefile`、`fpga/common.mk` |

## 阅读锚点

| 目标 | 文件 |
| --- | --- |
| SoC 顶层 IO | `design/soc/e603_subsys_top.v` |
| SoC 主集成 | `design/soc/e603_subsys_main.v` |
| 外设 | `design/soc/e603_subsys_perips.v` |
| 总线 | `design/soc/e603_subsys_bus_fab.v` |
| NICE 示例 | `design/soc/e603_subsys_nice_core.v` |
| NICE 译码 | `design/soc/e603_common_nice_decode.v` |
| DDR | `design/soc/e603_ddr3_top.v`、`design/soc/e603_ddr4_top.v` |
| FPGA 板卡 | `fpga/boards/ddr200t/`、`fpga/Makefile` |
