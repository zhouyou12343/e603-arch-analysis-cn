# E603 CSR 分析

## CSR 的位置

E603 的主 CSR 逻辑位于 `e603_exu` 内部。CSR 指令从 Decode 阶段被识别，经过 Dispatch、OP_BF、EX1、EX2，在 ALU/CSR 段完成读写数据计算和异常判断，最后在 Commit/WBCK 段更新 CSR 寄存器。

Debug CSR 是单独的模块 `e603_dbg_csr`，在 `e603_core` 层与 UCore 交互。它使用类似的 `csr_ena/csr_wr_en/csr_rd_en/csr_idx/wbck_csr_dat/read_csr_dat` 协议，但只有在 Debug 模式或合法访问条件下才允许访问 Debug 专用 CSR。

```mermaid
flowchart LR
    DEC["DEC<br/>dec_csr_op"] --> DISP["DISP<br/>itag / RF read"]
    DISP --> OPBF["OP_BF<br/>csr_op1 / csr_idx"]
    OPBF --> EX1["EX1<br/>ex1_buf_o_csr_op"]
    EX1 --> EX2["EX2<br/>ex2_buf_o_csr_op"]
    EX2 --> ALU["ALU/CSR<br/>csr_ena / wbck_csr_dat"]
    CMT["CMT/WBCK<br/>CSR register file"] --> ALU
    ALU --> CMT
    CMT --> RF["GPR 写回<br/>rd = old CSR value"]
    ALU --> EXCP["非法访问/异常"]
```

## CSR 指令路径

以 `CSRRW rd, csr, rs1` 为例:

| 阶段 | 关键行为 |
| --- | --- |
| IF | IFU 取到 CSR 指令并送入 EXU |
| DEC | `dec_csr_op = 1`，提取 CSR 地址、rs1、rd 和操作类型 |
| DISP | 分配 itag，读取 rs1，记录 rd 写回需求 |
| OP_BF | 旁路 rs1 值，形成 `csr_op1` |
| EX1/EX2 | CSR 操作标志和信息随流水寄存推进 |
| ALU/CSR | 产生 `csr_ena`、`csr_wr_en`、`csr_rd_en`、`csr_idx`，读取旧值并计算新值 |
| CMT/WBCK | 若合法且提交未被 flush，写入 CSR，同时旧 CSR 值写回 rd |

立即数形式 `CSRRWI/CSRRSI/CSRRCI` 的差异在于 `csr_op1` 来自 uimm[4:0]，不是 rs1。

## 关键信号

| 信号 | 阶段 | 作用 |
| --- | --- | --- |
| `dec_csr_op` | DEC | 当前指令被译码为 CSR 操作 |
| `dec_csr_fpu` | DEC | 访问目标与 FPU CSR 相关 |
| `op_bf_csr_op` | OP_BF | CSR 操作进入操作数旁路阶段 |
| `ex1_buf_o_csr_op` | EX1 | EX1 流水寄存中的 CSR 标志 |
| `ex2_buf_o_csr_op` | EX2 | EX2 流水寄存中的 CSR 标志 |
| `csr_ena` | ALU/CSR | CSR 访问总使能 |
| `csr_wr_en` | ALU/CSR | CSR 写使能 |
| `csr_rd_en` | ALU/CSR | CSR 读使能 |
| `csr_idx` | ALU/CSR | CSR 地址，宽度 12 bit |
| `read_csr_dat` | CMT -> ALU | 当前 CSR 旧值 |
| `wbck_csr_dat` | ALU -> CMT | 计算出的 CSR 新值 |
| `wbck_csr_msts_dat` | ALU -> CMT | 写 `mstatus` 时的规整数据 |
| `wbck_csr_ssts_dat` | ALU -> CMT | 写 `sstatus` 时的规整数据 |
| `csr_access_ilgl` | CMT/ALU | CSR 访问非法 |
| `csr_ilegl_noncsr` | CMT/ALU | CSR 地址不存在、保留或当前访问不成立 |
| `csr_ilegl_prvcsr` | CMT/ALU | 当前特权级不足 |
| `csr_ilegl_wrocsr` | CMT/ALU | 写只读 CSR 或写受限字段非法 |

