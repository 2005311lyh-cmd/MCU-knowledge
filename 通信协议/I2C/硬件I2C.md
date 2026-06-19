# 硬件 I2C

STM32 内部集成了硬件 I2C 收发电路，可以由硬件自动执行时钟生成、起始终止条件生成、应答位收发、数据收发等功能，减轻 CPU 的负担。

---

## 特性

- 支持多主机模型
- 支持 7 位 / 10 位地址模式
- 支持不同的通讯速度：标准速度（最高 100 kHz）、快速（最高 400 kHz）
- 支持 DMA
- 兼容 SMBus 协议

**STM32F103C8T6 硬件 I2C 资源：** I2C1、I2C2

![I2C框图](../../images/I2C/I2C框图.png)

---

## 硬件 I2C 基本结构

![I2C一主多从基本结构](../../images/I2C/I2C一主多从基本结构.png)

---

## 主发送器 / 主接收器时序

硬件 I2C 在发送和接收数据时遵循标准的传送序列，硬件会自动管理 SCL 时钟和 SDA 数据的翻转。

![硬件I2C主发送器传送序列图](../../images/I2C/硬件I2C主发送器传送序列图.png)

![硬件I2C主接收器传送序列图](../../images/I2C/硬件I2C主接收器传送序列图.png)

---

## I2C 快速模式低占空比原因

I2C 快速模式（400 kHz）使用 **$T_{LOW} > T_{HIGH}$**（即占空比 < 50%）的时钟信号，原因在于物理层的非对称充放电特性：

- **下降沿快**：I2C 总线采用开漏输出，下降沿由内部 MOS 管主动拉低，放电速度极快
- **上升沿慢**：上升沿由外部上拉电阻和寄生电容构成 RC 电路被动拉高，充电速度慢
- **协议时序约束**：SDA 数据线的电平切换必须在 SCL 低电平（$T_{LOW}$）期间完成，并在 SCL 变高前满足数据建立时间
- **高频瓶颈**：在快速模式（400 kHz）缩短的时钟周期内，若维持 50% 占空比，极短的 $T_{LOW}$ 无法让 SDA 完成 RC 上升沿爬升

**核心目的：** 压缩高电平时间（$T_{HIGH}$）来延长低电平时间（$T_{LOW}$），为缓慢的被动上升沿争取足够的电平转换裕量，确保数据采样正确。

