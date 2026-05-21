# Debug、中断、异常与时钟低功耗

## 总览

E603 的控制面由四部分协作:

| 子系统 | 主要模块 | 职责 |
| --- | --- | --- |
| Debug | `e603_dbg_top`、`e603_dtm_tap`、`e603_dtm_cdc`、`e603_dmi`、`e603_dbg_csr` | JTAG/DMI、halt/resume、step、trigger、Debug CSR |
| 中断 | `e603_irq_sync`、`e603_clic_top`、`e603_plic_top`、`e603_tmr_top` | IRQ 同步、CLIC、PLIC、Timer、软件中断 |
| 异常 | `e603_exu` 的 ALU/CSR/CMT 路径 | 指令/访存/CSR/Debug 异常检测和提交 |
| 时钟低功耗 | `e603_clk_ctrl`、`e603_clkgate` | EXU/IFU/LSU/FPU/MMU/BIU/外设时钟门控和 WFI/WFE |

这些路径最终都与 CSR 状态和流水线 flush 机制相连。

## Debug 架构

```mermaid
flowchart LR
    JTAG["JTAG pins"] --> TAP["e603_dtm_tap"]
    TAP --> CDC["e603_dtm_cdc"]
    CDC --> DMI["e603_dmi"]
    DMI --> DBG["e603_dbg_top"]
    DBG --> DBGCSR["e603_dbg_csr"]
    DBG --> CORE["e603_ucore / e603_exu"]
    CORE --> DBGCSR
```

Debug 侧主要能力:

- JTAG TAP 和 DMI 访问。
- System Bus Access 类访问。
- Core halt/resume。
- 单步执行 `step`。
- `dcsr/dpc/dscratch` 等 Debug CSR。
- Trigger CSR: `tselect/tdata1/tdata2/tdata3/tinfo`。
- Debug 模式下访问受保护 CSR。

`e603_dbg_csr` 与主 CSR 不在同一个存储块内，但协议相似。UCore 会输出 `dbg_csr_ena`、`dbg_csr_wr_en`、`dbg_csr_rd_en`、`dbg_wbck_csr_wen`、`dbg_csr_idx`、`dbg_wbck_csr_dat`，Debug CSR 返回 `dbg_read_csr_dat` 和合法性状态。

## Debug 对流水线的影响

Debug 请求会影响取指、提交和异常路径:

| 场景 | 影响 |
| --- | --- |
| halt request | 阻塞或 flush 流水线，进入 Debug mode |
| resume | 从 `dpc` 或指定状态恢复取指 |
| single step | 每提交一条后再次进入 Debug 或产生控制转移 |
| trigger 命中 | 根据 trigger 配置进入 Debug 或产生异常 |
| `dret` | 从 Debug mode 返回正常执行 |

Debug 状态会通过 `dbg_mode`、`dbg_halt`、`dbg_resumereq_flg`、`dbg_step_r`、`csr_dpc_r` 等信号参与 EXU 和 Commit 的控制。

## 中断控制器

E603 Core 内集成 CLIC、PLIC 和 Timer:

| 模块 | 作用 |
| --- | --- |
| `e603_irq_sync` | 将外部 IRQ/NMI 相关输入同步到 Core 域 |
| `e603_clic_top` | Core-Local Interrupt Controller，支持 CLIC 模式、优先级、向量化等 |
| `e603_plic_top` | Platform-Level Interrupt Controller，输出 M/S 外部中断 |
| `e603_tmr_top` | Timer，产生 `mtip` 和软件中断相关信号 |

中断来源包括:

- NMI。
- Machine software interrupt。
- Machine timer interrupt。
- Machine external interrupt。
- Supervisor external interrupt。
- Supervisor software/timer interrupt。
- CLIC 本地中断和自定义外设中断。

`e603_subsys_irq_alloc` 在 SoC 层负责把外设中断放入 Core 可见的 IRQ 向量。

## CLIC 与 PLIC 的关系

RTL 中 `clic_int_mode` 会影响外部 `irq_i` 如何进入 CLIC 或 PLIC:

- CLIC 模式下，本地中断优先级、ID、level、shv 等字段参与 trap。
- PLIC 模式下，`irq_i` 进入 PLIC，输出 `meip` 和 `seip`。
- Timer 产生 `mtip`，软件中断产生 `msip`。

CLIC 还会和 `mnxti/snxti`、`mintstatus/sintstatus`、vector PC 等 CSR/控制路径交互。

## 异常路径

异常通常在执行或提交附近被最终确认。常见异常来源:

| 来源 | 典型异常 |
| --- | --- |
| IFU | 指令地址未对齐、取指 bus error、PMP error、page fault |
| DEC | 非法指令、特权指令非法、FPU/NICE 关闭 |
| ALU/CSR | CSR 地址非法、特权不足、写只读 CSR、`ecall/ebreak` |
| LSU | Load/Store 地址未对齐、PMP error、page fault、bus error |
| MMU/TLB | 页权限错误、access fault、TLB fill 失败 |
| Debug | trigger、step、halt 相关事件 |

