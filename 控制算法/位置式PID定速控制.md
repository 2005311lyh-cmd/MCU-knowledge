# 位置式 PID 定速控制

---

## 概述

基于 STM32 的位置式 PID 定速控制实现，采用**前后台架构**：
- **前台（主循环）**：低优先级的 HMI 任务（OLED 刷新、电位器采样、串口数据解析）
- **后台（定时器中断）**：高实时性的闭环控制（采样 → PID 计算 → PWM 输出）

![位置式PID系统框图](../images/PID/PID系统框图.png)

> 关联：[[PID控制#位置式 PID 与增量式 PID|位置式PID公式推导]] ← 了解位置式 PID 的数学原理

---

## 全局变量与参数定义

```c
float Target, Actual, Out;
float Kp = 0.45, Ki = 0.30, Kd = 0.15;
float Error0, Error1, ErrorInt;
```

| 变量 | 含义 |
|------|------|
| `Target` | 目标值（设定速度） |
| `Actual` | 实际值（编码器测得的速度） |
| `Out` | 输出值（计算出的 PWM 占空比） |
| `Kp, Ki, Kd` | PID 三参数（比例/积分/微分） |
| `Error0` | 当前误差 |
| `Error1` | 上一次误差 |
| `ErrorInt` | 历史误差累加（积分项） |

> 关联：[[PID控制#比例项（P）|P/ I/ D详解]] ← 各参数的作用与调节方法

---

## 主函数（初始化与交互循环）

### 外设初始化

```c
int main(void)
{
    OLED_Init();
    Motor_Init();
    Encoder_Init();
    Serial_Init();
    RP_Init();	
    Timer_Init();
    
    OLED_Printf(0, 0, OLED_8X16, "Speed Control");
    OLED_Update();
```

初始化显示屏、电机驱动（PWM）、编码器、串口、电位器（ADC）和定时器。

### 目标值获取与显示

```c
    while (1)
    {        
        Target = RP_GetValue(1) / 4095.0 * 300 - 150;

        OLED_Printf(0, 24, OLED_6X8, "Tar:%+04.0f  Kp=%03.2f", Target, Kp);
        OLED_Printf(0, 36, OLED_6X8, "Act:%+04.0f  Ki=%03.2f", Actual, Ki);
        OLED_Printf(0, 48, OLED_6X8, "Out:%+04.0f  Kd=%03.2f", Out, Kd);
                    
        OLED_Update();

        Serial_Printf("[plot,%f,%f]\r\n", Target, Actual);
```

- **目标值映射**：读取 12 位 ADC 电位器值（$0 \sim 4095$），线性映射到 $[-150, 150]$ 作为目标转速
- **波形打印**：通过串口发送 `[plot,目标值,实际值]`，配合上位机软件（如 Vofa+、匿名科创）实时绘制波形，方便 PID 参数整定

> 关联：[[../ADC/ADC概述|ADC概述]]、[[../通信协议/串口/串口通信简介|串口通信]]

### 串口在线调参

```c
        if (Serial_GetRxFlag() == 1)
        {
            char *Tag = strtok(Serial_RxPacket, ",");
            
            if (strcmp(Tag, "slider") == 0)
            {
                char *Name = strtok(NULL, ",");
                char *Value = strtok(NULL, ",");
                if (strcmp(Name, "Kp") == 0)
                    Kp = atof(Value);
                else if (strcmp(Name, "Ki") == 0)
                    Ki = atof(Value);
                else if (strcmp(Name, "Kd") == 0)
                    Kd = atof(Value);
            }
        }
    }
}
```

上位机发来数据格式 `slider,Kp,0.50`，解析后直接更新 PID 参数，**无需重新烧录**即可在线整定。

> 关联：[[../通信协议/串口/串口接收_状态机数据包|串口数据包解析]]

---

## 定时器中断（PID 核心控制回路）

```c
void TIM1_UP_IRQHandler(void)
{
    static uint16_t Count;    
    if (TIM_GetITStatus(TIM1, TIM_IT_Update) == SET)
    {
        Count ++;
        if (Count >= 40)
        {
            Count = 0;
```

### 控制周期分频

假设定时器溢出中断周期为 1ms，通过 `Count` 分频 40 次，PID 控制算法**每 40ms 执行一次**（控制频率 25Hz），符合电机控制工程实践——编码器测速需要一定的采样窗口。

> 关联：[[../定时器/TIM概述|TIM概述]]

### 状态更新与误差计算

```c
            Actual = Encoder_Get();
            
            Error1 = Error0;
            Error0 = Target - Actual;
```

`Encoder_Get()` 获取当前电机实际速度，更新误差链。

> 关联：[[../电机驱动/旋转编码器|旋转编码器]]

### 积分项处理

```c
            if (Ki != 0)
                ErrorInt += Error0;
            else 
                ErrorInt = 0;
```

当 Ki 为 0 时清空积分累加量，防止历史累积误差导致系统振荡。**工程建议**：此处可加入积分限幅，防止积分饱和引发超调。

### 位置式 PID 计算

```c
            Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);
```

对应位置式 PID 公式：

$$Out(k) = K_p \cdot Error0 + K_i \sum Error_{int} + K_d \cdot (Error0 - Error1)$$

| 项 | 含义 |
|----|------|
| 比例项 $K_p \cdot Error0$ | 由当前误差决定，反应最快 |
| 积分项 $K_i \cdot Error_{int}$ | 消除系统静差 |
| 微分项 $K_d \cdot (Error0 - Error1)$ | 根据误差变化趋势进行阻尼控制，抑制超调 |

> 关联：[[PID控制#位置式 PID 与增量式 PID|位置式PID公式详解]]

### 输出限幅与驱动

```c
            if (Out > 100) Out = 100;
            if (Out < -100) Out = -100;
            
            Motor_SetPWM(Out);
        }
        Key_Tick();
        
        TIM_ClearITPendingBit(TIM1, TIM_IT_Update);
    }
}
```

PWM 占空比限制在 $[-100, 100]$，正数正转、负数反转。调用 `Key_Tick()` 处理按键状态机，清除定时器中断标志。

> 关联：[[../电机驱动/直流电机控制配置流程|直流电机控制配置]]

---

## 架构总结

| 层级 | 任务 | 实时性 |
|------|------|--------|
| 主循环（前台） | ADC 采样、OLED 显示、串口调参交互 | 低 |
| 定时器中断（后台） | 速度采集 → PID 计算 → PWM 控制（40ms 周期） | 高 |

这种前后台架构确保了速度控制周期稳定，保证 PID 算法的有效性和电机的平稳运行。

---

## 关联知识点

- [[PID控制]] ← PID 基础理论与公式推导
- [[增量式PID定速控制]] ← 增量式实现对比
- [[../电机驱动/直流电机及TB6612|直流电机及TB6612]] ← 电机驱动硬件
- [[../电机驱动/旋转编码器|旋转编码器]] ← 速度反馈
- [[../定时器/PWM配置流程|PWM配置流程]] ← 输出执行
- [[../通信协议/串口/串口接收_状态机数据包|串口数据包解析]] ← 在线调参实现
