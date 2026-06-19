# ADC 多通道扫描 + DMA 循环自动转储

> ADC 多通道连续扫描模式下，利用 DMA 循环模式自动将转换结果转储到数组，CPU 无需干预即可获取最新数据。

---

## 为什么 ADC 多通道必须用 DMA？

ADC 只有一个数据寄存器 `ADC_DR`，所有通道共享。没有 DMA 时：通道 1 转换完成存入 DR，若 CPU 未及时读取，通道 2 的新数据会立即覆盖旧数据，数据必漏。DMA 在每次转换完成后自动将数据挪到数组的不同元素中，完美解决覆盖问题。

---

## 1. 全局数据缓冲区

```c
uint16_t AD_Value[4];  // 存放 4 个通道的 ADC 转换结果
```

ADC 转换结果为 12 位，`uint16_t`（半字）最为精准。

---

## 2. 底层硬件初始化（GPIO 与时钟）

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
RCC_APB2PeriphClockCmd(RCC_APB2Periph_ADC1, ENABLE);
RCC_AHBPeriphClockCmd(RCC_AHBPeriph_DMA1, ENABLE);

RCC_ADCCLKConfig(RCC_PCLK2_Div6);      // ADC 时钟 6 分频（72/6=12MHz）

GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0 | GPIO_Pin_1 | GPIO_Pin_2 | GPIO_Pin_3;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

模拟输入模式下，引脚的数字施密特触发器断开，完全隔离数字信号干扰。

[[GPIO配置]]

---

## 3. ADC 规则组通道序列配置

```c
ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_55Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_1, 2, ADC_SampleTime_55Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_2, 3, ADC_SampleTime_55Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_3, 4, ADC_SampleTime_55Cycles5);
```

排列规则组"值日表"：序列 1 → Channel_0（PA0），序列 2 → Channel_1（PA1），以此类推。

[[ADC单通道配置#1. ADC初始化配置（AD_Init）]]

---

## 4. ADC 核心参数配置

```c
ADC_InitTypeDef ADC_InitStructure;
ADC_InitStructure.ADC_ContinuousConvMode = ENABLE;     // 连续转换
ADC_InitStructure.ADC_DataAlign = ADC_DataAlign_Right;  // 右对齐
ADC_InitStructure.ADC_ExternalTrigConv = ADC_ExternalTrigConv_None; // 软件触发
ADC_InitStructure.ADC_Mode = ADC_Mode_Independent;      // 独立模式
ADC_InitStructure.ADC_NbrOfChannel = 4;                 // 规则组通道数
ADC_InitStructure.ADC_ScanConvMode = ENABLE;            // 扫描模式
ADC_Init(ADC1, &ADC_InitStructure);
```

**关键组合（全自动采集铁三角）：**

- **扫描模式**：启动后按序列 1→4 全部读取一遍
- **连续转换**：读完序列 4 后立刻掉头从序列 1 重新开始，无穷循环
- **DMA 循环模式**：见下一步

[[ADC概述#转换模式]]

---

## 5. DMA 配置（自动输送带）

```c
DMA_InitTypeDef DMA_InitStructure;
DMA_InitStructure.DMA_BufferSize = 4;                                   // 传输计数器 4
DMA_InitStructure.DMA_DIR = DMA_DIR_PeripheralSRC;                       // 外设 → 内存
DMA_InitStructure.DMA_M2M = DMA_M2M_Disable;                            // 硬件触发
DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t)&AD_Value;              // 目的地
DMA_InitStructure.DMA_MemoryDataSize = DMA_MemoryDataSize_HalfWord;      // 16 位半字
DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Enable;                  // 地址自增
DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)&ADC1->DR;          // ADC 数据寄存器
DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_HalfWord;
DMA_InitStructure.DMA_PeripheralInc = DMA_PeripheralInc_Disable;         // 源地址不自增
DMA_InitStructure.DMA_Mode = DMA_Mode_Circular;                         // 循环模式
DMA_InitStructure.DMA_Priority = DMA_Priority_VeryHigh;
DMA_Init(DMA1_Channel1, &DMA_InitStructure);

DMA_Cmd(DMA1_Channel1, ENABLE);
ADC_DMACmd(ADC1, ENABLE);        // 建立 ADC → DMA 硬件触发通道
```

**关键配置要点：**

- **源地址不自增**：所有通道的转换结果共用一个 `ADC1->DR` 寄存器，DMA 每次都去同一个地址取数据
- **硬件触发**：`DMA_M2M = DISABLE` + `ADC_DMACmd`，DMA 听从 ADC 的 DREQ 信号，每完成一个通道转换才搬运一次
- **循环模式**：计数器到 0 后自动重装为 4，与 ADC 连续+扫描模式配合，构成无限闭环流水线

[[DMA概述]]

---

## 6. ADC 激活、校准与首发启动

```c
ADC_Cmd(ADC1, ENABLE);

// 硬件自校准
ADC_ResetCalibration(ADC1);
while (ADC_GetResetCalibrationStatus(ADC1) == SET);
ADC_StartCalibration(ADC1);
while (ADC_GetCalibrationStatus(ADC1) == SET);

// 软件触发第一次转换（推倒多米诺骨牌）
ADC_SoftwareStartConvCmd(ADC1, ENABLE);
```

校准减小芯片内部电容带来的测量误差。由于开启了连续转换，CPU 只需"踢"第一脚，ADC 就会永远不停地转下去。

[[ADC概述#校准]]

---

## 7. 主程序（坐享其成）

```c
int main(void){
    OLED_Init();
    AD_Init();  // 内部已全自动跑起来

    while(1){
        // CPU 直接读取最新数据，无需等待
        OLED_ShowNum(1, 5, AD_Value[0], 4);
        OLED_ShowNum(2, 5, AD_Value[1], 4);
        OLED_ShowNum(3, 5, AD_Value[2], 4);
        OLED_ShowNum(4, 5, AD_Value[3], 4);
    }
}
```

无需手动搬运和清除标志位，硬件在后台以微秒级速度刷新 `AD_Value` 数组，CPU 随时读取的都是最新数据。

[[数组转运DMA配置]] [[DMA概述]]
