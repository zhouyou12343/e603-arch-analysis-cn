# E603 存储与总线子系统

## 总览

E603 的存储系统可以分成 Core 内部和 SoC 外围两部分。Core 内部负责 ICache、DCache、TLB、PMP、MMU 和 BIU；SoC 外围负责 IRAM/DRAM、MROM、QSPI、外设、DDR/AXI2SRAM 和总线互连。

```mermaid
flowchart TB
    subgraph Core["Core 内部"]
        IFU["IFU"] --> IC["ICache / ILM"]
        LSU["LSU"] --> DC["DCache / DLM"]
        IFU --> MMU["MMU / ITLB"]
        LSU --> MMU
        IFU --> PMP["PMP"]
        LSU --> PMP
        IC --> BIU["nc_biu / lbiu"]
        DC --> BIU
    end

    subgraph SoC["SoC 外围"]
        BUS["e603_subsys_bus_fab"]
        IRAM["IRAM"]
        DRAM["DRAM"]
        MROM["MROM"]
        PERIP["Peripherals"]
        DDR["DDR3/DDR4 或 AXI2SRAM"]
    end

    BIU --> BUS
    BUS --> IRAM
    BUS --> DRAM
    BUS --> MROM
    BUS --> PERIP
    BUS --> DDR
```

## Cache 和 TLB 宏观结构

仓库 README 写明 E603 配置为 32KB ICache 和 32KB DCache。RTL 端口也能对应出这个组织方式:

| 结构 | RTL 端口特征 | 推断 |
| --- | --- | --- |
| ICache tag | `icache_tag0/1_addr[7:0]`、`din[21:0]` | 2 路 tag，每路 256 项 |
| ICache data | `icache_data0/1_addr[10:0]`、`din[63:0]` | 2 路 data，每路 2048 x 64 bit，共 32KB |
| DCache tag | `dcache_w0/1_tram_addr[7:0]`、`din[20:0]` | 2 路 tag，每路 256 项 |
| DCache data | `dcache_dram_b0-b7_addr[9:0]`、`din[31:0]` | 8 个 32-bit data bank，共 32KB |
| TLB tag | `tlb_tram_way0/1_addr[6:0]`、`din[39:0]` | 2 路 TLB tag，每路 128 项 |
| TLB data | `tlb_dram_way0/1_addr[6:0]`、`din[24:0]` 或 SoC SRAM 中 27 bit | 2 路 TLB data，每路 128 项 |

`e603_subsys_srams` 会把这些逻辑端口落到具体 RAM wrapper，例如 `e603_icache_data_ram`、`e603_icache_tag_ram`、`e603_data_ram`、`e603_dtag_ram`、`e603_tlb_tag_ram`、`e603_tlb_data_ram`。

## ICache/IFU 路径

IFU 的职责包括:

- 按 PC 访问 ICache 或 ILM。
- 处理 ICache miss 和外部取指返回。
- 结合 BPU、BTB、BHT、RAS 做预测。
- 处理取指侧异常: misalign、bus error、PMP error、page error。
- 响应 FENCE.I 和异常/中断/Debug flush。

ICache 由 CSR 控制:

| CSR 信号 | 作用 |
| --- | --- |
| `csr_icache_enable` | 控制 ICache 是否参与 |
| `csr_ilm_enable` | 控制 ILM |
| `csr_bpu_enable` | 控制分支预测 |
| `csr_rvcompm_enable` | 控制压缩指令相关路径 |
| `csr_icache_ecc_enable` | 控制 ICache ECC |
| `csr_icache_rwtecc/rwdecc` | ECC 测试或读写控制 |

## DCache/LSU 路径

LSU 接收来自 EXU/AGU 的访存请求，负责:

- DCache 命中访问。
- DCache miss 后向 BIU 发起外部访问。
- DLM 访问。
- 原子/排他访问相关处理。
- 非缓存区和设备区访问。
- DTLB 查询和页异常处理。
- PMP 权限检查。
- Load 结果前递和最终写回。

DCache 由 CSR 控制:

| CSR 信号 | 作用 |
| --- | --- |
| `csr_dcache_enable` | DCache 使能 |
| `csr_dlm_enable` | DLM 使能 |
| `csr_dcache_ecc_enable` | DCache ECC 使能 |
| `csr_dcache_ecc_excp_enable` | ECC 错误是否触发异常 |
| `csr_dcache_rwtecc/rwdecc` | Tag/Data ECC 测试或读写控制 |

## MMU、TLB 与 PMP

MMU 连接 IFU 和 LSU 两侧访问。关键输入来自 CSR:

- `satp_mode/asid/ppn` 控制页表根和地址空间。
- `mstatus_mprv/mpp/mxr/sum` 控制有效权限和页属性解释。
- `SFENCE.VMA` 触发 TLB 刷新。

PMP 通过 `pmpaddr_r`、`pmpcfg_bit_r/w/x/a/l` 对取指和访存提供物理地址保护。PMP 与 MMU 是两类检查: MMU 处理虚拟地址转换和页权限，PMP 处理物理地址访问权限。

## ICB/FICB、AXI、APB、AHB-Lite

仓库内部总线大量使用 ICB/FICB。可以粗略理解为:

