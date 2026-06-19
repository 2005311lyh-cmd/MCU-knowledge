# ADC多通道非扫描模式配置流程

> 单次非扫描模式实现多通道采集，"分时复用"软件轮询法

---

## 核心思路

标准多通道采集通常配合"扫描模式 + DMA"搬运数据。这里关闭扫描模式，采用**软件分时轮询**技巧：每次读取时临时更改通道的排队顺序，避开DMA配置，适合初学者理解多通道。

[[ADC单通道配置]] [[ADC概述#转换模式]]

---

## 1. ADC初始化配置 (`AD_Init`)

**步骤 1：开启外设时钟**

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
RCC_APB2PeriphClockCmd(RCC_APB2Periph_ADC1, ENABLE);
```

**步骤 2：配置ADC时钟分频**

```c
RCC_ADCCLKConfig(RCC_PCLK2_Div6);
```

72MHz 6分频 → 12MHz，确保ADC在14MHz上限内稳定工作。

**步骤 3：配置GPIO引脚（多引脚）**

```c
GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0 | GPIO_Pin_1 | GPIO_Pin_2 | GPIO_Pin_3;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

按位或一次性配置PA0~PA3四个引脚为模拟输入模式，对应ADC通道0~3。

[[GPIO配置]]

**步骤 4：初始化ADC工作模式**

```c
ADC_InitTypeDef ADC_InitStructure;
ADC_InitStructure.ADC_ContinuousConvMode = DISABLE;
ADC_InitStructure.ADC_DataAlign          = ADC_DataAlign_Right;
ADC_InitStructure.ADC_ExternalTrigConv   = ADC_ExternalTrigConv_None;
ADC_InitStructure.ADC_Mode               = ADC_Mode_Independent;
ADC_InitStructure.ADC_NbrOfChannel       = 4;
ADC_InitStructure.ADC_ScanConvMode       = DISABLE;
ADC_Init(ADC1, &ADC_InitStructure);
```

- **单次转换**（Continuous=DISABLE）：每次需手动触发
- **非扫描模式**（Scan=DISABLE）：每次触发只认排在"第1序列"的通道
- `ADC_NbrOfChannel=4` 在非扫描模式下被硬件忽略，写1也能正常运行

**步骤 5：上电与校准**

```c
ADC_Cmd(ADC1, ENABLE);

ADC_ResetCalibration(ADC1);
while (ADC_GetResetCalibrationStatus(ADC1) == SET);
ADC_StartCalibration(ADC1);
while (ADC_GetCalibrationStatus(ADC1) == SET);
```

[[ADC概述#校准]]

---

## 2. 数据读取 (`AD_GetValue`)

多通道采集的"灵魂"——增加 `ADC_Channel` 参数实现动态切通道。

**步骤 1：动态配置规则通道（核心技巧）**

```c
ADC_RegularChannelConfig(ADC1, ADC_Channel, 1, ADC_SampleTime_55Cycles5);
```

把这句话从 `Init` 移到读取函数中。谁调用，就把哪个通道"插队"放到转换序列第1位。例如传入 `ADC_Channel_2`，ADC1的第1个转换任务就变成通道2。

**步骤 2：触发转换与等待**

```c
ADC_SoftwareStartConvCmd(ADC1, ENABLE);
while (ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC) == RESET);
return ADC_GetConversionValue(ADC1);
```

目标通道已在第1位，非扫描单次模式下ADC只对指定通道转换一次。

---

## 3. 主循环逻辑

**轮询读取：**

```c
AD0 = AD_GetValue(ADC_Channel_0);
AD1 = AD_GetValue(ADC_Channel_1);
AD2 = AD_GetValue(ADC_Channel_2);
AD3 = AD_GetValue(ADC_Channel_3);

OLED_ShowNum(1, 5, AD0, 4);
// ... 显示 AD1, AD2, AD3
```

在 `while(1)` 中依次调用 `AD_GetValue` 传入不同通道号，OLED显示 `0000~4095` 原始数字量。

---

## 注意事项

- **为何不用扫描模式**：开启扫描模式后，ADC会一口气转换所有通道，但STM32F103规则组只有一个数据寄存器（ADC_DR），不配合DMA搬运后一个通道数据会覆盖前一个（数据溢出）。软件分时轮询法完美避开DMA配置。
- **采样频率限制**：软件动态切通道消耗CPU时间。采集电位器、光敏电阻等低速模拟量绰绰有余；采集高频信号（音频、高速交流电）需上"扫描模式 + 硬件定时器触发 + DMA"方案。

[[ADC单通道配置]] [[RCC时钟树]]