提交异常时，核心会:

1. 停止正常提交或 flush younger 指令。
2. 写入 `mepc/sepc`。
3. 写入 `mcause/scause` 和 `mtval/stval`。
4. 更新 `mstatus/sstatus` 的 privilege 和 interrupt enable。
5. 根据 `mtvec/stvec` 或 CLIC vector 重定向 PC。

## Trap 返回

| 指令 | 作用 |
| --- | --- |
| `mret` | 从 M-mode trap 返回，恢复 MPP/MPIE/MIE 等状态 |
| `sret` | 从 S-mode trap 返回，恢复 SPP/SPIE/SIE 等状态 |
| `dret` | 从 Debug mode 返回，使用 `dpc` |

这些指令都属于强控制流操作，会触发流水线重定向，并与 CSR 状态更新同步。

## 时钟门控

`e603_clk_ctrl` 统一生成多个时钟门控域:

| 时钟域 | 目标 |
| --- | --- |
| `clk_ifu` | 取指单元 |
| `clk_exu` | 执行单元和主 CSR 路径 |
| `clk_exu_rf` | 通用寄存器堆 |
| `clk_lsu` | Load/Store Unit |
| `clk_fpu` | 浮点执行单元 |
| `clk_fpu_rf` | 浮点寄存器堆 |
| `clk_fpu_div` | FPU divider |
| `clk_mmu` | MMU/TLB |
| `clk_biu` | Bus Interface |
| `clk_clic`、`clk_plic`、`clk_tmr` | 中断和 Timer |
| `core_clk_aon` | Always-on 相关逻辑和 RAM 门控输入 |

Cache、DCache bank、TLB way 等 RAM 还有更细粒度的 `e603_clkgate`，通常以 chip select 作为 `clock_en`。

## WFI/WFE 与低功耗

低功耗相关信号:

| 信号 | 说明 |
| --- | --- |
| `core_wfi` | Core 处于 WFI 状态 |
| `core_wfi_mode` | SoC 可见的 WFI 模式 |
| `core_sleep_value` | Core sleep 状态输出 |
| `csr_wfe_bit` | CSR 控制的 WFE 行为 |
| `rx_evt_req/rx_evt_ack` | 事件唤醒握手 |
| `tx_evt` | 事件输出 |
| `dbg_sleep` | Debug 侧观察到的 sleep 状态 |

WFI/WFE 不能只理解为停时钟。它必须和中断、Debug、事件唤醒、Timer、AON 域同步协作，否则可能出现无法唤醒或错误唤醒。

## Trace 输出

Core wrapper 暴露 trace 接口:

| 信号 | 说明 |
| --- | --- |
| `trace_ivalid` | 有指令提交 |
| `trace_instr` | 提交指令 |
| `trace_iaddr` | 提交 PC |
| `trace_priv` | 提交时特权态 |
| `trace_iexception` | 指令异常 |
| `trace_interrupt` | 中断 |
| `trace_cause` | cause |
| `trace_tval` | trap value |
| `trace_bjp_taken` | 分支跳转 |
| `trace_dmode` | Debug mode |
| `trace_cmt_ena` | 提交使能 |

仿真调试时，Trace 是定位“指令是否真的退休”的关键接口。

## 调试建议

| 现象 | 优先检查 |
| --- | --- |
| JTAG 不通 | TAP 时钟、reset、`jtag_DRV_TDO`、DMI active |
| halt 不生效 | `dbg_halt`、`dbg_mode`、流水线是否被 LSU/TLB 阻塞 |
| step 行为异常 | `dcsr.step`、`dbg_step_r`、提交点是否 flush |
| 中断不进 | `mie/mip`、`mstatus.MIE`、PLIC/CLIC enable、IRQ 同步 |
| 中断进错模式 | `medeleg/mideleg`、CLIC mode、`m_mode/s_mode` |
| WFI 后不醒 | Timer/外部 IRQ、event、AON clock、`core_wfi` |
| Trap 返回错误 | `mepc/sepc/dpc`、`mstatus/sstatus` previous privilege |

## 阅读锚点

| 目标 | 建议搜索 |
| --- | --- |
| Debug 顶层 | `e603_dbg_top`、`e603_dtm_tap`、`e603_dmi` |
| Debug CSR | `e603_dbg_csr`、`dcsr_r`、`csr_dpc_r` |
| CLIC | `e603_clic_top`、`clic_irq_id`、`clic_irq_lvl` |
| PLIC | `e603_plic_top`、`meip`、`seip` |
| Timer | `e603_tmr_top`、`mtip`、`mtime` |
| 时钟门控 | `e603_clk_ctrl`、`e603_clkgate` |
| WFI/WFE | `core_wfi`、`csr_wfe_bit`、`rx_evt_req` |
| Trace | `trace_ivalid`、`trace_iaddr`、`trace_cause` |
