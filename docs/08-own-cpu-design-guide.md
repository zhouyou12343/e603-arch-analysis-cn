# 参考 E603 的 CPU 设计指南

## 设计目标

本文给出一种参考 E603 架构思想设计 CPU 的实现路线。目标不是复用 E603 RTL，而是学习它的模块划分、流水线组织、CSR/异常提交方式、总线解耦方式和扩展接口思想，进而实现一个规模可控、可仿真、可验证、可持续扩展的教学/研究型 CPU。

建议目标:

| 维度 | 建议 |
| --- | --- |
| ISA | 先做 `RV64I` 或 `RV32I`，再逐步加 `M`、`C`、CSR、异常、中断 |
| 流水线 | 先做单发射 5 级有序流水，再考虑 E603 风格的多执行单元 |
| 特权级 | 第一版只做 M-mode，第二版加 S-mode/MMU |
| Cache | 第一版直连 SRAM/AXI-lite，第二版加简单 ICache/DCache |
| 总线 | 使用统一 valid/ready 内部总线，后续再桥接 AXI/APB |
| 验证 | 每一步都能跑小程序和指令测试，不等全部写完再调 |

实现边界: 可以参考 E603 的模块划分、流水线思想和接口风格，但不直接复用 E603 RTL、混淆信号或实现细节。新 CPU 应具有清晰的模块名、信号名、状态机和代码结构。

## 总体路线

推荐按 5 个阶段推进:

| 阶段 | 目标 | 完成标志 |
| --- | --- | --- |
| Phase 0 | 搭建工程骨架和仿真环境 | 能编译空 CPU top，testbench 能加载 memory |
| Phase 1 | 单周期或多周期 RV32I/RV64I | 能跑加减、跳转、load/store 小程序 |
| Phase 2 | 5 级流水线 | 支持旁路、停顿、flush，能跑基础 ISA 测试 |
| Phase 3 | CSR/异常/中断 | 支持 `mstatus/mepc/mcause/mtvec`、`ecall/mret/timer irq` |
| Phase 4 | E603 风格增强 | 加 ICache/DCache、M 扩展、分支预测、NICE-like 扩展口 |

不建议第一版直接实现完整 E603 级别的复杂度。E603 包含 FPU、MMU、CLIC/PLIC、Debug、Cache、TLB、双发射和复杂 SoC，总量很大。更稳妥的路线是先实现一个小而完整的 CPU，再逐步加入 E603 风格的增强特性。

## 推荐架构

可以设计一个 “MiniE603” 风格 CPU:

```mermaid
flowchart TB
    TOP["mycpu_top"] --> CORE["mycpu_core"]
    CORE --> IFU["ifu<br/>取指"]
    CORE --> IDU["idu<br/>译码"]
    CORE --> EXU["exu<br/>执行"]
    CORE --> LSU["lsu<br/>访存"]
    CORE --> CSR["csr<br/>特权状态"]
    CORE --> WBU["wbu<br/>提交/写回"]
    CORE --> RF["regfile"]
    CORE --> BUS["biu<br/>内部总线接口"]

    IFU --> IDU
    IDU --> EXU
    EXU --> LSU
    LSU --> WBU
    EXU --> WBU
    WBU --> RF
    CSR --> IFU
    EXU --> CSR
    BUS --> MEM["sram/axi/apb"]
```

### 与 E603 的对应关系

| 目标模块 | 借鉴 E603 的部分 | 简化方式 |
| --- | --- | --- |
| `ifu` | `e603_ifu` | 先不做复杂 BHT/BTB，只做 PC+4、branch redirect |
| `idu` | EXU 中 `_335` Decode | 保持清晰译码表，不使用生成式混淆信号 |
| `exu` | `e603_exu` | 第一版只放 ALU/BJU，乘除法后加 |
| `lsu` | `e603_lsu` | 先直连数据 SRAM，不做 DCache/MMU |
| `csr` | EXU 中 `_950` CSR/Commit | 先实现 M-mode 最小 CSR |
| `wbu` | E603 Commit/WBCK | 统一提交、写回、异常入口 |
| `biu` | `e603_nc_biu/e603_lbiu` | 先定义简单 memory bus |
| `nice_if` | E603 NICE | 作为后续自定义指令扩展接口 |