[[I2C通信简介#为什么用开漏输出 + 上拉电阻]] — 开漏输出与上拉电阻的物理层原理。

---

## 硬件 I2C 驱动代码实例（MPU6050）

以下示例使用 STM32 硬件 I2C 外设驱动 MPU6050 传感器。与[[软件模拟I2C]]不同，硬件 I2C 自动管理时序，代码只需配置外设参数并等待硬件事件。

### 底层外设初始化（MPU6050_Init）

```c
void MPU6050_Init(void){
    // 1. 开启时钟：I2C2 挂载在低速总线 APB1 上，GPIOB 挂载在 APB2 上
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_I2C2, ENABLE);
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);
    
    // 2. GPIO 配置为复用开漏输出 (AF_OD)
    //    - 复用 (AF)：引脚控制权交给 I2C 硬件外设
    //    - 开漏 (OD)：满足 I2C 物理层线与逻辑要求
    GPIO_InitTypeDef GPIO_InitStructure;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_OD;
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_10 | GPIO_Pin_11;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOB, &GPIO_InitStructure);
    
    // 3. I2C 核心参数配置：标准模式（50kHz），7 位地址模式
    I2C_InitTypeDef I2C_InitStructure;
    I2C_StructInit(&I2C_InitStructure);
    I2C_InitStructure.I2C_Ack = I2C_Ack_Enable;
    I2C_InitStructure.I2C_AcknowledgedAddress = I2C_AcknowledgedAddress_7bit;
    I2C_InitStructure.I2C_ClockSpeed = 50000;
    I2C_InitStructure.I2C_DutyCycle = I2C_DutyCycle_2;
    I2C_InitStructure.I2C_Mode = I2C_Mode_I2C;
    I2C_InitStructure.I2C_OwnAddress1 = 0x00;
    I2C_Init(I2C2, &I2C_InitStructure);
    
    // 4. 使能外设
    I2C_Cmd(I2C2, ENABLE);
    
    // 初始化 MPU6050 内部寄存器
    MPU6050_WriteReg(MPU6050_PWR_MGMT_1, 0x01);
    MPU6050_WriteReg(MPU6050_PWR_MGMT_1, 0x00);
    MPU6050_WriteReg(MPU6050_SMPLRT_DIV, 0x09);
    MPU6050_WriteReg(MPU6050_CONFIG, 0x06);
    MPU6050_WriteReg(MPU6050_GYRO_CONFIG, 0x18);
    MPU6050_WriteReg(MPU6050_ACCEL_CONFIG, 0x18);                
}
```

**要点：** GPIO 配置为复用开漏输出（`GPIO_Mode_AF_OD`），引脚控制权完全交给内部 I2C 硬件外设，时序和占空比由 `I2C_InitStructure` 参数直接决定。

### 硬件 I2C 写寄存器（MPU6050_WriteReg）

```c
#define MPU6050_ADDRESS 0xD0

void MPU6050_WriteReg(uint8_t RegAddress, uint8_t Data){
    // Step 1: 发送起始信号 (START)，等待 EV5
    I2C_GenerateSTART(I2C2, ENABLE);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_MODE_SELECT) != SUCCESS);
    
    // Step 2: 发送从机地址（写指令），等待 EV6
    I2C_SendData(I2C2, MPU6050_ADDRESS);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED) != SUCCESS);
    
    // Step 3: 发送寄存器地址，等待 EV8（DR 为空）
    I2C_SendData(I2C2, RegAddress);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_BYTE_TRANSMITTING) != SUCCESS);
    
    // Step 4: 发送写入的数据，等待 EV8_2（数据在总线上发送完毕并收到 ACK）
    I2C_SendData(I2C2, Data);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_BYTE_TRANSMITTED) != SUCCESS);
    
    // Step 5: 发送停止信号 (STOP)
    I2C_GenerateSTOP(I2C2, ENABLE);
}
```

**要点：** 硬件写操作是标准的状态机流水线作业。`I2C_CheckEvent` 对应 STM32 手册中的 EV5、EV6、EV8 等事件标志位。核心逻辑：向硬件下达指令 → 等待标志位确认物理层动作完成 → 推进下一步。

| 事件 | 标志位组合 | 含义 |
|------|-----------|------|
| **EV5** | `I2C_EVENT_MASTER_MODE_SELECT` | 主机模式已选择（起始信号已发送） |
| **EV6** | `I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED` | 发送模式已选择（地址 + 写已发出并收到 ACK） |
| **EV8** | `I2C_EVENT_MASTER_BYTE_TRANSMITTING` | 数据寄存器 DR 为空，数据已移入移位寄存器 |
| **EV8_2** | `I2C_EVENT_MASTER_BYTE_TRANSMITTED` | DR 为空且总线上已发送完毕并收到 ACK |

### 硬件 I2C 读寄存器（MPU6050_ReadReg）

```c
uint8_t MPU6050_ReadReg(uint8_t RegAddress){
    uint8_t Data = 0;
        
    // Step 1: 假写操作 —— 将内部读写指针拨到目标寄存器地址
    I2C_GenerateSTART(I2C2, ENABLE);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_MODE_SELECT) != SUCCESS); // EV5
    I2C_SendData(I2C2, MPU6050_ADDRESS);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED) != SUCCESS); // EV6
    I2C_SendData(I2C2, RegAddress);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_BYTE_TRANSMITTED) != SUCCESS);

    // Step 2: 复合起始 (Repeated Start) —— 不发送 STOP，直接切换数据方向
    I2C_GenerateSTART(I2C2, ENABLE);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_MODE_SELECT) != SUCCESS); // EV5

    // Step 3: 发送从机地址（读指令）0xD0 | 0x01 = 0xD1
    I2C_SendData(I2C2, MPU6050_ADDRESS | 0x01);
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_RECEIVER_MODE_SELECTED) != SUCCESS);
    
    // Step 4: 单字节读取——收到字节前立即禁止 ACK 并置位 STOP
    I2C_AcknowledgeConfig(I2C2, DISABLE); 
    I2C_GenerateSTOP(I2C2, ENABLE);
    
    // Step 5: 等待数据接收完成并读取
    while (I2C_CheckEvent(I2C2, I2C_EVENT_MASTER_BYTE_RECEIVED) != SUCCESS);    
    Data = I2C_ReceiveData(I2C2);
    
    // Step 6: 恢复默认 ACK，为下一次通信做准备
    I2C_AcknowledgeConfig(I2C2, ENABLE);
        
    return Data;
}
```

**要点（单字节读取核心机制）：** 硬件外设接收速度极快，必须在产生 EV6 事件后立刻配置 `I2C_AcknowledgeConfig(DISABLE)` 和 `I2C_GenerateSTOP`。这样硬件在收完唯一的一个字节后会准确切断通信，避免收到多余数据。

---

## 关联知识点

- [[I2C通信简介]] — I2C 协议概述与硬件连接
- [[I2C时序]] — I2C 时序详解
- [[软件模拟I2C]] — 软件 I2C 驱动对比
- [[MPU6050]] — MPU6050 传感器（含软件 I2C 驱动版本）
