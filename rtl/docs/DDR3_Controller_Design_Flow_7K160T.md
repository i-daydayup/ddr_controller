# XC7K160T DDR3 控制器设计流程

> 基于 AMD 7 Series FPGAs Memory Interface Solutions (UG586 v4.2)  
> 时钟资源参考 7 Series FPGAs Clocking Resources (UG472 v1.14)

---

## 目录

1. [设计流程概览](#1-设计流程概览)
2. [阶段1: Vivado项目创建与MIG IP生成](#阶段1-vivado项目创建与mig-ip生成)
3. [阶段2: 架构设计](#阶段2-架构设计)
4. [阶段3: 时钟资源规划](#阶段3-时钟资源规划)
5. [阶段4: 用户接口设计](#阶段4-用户接口设计)
6. [阶段5: 7K160T引脚与时钟约束](#阶段5-7k160t引脚与时钟约束)
7. [阶段6: 仿真验证](#阶段6-仿真验证)
8. [阶段7: 硬件调试](#阶段7-硬件调试)
9. [参考文档](#参考文档)

---

## 1. 设计流程概览

```
┌─────────────────────────────────────────────────────────────────────┐
│  阶段1: 项目创建与IP生成 (Vivado MIG工具)                           │
│  阶段2: 架构理解与模块设计                                          │
│  阶段3: 时钟资源规划 (CMT/MMCM/PLL/BUFG)                            │
│  阶段4: 用户接口设计与集成                                          │
│  阶段5: 引脚约束与时钟约束                                          │
│  阶段6: 仿真验证                                                    │
│  阶段7: 硬件调试                                                    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 阶段1: Vivado项目创建与MIG IP生成

### 1.1 创建Vivado项目

| 步骤 | 操作 |
|------|------|
| 1 | 打开Vivado → Create New Project |
| 2 | Project Type选择 **RTL Project** |
| 3 | 选择器件: **Kintex-7 → xc7k160t** → 选择具体封装(如FFG676) |

### 1.2 生成MIG IP核

```
IP Catalog → Memories & Storage Elements → Memory Interface Generators → MIG 7 Series
```

### 1.3 MIG配置步骤

| 配置页面 | 7K160T特定设置 |
|----------|----------------|
| **Component Name** | 输入设计名称(如`ddr3_controller`) |
| **Pin Compatible FPGAs** | 可选择同封装兼容器件 |
| **Memory Selection** | 选择 **DDR3 SDRAM** |
| **Controller Options** | 根据需求设置数据位宽(8/16/32/64位)、频率等 |
| **Memory Options** | 选择DDR3芯片型号或自定义参数 |
| **FPGA Options** | 系统时钟类型: Single Ended / Differential |
| **Pin Selection** | 使用MIG自动分配或导入自定义XDC |

---

## 阶段2: 架构设计

### 2.1 核心架构模块

```
┌─────────────────────────────────────────────────────────────────────┐
│                        FPGA (XC7K160T)                              │
│  ┌──────────────┐    ┌─────────────┐    ┌──────────────────┐       │
│  │  User FPGA   │◄──►│ User Interface│◄──►│ Memory Controller │     │
│  │    Logic     │    │    (UI)       │    │      (MC)         │     │
│  └──────────────┘    └─────────────┘    └─────────┬─────────┘       │
│                                                   │                  │
│                         ┌─────────────────────────┘                  │
│                         ▼                                            │
│                    ┌─────────────┐    ┌──────────────────┐          │
│                    │  PHY Layer  │◄──►│   DDR3 SDRAM     │          │
│                    │             │    │   (外部存储器)    │          │
│                    └─────────────┘    └──────────────────┘          │
│                          │                                          │
│                    ┌─────────────┐                                  │
│                    │ IDELAYCTRL  │                                  │
│                    └─────────────┘                                  │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 关键时钟架构

| 时钟类型 | 说明 | 7K160T要求 |
|----------|------|------------|
| **System Clock** | 输入参考时钟 | 必须与存储器接口同一列 |
| **Reference Clock** | IDELAYCTRL参考时钟 | 200/300/400 MHz |
| **Memory Clock** | DDR3接口时钟 | 根据DDR3速率决定 |
| **User Clock** | UI时钟 = Memory Clock/4 | 控制器与用户接口时钟 |

---

## 阶段3: 时钟资源规划

基于 **UG472** 的时钟资源设计指南。

### 3.1 7K160T时钟资源概览

```
┌─────────────────────────────────────────────────────────────────┐
│                     XC7K160T 时钟架构                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐     │
│  │   CMT #0    │◄────►│   CMT #1    │◄────►│   CMT #2    │     │
│  │ MMCM + PLL  │      │ MMCM + PLL  │      │ MMCM + PLL  │     │
│  └──────┬──────┘      └──────┬──────┘      └──────┬──────┘     │
│         │                    │                    │             │
│         └────────────────────┼────────────────────┘             │
│                              ▼                                  │
│                    ┌─────────────────┐                         │
│                    │  16 BUFG (Top)  │                         │
│                    │  16 BUFG (Bot)  │                         │
│                    └─────────────────┘                         │
│                              │                                  │
│         ┌────────────────────┼────────────────────┐             │
│         ▼                    ▼                    ▼             │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐     │
│  │  HROW/BUFH  │      │  HROW/BUFH  │      │  HROW/BUFH  │     │
│  │ (12 per CR) │      │ (12 per CR) │      │ (12 per CR) │     │
│  └─────────────┘      └─────────────┘      └─────────────┘     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 CMT (Clock Management Tile) 结构

每个CMT包含 **1个MMCM + 1个PLL**：

| 特性 | MMCM | PLL |
|------|------|-----|
| **主要功能** | 频率合成、抖动滤波、时钟去偏 | 频率合成、抖动滤波 |
| **输出数量** | 8路 (CLKOUT0-6, CLKOUT0B-3B) | 6路 (CLKOUT0-5) |
| **分数分频** | 支持 (CLKOUT0_DIVIDE_F) | 不支持 |
| **小数倍频** | 支持 (CLKFBOUT_MULT_F) | 不支持 |
| **精细相移** | 支持动态/静态相移 | 不支持 |
| **HPC连接** | CLKOUT0-3可连接HPC | 不支持 |

### 3.3 DDR3时钟方案设计

#### 推荐时钟架构

```
                    ┌──────────────────────────────────────┐
                    │           DDR3 时钟方案               │
                    └──────────────────────────────────────┘
                                    │
    ┌───────────────────────────────┼───────────────────────────────┐
    │                               │                               │
    ▼                               ▼                               ▼
┌──────────┐                 ┌──────────┐                 ┌──────────┐
│ System   │                 │ IDELAY   │                 │ Memory   │
│ Clock    │                 │ Ref Clk  │                 │ Clk      │
│ Input    │                 │          │                 │          │
│(单端/差分)│                │(200/300/ │                 │(DDR3速率)│
│          │                 │ 400MHz)  │                 │          │
└────┬─────┘                 └────┬─────┘                 └────┬─────┘
     │                            │                            │
     ▼                            ▼                            ▼
┌──────────┐                 ┌──────────┐                 ┌──────────┐
│  MMCM    │                 │  MMCM    │                 │  MMCM    │
│  (CMT)   │                 │  (CMT)   │                 │  (CMT)   │
│          │                 │          │                 │          │
│ 生成:    │                 │ 生成:    │                 │ 生成:    │
│ • ui_clk │                 │ • ref_clk│                 │ • ddr_ck │
│ • sys_clk│                 │          │                 │          │
└──────────┘                 └──────────┘                 └──────────┘
```

#### 时钟路径要求

| 时钟信号 | 来源 | 目的地 | 约束 |
|----------|------|--------|------|
| **sys_clk** | CCIO (Clock-Capable I/O) | MMCM/PLL | 必须与DDR3接口同一列 |
| **ref_clk** | CCIO或BUFG | IDELAYCTRL | 200/300/400 MHz |
| **ui_clk** | MMCM CLKOUT0 | 用户逻辑 | Memory Clock/4 |
| **ddr_ck** | MMCM → BUFIO/BUFR | DDR3接口 | 差分输出 |

### 3.4 7K160T特定时钟约束

#### Bank与CMT位置关系

```
XC7K160T (FFG676封装示例):

        ┌─────────────┐
        │    Bank     │
        │     0       │─── CMT Column 0
        ├─────────────┤      (CMT #0-2)
        │    Bank     │
        │     1       │
        ├─────────────┤
        │    Bank     │
        │     2       │─── CMT Column 1
        ├─────────────┤      (CMT #3-5)
        │    ...      │
        └─────────────┘

重要规则:
• 单个DDR3接口最多跨3个垂直Bank
• MMCM/PLL必须位于存储器接口的同一时钟区域
• 7K160T的CMT分布在I/O列旁边
```

#### BUFG使用限制

| 限制项 | 说明 |
|--------|------|
| **总数** | 32个BUFG (上半部16个 + 下半部16个) |
| **半区限制** | 上半部CMT只能驱动上半部BUFG |
| **时钟区域限制** | 每个时钟区域最多支持12个全局时钟 |
| **级联** | 相邻BUFG可在同16个组内级联 |

---

## 阶段4: 用户接口设计

### 4.1 User Interface (UI) 信号

| 信号名 | 方向 | 说明 |
|--------|------|------|
| `app_addr[27:0]` | I | 请求地址 |
| `app_cmd[2:0]` | I | 命令 (读/写) |
| `app_en` | I | 命令使能 |
| `app_rdy` | O | UI就绪指示 |
| `app_wdf_data[511:0]` | I | 写数据 (64位×8突发) |
| `app_wdf_wren` | I | 写数据使能 |
| `app_wdf_rdy` | O | 写FIFO就绪 |
| `app_rd_data[511:0]` | O | 读数据 |
| `app_rd_data_valid` | O | 读数据有效 |
| `app_ref_req/ack` | I/O | 刷新请求/确认 |
| `app_zq_req/ack` | I/O | ZQ校准请求/确认 |

### 4.2 接口时序示例

```verilog
// 写操作示例
always @(posedge ui_clk) begin
    if (app_rdy) begin
        app_addr   <= write_address;
        app_cmd    <= 3'b000;  // 写命令
        app_en     <= 1'b1;
    end
    
    if (app_wdf_rdy) begin
        app_wdf_data <= write_data;
        app_wdf_wren <= 1'b1;
        app_wdf_end  <= 1'b1;  // 突发结束
    end
end
```

---

## 阶段5: 7K160T引脚与时钟约束

### 5.1 Bank选择规则

| 规则 | 说明 |
|------|------|
| **Bank数量** | 单个接口最多使用3个垂直相邻Bank |
| **地址/控制** | 必须位于中间Bank，且所有地址/控制必须在同一Bank |
| **数据组** | 每个Bank有4个DQS字节组，每组含1个DQS对+10个IO |
| **系统时钟** | 建议与地址/控制同Bank，必须在同一列 |

### 5.2 时钟约束详解

#### XDC时钟约束

```tcl
# =============================================================================
# 1. 输入时钟约束
# =============================================================================

# 系统时钟 (差分)
create_clock -period 5.000 -name sys_clk [get_ports sys_clk_p]
set_property DIFF_TERM TRUE [get_ports sys_clk_p]
set_property DIFF_TERM TRUE [get_ports sys_clk_n]

# 参考时钟 (用于IDELAYCTRL)
create_clock -period 3.333 -name ref_clk [get_ports clk_ref_p]  ;# 300MHz

# =============================================================================
# 2. 生成时钟约束
# =============================================================================

# MMCM生成的时钟 (MIG会自动处理，以下供参考)
# ui_clk = Memory Clock / 4
create_generated_clock -name ui_clk \
    -source [get_pins mmcme2_adv_inst/CLKIN1] \
    -multiply_by 1 -divide_by 4 \
    [get_pins mmcme2_adv_inst/CLKOUT0]

# =============================================================================
# 3. 时钟组设置 (异步时钟域)
# =============================================================================
set_clock_groups -asynchronous \
    -group [get_clocks sys_clk] \
    -group [get_clocks ref_clk] \
    -group [get_clocks ui_clk]

# =============================================================================
# 4. 假路径设置
# =============================================================================
set_false_path -from [get_cells rst_sync*] -to [get_pins rst_reg*/PRE]
set_false_path -from [get_cells -hier -filter {name =~ */rst_async*}]

# =============================================================================
# 5. I/O标准约束
# =============================================================================
set_property IOSTANDARD SSTL15 [get_ports ddr3_addr*]
set_property IOSTANDARD SSTL15 [get_ports ddr3_ba*]
set_property IOSTANDARD SSTL15 [get_ports ddr3_ras_n]
set_property IOSTANDARD SSTL15 [get_ports ddr3_cas_n]
set_property IOSTANDARD SSTL15 [get_ports ddr3_we_n]
set_property IOSTANDARD SSTL15 [get_ports ddr3_cs_n]
set_property IOSTANDARD SSTL15 [get_ports ddr3_cke]
set_property IOSTANDARD SSTL15 [get_ports ddr3_odt]
set_property IOSTANDARD SSTL15 [get_ports ddr3_dm*]
set_property IOSTANDARD SSTL15 [get_ports ddr3_dq*]
set_property IOSTANDARD DIFF_SSTL15 [get_ports ddr3_dqs*]
set_property IOSTANDARD DIFF_SSTL15 [get_ports ddr3_ck*]

# DDR3复位 (1.5V或1.35V根据DDR3类型)
set_property IOSTANDARD SSTL15 [get_ports ddr3_reset_n]

# =============================================================================
# 6. 输入延迟约束 (根据PCB走线调整)
# =============================================================================
# 数据输入延迟 (读路径)
set_input_delay -clock ddr3_ck -max 0.500 [get_ports ddr3_dq*]
set_input_delay -clock ddr3_ck -min -0.500 [get_ports ddr3_dq*]

# 数据输出延迟 (写路径)
set_output_delay -clock ddr3_ck -max 0.300 [get_ports ddr3_dq*]
set_output_delay -clock ddr3_ck -min -0.300 [get_ports ddr3_dq*]
```

### 5.3 7K160T特定约束

| 约束项 | 要求 |
|--------|------|
| **PLL/MMCM位置** | 必须位于提供存储器时钟的Bank内 |
| **IDELAYCTRL** | 每个使用IDELAY的Bank区域需要1个 |
| **DCI级联** | HP Bank使用VRN/VRP引脚作为阻抗参考 |
| **引脚交换** | 字节组内可自由交换，DQS必须在专用DQS对 |
| **BUFG使用** | 上半部CMT只能连接上半部BUFG (共32个，分上下各16) |

---

## 阶段6: 仿真验证

### 6.1 仿真文件结构

```
sim/
├── tb_ddr3_controller.sv    # 顶层测试平台
├── sim.do                    # ModelSim/Questa脚本
└── wave.do                   # 波形配置文件
```

### 6.2 关键测试场景

| 测试项 | 说明 |
|--------|------|
| 初始化序列 | 检查DDR3初始化时序 |
| 写/读操作 | 验证数据正确性 |
| 突发传输 | 测试连续读写 |
| 刷新操作 | 验证自动刷新功能 |
| 边界条件 | 地址边界、满/空FIFO测试 |
| 时钟切换 | 验证MMCM锁定和时钟稳定 |

---

## 阶段7: 硬件调试

### 7.1 ILA调试信号

| 信号组 | 调试内容 |
|--------|----------|
| UI接口 | app_addr, app_cmd, app_en, app_rdy |
| 写数据 | app_wdf_data, app_wdf_wren, app_wdf_rdy |
| 读数据 | app_rd_data, app_rd_data_valid |
| PHY层 | init_calib_complete, pll_locked |
| 时钟 | ui_clk, mmcm_locked, clk_ref |

### 7.2 调试检查清单

- [ ] `init_calib_complete` 拉高 (初始化完成)
- [ ] `mmcm_locked` 保持稳定
- [ ] `pll_locked` 保持稳定
- [ ] 读回数据与写入数据一致
- [ ] 时序报告无违例 (WNS/TNS > 0)
- [ ] 时钟抖动在规格范围内

---

## 参考文档

| 文档 | 路径 | 说明 |
|------|------|------|
| UG586 | `rtl/ref/ug586_7Series_MIS_20241113_V4.2.pdf` | MIS核心用户指南 |
| UG483 | `rtl/ref/ug483_7Series_PCB_20190521_V1.14.pdf` | PCB设计指南 |
| UG472 | `rtl/ref/ug472_7Series_Clocking_20180730_V1.14.pdf` | 时钟资源用户指南 |

---

## 附录A: UG586关键章节索引

| 章节 | 页码 | 内容 |
|------|------|------|
| Chapter 1: DDR3/DDR2 SDRAM | 第4页 | DDR3控制器完整介绍 |
| Core Architecture | 第73页 | 核心架构详解 |
| User Interface | 第74-75页 | UI信号定义 |
| Interfacing to the Core | 第144页 | 接口设计指南 |
| Customizing the Core | 第160页 | 核心定制参数 |
| Design Guidelines | 第170页 | DDR3设计规则 |
| Debugging DDR3/DDR2 | 第203页 | 调试指南 |

---

## 附录B: UG472关键章节索引

| 章节 | 页码 | 内容 |
|------|------|------|
| Chapter 1: Clocking Overview | 第13页 | 时钟架构概览 |
| Chapter 2: Clock Routing Resources | 第35页 | 时钟布线资源 |
| Chapter 3: Clock Management Tile | 第65页 | CMT/MMCM/PLL详解 |
| Clock Buffers | 第36页 | BUFG/BUFH/BUFR/BUFIO |
| MMCM/PLL Usage | 第69页 | MMCM和PLL使用指南 |

---

## 附录C: 7K160T时钟资源速查

| 资源类型 | 数量 | 备注 |
|----------|------|------|
| CMT | 6个 | 每个含1个MMCM + 1个PLL |
| BUFG | 32个 | 上半部16个 + 下半部16个 |
| BUFH | 每CR 12个 | 每个时钟区域12个 |
| BUFR | 每Bank 4个 | 区域时钟缓冲 |
| BUFIO | 每Bank 4个 | I/O时钟缓冲 |
| CCIO | 每Bank 4对 | 时钟 capable I/O |

---

> **提示**: 7K160T属于中等规模的Kintex-7器件，支持高达800Mb/s的DDR3速率。设计时请确保参考Vivado生成的Example Design作为起点，并严格遵循时钟资源的上下半区限制。
