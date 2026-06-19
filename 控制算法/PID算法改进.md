# PID 算法改进

> PID 基础原理参见 → [[PID控制.md|PID控制]]

标准 PID 控制器在实际工程中会遇到积分饱和、微分冲击、噪声干扰等问题，因此衍生出了多种改进方案。本文整理了 7 种常见的 PID 改进方法。

---

## 总览

| 改进方法 | 针对问题 | 核心思路 |
|---------|---------|---------|
| [[#积分限幅]] | 积分深度饱和 | 限制积分累积幅度 |
| [[#积分分离]] | 积分累积导致超调 | 大误差时关闭积分 |
| [[#变速积分]] | 积分分离的边界问题 | 误差越大积分越慢 |
| [[#微分先行]] | 目标跳变导致微分冲击 | 微分对象改为实际值 |
| [[#不完全微分]] | 噪声导致微分抖动 | 微分项加低通滤波 |
| [[#输出偏移]] | 执行器死区 | 非零输出加固定偏移 |
| [[#输入死区]] | 微小波动频繁调控 | 小误差不调控 |

---

## 1. 积分限幅（Integral Clamping）

### 要解决的问题

如果执行器因为卡住、断电、损坏等原因不能消除误差，误差积分会无限制加大，达到**深度饱和**状态。此时 PID 控制器会持续输出最大的调控力，即使后续执行器恢复正常，PID 控制器在短时间内也会维持最大的调控力，直到误差积分从深度饱和状态退出。

### 实现思路

对误差积分或积分项输出进行判断，如果幅值超过指定阈值，则进行限制。

### 代码示例

```c
Actual = Encoder_Get();

Error1 = Error0;
Error0 = Target - Actual;

ErrorInt += Error0;

if (ErrorInt > 500)  { ErrorInt = 500; }
if (ErrorInt < -500) { ErrorInt = -500; }

Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);

if (Out > 100)  { Out = 100; }
if (Out < -100) { Out = -100; }

Motor_SetPWM(Out);
```

---

## 2. 积分分离（Integral Separation）

### 要解决的问题

积分项作用一般位于调控后期，用来消除持续的误差。调控前期一般误差较大且不需要积分项作用，如果此时仍然进行积分，则调控进行到后期时，积分项可能已经累积了过大的调控力，这会导致**超调**。

### 实现思路

对误差大小进行判断：如果误差绝对值小于指定阈值，则加入积分项作用；反之，则直接将误差积分清零或不加入积分项作用。

### 代码示例

```c
Actual += Encoder_Get();

Error1 = Error0;
Error0 = Target - Actual;

if (fabs(Error0) < 50)
{
    ErrorInt += Error0;
} else {
    ErrorInt = 0;
}

Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);

if (Out > 100)  { Out = 100; }
if (Out < -100) { Out = -100; }

Motor_SetPWM(Out);
```

---

## 3. 变速积分（Variable Speed Integral）

### 要解决的问题

如果积分分离的阈值没有设定好，被控对象正好在阈值边界附近停下来，则控制器完全没有积分作用，误差不能消除。

### 实现思路

变速积分是积分分离的升级版。设计一个函数值随误差绝对值增大而减小的函数 $C$，作为系数用于调整误差积分的速度：

$$C = \frac{1}{k \cdot |error(k)| + 1}$$

系数 $k$ 控制变速的敏感度。$k$ 越大，积分速度随误差增大衰减得越快。

$$ErrorInt(k+1) = ErrorInt(k) + C \cdot error(k)$$

### 代码示例

```c
Actual += Encoder_Get();

Error1 = Error0;
Error0 = Target - Actual;

float C = 1 / (0.2 /*系数 k*/ * fabs(Error0) + 1);

ErrorInt += C * Error0;

Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);

if (Out > 100)  { Out = 100; }
if (Out < -100) { Out = -100; }

Motor_SetPWM(Out);
```

---

## 4. 微分先行（Derivative on Measurement）

### 要解决的问题

普通 PID 的微分项对误差进行微分。当目标值大幅度跳变时，误差也会瞬间大幅度跳变，这会导致微分项突然输出一个很大的调控力。如果系统的目标值频繁大幅度切换，微分项不利于系统稳定。

### 实现思路

将对误差的微分替换为对**实际值**的微分。

**普通 PID 微分项输出：**
$$d_{out}(k) = K_d \cdot (error(k) - error(k-1))$$

**微分先行 PID 微分项输出：**
$$d_{out}(k) = -K_d \cdot (actual(k) - actual(k-1))$$

由于实际值的变化一般是连续的、平滑的，微分先行可以有效避免目标值跳变带来的微分冲击。

### 代码示例

```c
Actual1 = Actual;
Actual += Encoder_Get();

Error1 = Error0;
Error0 = Target - Actual;

if (Ki != 0)
{
    ErrorInt += Error0;
} else {
    ErrorInt = 0;
}

DifOut = -Kd * (Actual - Actual1);

Out = Kp * Error0 + Ki * ErrorInt + DifOut;

if (Out > 100)  { Out = 100; }
if (Out < -100) { Out = -100; }

Motor_SetPWM(Out);
```

---

## 5. 不完全微分（Incomplete Differential）

### 要解决的问题

传感器获取的实际值经常会受到噪声干扰，而 PID 控制器中的微分项对噪声最为敏感。噪声干扰可能会导致微分项输出**抖动**，进而影响系统性能。

### 实现思路

给微分项加入一阶惯性单元（低通滤波器），滤除高频噪声的影响。

**普通 PID 微分项输出：**
$$d_{out}(k) = K_d \cdot (error(k) - error(k-1))$$

**不完全微分 PID 微分项输出：**
$$d_{out}(k) = (1 - \alpha) \cdot K_d \cdot (error(k) - error(k-1)) + \alpha \cdot d_{out}(k-1)$$

其中 $\alpha$ 为滤波系数（$0 < \alpha < 1$），$\alpha$ 越接近 1，滤波效果越强，微分响应越慢。

### 代码示例

```c
Actual += Encoder_Get();

Error1 = Error0;
Error0 = Target - Actual;

if (Ki != 0)
{
    ErrorInt += Error0;
} else {
    ErrorInt = 0;
}

float a = 0.9;
DifOut = (1 - a) * Kd * (Error0 - Error1) + a * DifOut;

Out = Kp * Error0 + Ki * ErrorInt + DifOut;

if (Out > 100)  { Out = 100; }
if (Out < -100) { Out = -100; }

Motor_SetPWM(Out);
```

---

## 6. 输出偏移（Output Offset）

### 要解决的问题

对于一些启动需要一定力度的执行器（如直流电机），若输出值较小，执行器可能完全无动作，这会引起调控误差，同时降低系统响应速度。

### 实现思路

- 若输出值为 0，则正常输出 0，不进行调控
- 若输出值非 0，则给输出值加一个固定偏移，跳过执行器无动作的阶段

$$out(k) = \begin{cases}
0, & out(k) = 0 \\
out(k) + offset, & out(k) > 0 \\
out(k) - offset, & out(k) < 0
\end{cases}$$

---

## 7. 输入死区（Input Dead Zone）

### 要解决的问题

在某些系统中，输入的目标值或实际值有微小的噪声波动，或者系统有一定的滞后，这些情况可能会导致执行器在误差很小时频繁调控，不能最终稳定下来。

### 实现思路

若误差绝对值小于一个限度，则固定输出 0，不进行调控。

$$out(k) = \begin{cases}
0, & |error(k)| < A \\
out(k), & |error(k)| \geq A
\end{cases}$$

---

### 结合示例：输入死区 + 输出偏移

输入死区和输出偏移经常配合使用：先用死区过滤小误差，再对有效输出施加偏移补偿。

```c
Actual += Encoder_Get();

Error1 = Error0;
Error0 = Target - Actual;

if (fabs(Error0) < 5)
{
    Out = 0;
}
else
{
    if (Ki != 0)
    {
        ErrorInt += Error0;
    } else {
        ErrorInt = 0;
    }

    Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);

    if (Out > 0)
    {
        Out += 6;    // 正向偏移
    }
    else if (Out < 0)
    {
        Out -= 6;    // 负向偏移
    }
    else
    {
        Out = 0;
    }
}

if (Out > 100)  { Out = 100; }
if (Out < -100) { Out = -100; }

Motor_SetPWM(Out);
```

---

## 关联知识点

- PID 基础原理 → [[PID控制.md|PID控制]]
- 位置式 PID 完整工程实现 → [[位置式PID定速控制.md|位置式PID定速控制]]
- 增量式 PID 完整工程实现 → [[增量式PID定速控制.md|增量式PID定速控制]]
- PID 输出通过 PWM 驱动执行器 → [[../定时器/PWM配置流程.md|PWM配置流程]]
- 电机控制场景配合驱动芯片 → [[../电机驱动/直流电机及TB6612.md|直流电机及TB6612]]
- 闭环控制需要速度/位置反馈 → [[../电机驱动/旋转编码器.md|旋转编码器]]
