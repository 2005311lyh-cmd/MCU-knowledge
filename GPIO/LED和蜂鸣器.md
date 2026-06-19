# LED和蜂鸣器

---

## LED

LED（发光二极管），正向通电点亮，反向通电不亮。

### LED翻转示例

```c
void LED1_Turn(void){
    if(GPIO_ReadOutputDataBit(GPIOA, GPIO_Pin_1) == 0){
        GPIO_SetBits(GPIOA, GPIO_Pin_1);
    } else {
        GPIO_ResetBits(GPIOA, GPIO_Pin_1);
    }
}
```

通过 `GPIO_ReadOutputDataBit()` 读取输出数据寄存器实现电平翻转，无需额外变量记录状态。参考：[[GPIO配置]]

---

## 蜂鸣器

### 有源蜂鸣器（Active Buzzer）

内部自带**振荡源**，只需给额定直流电压（如 3.3V 或 5V），内部振荡器即产生固定频率驱动振动板发声。**给电即响**，频率不可变。

### 无源蜂鸣器（Passive Buzzer）

内部不带振荡源，本质像一个微型喇叭。需单片机不断翻转GPIO口电平产生**方波（PWM）**驱动发声，调整PWM频率可发出不同音调。

参考：[[GPIO概述]]、[[定时器/输出比较]]（无源蜂鸣器可通过PWM控制发声频率）