## 工程目录建议

```text
mycpu/
├── rtl/
│   ├── mycpu_top.v
│   ├── mycpu_core.v
│   ├── ifu.v
│   ├── idu.v
│   ├── exu.v
│   ├── lsu.v
│   ├── csr.v
│   ├── regfile.v
│   ├── wbu.v
│   ├── biu.v
│   └── common/
│       ├── defines.vh
│       └── bus_if.vh
├── tb/
│   ├── tb_top.v
│   ├── sim_sram.v
│   └── mem_init.vh
├── tests/
│   ├── asm/
│   └── c/
├── scripts/
│   ├── build_test.sh
│   └── run_sim.sh
└── docs/
    ├── architecture.md
    ├── pipeline.md
    └── verification.md
```

## 第一版 CPU 的最小规格

建议第一版不要超过这个范围:

| 项目 | 规格 |
| --- | --- |
| XLEN | `32` 或 `64`，如果参考 E603 可选 `64` |
| 指令 | `add/sub/and/or/xor/sll/srl/sra/slt/sltu`、立即数版本、`lui/auipc` |
| 跳转 | `jal/jalr/beq/bne/blt/bge/bltu/bgeu` |
| 访存 | `lb/lh/lw/ld`、`sb/sh/sw/sd`，若 RV32 则不做 `ld/sd` |
| CSR | 先做 `mstatus/mtvec/mepc/mcause/mtval/mhartid/mcycle/minstret` |
| 异常 | 非法指令、`ecall`、地址未对齐 |
| 中断 | 可选机器 timer interrupt |
| 总线 | 指令和数据分开两个 SRAM 口，或统一一个简单 valid/ready 总线 |

这样已经足够体现 CPU 架构能力，并能扩展成更像 E603 的结构。

## 流水线设计

### 推荐 5 级流水线

| 阶段 | 输入 | 输出 | 主要逻辑 |
| --- | --- | --- | --- |
| IF | 当前 PC、redirect | 指令、PC、取指异常 | PC 选择、取指 memory 请求 |
| ID | 指令、PC | 控制信号、立即数、rs/rd | 译码、寄存器读取、冒险检测 |
| EX | 操作数、控制信号 | ALU 结果、branch 结果、访存地址 | ALU、BJU、CSR 初步判断 |
| MEM | 地址、写数据 | load 数据、访存异常 | 访问 data memory |
| WB | 执行/访存结果 | 写回 RF、提交信息 | 写回、CSR 更新、异常提交 |

### 流水线寄存器

每级之间保留结构化寄存器:

```verilog
typedef struct packed {
    logic        valid;
    logic [63:0] pc;
    logic [31:0] inst;
    logic [4:0]  rd;
    logic        rd_wen;
    logic [4:0]  rs1;
    logic [4:0]  rs2;
    logic [63:0] rs1_data;
    logic [63:0] rs2_data;
    logic [63:0] imm;
    logic [7:0]  op;
} id_ex_bus_t;
```

如果不用 SystemVerilog，也可以用 Verilog 的打包 bus，但建议文档中写清楚每一段 bit 的含义。

### valid/ready 规则

参考 E603 的握手思想，每级流水线建议使用:

```text
valid: 本级寄存器中有有效指令
ready: 下一级可以接收
fire = valid & ready
stall: 下一级不 ready，本级保持
flush: 当前指令被取消，valid 清零或替换为 bubble
```

这个规则比直接写一堆 enable 更容易扩展到 LSU miss、乘除法多周期、Cache miss 和中断 flush。

## 冒险处理

### 数据冒险

第一版需要支持:

