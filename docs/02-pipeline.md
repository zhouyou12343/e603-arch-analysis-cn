# E603 流水线分析

## 总体结构

E603 的核心流水线集中在 `e603_ucore` 和 `e603_exu` 中。`e603_ucore` 负责把 IFU、EXU、FPU、LSU、MMU、BIU 连接起来；`e603_exu` 内部包含译码、派发、旁路、ALU/BJU/CSR/MULDIV/NICE/FPU 派发、提交和写回相关逻辑。

```mermaid
flowchart LR
    IFU["IFU<br/>取指/预测/ICache"] --> DEC["DEC<br/>译码"]
    DEC --> DISP["DISP<br/>派发/itag/寄存器读"]
    DISP --> OPBF["OP_BF<br/>操作数旁路"]
    OPBF --> EX1["EX1<br/>执行前段"]
    EX1 --> EX2["EX2<br/>执行后段"]
    EX2 --> ALUCSR["ALU/CSR<br/>结果/CSR/异常判断"]
    ALUCSR --> CMT["CMT/WBCK<br/>提交/写回"]

    DISP --> FPU["FPU"]
    DISP --> MULDIV["MUL/DIV"]
    DISP --> NICE["NICE"]
    OPBF --> AGU["AGU"]
    AGU --> LSU["LSU<br/>DCache/DLM/MMU"]
    LSU --> LSU2WB["LSU2WB"]
    LSU2WB --> CMT
```

RTL 中常见的 `_335`、`_339`、`_347`、`_605`、`_638`、`_648`、`_950` 等后缀，可作为阅读流水线的锚点。它们不是手写模块名，而是当前生成 RTL 中保留下来的阶段/逻辑块后缀。

## 阶段划分

| 阶段 | 典型后缀 | 主要职责 | 关键可读信号 |
| --- | --- | --- | --- |
| IF | `_45` 附近 | PC 产生、取指、BPU、ICache/ILM、取指异常 | `ifu_o_valid`、`ifu_o_ir`、`ifu_o_pc` |
| DEC | `_335` | 指令译码、操作类型分类、立即数生成、特权合法性预检查 | `dec_alu_op`、`dec_agu_op`、`dec_bjp_op`、`dec_csr_op`、`dec_nice_op` |
| DISP | `_339` | 派发、itag 分配、读寄存器、相关性追踪 | `disp_valid`、`disp_itag`、`disp_rs1/rs2/rs3` |
| OP_BF | `_347` | 操作数旁路和进入 EX1 前的流水寄存 | `op_bf_*`、`op_bf_csr_op` |
| EX1 | `_605` | ALU/AGU/BJU 初段、流水寄存、部分条件计算 | `ex1_buf_o_*` |
| EX2 | `_638` | ALU 后段、分支解析、CSR/NICE/FPU/MULDIV 控制继续传播 | `ex2_buf_o_*`、`ex2_buf_o_csr_op` |
| ALU/CSR | `_648` | ALU 结果、CSR 读写数据计算、异常判断、FPU/NICE/MULDIV 写回仲裁 | `csr_ena`、`alu_wbck_o_*`、`alu_need_excp` |
| CMT/WBCK | `_950` | 保序提交、CSR 寄存器更新、异常/中断状态更新、Trace 输出 | `nonflush_cmt_ena`、`wbck_csr_*`、`trace_*` |

## 取指与前端

`e603_ifu` 负责前端取指和预测。它接收来自提交段的重定向请求，并向 EXU 输出指令、PC、当前特权态和取指异常信息。

前端主要输入来源:

- Reset 向量和异常/中断向量。
- 分支预测和顺序 PC。
- Commit 阶段的分支失败、RAS 覆盖、FENCE.I、SFENCE、异常和 Debug 重定向。

前端主要输出:

- `i_ir`: 进入 EXU 的指令。
- `i_pc`: 指令 PC。
- `i_mmode/i_smode/i_dmode`: 指令对应的特权/Debug 状态。
- `i_misalgn/i_buserr/i_pmperr/i_pagerr`: 取指侧异常。
- 分支预测信息，如 `i_bp_taken`、`i_prdt_tgt_pc`、`i_btb_hit` 等。

