# 增量式 PID 定速控制

---

## 概述

基于 STM32 的增量式 PID 定速控制实现。与[[位置式PID定速控制|位置式 PID]] 相比，增量式 PID 只计算控制量的**增量**，不累加历史误差，因此：

- 不会产生严重的积分饱和问题
- 切换到手动模式或受到外界冲击时动作更平稳

采用前后台架构：主循环负责 HMI 任务，定时器中断负责实时闭环控制。

> 关联：[[PID控制#位置式 PID 与增量式 PID|增量式PID公式推导]] ← 增量式的数学原理与推导过程

---

## 全局变量与参数定义

```c
float Target, Actual, Out;
float Kp = 0.16, Ki = 0, Kd = 0.12;
float Error0, Error1, Error2;
```

| 变量 | 含义 |
|------|------|
| `Target / Actual / Out` | 目标值 / 实际值 / PWM 输出 |
| `Kp / Ki / Kd` | 比例系数 0.16、积分系数 0、微分系数 0.12 |
| `Error0` | 当前误差 $e(k)$ |
| `Error1` | 上一次误差 $e(k-1)$ |
| `Error2` | 上上次误差 $e(k-2)$ |

增量式 PID 需要保存连续三次的误差值用于计算增量。

> 关联：[[PID控制#增量式 PID 程序实现（控制器内积分，输出全量）|增量式PID程序流程图]]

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

初始化 OLED、电机驱动（PWM）、编码器、串口、电位器（ADC）和定时器。

> 关联：[[../电机驱动/直流电机控制配置流程|直流电机控制配置]]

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

- **目标值映射**：12 位 ADC 电位器值 $0 \sim 4095$ 映射到 $[-150, 150]$
- **OLED 刷新**：格式化显示目标值、实际值、输出值和 PID 参数
- **波形打印**：串口发送 `[plot, Target, Actual]` 至上位机调参软件

> 关联：[[../ADC/ADC概述|ADC概述]]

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

数据格式 `slider,Kp,0.50`，无需重新烧录即可在线整定 PID 参数。

> 关联：[[../通信协议/串口/串口接收_状态机数据包|串口数据包解析]]

---

## 定时器中断（PID 核心控制算法）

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
            Actual = Encoder_Get();
```

### 控制周期

定时器中断周期为 1ms，Count 分频 40 次 → **控制周期 40ms（25Hz）**。

> 关联：[[../定时器/TIM概述|TIM概述]]

### 误差更新与增量式 PID 计算

```c
            Error2 = Error1;            
            Error1 = Error0;
            Error0 = Target - Actual;
                         
            Out += Kp * (Error0 - Error1) + Ki * Error0 + Kd * (Error0 - 2 * Error1 + Error2);
```

误差链后移（$e(k-2) \leftarrow e(k-1) \leftarrow e(k)$），然后计算当前误差。

增量式 PID 公式：

$$
\begin{aligned}
\Delta Out(k) &= K_p \cdot [e(k) - e(k-1)] \\
&+ K_i \cdot e(k) \\
&+ K_d \cdot [e(k) - 2e(k-1) + e(k-2)]
\end{aligned}
$$

通过 `Out += ...` 将增量累加到当前输出中。

### 输出限幅与驱动

```c
            if (Out > 100) Out = 100;
            if (Out < -100) Out = -100;
            
            Motor_SetPWM(Out);
        }
        
        TIM_ClearITPendingBit(TIM1, TIM_IT_Update);
    }
}
```

- **限幅**：PWM 占空比限制在 $\pm 100$，防止输出溢出导致电机长时间超载
- **驱动**：将限幅后的 Out 通过 `Motor_SetPWM()` 输出

> 关联：[[../定时器/PWM配置流程|PWM配置流程]]

---

## 架构总结

| 层级 | 任务 | 实时性 |
|------|------|--------|
| 主循环（前台） | ADC 采样、OLED 显示、串口调参交互 | 低 |
| 定时器中断（后台） | 速度采集 → 增量式 PID 计算 → PWM 控制（40ms 周期） | 高 |

> 关联：[[位置式PID定速控制#架构总结|位置式PID架构对比]] ← 两种 PID 实现架构对比

---

## 关联知识点

- [[PID控制]] ← PID 基础理论与公式推导
- [[位置式PID定速控制]] ← 位置式实现对比
- [[../电机驱动/直流电机及TB6612|直流电机及TB6612]] ← 电机驱动硬件
- [[../电机驱动/旋转编码器|旋转编码器]] ← 速度反馈
- [[../定时器/PWM配置流程|PWM配置流程]] ← 输出执行
- [[../通信协议/串口/串口接收_状态机数据包|串口数据包解析]] ← 在线调参实现
