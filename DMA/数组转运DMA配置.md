# 数组转运 DMA 配置（M2M 模式）

> 存储器到存储器（M2M）模式示例：将 DataA 数组的数据通过 DMA 搬运到 DataB 数组。

---

## 1. 全局变量定义

```c
uint16_t MyDMA_Size;                    // 缓存传输的数据大小

uint8_t DataA[] = {0x01, 0x02, 0x03, 0x04};  // 源数组
uint8_t DataB[] = {0, 0, 0, 0};               // 目的数组
```

32 位 STM32 中所有地址都是 32 位的，向 DMA 寄存器填入数组地址时需强制转换为 `uint32_t`。

---

## 2. DMA 初始化配置 (`MyDMA_Init`)

```c
void MyDMA_Init(uint32_t AddrA, uint32_t AddrB, uint16_t Size){
    MyDMA_Size = Size;

    // 1. 开启 DMA1 时钟
    RCC_AHBPeriphClockCmd(RCC_AHBPeriph_DMA1, ENABLE);

    // 2. 配置 DMA 结构体参数
    DMA_InitTypeDef DMA_InitStructure;
    DMA_InitStructure.DMA_BufferSize = Size;
    DMA_InitStructure.DMA_DIR = DMA_DIR_PeripheralSRC;
    DMA_InitStructure.DMA_M2M = DMA_M2M_Enable;
    DMA_InitStructure.DMA_MemoryBaseAddr = AddrB;
    DMA_InitStructure.DMA_MemoryDataSize = DMA_MemoryDataSize_Byte;
    DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Enable;
    DMA_InitStructure.DMA_PeripheralBaseAddr = AddrA;
    DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_Byte;
    DMA_InitStructure.DMA_PeripheralInc = DMA_PeripheralInc_Enable;
    DMA_InitStructure.DMA_Priority = DMA_Priority_VeryHigh;

    // 3. 写入寄存器并初始化
    DMA_Init(DMA1_Channel1, &DMA_InitStructure);

    // 4. 先关闭 DMA，等待手动触发
    DMA_Cmd(DMA1_Channel1, DISABLE);
}
```

**要点说明：**

- **时钟**：DMA 属于 AHB 总线外设，使用 `RCC_AHBPeriphClockCmd` 开启
- **M2M 模式**：`DMA_M2M_Enable` 使能后不需要硬件触发，使能即开始搬运
- **地址自增**：搬运数组（连续数据）时源和目的地址都 `Enable`；若操作固定寄存器（如串口 DR），对应地址设为 `Disable`
- **外设/内存命名**：M2M 模式下 DMA 的 Peripheral 站点被赋予访问内存的能力，`DMA_DIR_PeripheralSRC` 表示数据从 Peripheral 站点（DataA）流向 Memory 站点（DataB）

---

## 3. DMA 传输执行 (`MyDMA_Transfer`)

```c
void MyDMA_Transfer(void){
    // 1. 先关闭 DMA，才能修改计数器
    DMA_Cmd(DMA1_Channel1, DISABLE);
    // 2. 重新写入传输计数值
    DMA_SetCurrDataCounter(DMA1_Channel1, MyDMA_Size);
    // 3. 重新开启 DMA，M2M 模式下立即开始搬运
    DMA_Cmd(DMA1_Channel1, ENABLE);

    // 4. 等待传输完成
    while (DMA_GetFlagStatus(DMA1_FLAG_TC1) == RESET);
    // 5. 清除传输完成标志位
    DMA_ClearFlag(DMA1_FLAG_TC1);
}
```

由于配置为 `DMA_Mode_Normal`（正常/单次模式），传输完成后自动停止。下次搬运需重复此流程：**关闭 DMA → 重新装载计数器 → 开启 DMA → 等待完成并清标志**。

**为什么必须先 `DISABLE`？** 这是 STM32 DMA 的硬性保护机制。使能状态下 `DMA_CNDTR` 寄存器只读（供查询剩余数据量），只有关闭后才允许写入新计数值。

---

## 4. 主程序流程

```c
int main(void){
    OLED_Init();
    MyDMA_Init((uint32_t)DataA, (uint32_t)DataB, 4);

    // 显示 DataA 和 DataB 的物理地址
    OLED_ShowString(1, 1, "DataA:");
    OLED_ShowString(3, 1, "DataB:");
    OLED_ShowHexNum(1, 7, (uint32_t)DataA, 8);
    OLED_ShowHexNum(3, 7, (uint32_t)DataB, 8);

    // 初始显示 DataA[01,02,03,04] 和 DataB[00,00,00,00]
    OLED_ShowHexNum(2, 1, DataA[0], 2);
    // ...（显示剩余数据）

    while(1){
        // CPU 修改 DataA，自增 1
        DataA[0]++; DataA[1]++; DataA[2]++; DataA[3]++;

        // 显示自增后的 DataA 和未同步的 DataB
        // OLED_ShowHexNum(...)
        Delay_ms(1000);

        // DMA 介入，将 DataA 的数据瞬间复制到 DataB
        MyDMA_Transfer();

        // 显示同步后的 DataA 和 DataB
        // OLED_ShowHexNum(...)
        Delay_ms(1000);
    }
}
```

`while(1)` 直观展示了 "CPU 修改数据" 与 "DMA 搬运数据" 的分离：
- **前半段**：CPU 将 DataA 各元素加 1，DataB 保持不变
- **后半段**：`MyDMA_Transfer()` 触发搬运，DataB 瞬间同步

**注意**：M2M 模式下**绝对不要**同时开启 `Circular`（循环模式）。M2M 无硬件触发源、全速传输，配上循环模式会导致 DMA 死锁，占满总线带宽使 CPU 无法正常工作。

[[DMA概述]] [[ADC多通道DMA配置]]