| 冒险 | 处理 |
| --- | --- |
| EX -> ID/EX | ALU 结果旁路 |
| MEM -> ID/EX | Load 或 ALU 后续结果旁路 |
| WB -> ID/EX | 写回结果旁路 |
| Load-use | 如果 load 数据还没回来，暂停 ID/IF 一拍或多拍 |

旁路选择优先级通常是 EX 最新，其次 MEM，再其次 WB。

### 控制冒险

第一版可以在 EX 阶段解析 branch:

```text
branch_taken 或 jal/jalr 成立
  -> 产生 redirect_valid 和 redirect_pc
  -> flush IF/ID 中错误路径指令
```

后续再加静态预测或简单 BHT。不要一开始就做 E603 那种复杂 BHT/BTB/RAS。

### 结构冒险

如果指令和数据共用一个 memory port，就要在 IF 和 LSU 同时访问时仲裁。更简单的初始实现是分离 imem 和 dmem，等 CPU 稳定后再统一总线。

## CSR 与异常设计

CSR 是让 CPU 从“能跑指令”变成“像一个处理器”的关键。建议单独写 `csr.v`，不要把 CSR 散落在所有阶段。

### 最小 CSR 表

| CSR | 地址 | 说明 |
| --- | --- | --- |
| `mstatus` | `0x300` | 中断使能和特权状态 |
| `mtvec` | `0x305` | trap 入口 |
| `mepc` | `0x341` | trap 返回 PC |
| `mcause` | `0x342` | trap 原因 |
| `mtval` | `0x343` | trap 附加值 |
| `mip` | `0x344` | interrupt pending |
| `mie` | `0x304` | interrupt enable |
| `mcycle` | `0xB00` | cycle 计数 |
| `minstret` | `0xB02` | retired 指令计数 |
| `mhartid` | `0xF14` | hart id，可固定为 0 |

### 异常提交原则

异常不要在前级随便修改 CSR。推荐在 WB/Commit 统一处理:

```text
如果本条指令提交且发现异常:
  mepc   = fault_pc
  mcause = exception_code
  mtval  = badaddr 或 bad_inst
  pc     = mtvec
  flush  = 1
```

这样和 E603 的 Commit/WBCK 思想一致，便于保证架构状态精确。

## 存储与总线设计

第一版:

```mermaid
flowchart LR
    IFU --> IMEM["instruction SRAM"]
    LSU --> DMEM["data SRAM"]
```

第二版:

```mermaid
flowchart LR
    IFU --> IBUS["ibus valid/ready"]
    LSU --> DBUS["dbus valid/ready"]
    IBUS --> XBAR["simple bus arbiter"]
    DBUS --> XBAR
    XBAR --> SRAM["SRAM"]
    XBAR --> UART["UART MMIO"]
    XBAR --> TIMER["Timer MMIO"]
```

第三版再考虑:

- ICache。
- DCache。
- AXI bridge。
- APB 外设桥。
- MMU/TLB。

## NICE-like 自定义扩展接口

可以参考 E603 NICE 思路，为目标 CPU 预留自定义指令接口:

```text
custom_req_valid
custom_req_ready
custom_req_inst
custom_req_rs1
custom_req_rs2
custom_rsp_valid
custom_rsp_ready
custom_rsp_data
custom_rsp_err
```

译码时把某个 custom opcode 送到 `custom_unit`，由它返回结果。第一版可以做一个简单功能，例如:

- `custom.add3 rd, rs1, rs2`: 返回 `rs1 + rs2 + 3`。
- `custom.clz rd, rs1`: 计算前导零。
- `custom.xorrot rd, rs1, rs2`: 自定义 bit 操作。

这样既容易验证，又能说明你理解了 E603 的可扩展思想。

## 验证计划

### 单元测试

| 模块 | 测试内容 |
| --- | --- |
| `regfile` | x0 恒为 0，读写同周期行为 |
| `alu` | 所有算术逻辑操作 |
| `decoder` | 每类指令译码输出 |
| `imm_gen` | I/S/B/U/J 立即数 |
| `csr` | 读写、非法地址、异常更新 |
| `lsu` | byte/half/word/dword 读写、符号扩展、未对齐 |