## 译码

DEC 阶段把指令拆成若干功能类别:

| 类别 | 说明 |
| --- | --- |
| `dec_alu_op` | 整数 ALU、移位、比较等 |
| `dec_agu_op` | Load/Store 地址生成和访存类操作 |
| `dec_bjp_op` | Branch、Jump、Return 等控制流操作 |
| `dec_csr_op` | CSRRS/CSRRC/CSRRW 及立即数 CSR 指令 |
| `dec_muldiv_op` | 乘除法操作 |
| `dec_fpu_op` | 浮点操作 |
| `dec_nice_op` | NICE 自定义指令 |
| `dec_exu_block_op` | 需要阻塞或序列化的特殊操作 |

译码阶段还会生成立即数、寄存器读索引、写回目的寄存器、`dec_info_bus` 和若干非法指令标志。比如 SRET/WFI/SFENCE 等与特权态有关的指令，会受到 `mstatus_tsr`、`mstatus_tw`、`mstatus_tvm` 等 CSR 状态影响。

## 派发、itag 与双发射

E603 具备有序双发射特征。双发射不是简单地把任意两条指令同时送入两个执行槽，而是要满足资源、相关性和提交顺序约束。

核心机制:

| 机制 | 作用 |
| --- | --- |
| itag | 为在飞指令分配短标签，便于结果旁路、唤醒和保序提交 |
| 相关性检测 | 通过源/目的寄存器和 itag 检查 RAW 等冒险 |
| 资源仲裁 | ALU、AGU、BJU、CSR、MULDIV、FPU、NICE、LSU 分别有不同 ready/valid 条件 |
| 阻塞控制 | EX1/EX2、LSU、FPU、MULDIV、NICE、异常、Debug、TLB miss 等会向前级施加反压 |

可以把派发路径粗略理解为:

- 主执行路径偏向 ALU、BJU、CSR 和提交控制。
- 访存路径通过 AGU 和 `e603_exu2lsu` 进入 LSU。
- FPU、MULDIV、NICE 作为并行执行资源，与通用寄存器写回和提交阶段汇合。

## 旁路网络

OP_BF 阶段承担大量操作数旁路。它从多个结果源拿到最新数据，以减少流水线停顿。

| 旁路来源 | 典型信号 | 目的 |
| --- | --- | --- |
| ALU 写回 | `alu_wbck_o_valid/wdat/itag` | 整数操作数 |
| LSU 前递 | `lsu_o_fwd_valid/wdat/itag` | Load 返回值或访存结果 |
| MUL 写回 | `mul_o_wbck_valid/wdat/itag` | 乘法结果 |
| DIV 写回 | `div_o_wbck_valid/wdat/itag` | 除法结果 |
| NICE 写回 | `nice_o_wbck_valid/wdat/itag` | 自定义指令结果 |
| FPU 写回 | `fpu_rf_wbck_ena/wdat/rdidx` | 浮点寄存器结果 |

旁路网络的关键难点是和双发射、itag、异常 flush 同时工作。若某条指令将被 flush，相关结果不能被错误地提交为架构状态。

## 执行单元

### ALU/BJU

ALU/BJU 主要在 EX1/EX2 和 `_648` 附近完成:

- 整数算术逻辑、移位和比较。
- 分支条件判断、实际目标地址计算。
- 分支预测更新，包含 BHT、BTB、RAS 相关信号。
- `mret/sret/dret/ecall/ebreak/wfi/fencei/sfence` 等控制指令向提交段传递。

分支解析后，如果预测错误或 RAS 需要覆盖，会通过 `p1_flush_req`、`p2_flush_req`、`p*_flush_pc` 等信号通知 IFU 重定向。

### AGU/LSU

AGU 在 EXU 内生成地址和访存属性，之后通过 `e603_exu2lsu` 进入 `e603_lsu`。LSU 处理:

- DCache 命中/未命中。
- DLM 或本地存储访问。
- 非缓存区访问。
- DTLB 查询和页异常。
- PMP 访问权限检查。
- 访存异常向提交段回报。

