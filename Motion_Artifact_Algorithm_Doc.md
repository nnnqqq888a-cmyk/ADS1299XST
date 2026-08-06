# 小神探 (XiaoShenTan) 运动伪迹评级算法技术文档

本文档详细介绍了“小神探”高精度脑电信号采集设备中，基于 IMU（六轴姿态传感器）数据的运动伪迹分级算法逻辑。

---

## 1. 代码出处与核心定义

该算法逻辑主要实现在以下文件中：
- **源代码文件**：`Src/commands_impl.c`
- **头文件参考**：`Inc/commands_impl.h`

### 1.1 运动状态等级定义 (motion_state_t)
系统通过枚举类型定义了 5 个运动等级，用于量化运动对脑电信号的影响：

```c
// commands_impl.c L18-24
typedef enum {
    MOTION_STABLE   = 0,  // 安静/无伪迹
    MOTION_MICRO    = 1,  // 微动 (通常不影响EEG)
    MOTION_ACTIVE   = 2,  // 明显活动 (可能产生轻微基线漂移)
    MOTION_ARTIFACT = 3,  // 运动伪迹 (建议剔除该段EEG)
    MOTION_SEVERE   = 4   // 剧烈运动/磕碰 (数据不可用)
} motion_state_t;
```

---

## 2. 原始运动能量得分计算 (Raw Score)

原始得分 `motion_score` (0-100) 是基于加速度计和陀螺仪的实时数据融合计算得出的。

### 2.1 瞬时能量融合公式
系统计算加速度的瞬时突变（Jerk）和陀螺仪的角速度模值，并进行加权融合：

```c
// 1. 计算加速度突变 (Jerk) - 曼哈顿距离差
float acc_diff = fabsf(acc[0] - last_acc[0]) + 
                 fabsf(acc[1] - last_acc[1]) + 
                 fabsf(acc[2] - last_acc[2]);
if (acc_diff > 0.5f) acc_diff = 0.5f; // 钳制极端尖峰

// 2. 计算陀螺仪模值 (Angular Velocity Magnitude)
float gyro_mag = sqrtf(gyro[0]*gyro[0] + gyro[1]*gyro[1] + gyro[2]*gyro[2]);
if (gyro_mag > 500.0f) gyro_mag = 500.0f; // 钳制极端旋转

// 3. 瞬时能量融合
float energy_now = (50.0f * acc_diff) + (0.02f * gyro_mag);
```

### 2.2 能量平滑与峰值保持
为了防止信号波动过快，算法维护了一个平均值和衰减峰值：
- **平均运动强度 (`avg_motion`)**：使用 0.95 的系数进行 EMA 平滑。
- **峰值能量 (`peak_energy`)**：记录最大值，并以 0.95 的速度缓慢衰减。

### 2.3 归一化得分 (Normalization)
```c
float final_energy = (avg_motion > peak_energy) ? avg_motion : peak_energy;
float motion_score = final_energy * 5.0f; // 映射到 0-100 范围
```

---

## 3. 状态机与动态过滤算法 (Motion_State_Update)

这是算法的核心，旨在消除背景噪声并提取真实的运动突变。

### 3.1 核心算法步骤
1.  **死区抑制**：过滤低于 `DEAD_BAND` (5.0f) 的微小噪声。
2.  **动态基线跟踪**：使用 EMA (`0.01` 增益) 缓慢跟踪环境背景运动。
3.  **突变提取**：计算 `adjusted_score = raw_score - baseline`，只关注相对于背景的突变部分。

### 3.2 源代码实现
```c
static motion_state_t Motion_State_Update(float raw_score) 
{
    static motion_state_machine_t sm = {MOTION_STABLE, 0};
    static float baseline = 0.0f;
    float adjusted_score = 0.0f;

    // 1.1 死区抑制
    if (raw_score < 5.0f) raw_score = 0.0f;

    // 1.2 动态基线跟踪 (EMA 滤波)
    baseline = 0.99f * baseline + 0.01f * raw_score;

    // 1.3 提取真实的动态突变
    adjusted_score = raw_score - baseline;
    if (adjusted_score < 0.0f) adjusted_score = 0.0f;

    // 2. 阈值映射逻辑
    motion_state_t target_state;
    if (adjusted_score > 60.0f)      target_state = MOTION_SEVERE;
    else if (adjusted_score > 35.0f) target_state = MOTION_ARTIFACT;
    else if (adjusted_score > 15.0f) target_state = MOTION_ACTIVE;
    else if (adjusted_score > 5.0f)  target_state = MOTION_MICRO;
    else                             target_state = MOTION_STABLE;

    sm.current_state = target_state;
    return sm.current_state;
}
```

---

## 4. 系统反馈机制

### 4.1 语音报警触发
当系统检测到最高等级的运动伪迹 (`MOTION_SEVERE`) 且 **连续维持 2 秒** 时，会触发语音播报“请保持安静”。
- **语音 ID**：11 (`ARTIFACT_HIGH`)
- **防抖逻辑**：触发后 10 秒内不再重复播报。

### 4.2 上位机数据上报
最终计算出的 `final_state` 会被封装在 `TYPE_AUX (0x05)` 数据包中，以 1Hz 的频率通过 USB 上报给上位机 GUI 实时展示。

---
*文档生成日期：2026-07-16*
*系统版本：T1.0.3*
