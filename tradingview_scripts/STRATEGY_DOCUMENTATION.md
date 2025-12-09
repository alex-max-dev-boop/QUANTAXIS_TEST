# TradingView 反转策略脚本 (Pine Script v5)
## Reversal Strategy - MFI+RSI+MACD Multi-Signal System

### 概述

这是一个专业的 TradingView Pine Script v5 反转策略，基于多信号融合系统，结合了 MFI+RSI 共振背离检测和 MACD 超买超卖判断，配合智能的盈亏比验证系统。

---

## 1. 基本配置

### 策略特性
- **策略类型**：多空双向交易 (Long & Short)
- **手续费**：万分之五（0.05%）
- **默认仓位**：可配置，默认为账户权益的 10%
- **订单类型**：市价单入场，限价单止盈，市价单止损

### 输入参数

#### 策略设置 (Strategy Settings)
| 参数名 | 默认值 | 说明 |
|-------|-------|------|
| Position Size (%) | 100 | 仓位大小，占可用资金比例 |
| Risk/Reward Ratio (Min) | 1.5 | 最小盈亏比，只在 RR > 此值时开单 |
| Max Open Trades | 1 | 最大同时开仓数，防止过度交易 |

---

## 2. 信号融合逻辑

### 2.1 双信号触发机制

策略通过两种独立的信号来判断入场时机：

#### 信号 A：MFI+RSI 共振背离检测
- 基于 MFI 和 RSI 的联动背离
- 在极值区（极度超买/超卖）检测
- 支持量化步长对齐，增强信号稳定性

#### 信号 B：MACD 超买超卖检测
- 基于 MACD 线与信号线的关系
- 检测 MACD 直方图的极值
- 更敏感的短期信号

### 2.2 K 线确认条件

入场前必须满足当前 K 线方向确认：
- **Long 入场**：当前收盘价 > 前一根 K 线收盘价（看涨确认）
- **Short 入场**：当前收盘价 < 前一根 K 线收盘价（看跌确认）

### 2.3 盈亏比验证 (RR Ratio)

这是策略的核心过滤机制：

**Long 交易盈亏比计算：**
```
Entry Price = Current Close
Stop Loss = Last Pivot Low (或固定点数)
Stop Distance = Entry Price - Stop Loss

Target Price = Entry Price + (Stop Distance × RR Ratio)
Risk/Reward = (Target - Entry) / (Entry - Stop)

仅当 Risk/Reward ≥ 设定阈值（默认 1.5）时才开单
```

**Short 交易盈亏比计算：**
```
Entry Price = Current Close
Stop Loss = Last Pivot High (或固定点数)
Stop Distance = Stop Loss - Entry Price

Target Price = Entry Price - (Stop Distance × RR Ratio)
Risk/Reward = (Entry - Target) / (Stop - Entry)

仅当 Risk/Reward ≥ 设定阈值（默认 1.5）时才开单
```

这确保了每次交易都有正期望值。

---

## 3. 指标实现与参数

### 3.1 MFI+RSI 共振背离检测

#### MFI (Money Flow Index) 计算
```
参数：
- Period (周期)：14（可配置）
- Smooth (平滑周期)：3（可配置）
- Quantization Step (量化步长)：1.0（可配置）

计算流程：
1. 计算 TP (Typical Price) = (High + Low + Close) / 3
2. 判断 TP 是否上升：Volume × (TP 上升 ? +1 : -1)
3. 对所有 Volume 加权的方向求和
4. 使用移动平均进行平滑处理
5. 对结果进行量化处理：round(value / step) × step
```

#### RSI 计算
```
参数：
- Period (周期)：14（可配置）

标准 RSI 实现：
- 衡量收盘价上升的强度
- 取值 0-100
```