### MULDIV

MULDIV 作为独立长延迟执行资源参与调度。它的结果通过 `mul_o_wbck_*`、`div_o_wbck_*` 汇入写回/旁路网络。由于延迟可能超过 ALU，itag 对保持顺序和相关性尤其关键。

### FPU

FPU 通过 EXU 派发，使用独立的浮点执行和浮点寄存器路径。CSR 中的 `fcsr/frm/fflags`、`mstatus.FS` 等状态会影响 FPU 指令合法性、舍入模式和异常标志更新。

### NICE

NICE 指令在译码阶段由 `dec_nice_op` 标识，进入 EXU 后生成 `nice_req_*`。SoC 侧的 `e603_subsys_nice_core` 接收请求，可以返回 1-cycle 或 multi-cycle 响应，也可以通过 NICE ICB 通道访问存储。

## 提交和写回

E603 虽然有多个并行执行单元，但架构状态在提交点统一更新。提交段负责:

- 通用寄存器写回。
- CSR 寄存器写入。
- `mepc/sepc`、`mcause/scause`、`mtval/stval`、`mstatus/sstatus` 等异常状态更新。
- `mret/sret/dret` 返回状态恢复。
- Trace 输出: `trace_ivalid`、`trace_instr`、`trace_iaddr`、`trace_priv` 等。
- Debug halt/step/resume 状态协作。

## Flush 来源

| Flush 来源 | 说明 |
| --- | --- |
| 分支预测失败 | 分支条件或目标地址与预测不一致 |
| RAS 覆盖 | Return Address Stack 预测需要修正 |
| 异常 | 取指、译码、访存、CSR、非法指令等异常 |
| 中断 | CLIC/PLIC/Timer/NMI 等进入 trap |
| Debug | halt、step、dret、trigger 等 |
| TLB/SFENCE | DTLB/ITLB 相关阻塞或刷新 |
| FENCE.I | 指令缓存一致性刷新 |
| 长延迟单元反压 | LSU、MULDIV、FPU、NICE 等资源未 ready |

两个 flush 端口 `p1_flush` 和 `p2_flush` 用于承载不同优先级或不同来源的重定向。阅读时应同时看 `p*_flush_req`、`p*_flush_ack`、`p*_flush_pc` 和 `p*_flush_fencei/sfence`。

## CSR 指令在流水线中的简要轨迹

CSR 是理解 EXU 的好入口，因为它横跨译码、执行和提交:

```text
IFU       : 取到 CSRRW/CSRRS/CSRRC 等指令
DEC _335  : dec_csr_op = 1, 解析 CSR index 和源操作数类型
DISP _339 : 分配 itag, 读取源寄存器
OP_BF _347: 操作数旁路, 保留 op_bf_csr_op
EX1 _605  : ex1_buf_o_csr_op
EX2 _638  : ex2_buf_o_csr_op
ALU _648  : csr_ena/csr_wr_en/csr_rd_en, 计算 wbck_csr_dat
CMT _950  : 检查合法性, 更新 CSR 寄存器, 将旧 CSR 值写回 rd
```

更完整的 CSR 路径见 [03-csr.md](03-csr.md)。

## 阅读锚点

| 目标 | 建议搜索 |
| --- | --- |
| 译码分类 | `dec_alu_op`、`dec_csr_op`、`dec_nice_op` |
| 派发/旁路 | `op_bf_`、`disp_itag`、`alu_wbck_o_itag` |
| EX1/EX2 寄存 | `ex1_buf_o_`、`ex2_buf_o_` |
| 分支重定向 | `cmt_ras_brchmis_flush`、`p1_flush_req`、`p2_flush_req` |
| LSU 接口 | `e603_exu2lsu`、`lsu_o_fwd_valid` |
| FPU 派发 | `fpu_disp_valid`、`fpu_rf_wbck_ena` |
| NICE 派发 | `nice_req_valid`、`nice_rsp_multicyc_valid` |
| 提交 | `alu_cmt_valid`、`nonflush_cmt_ena`、`trace_ivalid` |