## 读写数据计算

CSR 写数据由旧 CSR 值和源操作数合成:

| 指令 | 新 CSR 值 |
| --- | --- |
| `CSRRW` | `csr_op1` |
| `CSRRS` | `read_csr_dat \| csr_op1` |
| `CSRRC` | `read_csr_dat & ~csr_op1` |
| `CSRRWI` | `uimm[4:0]` |
| `CSRRSI` | `read_csr_dat \| uimm[4:0]` |
| `CSRRCI` | `read_csr_dat & ~uimm[4:0]` |

写回 GPR 的值是旧 CSR 值，即 `read_csr_dat`。这一点对 `rd != x0` 的 CSR 指令很重要。

## 合法性检查

CSR 访问至少需要通过三类检查:

| 检查 | 含义 |
| --- | --- |
| 地址合法 | CSR 是否存在，是否属于实现范围 |
| 特权合法 | 当前 M/S/U/Debug 模式是否允许访问目标 CSR |
| 写合法 | 是否写了只读 CSR，或写了当前配置不允许写的字段 |

RISC-V CSR 地址空间本身带有权限编码:

| 地址范围 | 典型级别 |
| --- | --- |
| `0x000-0x0FF` | User 级标准 CSR |
| `0x100-0x1FF` | Supervisor 级标准 CSR |
| `0x300-0x3FF` | Machine 级标准 CSR |
| `0x7A0-0x7BF` | Debug/Trigger 相关 CSR |
| `0x7C0` 以后部分地址 | Nuclei 自定义 CSR |
| `csr[11:10] == 2'b11` | 通常表示只读 CSR，写操作需要报非法 |

当前 RTL 中 CSR 非法访问最终会汇聚到 `csr_access_ilgl`，再作为非法指令异常的一部分进入提交/异常路径。

## 主要 CSR 类型

### Machine/Supervisor 状态 CSR

| CSR | 作用 |
| --- | --- |
| `mstatus` | 全局特权状态，中断使能，MPP/MPIE，MPRV/MXR/SUM 等 |
| `sstatus` | `mstatus` 的 Supervisor 可见子集 |
| `mepc/sepc` | trap 发生时保存返回 PC |
| `mcause/scause` | trap cause |
| `mtval/stval` | trap 附加值，例如 fault 地址或非法指令 |
| `mtvec/stvec` | trap 入口向量 |
| `medeleg/mideleg` | M 到 S 的异常/中断委托 |
| `mie/mip/sie/sip` | 中断 enable/pending |
| `satp` | 虚拟地址转换控制 |

`sstatus` 写入不会覆盖 `mstatus` 中 M-mode 专属字段。RTL 中可看到 `read_msts_dat`、`read_ssts_dat`、`wbck_csr_msts_dat`、`wbck_csr_ssts_dat` 分别服务于这类关系。

### PMP CSR

PMP 相关状态以打包形式输出到 IFU/LSU/MMU 相关路径:

| 信号 | 含义 |
| --- | --- |
| `pmpaddr_r` | PMP 地址寄存器集合 |
| `pmpcfg_bit_r` | 可读权限 |
| `pmpcfg_bit_w` | 可写权限 |
| `pmpcfg_bit_x` | 可执行权限 |
| `pmpcfg_bit_a` | 地址匹配模式 |
| `pmpcfg_bit_l` | lock 位 |

PMP 会影响取指和访存两侧的权限检查，异常通常表现为 access fault 或 PMP 相关错误。

### FPU CSR

FPU 状态通过 CSR 与 EXU/FPU 交互:

| CSR/字段 | 作用 |
| --- | --- |
| `fflags` | 浮点异常标志 |
| `frm` | 浮点舍入模式 |
| `fcsr` | `frm + fflags` 汇总 |
| `mstatus.FS` | FPU 状态，关闭时 FPU 指令非法 |

EXU 中 `dec_csr_fpu`、`csr_rmode`、`fpu_fs_off`、`wbck_fflags_en` 等信号体现了这条路径。

### Debug CSR

`e603_dbg_csr` 处理 Debug/Trigger CSR:

| CSR | 地址 | 作用 |
| --- | --- | --- |
| `tselect` | `0x7A0` | 选择 trigger |
| `tdata1/2/3` | `0x7A1-0x7A3` | trigger 配置 |
| `tinfo` | `0x7A4` | trigger 能力 |
| `mcontext/scontext` | `0x7A8/0x7AA` | 上下文匹配 |
| `dcsr` | `0x7B0` | Debug 控制状态 |
| `dpc` | `0x7B1` | Debug 返回 PC |
| `dscratch0/1` | `0x7B2/0x7B3` | Debug scratch |

Debug CSR 的访问需要满足 Debug 模式限制。非 Debug 模式直接访问 Debug-only CSR 会触发 `csr_prv_ilgl` 类非法访问。

## CSR 与 MMU

`satp` 和 `mstatus` 是 MMU 的关键输入:

| 信号 | 作用 |
| --- | --- |
| `exu_mmu_csr_satp_mode` | 地址转换模式，关闭时为 bare mode |
| `exu_mmu_csr_satp_asid` | 地址空间 ID |
| `exu_mmu_csr_satp_ppn` | 页表根 PPN |
| `exu_mmu_csr_mstatus_mprv` | 数据访问可按 MPRV 改变有效权限 |
| `exu_mmu_csr_mstatus_mpp` | MPRV 下使用的 previous privilege |
| `exu_mmu_csr_mstatus_mxr` | 允许读取 execute-only 页 |
| `exu_mmu_csr_mstatus_sum` | S-mode 是否允许访问 U 页 |

`SFENCE.VMA` 会通过 flush/清 TLB 路径影响 IFU/LSU/MMU。写 `satp` 时也需要考虑流水线同步，否则旧翻译可能被错误复用。

## CSR 与 Cache/TLB 控制

E603 有一组实现相关 CSR 控制 Cache、BPU、局部存储和 ECC:

| 信号 | 控制对象 |
| --- | --- |
| `csr_icache_enable` | ICache 使能 |
| `csr_dcache_enable` | DCache 使能 |
| `csr_ilm_enable` | ILM 使能 |
| `csr_dlm_enable` | DLM 使能 |
| `csr_bpu_enable` | 分支预测使能 |
| `csr_rvcompm_enable` | RVC 压缩指令使能 |
| `csr_icache_ecc_enable` | ICache ECC |
| `csr_dcache_ecc_enable` | DCache ECC |
| `csr_mtlb_ecc_enable` | TLB ECC |
| `csr_*_rwtecc/rwdecc` | Tag/Data ECC 读写测试或注入控制 |

这些信号在 `e603_ucore` 中同时连接到 IFU、EXU、LSU 和 MMU，因此调试 Cache/TLB 行为时不能只看单一模块。

## CSR 与异常/中断

异常和中断在提交点更新 CSR。典型操作包括:

- 保存当前 PC 到 `mepc` 或 `sepc`。
- 写入 `mcause/scause`、`mtval/stval`。
- 根据委托寄存器决定进入 M-mode 还是 S-mode。
- 更新 `mstatus` 或 `sstatus` 中的 interrupt enable、previous privilege。
- 根据 `mtvec/stvec` 或 CLIC vector 跳转到 handler。

`mret/sret/dret` 则反向恢复 privilege 和 interrupt enable，并触发 PC 重定向。

## 阅读锚点

| 目标 | 建议搜索 |
| --- | --- |
| CSR 译码 | `dec_csr_op`、`dec_csr_fpu` |
| CSR 执行 | `csr_ena`、`csr_wr_en`、`csr_rd_en`、`csr_idx` |
| CSR 数据 | `read_csr_dat`、`wbck_csr_dat`、`csr_op1` |
| `mstatus/sstatus` | `read_msts_dat`、`wbck_csr_msts_dat`、`read_ssts_dat` |
| MMU 接口 | `exu_mmu_csr_satp_mode`、`mstatus_mxr`、`mstatus_sum` |
| Debug CSR | `e603_dbg_csr`、`dbg_csr_ena`、`csr_dpc_r` |
| 非法访问 | `csr_access_ilgl`、`csr_ilegl_prvcsr`、`csr_ilegl_wrocsr` |
