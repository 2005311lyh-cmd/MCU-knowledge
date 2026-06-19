# ADC单通道单次转换配置流程

> 单通道、单次转换、软件触发

---

## 1. ADC初始化配置 (`AD_Init`)

**步骤 1：开启外设时钟**

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
RCC_APB2PeriphClockCmd(RCC_APB2Periph_ADC1, ENABLE);
```

STM32外设默认关闭，需分别开启GPIOA（使用PA0引脚）和ADC1的时钟。

**步骤 2：配置ADC时钟分频**

```c
RCC_ADCCLKConfig(RCC_PCLK2_Div6);
```

STM32主频72MHz，ADC时钟不能超过14MHz，选择6分频（`72/6=12MHz`）。

**步骤 3：配置GPIO引脚**

```c
GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

PA0配置为**模拟输入（AIN）模式**，引脚内部数字触发器断开，防止数字电路干扰模拟信号。

[[GPIO配置]]

**步骤 4：配置规则通道**

```c
ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_55Cycles5);
```

设定采集通道0（对应PA0），放在转换序列第1位，采样时间55.5个周期。采样时间越长数据越稳定。

**步骤 5：初始化ADC工作模式**

```c
ADC_InitTypeDef ADC_InitStructure;
ADC_InitStructure.ADC_ContinuousConvMode = DISABLE;
ADC_InitStructure.ADC_DataAlign          = ADC_DataAlign_Right;
ADC_InitStructure.ADC_ExternalTrigConv   = ADC_ExternalTrigConv_None;
ADC_InitStructure.ADC_Mode               = ADC_Mode_Independent;
ADC_InitStructure.ADC_NbrOfChannel       = 1;
ADC_InitStructure.ADC_ScanConvMode       = DISABLE;
ADC_Init(ADC1, &ADC_InitStructure);
```

- **单次转换**（Continuous=DISABLE）：每次需手动触发
- **非扫描模式**（Scan=DISABLE）：只测一个通道
- **软件触发**（ExternalTrigConv_None）：代码手动启动
- **右对齐**（DataAlign_Right）：12位数据直接对应真实数值

**步骤 6：上电与校准**

```c
ADC_Cmd(ADC1, ENABLE);

ADC_ResetCalibration(ADC1);
while (ADC_GetResetCalibrationStatus(ADC1) == SET);
ADC_StartCalibration(ADC1);
while (ADC_GetCalibrationStatus(ADC1) == SET);
```

给ADC通电，执行复位校准和开始校准，通过`while`等待校准完成。

[[ADC概述#校准]]

---

## 2. 数据读取 (`AD_GetValue`)

**步骤 1：触发转换**

```c
ADC_SoftwareStartConvCmd(ADC1, ENABLE);
```

用软件让ADC开始转换模拟电压。

**步骤 2：等待转换完成并返回**

```c
while (ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC) == RESET);
return ADC_GetConversionValue(ADC1);
```

`EOC` 是转换完成标志，等待硬件置位后从寄存器读出 `0~4095` 的数字结果。

---

## 3. 电压计算与显示

**核心计算：**

```c
Voltage = (float)AD_Value / 4095 * 3.3;
```

12位ADC满量程4095，基准电压3.3V，按比例换算：`实际电压 = (当前数字量 / 满量程) * 3.3V`。

**OLED显示技巧：**

```c
OLED_ShowNum(2, 9, Voltage, 1);
OLED_ShowNum(2, 11, ((uint16_t)(Voltage * 100)) % 100, 2);
```

基础OLED驱动库不支持浮点数，这里先显示整数部分，再将电压放大100倍取余数提取小数后两位。

[[OLED]] [[ADC多通道配置]]