#### 共振背离检测
```
Bullish Divergence Resonance 触发条件：
- MFI_Quantized < Oversold Level (-40)
- RSI_Quantized < Oversold Level (-40)
- Close < 前 L 根柱的最低点（找到下降势）
- Close > 前一根柱的收盘价（看涨确认）

Bearish Divergence Resonance 触发条件：
- MFI_Quantized > Overbought Level (+40)
- RSI_Quantized > Overbought Level (+40)
- Close > 前 L 根柱的最高点（找到上升势）
- Close < 前一根柱的收盘价（看跌确认）
```

#### MFI+RSI 参数设置表

| 参数名 | 默认值 | 范围 | 说明 |
|-------|-------|------|------|
| MFI Period | 14 | 2-50 | MFI 计算周期 |
| MFI Smooth | 3 | 1-10 | 平滑周期，减少噪音 |
| RSI Period | 14 | 2-50 | RSI 计算周期 |
| Quantization Step | 1.0 | 0.1-5.0 | 量化步长，越大过滤越强 |
| Overbought Level | 40 | 0-100 | 超买阈值（绝对值） |
| Oversold Level | -40 | -100-0 | 超卖阈值（绝对值） |
| Pivot Lookback Left (L) | 5 | 1-20 | 左侧枢轴检测周期 |
| Pivot Lookback Right (R) | 5 | 1-20 | 右侧枢轴检测周期 |
| Use Zone Filter | true | - | 仅在极值区判定背离 |

### 3.2 MACD 超买超卖检测

#### MACD 计算
```
参数：
- Fast EMA Period (快线)：8（可配置）
- Slow EMA Period (慢线)：17（可配置）
- Signal EMA Period (信号线)：9（可配置）

计算流程：
1. MACD Line = EMA(Close, Fast) - EMA(Close, Slow)
2. Signal Line = EMA(MACD Line, Signal)
3. Histogram = MACD Line - Signal Line
```

#### 超买超卖判断
```
is_oversold 触发条件：
- MACD Line < Signal Line（下降）
- Histogram 处于 20 周期最低值的 80% 以下

is_overbought 触发条件：
- MACD Line > Signal Line（上升）
- Histogram 处于 20 周期最高值的 80% 以上
```

#### MACD 参数设置表

| 参数名 | 默认值 | 范围 | 说明 |
|-------|-------|------|------|
| MACD Fast | 8 | 2-50 | 快速 EMA 周期 |
| MACD Slow | 17 | 2-50 | 慢速 EMA 周期 |
| MACD Signal | 9 | 2-50 | 信号线 EMA 周期 |

---

## 4. 入场逻辑

### 4.1 Long 入场条件

```
IF (bullDivResonance OR is_oversold)
   AND Current_Close > Previous_Close
   AND Risk/Reward Ratio >= 1.5
THEN
   Enter Long Position
END
```

**具体步骤：**
1. **触发信号**：MFI+RSI 共振看涨背离 或 MACD 超卖
2. **K 线确认**：当前收盘价 > 前一根 K 线收盘价
3. **寻找前低**：在历史数据中查找最近的 Pivot Low（前 5 根柱的最低点）
4. **计算止损**：Stop Loss = Pivot Low（或如果没有 Pivot，使用固定点数）
5. **计算止盈**：Target = Entry + (Entry - Stop) × RR Ratio
6. **验证盈亏比**：只有当 RR ≥ 1.5 时才确认开单
7. **开仓**：以市价单入场，设置止盈和止损

### 4.2 Short 入场条件

```
IF (bearDivResonance OR is_overbought)
   AND Current_Close < Previous_Close
   AND Risk/Reward Ratio >= 1.5
THEN
   Enter Short Position
END
```

**具体步骤：**
1. **触发信号**：MFI+RSI 共振看跌背离 或 MACD 超买
2. **K 线确认**：当前收盘价 < 前一根 K 线收盘价
3. **寻找前高**：在历史数据中查找最近的 Pivot High（前 5 根柱的最高点）
4. **计算止损**：Stop Loss = Pivot High（或如果没有 Pivot，使用固定点数）
5. **计算止盈**：Target = Entry - (Stop - Entry) × RR Ratio
6. **验证盈亏比**：只有当 RR ≥ 1.5 时才确认开单
7. **开仓**：以市价单入场，设置止盈和止损

