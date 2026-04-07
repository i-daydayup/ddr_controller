# XC7K160T DDR3 控制器设计流程

> 基于 AMD 7 Series FPGAs Memory Interface Solutions (UG586 v4.2)

---

## 目录

1. [设计流程概览](#1-设计流程概览)
2. [阶段1: Vivado项目创建与MIG IP生成](#阶段1-vivado项目创建与mig-ip生成)
3. [阶段2: 架构设计](#阶段2-架构设计)
4. [阶段3: 用户接口设计](#阶段3-用户接口设计)
5. [阶段4: 7K160T引脚与时钟约束](#阶段4-7k160t引脚与时钟约束)
6. [阶段5: 仿真验证](#阶段5-仿真验证)
7. [阶段6: 硬件调试](#阶段6-硬件调试)
8. [参考文档](#参考文档)

---

## 1. 设计流程概览

```
┌─────────────────────────────────────────────────────────────────────┐
│  阶段1: 项目创建与IP生成 (Vivado MIG工具)                           │
│  阶段2: 架构理解与模块设计                                          │
│  阶段3: 用户接口设计与集成                                          │
│  阶段4: 引脚约束与时钟规划                                          │
│  阶段5: 仿真验证                                                    │
│  阶段6: 硬件调试                                                    │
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

## 阶段3: 用户接口设计

### 3.1 User Interface (UI) 信号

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

### 3.2 接口时序示例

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

## 阶段4: 7K160T引脚与时钟约束

### 4.1 Bank选择规则

| 规则 | 说明 |
|------|------|
| **Bank数量** | 单个接口最多使用3个垂直相邻Bank |
| **地址/控制** | 必须位于中间Bank，且所有地址/控制必须在同一Bank |
| **数据组** | 每个Bank有4个DQS字节组，每组含1个DQS对+10个IO |
| **系统时钟** | 建议与地址/控制同Bank，必须在同一列 |

### 4.2 7K160T特定约束

| 约束项 | 要求 |
|--------|------|
| **PLL/MMCM位置** | 必须位于提供存储器时钟的Bank内 |
| **IDELAYCTRL** | 每个使用IDELAY的Bank区域需要1个 |
| **DCI级联** | HP Bank使用VRN/VRP引脚作为阻抗参考 |
| **引脚交换** | 字节组内可自由交换，DQS必须在专用DQS对 |

### 4.3 XDC约束示例

```tcl
# 时钟约束
create_clock -period 5.000 -name sys_clk [get_ports sys_clk_p]

# 时钟组
set_clock_groups -asynchronous -group [get_clocks clk_pll_i] \
    -group [get_clocks clk_ref_i]

# 假路径
set_false_path -from [get_cells rst_sync*] -to [get_pins rst_reg*/PRE]

# I/O标准
set_property IOSTANDARD SSTL15 [get_ports ddr3_*]
set_property IOSTANDARD DIFF_SSTL15 [get_ports ddr3_ck_*]
```

---

## 阶段5: 仿真验证

### 5.1 仿真文件结构

```
sim/
├── tb_ddr3_controller.sv    # 顶层测试平台
├── sim.do                    # ModelSim/Questa脚本
└── wave.do                   # 波形配置文件
```

### 5.2 关键测试场景

| 测试项 | 说明 |
|--------|------|
| 初始化序列 | 检查DDR3初始化时序 |
| 写/读操作 | 验证数据正确性 |
| 突发传输 | 测试连续读写 |
| 刷新操作 | 验证自动刷新功能 |
| 边界条件 | 地址边界、满/空FIFO测试 |

---

## 阶段6: 硬件调试

### 6.1 ILA调试信号

| 信号组 | 调试内容 |
|--------|----------|
| UI接口 | app_addr, app_cmd, app_en, app_rdy |
| 写数据 | app_wdf_data, app_wdf_wren, app_wdf_rdy |
| 读数据 | app_rd_data, app_rd_data_valid |
| PHY层 | init_calib_complete, pll_locked |

### 6.2 调试检查清单

- [ ] `init_calib_complete` 拉高 (初始化完成)
- [ ] `pll_locked` 保持稳定
- [ ] 读回数据与写入数据一致
- [ ] 时序报告无违例 (WNS/TNS)

---

## 参考文档

| 文档 | 路径 | 说明 |
|------|------|------|
| UG586 | `rtl/ref/ug586_7Series_MIS_20241113_V4.2.pdf` | MIS核心用户指南 |
| UG483 | `rtl/ref/ug483_7Series_PCB_20190521_V1.14.pdf` | PCB设计指南 |
| UG472 | - | 7 Series FPGAs Clocking Resources |

---

## 附录: UG586关键章节索引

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

> **提示**: 7K160T属于中等规模的Kintex-7器件，支持高达800Mb/s的DDR3速率。设计时请确保参考Vivado生成的Example Design作为起点。
