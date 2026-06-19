# GPIO 配置

---

在 STM32 的标准外设库（Standard Peripheral Libraries）中，配置 GPIO 口的流程非常程序化，分为以下步骤。

---

## 配置流程

### 1. 开启 GPIO 外设时钟

STM32 为了节能，默认关闭所有外设时钟。在配置引脚前，必须先开启对应端口的时钟。

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
```

> F1 系列 GPIO 挂载在 APB2 总线上，使用 `RCC_APB2PeriphClockCmd`。

### 2. 定义并填充初始化结构体

标准库使用 `GPIO_InitTypeDef` 结构体来管理引脚参数，需设置三个核心成员：

| 成员           | 说明              | 示例值                                                    |
| ------------ | --------------- | ------------------------------------------------------ |
| `GPIO_Pin`   | 指定引脚编号，支持同时选中多个 | `GPIO_Pin_0`、`GPIO_Pin_0 \| GPIO_Pin_1`、`GPIO_Pin_All` |
| `GPIO_Mode`  | 引脚模式            | `GPIO_Mode_Out_PP`（推挽输出）                               |
| `GPIO_Speed` | 翻转速度（仅输出有效）     | `GPIO_Speed_50MHz`                                     |

> `GPIO_Pin` 支持按位或一次性配置多个引脚，例如 `GPIO_Pin_0 | GPIO_Pin_1 | GPIO_Pin_2`。前提是这些引脚的模式和速度相同。如需配置不同模式，须分开多次调用 `GPIO_Init`。

### 3. 调用初始化函数

将配置写入硬件寄存器：

```c
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

---

## 完整示例（PA0 推挽输出）

```c
// 1. 开启时钟 (PA口在APB2总线上)
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);

// 2. 定义结构体
GPIO_InitTypeDef GPIO_InitStructure;

// 3. 配置结构体参数
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0;          // 选择 0 号引脚
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;    // 推挽输出
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;  // 速度 50MHz

// 4. 初始化
GPIO_Init(GPIOA, &GPIO_InitStructure);

// 5. 使用 (初始化后让引脚输出高电平)
GPIO_SetBits(GPIOA, GPIO_Pin_0);
```

---

## 后续操作（读/写）

初始化完成后，通过以下函数控制引脚：

| 功能 | 函数 |
|------|------|
| 写高电平 | `GPIO_SetBits(GPIOx, GPIO_Pin_n)` |
| 写低电平 | `GPIO_ResetBits(GPIOx, GPIO_Pin_n)` |
| 读取输入 | `GPIO_ReadInputDataBit(GPIOx, GPIO_Pin_n)` |

---

参考：[[GPIO概述]]、[[GPIO输入输出模式详解]]、[[按键]]、[[RCC时钟树]]
