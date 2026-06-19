# EXTI配置流程（标准库）

---

基于 STM32F10x 标准库的外部中断配置，共 6 步。

参考：[[EXTI外部中断]]、[[中断系统]]、[[GPIO配置]]

---

## 1. 开启时钟

除 GPIO 时钟外，外部中断还需开启 **AFIO（复用功能）** 时钟，因为引脚到中断线的映射由 AFIO 控制。

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO, ENABLE);  // AFIO时钟（必须）
```

参考：[[RCC时钟树]]

---

## 2. 配置 GPIO 为输入模式

中断源引脚必须配置为输入状态，建议使用**上拉输入（IPU）**或**下拉输入（IPD）**以保证电平稳定。

```c
GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;  // 上拉输入，按键按下接地触发
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

参考：[[GPIO输入输出模式详解]]

---

## 3. 设置引脚与中断线的映射

STM32 引脚和 EXTI 中断线共用（如 PA0、PB0、PC0 均对应 EXTI0），需通过 AFIO 指定当前使用哪条线。

```c
GPIO_EXTILineConfig(GPIO_PortSourceGPIOA, GPIO_PinSource0);  // PA0 → EXTI0
```

---

## 4. 配置 EXTI 外部中断线路

决定触发方式（上升沿/下降沿/双边沿）。

```c
EXTI_InitTypeDef EXTI_InitStructure;
EXTI_InitStructure.EXTI_Line = EXTI_Line0;
EXTI_InitStructure.EXTI_Mode = EXTI_Mode_Interrupt;    // 中断模式（非事件模式）
EXTI_InitStructure.EXTI_Trigger = EXTI_Trigger_Falling; // 下降沿触发
EXTI_InitStructure.EXTI_LineCmd = ENABLE;
EXTI_Init(&EXTI_InitStructure);
```

---

## 5. 配置 NVIC 中断优先级

告知内核如何处理中断请求并分配优先级。

```c
NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);  // 优先级分组（整个工程通常只设一次）

NVIC_InitTypeDef NVIC_InitStructure;
NVIC_InitStructure.NVIC_IRQChannel = EXTI0_IRQn;
NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
NVIC_InitStructure.NVIC_IRQChannelSubPriority = 1;
NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
NVIC_Init(&NVIC_InitStructure);
```

参考：[[中断系统#NVIC优先级分组]]

---

## 6. 编写中断服务函数（ISR）

触发时硬件自动跳转到启动文件（`.s`）中预定义的函数名。**必须检查标志位，执行后清除标志位**，否则中断会死循环触发。

```c
void EXTI0_IRQHandler(void) {
    if (EXTI_GetITStatus(EXTI_Line0) != RESET) {

        // --- 业务逻辑（如翻转LED）---
        GPIO_WriteBit(GPIOA, GPIO_Pin_1,
            (BitAction)(1 - GPIO_ReadOutputDataBit(GPIOA, GPIO_Pin_1)));

        EXTI_ClearITPendingBit(EXTI_Line0);  // 清除标志位（必须）
    }
}
```

---

## 流程总结

| 步骤 | 关键外设 | 作用 |
|------|---------|------|
| 1. 开启时钟 | RCC | 激活 GPIO 和 AFIO |
| 2. 初始化引脚 | GPIO | 设置为输入模式 |
| 3. 引脚映射 | AFIO | 建立引脚(PA0)与中断线(EXTI0)的连接 |
| 4. 触发设置 | EXTI | 设置边沿触发方式 |
| 5. 优先级分配 | NVIC | 告知内核处理中断的顺序 |
| 6. 服务程序 | CPU | 编写 IRQHandler 逻辑并清除标志位 |

---

## 实践技巧：合体中断函数与双重判断

STM32 硬件设计中，EXTI5~EXTI9 共用一个中断入口，EXTI10~EXTI15 也共用一个入口。例如 `EXTI15_10_IRQHandler` 同时服务 10~15 号中断线。不加区分时，任意一个引脚触发都会进入该函数。

### 双重判断模式

```c
void EXTI15_10_IRQHandler(void){
    if(EXTI_GetITStatus(EXTI_Line14) == SET){
        if(GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_14) == 1){
            CountSensor_Count ++;
        }
        EXTI_ClearITPendingBit(EXTI_Line14);
    }
}
```

**第一层：`EXTI_GetITStatus` — 区分中断线**

问硬件："是 Line14 触发的中断吗？"排除同入口其他引脚（10~13、15）的误入。

**第二层：`GPIO_ReadInputDataBit` — 双重确认**

即使 Line14 标志位置位，仍再读一次引脚电平确认，目的有三：

1. **过滤干扰（软件去抖）**：电磁干扰产生的尖峰脉冲可能误置标志位，进入 ISR 时脉冲已消失，读电平不符合预期则不计数。
2. **确认触发逻辑正确**：上升沿触发时引脚应为高电平，二次读取确保不是异常回落或杂散信号。
3. **满足特定传感器逻辑**：某些传感器（如红外对管）仅在被遮挡（高电平）时才需计数。

### 总结

| 判断 | 角色 | 作用 |
|------|------|------|
| `EXTI_GetITStatus` | 硬件层 | "是你叫我进来的吗？" |
| `GPIO_ReadInputDataBit` | 信号层 | "你现在真的是这个状态吗？" |

这是一种**防御式编程**方法，使计数器更准确，不会因信号抖动而跳数。

> **小贴士**：若按键或传感器仍出现"跳数"（按一下加 2~3），除软件过滤外，可考虑在硬件上并联电容或在中断中加入极短逻辑延时。
