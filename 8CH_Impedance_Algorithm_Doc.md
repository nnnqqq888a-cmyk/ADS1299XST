# 小神探 (XiaoShenTan) 8通道全阻抗检测技术文档

本文档基于固件 V1.0.3，详细解析 `TEST_IMP_ALL` 指令下的 8 通道全阻抗并行测量逻辑。该模式是系统评估电极佩戴质量的核心功能。

---

## 1. 物理原理：AC 激励法 (24nA 模式)

系统采用 **AC Lead-Off** 模式，通过向 8 个通道同时注入交流恒流源来测量电压波动。
- **激励电流 ($I_{rms}$)**：24 nA
- **峰峰值电流 ($I_{pp}$)**：$2 \times 24 nA = 48 nA$
- **激励频率**：$f_{DR}/4$ (采样率为 250Hz 时，频率为 62.5Hz)
- **测量原理**：$R_{impedance} = \frac{V_{pp} \text{(测量峰峰值电压)}}{I_{pp} \text{(注入峰峰值电流)}}$

---

## 2. ADS1299 硬件寄存器详细配置

在执行 `TEST_IMP_ALL` 指令时，系统会强制按照以下参数重置 ADS1299。

### 2.1 核心配置表
| 寄存器地址 | 寄存器名称 | 设定值 | 代码中体现的详细功能 |
| :--- | :--- | :--- | :--- |
| **0x01** | **CONFIG1** | `0x96` | 采样率固定为 **250 SPS**，禁用时钟输出。 |
| **0x02** | **CONFIG2** | `0xC0` | 内部测试信号生成使能。 |
| **0x03** | **CONFIG3** | `0xE6` | 内部参考缓冲使能，**VREF = 4.5V**，偏置电路使能。 |
| **0x04** | **LOFF** | `0x05` | **关键**：设置激励电流为 **24nA**，开启 **AC 模式**。 |
| **0x05-0x0C**| **CHnSET** | `0x60` | **全部 8 通道开启**，增益设为 **24 倍**，正常输入。 |
| **0x0F** | **LOFF_SENSP**| `0xFF` | **全部 8 通道**开启正极导联脱落检测。 |
| **0x15** | **MISC1** | `0x20` | 将 SRB1 连接至所有通道负极作为公共参考点。 |
| **0x17** | **CONFIG4** | `0x02` | 开启 `PD_LOFF_COMP` 导联脱落硬件比较器。 |

### 2.2 寄存器初始化代码 (`commands_impl.c`)
```c
// 选自 cmd_test_imp_all_handler
ADS1299_Write_Reg(0x01, 0x96); // 250 SPS
ADS1299_Write_Reg(0x04, 0x05); // LOFF: 24nA 电流, AC 模式
for(int i=1; i<=8; i++) {
    ADS1299_Write_Reg(0x04 + i, 0x60); // 8个通道全部开启, 24倍增益
}
ADS1299_Write_Reg(0x0F, 0xFF); // LOFF_SENSP: 8路正极全开
ADS1299_Write_Reg(0x17, 0x02); // 开启比较器
```

---

## 3. 核心计算算法与逻辑

### 3.1 极值窗口统计 (Vpp)
在 `app_run_loop` 中，系统每 0.5 秒（125 个采样点）为一个窗口进行一次计算：

```c
// 1. 实时更新每个通道的 Max 和 Min
if (voltage > imp_all_max[i]) imp_all_max[i] = voltage;
if (voltage < imp_all_min[i]) imp_all_min[i] = voltage;

// 2. 窗口结束时计算 Vpp
float vpp = imp_all_max[i] - imp_all_min[i]; 
```

### 3.2 阻抗转换与特殊缩放逻辑
代码中使用了 24nA 的激励电流，并对最终结果进行了特定的非线性缩放处理：

```c
// 1. 基础物理转换 (单位: Ohm)
// I_pp = 48nA
float impedance_ohm = (vpp * 1e-6f) / 48.0e-9f;

// 2. 转换为 kOhm 并应用缩放逻辑
float imp_kohm = impedance_ohm / 1000.0f;

// 【重要算法】：低阻抗区间灵敏度调整
// 如果计算出的阻抗小于 100 kOhm，则额外除以 10
if (imp_kohm < 100.0f) {
    imp_kohm = imp_kohm / 10.0f;
}
```

### 3.3 硬件脱落否决逻辑 (Hardware Override)
系统同时读取 ADS1299 的 `LOFF_STATP` 状态字。如果硬件比较器判定导联完全脱落，则直接强行输出极大值：

```c
// 如果硬件状态位指示脱落
if (imp_lead_off_flag[i]) {
    imp_kohm = 9999.0f; // 强制拉满显示为 9999 kOhm
}
```

---

## 4. 数据输出格式

计算结果通过 `TYPE_IMP (0x03)` 二进制包实时上报上位机。
- **频率**：2 Hz (每 0.5 秒一包)
- **数据结构**：16 字节 Payload，包含 8 个通道的 `uint16_t` 阻抗值（单位 kOhm）。

---
*文档生成日期：2026-07-16*
*适用版本：T1.0.3 (TEST_IMP_ALL 专用)*
