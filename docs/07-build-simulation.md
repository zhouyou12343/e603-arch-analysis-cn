# 构建、仿真与验证检查

## 工程入口

| 目录 | 用途 |
| --- | --- |
| `vsim/` | RTL 仿真、riscv-tests、SDK 应用运行 |
| `fpga/` | FPGA 工程生成、综合、实现、bit/mcs |
| `syn/` | ASIC 综合参考脚本 |
| `riscv-tests/` | RISC-V ISA 测试原始文件和生成环境 |
| `nuclei-sdk/` | 定制版 Nuclei SDK 和示例应用 |
| `prebuilt/` | 预构建 bitstream、freeloader、Linux boot image |

## RTL 文件列表

顶层文件列表:

```text
design/rtl.vf
  -f ../design/core/rtl.vf
  -f ../design/soc/rtl.vf
  -f ../design/tech/rtl.vf
```

Core 文件列表很小:

```text
design/core/rtl.vf
  ../design/core/e603_core_wrapper.v
  ../design/core/e603_core_rams.v
  ../design/core/global.v
```

SoC 文件列表包含总线、外设、DDR、NICE、SRAM wrapper 和顶层。综合侧 `syn/rtl.vf` 只纳入 Core、NICE 示例、SoC RAM misc 和 tech wrapper，适合做 Core 级综合参考。

## 仿真流程

`vsim/Makefile` 是仿真主入口。典型目标:

| 目标 | 作用 |
| --- | --- |
| `make install` | 创建 `vsim/run`、链接 testbench、生成 filelist、准备 riscv-tests |
| `make compile` | 编译 testbench 和 RTL |
| `make run_test TESTCASE=<elf>` | 运行指定 ELF |
| `make regress` | 跑 ISA regression 并收集结果 |
| `make build_sdk TESTNAME=<case>` | 编译 SDK 示例 |
| `make run_sdk TESTNAME=<case>` | 运行 SDK 示例 |
| `make wave TESTCASE=<elf>` | 启动波形调试 |
| `make verilog_core` | 打开 Core 代码查看 |

默认配置中:

```text
CORE=e603
CPU_TOP_MODULE_NAME=e603_core_rams
XLEN=64
TESTNAME=rv64ui-p-lb
DOWNLOAD=sram
```

运行前需要本机有对应的 RISC-V toolchain 和仿真工具。`vsim/Makefile` 会检查 `riscv64-unknown-elf-gcc`，如果不存在会报错。

## SDK 用例

`vsim/cpufeature.mk` 中 SDK 默认配置:

```text
CORE=ux600fd
SDK_CORE=ux600fd
SOC=evalsoc
QEMU_SOCCFG=evalsoc.json
```

SDK 应用位于:

- `nuclei-sdk/application/baremetal/`
- `nuclei-sdk/application/cpu_features/`
- `nuclei-sdk/application/freertos/demo`
- `nuclei-sdk/application/rtthread/demo`
- `nuclei-sdk/application/ucosii/demo`

推荐先跑简单 baremetal 或 ISA 用例，再跑 RTOS 和 Linux/boot 相关材料。

## FPGA 流程

`fpga/Makefile` 支持的板卡列表:

```text
ddr200t mcu200t ku060 vcu118 vu440_s2c
```

关键变量:

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `BOARD_NAME` | `ddr200t` | 目标板卡 |
| `CORE` | `n600` | FPGA system 名称前缀 |
| `DDR_FREQ` | `200` | DDR 频率 |
| `CORE_FREQ` | `16` | Core 频率 |
| `BITFILE_NAME` | `n600_16M.bit` | 输出 bit 文件名 |
| `MCSFILE_NAME` | `n600_16M.mcs` | 输出 mcs 文件名 |

常用目标:

| 目标 | 作用 |
| --- | --- |
| `make install` | 复制 RTL、生成板级 global 宏、复制约束和脚本 |
| `make bit BOARD_NAME=ddr200t` | 构建 bit 文件 |
| `make mcs BOARD_NAME=ddr200t` | 构建 mcs 文件 |
| `make syn` | FPGA 综合 |
| `make ela` | FPGA elaborate |
| `make clean` | 清理当前板卡生成目录 |
| `make clean_all` | 清理所有 FPGA 生成目录 |

FPGA install 会在生成目录的 `core/global.v` 写入:

- `FPGA_SOURCE`
- `TEMAC_CONTROLLER`，若以太网启用
- `DDR_CONTROLLER`
- `DDR3_CONTROLLER` 或 `DDR4_CONTROLLER`
- `BOARD_KU060`、`BOARD_VCU118`、`BOARD_VU440_S2C` 等板卡宏

## 综合流程

`syn/Makefile` 以 `e603_core_rams` 为 top:

```text
TOP=e603_core_rams
RTL_FILELIST=./rtl.vf
SDC_FILE=constraints/e603_core_rams_func.sdc
SYN_WITH_SRAM=1
```

综合相关内容:

- `syn/run_tcl/`: Design Compiler、Formality、PrimeTime 相关脚本。
- `syn/constraints/`: SDC 和约束脚本。
- `syn/memgen/`: SRAM wrapper、行为模型、db/lib。
- `syn/techlib/`: 示例标准单元库。

常用目标:

| 目标 | 作用 |
| --- | --- |
| `make dc` | 执行 DC 综合 |
| `make rtl_verdi` | 打开 RTL |
| `make net_verdi` | 打开综合后网表 |
| `make dc_open_rtl` | 用 DC 打开 RTL |
| `make clean` | 清理综合输出 |

## 提交前检查建议

如果只是提交中文文档目录，建议检查:

```sh
find e603-arch-analysis-cn -type f | sort
rg -n "TO[D]O|T[B]D|待[补]|占[位]" e603-arch-analysis-cn
```

如果要一起提交 RTL 或脚本改动，建议至少:

```sh
cd vsim
make install
make run_test TESTNAME=rv64ui-p-lb
```

实际命令是否可跑取决于本机是否安装仿真器、Verdi、Vivado、Design Compiler 和 RISC-V toolchain。

## 推荐验证层次

| 层次 | 验证内容 |
| --- | --- |
| Markdown | 文档链接、目录结构、无未完成标记 |
| RTL 编译 | `make compile` 或仿真器 filelist 编译 |
| ISA smoke | `rv64ui-p-*` 中少量基础用例 |
| ISA regression | `make regress` |
| SDK smoke | baremetal `cpuinfo`、`demo_nice` 等 |
| Cache/MMU | dcache、low_power、Linux boot 或页表相关用例 |
| FPGA | `make bit`、板级下载、串口/JTAG 验证 |
| 综合 | `make dc`、timing/area/power 结果 |

## 常见问题

| 问题 | 可能原因 |
| --- | --- |
| `make install` 报找不到 GCC | 没有安装 `riscv64-unknown-elf-gcc` 或 PATH 未配置 |
| 仿真找不到 RTL | 没有先生成 `vsim/run` 或 filelist 路径不对 |
| SDK case 找不到 | `TESTNAME` 与 `nuclei-sdk/application` 下目录名不匹配 |
| FPGA 生成失败 | `BOARD_NAME` 不在支持列表，或 Vivado/板级脚本缺失 |
| DDR 不工作 | DDR 宏、板卡宏、时钟复位、校准完成信号未满足 |
| 综合 RAM 报错 | `SYN_WITH_SRAM`、`TECH_NUCLEI_DUMMY_RAM`、`memgen` 路径不匹配 |
