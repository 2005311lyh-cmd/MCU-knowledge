软件模拟 SPI（Bit-Banging）通过 GPIO 引脚电平翻转来模拟 SPI 时序，不依赖硬件 SPI 外设，可任意选择引脚。

---

## GPIO 初始化

使用 PA4（SS）、PA5（SCK）、PA7（MOSI）为推挽输出，PA6（MISO）为上拉输入。

```c
#include "stm32f10x.h"                  // Device header

void MySPI_W_SS(uint8_t BitValue){
    GPIO_WriteBit(GPIOA, GPIO_Pin_4, (BitAction)BitValue);
}

void MySPI_W_SCK(uint8_t BitValue){
    GPIO_WriteBit(GPIOA, GPIO_Pin_5, (BitAction)BitValue);
}

void MySPI_W_MOSI(uint8_t BitValue){
    GPIO_WriteBit(GPIOA, GPIO_Pin_7, (BitAction)BitValue);
}

uint8_t MySPI_R_MISO(void){
    return GPIO_ReadInputDataBit(GPIOA, GPIO_Pin_6);
}

void MySPI_Init(void){
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
    
    GPIO_InitTypeDef GPIO_InitStructure;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_4 | GPIO_Pin_5 | GPIO_Pin_7;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);
    
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_6;
    GPIO_Init(GPIOA, &GPIO_InitStructure);
    
    MySPI_W_SS(1);   // 默认拉高片选
    MySPI_W_SCK(0);  // 默认低电平（CPOL=0）
}
```

---

## 起始 / 终止条件

```c
void MySPI_Start(void){
    MySPI_W_SS(0);  // 拉低片选，开始通信
}

void MySPI_Stop(void){
    MySPI_W_SS(1);  // 拉高片选，结束通信
}
```

---

## 核心：交换一个字节（模式 0）

模式 0：空闲 SCK=0，上升沿采样（从机在上升沿读取 MOSI），下降沿移位输出。

```c
uint8_t MySPI_SwapByte(uint8_t ByteSend){
    uint8_t i;
    for(i = 0; i < 8; i++){
        MySPI_W_MOSI(ByteSend & 0x80);   // MSB 先行
        ByteSend <<= 1;
        MySPI_W_SCK(1);                   // 上升沿，从机采样 MOSI
        if(MySPI_R_MISO() == 1){
            ByteSend |= 0x01;             // 读取 MISO 放在最低位
        }
        MySPI_W_SCK(0);                   // 下降沿，准备下一位
    }
    return ByteSend;
}
```

**关键点**：
- **MSB First**：SPI 通常高位先行，通过 `ByteSend & 0x80` 取出最高位
- **全双工交换**：发送一位的同时接收一位，数据存入同一字节的不同位
- **模式 0 时序**：详见 [[SPI时序#模式 0（CPOL=0, CPHA=0）— 最常用]]

---

## 关联知识点

- [[SPI通信简介#SPI 四种模式（CPOL / CPHA）]] — SPI 模式定义
- [[SPI时序]] — 时序图解
- [[W25Q64]] — 基于本驱动的 SPI Flash 设备示例

---