| 总线 | 使用位置 | 说明 |
| --- | --- | --- |
| ICB | Core/SoC 内部点对点或低复杂互连 | 命令/响应握手，字段包含地址、读写、mask、size、burst 等 |
| FICB | 更宽或带更多属性的 ICB 变体 | SoC bus fabric 和转换器中大量出现 |
| AXI4 | DDR、外部存储、部分 DMA/以太网路径 | `mem_ar*`、`mem_aw*`、`mem_w*`、`mem_r*`、`mem_b*` |
| APB | 外设配置桥接，例如以太网配置侧 | 低速寄存器访问 |
| AHB-Lite | 通用桥接模块支持 | `e603_gnrl_ficb2ahbl`、`e603_gnrl_ahbl2ficb` 等 |

通用转换器集中在 `design/core/e603_core_wrapper.v` 后段，例如:

- `e603_gnrl_ficb2axi`
- `e603_gnrl_axi2ficb`
- `e603_gnrl_ficb2apb`
- `e603_gnrl_apb2ficb`
- `e603_gnrl_ficb2ahbl`
- `e603_gnrl_ahbl2ficb`
- `e603_gnrl_icb_arbt`
- `e603_gnrl_icb_splt`

SoC 侧还有专门的 `e603_subsys_axi1to2/1to3/1to5`、`e603_subsys_axi_splt`、`e603_subsys_axi2axi_async`、`e603_subsys_axi2sram` 等模块。

## SoC 地址访问路径

典型路径如下:

### ICache miss 或非缓存取指

```text
IFU -> ICache miss -> nc_biu/lbiu -> e603_subsys_bus_fab -> DDR/IRAM/QSPI/MROM
```

### Load/Store miss

```text
EXU/AGU -> e603_exu2lsu -> LSU -> DCache miss -> BIU -> Bus Fabric -> DDR/SRAM/外设
```

### 外设 MMIO

```text
LSU -> 非缓存/设备区判断 -> BIU -> Bus Fabric -> e603_subsys_perips -> UART/QSPI/SDIO/UDMA/Misc
```

### DMA/UDMA 主访问

```text
UDMA -> udma_r/w_icb -> Bus Fabric -> DDR/SRAM/外设目标
```

DMA 是 SoC 侧主设备之一，不经过 CPU 流水线提交路径，但会和 CPU 共享总线和内存，因此软件需要考虑缓存一致性或使用非缓存区。

## 片上存储

SoC 侧本地存储主要包括:

| 模块 | 说明 |
| --- | --- |
| `e603_mrom`、`e603_mrom_top` | Boot ROM 或固定只读内容 |
| `e603_subsys_ram` | 子系统 SRAM，总线可访问 |
| `e603_subsys_srams` | Core 内 Cache/TLB/BHT/BTB 等 RAM 实例 |
| `e603_icb_ram_top`、`e603_sram_top` | ICB 到 SRAM 的封装 |
| `e603_subsys_iram_icb2to1_bus` | IRAM 多源到单 SRAM 通路 |
| `e603_subsys_dram_icb2to1_bus` | DRAM 多源到单 SRAM 通路 |
| `e603_subsys_dlm_icb2sram` | DLM ICB 到 SRAM |

## DDR 与仿真内存

`e603_subsys_main` 根据宏选择外部 DDR 或仿真 SRAM:

| 条件 | 实例 |
| --- | --- |
| 未定义 `DDR_CONTROLLER` | `e603_subsys_axi2sram`，用于无 DDR 控制器的仿真或简化环境 |
| 定义 `DDR3_CONTROLLER` | `e603_ddr3_wrapper` |
| 定义 `DDR4_CONTROLLER` 且板卡宏匹配 | `e603_vcu118_ddr4_wrapper`、`e603_vu440_s2c_ddr4_wrapper` 或 `e603_ku060_ddr4_wrapper` |

FPGA 工程会在生成目录的 `global.v` 中注入这些宏。

## 存储系统调试建议

| 现象 | 优先检查 |
| --- | --- |
| 取指跑飞 | IFU flush PC、ICache enable、reset vector、MROM/QSPI/DDR 地址映射 |
| Load/Store 异常 | LSU exception、DTLB response、PMP 配置、设备区属性 |
| Linux 页表异常 | `satp`、`mstatus.MXR/SUM/MPRV`、SFENCE.VMA、TLB fill |
| Cache 数据不一致 | DCache enable、DMA 是否绕过 Cache、软件是否 flush/invalidate |
| ECC 异常 | `csr_*_ecc_enable` 和 `*_ecc_excp_enable` |
| DDR 不响应 | `DDR_CONTROLLER` 宏、board 宏、`init_calib_complete`、AXI ready/valid |

## 阅读锚点

| 目标 | 建议文件/信号 |
| --- | --- |
| ICache RAM | `icache_tag0/1_*`、`icache_data0/1_*` |
| DCache RAM | `dcache_w0/1_tram_*`、`dcache_dram_b0-b7_*` |
| TLB RAM | `tlb_tram_way0/1_*`、`tlb_dram_way0/1_*` |
| MMU CSR 输入 | `exu_mmu_csr_satp_*`、`exu_mmu_csr_mstatus_*` |
| Bus Fabric | `design/soc/e603_subsys_bus_fab.v` |
| 外设通路 | `design/soc/e603_subsys_perips.v` |
| DDR Wrapper | `design/soc/e603_ddr3_top.v`、`design/soc/e603_ddr4_top.v` |
