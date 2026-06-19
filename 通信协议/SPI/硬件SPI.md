STM32 内部集成了硬件 SPI 收发电路，可由硬件自动执行时钟生成、数据收发等功能，大幅减轻 CPU 负担。

---

## 硬件 SPI 外设简介

### 基本特性

| 特性 | 说明 |
|------|------|
| 数据帧 | 可配置 8位 / 16位，高位先行（MSB）/ 低位先行（LSB） |
| 时钟频率 | `fPCLK / (2, 4, 8, 16, 32, 64, 128, 256)` |
| 工作模式 | 主模式 / 从模式，支持多主机模型 |
| 通信模式 | 全双工，可精简为半双工 / 单工 |
| 附加功能 | 支持 DMA、兼容 I2S 协议 |

### STM32F103C8T6 硬件 SPI 资源

| 外设 | 对应引脚 |
|------|---------|
| **SPI1** | PA5(SCK), PA6(MISO), PA7(MOSI), PA4/PA15(NSS) |
| **SPI2** | PB13(SCK), PB14(MISO), PB15(MOSI), PB12(NSS) |

![SPI基本结构](../../images/SPI/SPI基本结构.png)

---

## 硬件 SPI 底层驱动模块

以下驱动基于 STM32 标准库，演示 SPI1 在主机模式下的完整配置流程。

### 流程一：片选信号（SS/CS）控制

```c
void MySPI_W_SS(uint8_t BitValue){
    // 将传入的 BitValue（0或1）写入 GPIOA 的引脚 4，用于控制片选电平
    GPIO_WriteBit(GPIOA, GPIO_Pin_4, (BitAction)BitValue);
}
```

**知识点：**
- **硬件解耦**：将具体的引脚操作封装成函数，更改硬件接线时只需修改函数内参数，提高代码可移植性。
- **强制类型转换**：`(BitAction)BitValue` 是标准库的要求，将 `uint8_t` 转换为枚举类型 `BitAction`，保证代码严谨性。

### 流程二：硬件 SPI 与 GPIO 初始化

```c
void MySPI_Init(void){
    // 1. 开启 GPIOA 和 SPI1 的 APB2 总线时钟
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_SPI1, ENABLE);
    
    // 2. 配置 PA4 作为软件片选（NSS）引脚
    GPIO_InitTypeDef GPIO_InitStructure;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP; // 推挽输出
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_4;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);
    
    // 3. 配置 PA5(SCK) 和 PA7(MOSI) 为复用推挽输出（由 SPI 外设接管控制权）
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;  // 复用推挽输出
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_5 | GPIO_Pin_7;
    GPIO_Init(GPIOA, &GPIO_InitStructure);
    
    // 4. 配置 PA6(MISO) 为上拉输入（接收从机发来的数据）
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;    // 上拉输入
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_6;
    GPIO_Init(GPIOA, &GPIO_InitStructure);
    
    // 5. 配置 SPI1 核心参数
    SPI_InitTypeDef SPI_InitStructure;
    SPI_InitStructure.SPI_BaudRatePrescaler = SPI_BaudRatePrescaler_128; // 波特率 128 分频
    SPI_InitStructure.SPI_CPHA = SPI_CPHA_1Edge;                         // 第一个时钟边沿采样（CPHA=0）
    SPI_InitStructure.SPI_CPOL = SPI_CPOL_Low;                           // 时钟空闲时为低电平（CPOL=0）
    SPI_InitStructure.SPI_CRCPolynomial = 7;                             // CRC 校验多项式
    SPI_InitStructure.SPI_DataSize = SPI_DataSize_8b;                    // 8位数据帧
    SPI_InitStructure.SPI_Direction = SPI_Direction_2Lines_FullDuplex;   // 双线全双工模式
    SPI_InitStructure.SPI_FirstBit = SPI_FirstBit_MSB;                   // 高位先行 (MSB)
    SPI_InitStructure.SPI_Mode = SPI_Mode_Master;                        // 主机模式
    SPI_InitStructure.SPI_NSS = SPI_NSS_Soft;                            // 软件 NSS 管理
    SPI_Init(SPI1, &SPI_InitStructure);
    
    // 6. 使能 SPI1 外设
    SPI_Cmd(SPI1, ENABLE);
    
    // 7. 初始化片选信号为高电平（空闲状态，不选中任何从机）
    MySPI_W_SS(1);
}
```