---

## 5. 出场逻辑

### 5.1 止损和止盈

**Long 交易：**
- **止损**：Pivot Low（最近的前低）或固定点数（默认 50）
- **止盈**：根据盈亏比计算得出的目标价

**Short 交易：**
- **止损**：Pivot High（最近的前高）或固定点数（默认 50）
- **止盈**：根据盈亏比计算得出的目标价

### 5.2 可选：跟踪止损（Trail Stop）

如需启用跟踪止损功能，可通过参数调整：
- 启用 `Use Trailing Stop` 选项
- 设置 `Trailing Stop (%)` - 默认 2%

---

## 6. 可视化

### 6.1 图表标记

脚本提供了详细的可视化标记，帮助您理解策略的决策过程：

#### 入场信号标记
- **Long Entry**：绿色上三角形，显示在蜡烛图下方，标注 "BUY"
- **Short Entry**：红色下三角形，显示在蜡烛图上方，标注 "SELL"

#### 价格水平线
- **Entry Price**：当前仓位的入场价（绿色实线 Long / 红色实线 Short）
- **Stop Loss**：止损价（红色虚线 Long / 绿色虚线 Short）
- **Take Profit**：止盈价（蓝色虚线）

#### 枢轴点
- **Last Pivot High**：橙色阶梯线，显示最近的前高
- **Last Pivot Low**：紫色阶梯线，显示最近的前低

#### 背景高亮
- 入场信号触发时，蜡烛图背景被高亮显示
- 绿色背景：Long 信号
- 红色背景：Short 信号

### 6.2 指标面板

脚本在图表下方显示：
1. **MFI Quantized**：蓝色线，MFI 量化值
2. **RSI Quantized**：橙色线，RSI 量化值
3. **MACD Histogram**：绿/红柱状图，MACD 动量

### 6.3 自定义可视化

所有可视化元素都可以通过参数控制：
- `Show Signals`：显示/隐藏入场信号标记
- `Show Pivot Points`：显示/隐藏枢轴点
- `Show R/R Lines`：显示/隐藏风险/回报线

---

## 7. 参数调整指南

### 7.1 保守交易 (Conservative)

适合风险承受度较低、要求较高胜率的交易者：

```
MFI Period: 14
MFI Smooth: 5
RSI Period: 14
Quantization Step: 2.0  (← 增加，过滤更强)
Overbought Level: 50   (← 提高，信号更少)
Oversold Level: -50    (← 降低，信号更少)
Pivot Lookback: 7-10   (← 增加，使用更长期的枢轴)
Risk/Reward Ratio: 2.0-2.5  (← 提高最小盈亏比)
Position Size: 5-7%    (← 减少仓位)
```

### 7.2 激进交易 (Aggressive)

适合风险承受度较高、追求更多交易机会的交易者：

```
MFI Period: 10
MFI Smooth: 2
RSI Period: 10
Quantization Step: 0.5  (← 减少，信号更敏感)
Overbought Level: 30    (← 降低，信号更多)
Oversold Level: -30     (← 提高，信号更多)
Pivot Lookback: 3-4     (← 减少，使用短期枢轴)
Risk/Reward Ratio: 1.0-1.2  (← 降低最小盈亏比)
Position Size: 15-20%   (← 增加仓位)
MACD Fast: 5
MACD Slow: 13
MACD Signal: 5
```

### 7.3 平衡交易 (Balanced)

默认参数已经设置为平衡方案，适合大多数市场。

---

## 8. 使用说明

### 8.1 导入到 TradingView

