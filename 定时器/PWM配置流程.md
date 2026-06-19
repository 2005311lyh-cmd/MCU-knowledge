# PWM 配置流程

---

## 基本 PWM 输出配置

核心功能：利用定时器的输出比较（OC）功能，在芯片引脚上产生频率固定、占空比可调的 PWM 信号。

### 1. 开启时钟（定时器 + GPIO）

```c
RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
```

TIM2 的通道 1（CH1）默认复用在 PA0 引脚，需同时开启 TIM2 和 GPIOA 的时钟。

### 2. 配置 GPIO 为复用推挽输出

```c
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;  // 复用推挽输出
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

> `GPIO_Mode_AF_PP` 将引脚控制权"移交"给定时器硬件，而非由 GPIO 寄存器控制。

### 3. 配置时基单元（决定 PWM 频率）

```c
TIM_InternalClockConfig(TIM2);

TIM_TimeBaseInitTypeDef TIM_TimeBaseInitstructure;
TIM_TimeBaseInitstructure.TIM_ClockDivision = TIM_CKD_DIV1;
TIM_TimeBaseInitstructure.TIM_CounterMode = TIM_CounterMode_Up;
TIM_TimeBaseInitstructure.TIM_Period = 100 - 1;          // ARR
TIM_TimeBaseInitstructure.TIM_Prescaler = 720 - 1;       // PSC
TIM_TimeBaseInitstructure.TIM_RepetitionCounter = 0;
TIM_TimeBaseInit(TIM2, &TIM_TimeBaseInitstructure);
```

### 4. 配置输出比较通道（决定 PWM 模式与占空比）

```c
TIM_OCInitTypeDef TIM_OCInitStructure;
TIM_OCStructInit(&TIM_OCInitStructure);                   // 给结构体赋初值
TIM_OCInitStructure.TIM_OCMode = TIM_OCMode_PWM1;         // PWM 模式 1
TIM_OCInitStructure.TIM_OCPolarity = TIM_OCPolarity_High; // 输出极性高
TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;
TIM_OCInitStructure.TIM_Pulse = 0;                        // 初始 CCR = 0
TIM_OC1Init(TIM2, &TIM_OCInitStructure);                  // 通道 1（PA0）
```

> **PWM 模式 1 + 极性高：** CNT < CCR 时引脚输出高电平，反之低电平。
>
> `TIM_OC1Init` 对应通道 1（PA0），`OC2` 对应 PA1，依此类推。

### 5. 启动定时器

```c
TIM_Cmd(TIM2, ENABLE);
```

> PWM 是硬件自动输出，不需要配置 NVIC 中断，不占用 CPU 资源。

### 动态调节占空比

```c
void PWM_SetCompare1(uint16_t Compare){
    TIM_SetCompare1(TIM2, Compare);  // 修改 CCR1 寄存器的值
}
```

参考：[[输出比较 / PWM]]、[[TIM概述]]、[[GPIO配置]]

---

## 应用：LED 呼吸灯

```c
for(i = 0; i <= 100; i++){
    PWM_SetCompare1(i);
    Delay_ms(10);
}
for(i = 0; i <= 100; i++){
    PWM_SetCompare1(100 - i);
    Delay_ms(10);
}
```

**效果：** 每次改变占空比后延时 10ms，肉眼不会察觉闪烁，只会看到 LED 平滑变亮/变暗。

**关于最大值 100：** 若 ARR = 100 - 1 = 99，当 CCR = 100 时已超过 ARR。在 PWM1 + 高极性下，CCR > ARR 时输出保持高电平（100% 全亮），因此写 100 没有问题。

**调节呼吸速度：** 修改 `Delay_ms()` 的参数即可——减小延时变快，增大延时变慢。

> **人眼非线性问题：** 实际运行时 LED 在低亮度区变化明显、高亮度区"卡住"，因为人眼对光强的感知是对数曲线。要获得完美效果，可引入正弦函数表来映射占空比变化步长。

参考：[[输出比较 / PWM]]、[[LED和蜂鸣器]]
