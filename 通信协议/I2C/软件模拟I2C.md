# 软件模拟 I2C

通过直接控制 GPIO 引脚高低电平，模拟 I2C 总线通信协议时序。

---

## 引脚操作封装

```c
void MyI2C_W_SCL(uint8_t BitValue){
    GPIO_WriteBit(GPIOB, GPIO_Pin_10, (BitAction)BitValue);
    Delay_us(10);
}

void MyI2C_W_SDA(uint8_t BitValue){
    GPIO_WriteBit(GPIOB, GPIO_Pin_11, (BitAction)BitValue);
    Delay_us(10);
}

uint8_t MyI2C_R_SDA(void){
    uint8_t BitValue;
    BitValue = GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_11);
    return BitValue;
}
```

每次改变电平后延时 10μs，确保通信速率在 I2C 设备支持范围内。

---

## 初始化

```c
void MyI2C_Init(void){
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    GPIO_InitTypeDef GPIO_InitStructure;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_OD;
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_10 | GPIO_Pin_11;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOB, &GPIO_InitStructure);

    GPIO_SetBits(GPIOB, GPIO_Pin_10 | GPIO_Pin_11);
}
```

- 开漏输出（`GPIO_Mode_Out_OD`）是 I2C 必备条件，允许"线与"和双向通信
- 最后将总线拉高（`GPIO_SetBits`），使总线处于空闲状态
- 高电平时靠外部上拉电阻实现

[[GPIO输入输出模式详解#开漏输出（Open-Drain Output - Out_OD）]] — 开漏输出原理。

---

## 起始与停止条件

```c
void MyI2C_Start(void){
    MyI2C_W_SDA(1);
    MyI2C_W_SCL(1);
    MyI2C_W_SDA(0);
    MyI2C_W_SCL(0);
}

void MyI2C_Stop(void){
    MyI2C_W_SDA(0);
    MyI2C_W_SCL(1);
    MyI2C_W_SDA(1);
}
```

- **起始**：SCL 为高时，SDA 由高变低
- **停止**：SCL 为高时，SDA 由低变高

[[I2C时序#起始条件与停止条件]] — 时序图参考。

---

## 数据收发

```c
void MyI2C_SendByte(uint8_t Byte){
    uint8_t i;
    for (i = 0; i < 8; i ++){
        MyI2C_W_SDA(!!(Byte & (0x80 >> i)));
        MyI2C_W_SCL(1);
        MyI2C_W_SCL(0);
    }
}

uint8_t MyI2C_ReceiveByte(void){
    uint8_t i, Byte = 0x00;
    MyI2C_W_SDA(1);           // 释放 SDA
    for (i = 0; i < 8; i ++){
        MyI2C_W_SCL(1);
        if (MyI2C_R_SDA() == 1){ Byte |= (0x80 >> i); }
        MyI2C_W_SCL(0);
    }
    return Byte;
}
```

- **发送**：`Byte & (0x80 >> i)` 提取最高位并依次向低位移动，高位先行
- **接收**：主机先释放 SDA（写 1 进入高阻态），在 SCL 高电平时读取，按位拼装为完整字节

[[I2C时序#发送一个字节]] — 字节发送时序图。

---

## 应答控制

```c
void MyI2C_SendAck(uint8_t AckBit){
    MyI2C_W_SDA(AckBit);
    MyI2C_W_SCL(1);
    MyI2C_W_SCL(0);
}

uint8_t MyI2C_ReceiveAck(void){
    uint8_t AckBit = 0;
    MyI2C_W_SDA(1);       // 释放 SDA，让从机控制
    MyI2C_W_SCL(1);
    AckBit = MyI2C_R_SDA();
    MyI2C_W_SCL(0);
    return AckBit;
}
```

- I2C 规定每传输 8 位数据后跟 1 位应答位
- **ACK (0)**：接收成功，可以继续
- **NACK (1)**：接收结束或异常

[[I2C时序#应答机制]] — 应答时序图。

---

## 关联知识点

- [[I2C通信简介]] — I2C 协议概述与硬件连接
- [[I2C时序]] — I2C 时序详解
- [[MPU6050]] — 基于软件 I2C 的 MPU6050 驱动实例