**知识点：**

- **复用功能（Alternate Function）**：当引脚作为 SPI 的 SCK 和 MOSI 时，不能使用普通输出模式，必须配置为 `GPIO_Mode_AF_PP`，这样引脚的高低电平才能交由 SPI1 硬件电路自动控制。

- **SPI 模式配置（极性与相位）**：代码中 CPOL_Low(0) 且 CPHA_1Edge(0)，构成经典的 **SPI 模式 0**。这是大多数 SPI 传感器（如 W25Q64、NRF24L01）默认支持的模式。详见 [[SPI通信简介#SPI 四种模式（CPOL / CPHA）]]

- **软件 NSS**：实际工程中极少使用硬件 NSS 控制片选。使用 `SPI_NSS_Soft` 配合普通 GPIO（PA4）推挽输出，能更灵活地控制从机，甚至支持一主多从。

### 流程三：SPI 通信启停控制

```c
void MySPI_Start(void){
    // 拉低片选线，产生起始信号，通知从机开始通信
    MySPI_W_SS(0);
}

void MySPI_Stop(void){
    // 拉高片选线，产生停止信号，结束本次通信
    MySPI_W_SS(1);
}
```

**知识点：**
- **时序边界**：几乎所有 SPI 从机都依赖 CS 引脚的下降沿来唤醒和对齐数据字节，依赖上升沿来确认指令结束或将数据写入闪存。

详见 [[SPI时序#起始条件与终止条件]]

### 流程四：SPI 字节交换（收发核心）

```c
uint8_t MySPI_SwapByte(uint8_t ByteSend){
    // 1. 轮询等待发送缓冲区为空（TXE 标志位被置 1）
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE) != 1);
    
    // 2. 将要发送的数据写入数据寄存器（硬件会自动将其移位发送出去）
    SPI_I2S_SendData(SPI1, ByteSend);
    
    // 3. 轮询等待接收缓冲区非空（RXNE 标志位被置 1）
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_RXNE) != 1);
    
    // 4. 读取数据寄存器中的接收数据，并作为函数返回值返回
    return SPI_I2S_ReceiveData(SPI1);
}
```

**知识点：**

- **全双工移位本质（Swap）**：SPI 的本质是主从机之间的移位寄存器首尾相连形成一个环。主设备每发送 1 bit，必然同时接收 1 bit。因此发送和接收是同时发生的，函数命名为 `SwapByte`（交换字节）正是体现此本质。

- **轮询等待（Polling）**：代码使用阻塞式 `while` 循环读取硬件状态寄存器标志位。这种方式简单直接，但在 OS 或高实时性系统中，若硬件故障导致标志位一直不置位，程序会卡死（实际产品中通常加入超时退出机制）。

---

## 硬件 SPI 与软件 SPI 对比

| 对比维度 | 硬件 SPI | 软件 SPI（GPIO 模拟） |
|---------|---------|-------------------|
| CPU 占用 | 低（硬件自动控制时钟和数据移位） | 高（每条指令由 CPU 逐位翻转） |
| 通信速率 | 高（可达十几 MHz） | 较低（受 GPIO 翻转速度限制） |
| 引脚选择 | 固定引脚（需查复用功能表） | 任意 GPIO 引脚 |
| 代码复杂度 | 配置参数较多，但使用简单 | 实现逻辑直观，但需逐位控制 |
| 适用场景 | 高速通信、复杂系统 | 低速通信、引脚资源受限 |

---

## 关联知识点

- [[SPI通信简介#SPI 四种模式（CPOL / CPHA）]] — SPI 模式定义
- [[SPI时序]] — SPI 时序图解
- [[软件模拟SPI]] — 对比软件 SPI 实现
- [[通信协议/I2C/硬件I2C]] — 对比硬件 I2C 实现
- [[W25Q64]] — 基于 SPI 的 Flash 设备驱动（可复用本驱动的 `SwapByte` 接口）

---