### 程序级测试

推荐按顺序写:

1. `addi/add/sub` 小程序。
2. 分支循环。
3. load/store 数组求和。
4. 函数调用 `jal/jalr`。
5. CSR 读写。
6. `ecall` 进入 trap，再 `mret` 返回。
7. timer interrupt。
8. 自定义指令测试。

### 对照测试

可以用 RISC-V 模拟器做参考模型:

- Spike。
- QEMU。
- NEMU。
- 轻量级 Python/C 指令解释器。

每提交一条指令，比较:

```text
pc
inst
rd 写回值
关键 CSR
memory 写入
异常 cause
```

## 与 E603 的对比模板

| 主题 | E603 | 自研 CPU | 说明 |
| --- | --- | --- | --- |
| ISA | RV64IMAFDC | RV64I/RV32I 起步 | 先保证基础正确 |
| 发射 | 双发射有序 | 单发射有序 | 降低 hazard 和提交复杂度 |
| 流水线 | IFU + EXU 内多段 + LSU/FPU/MMU | IF/ID/EX/MEM/WB | 保留分层思想 |
| CSR | 完整 M/S/Debug/Custom CSR | M-mode 最小 CSR | 后续可扩展 |
| Cache | ICache/DCache + ECC | 第一版无 Cache | 先直连 SRAM |
| MMU | 支持虚拟内存 | 第一版无 MMU | Linux 能力后续再做 |
| 中断 | CLIC/PLIC/Timer | Timer 或简单外部中断 | 先掌握 trap 流程 |
| 扩展 | NICE | custom_unit | 学习扩展接口思想 |
| Debug | JTAG DTM/DMI | 波形/trace 输出 | 初始实现可简化 |

## 常见问题与建议

| 问题 | 建议 |
| --- | --- |
| 初始范围过大 | 先做单周期或 5 级流水最小闭环 |
| 译码逻辑分散 | 用统一 decoder 输出控制信号 |
| 缺少提交概念 | 区分执行完成和架构提交 |
| 异常不精确 | CSR 更新集中在 commit 阶段 |
| 旁路优先级错误 | EX/MEM/WB 结果按新旧顺序选择 |
| load-use 未停顿 | load 数据未返回时必须 stall |
| branch flush 不完整 | IF/ID 中错误路径指令都要清掉 |
| x0 被写入 | regfile 永远保证 x0 为 0 |
| CSR 位域不清晰 | 每个 CSR 明确可写位、只读位和复位值 |
| 缺少验证计划 | 每加一个功能就加一个小测试 |

## 推荐的实现顺序

1. `defines.vh`: opcode、funct3、funct7、CSR 地址、异常码。
2. `regfile.v`: 32 个通用寄存器。
3. `alu.v`: 整数 ALU。
4. `decoder.v`: 指令译码和立即数生成。
5. `mycpu_core.v`: 单周期数据通路。
6. `ifu/idu/exu/lsu/wbu`: 拆成 5 级流水。
7. `hazard_unit.v`: 旁路、stall、flush。
8. `csr.v`: M-mode CSR。
9. `trap_ctrl.v`: 异常和中断入口。
10. `simple_bus.v`: SRAM/MMIO 访问。
11. `custom_unit.v`: NICE-like 扩展。
12. `trace.v`: 每条提交指令输出 PC/inst/rd/wdata。

## 结论

参考 E603 设计 CPU，核心不是追求同等复杂度，而是学习它的工程分层:

- 前端取指和后端执行分开。
- 译码、派发、执行、访存、提交各司其职。
- CSR、异常、中断在提交点统一管理。
- 存储系统和总线通过清晰接口解耦。
- 自定义扩展通过独立握手接口接入。

完成一个可运行、可验证、可解释的 5 级流水 CPU 后，可以继续围绕 Cache、MMU、Debug、双发射和自定义扩展逐步演进。