1. 打开 TradingView 的 Pine Script 编辑器
2. 创建新的 Script，选择 "Strategy"
3. 将脚本内容完整复制粘贴
4. 点击 "Save" 保存脚本
5. 点击 "Add to Chart" 添加到图表

### 8.2 配置参数

1. 在 "Strategy Settings" 选项卡中调整参数
2. 设置合适的 "Position Size" 和 "Risk/Reward Ratio"
3. 根据交易品种调整 MFI、RSI 和 MACD 参数

### 8.3 进行回测

1. 点击图表上的 "Strategy" 面板
2. 选择回测时间范围和账户初始资金
3. 观察回测统计数据（胜率、夏普比率、最大回撤等）
4. 根据结果微调参数

### 8.4 实盘交易

1. 确保已经进行了充分的回测验证
2. 在模拟账户中小规模测试一段时间
3. 始终使用合理的仓位（建议 2-5%）
4. 监控止损和止盈执行情况
5. 定期检查策略表现，必要时调整参数

---

## 9. 策略优势与风险

### 9.1 优势

1. **多信号融合**：结合 MFI、RSI、MACD 三个指标，降低虚假信号
2. **严格的 RR 验证**：只在盈亏比 > 1.5 时交易，保证正期望值
3. **动态止损**：基于枢轴点的智能止损，而非固定点数
4. **双向交易**：可以在上升和下降趋势中都获利
5. **完整的参数配置**：可根据不同品种和时间框架调整
6. **清晰的可视化**：便于理解和监控策略执行

### 9.2 风险

1. **指标滞后性**：所有技术指标都存在滞后，可能错过快速反转
2. **枢轴点依赖**：如果市场缺乏明显的枢轴点，止损可能过大
3. **趋势市场表现**：在强势趋势中，反转信号可能频繁被打止损
4. **参数敏感性**：参数设置不当可能导致过度交易或信号不足
5. **系统性风险**：任何系统化策略都无法避免黑天鹅事件

---

## 10. 常见问题

### Q1：如何处理信号过多的情况？
**A**：增加 Quantization Step、提高 Overbought/Oversold 阈值、增加 Pivot Lookback 周期。

### Q2：如何处理信号太少的情况？
**A**：减少 Quantization Step、降低 Overbought/Oversold 阈值、减少 Pivot Lookback 周期。

### Q3：如何选择适合的 Risk/Reward Ratio？
**A**：默认 1.5 是比较平衡的选择。如果想要更保守，可以提高到 2.0 或以上；如果想要更激进，可以降低到 1.0-1.2。

### Q4：为什么有些信号没有入场？
**A**：可能是因为：
- 当前 K 线方向不符合信号方向
- 计算出的 RR Ratio 低于设定的最小值
- 没有有效的前高/前低作为止损

### Q5：如何处理止损被打但后来又趋势反转的情况？
**A**：这是正常的。任何止损都会被打。重要的是保证盈亏比 > 1.5，这样即使胜率只有 40%，你仍然能获利。

### Q6：可以用于什么时间框架？
**A**：策略通用于任何时间框架（1分钟到月线）。建议在 15 分钟以上的时间框架上使用，以减少虚假信号。

---

## 11. 更新日志

### Version 1.0 (初版)
- ✅ 实现 MFI+RSI 共振背离检测
- ✅ 实现 MACD 超买超卖检测
- ✅ 实现盈亏比验证系统
- ✅ 实现智能止损止盈
- ✅ 完整的可视化标记
- ✅ 详细的参数配置

---

## 12. 联系与支持

本策略由 QUANTAXIS 开发和维护。
- 项目地址：https://github.com/QUANTAXIS/QUANTAXIS
- 问题报告：请提交 Issue 或 Pull Request

---

**免责声明**：本策略仅供学习和研究使用。任何使用本策略进行的交易都由使用者自行承担风险。过去的表现不代表未来的结果。在使用任何交易策略前，请确保您理解其原理，并在模拟账户中充分测试。
