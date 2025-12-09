# Pine Script 参数预设配置

这个文档包含了多种预设的参数组合，可以根据不同的交易风格和市场条件快速调整。

## 快速使用指南

在 TradingView 的 Strategy 面板中，依次设置以下参数即可：

---

## 预设 1：超保守 (Ultra Conservative)

**适用场景**：高风险市场、新手交易者、资金管理严格

```
Position Size (%): 2
Risk/Reward Ratio (Min): 2.5

MFI Period: 20
MFI Smooth: 5
RSI Period: 20
Quantization Step: 2.5
Overbought Level: 50
Oversold Level: -50
Pivot Lookback Left: 8
Pivot Lookback Right: 8
Use Zone Filter: true

MACD Fast: 10
MACD Slow: 20
MACD Signal: 10

Stop Loss (points): 100
Use Trailing Stop: false
```

**预期表现**：
- ✅ 最少的交易次数
- ✅ 最高的胜率
- ✅ 每次交易风险最小
- ❌ 收益相对较少
- ❌ 可能错过部分机会

---

## 预设 2：保守 (Conservative)

**适用场景**：稳定增长、中等风险承受、有经验的交易者

```
Position Size (%): 5
Risk/Reward Ratio (Min): 2.0

MFI Period: 14
MFI Smooth: 4
RSI Period: 14
Quantization Step: 1.5
Overbought Level: 45
Oversold Level: -45
Pivot Lookback Left: 6
Pivot Lookback Right: 6
Use Zone Filter: true

MACD Fast: 8
MACD Slow: 17
MACD Signal: 9

Stop Loss (points): 75
Use Trailing Stop: false
```

**预期表现**：
- ✅ 信号可靠，虚假信号较少
- ✅ 较高的胜率（50%-60%）
- ✅ 稳定的收益
- ⚠️ 交易频率中等

---

## 预设 3：平衡 (Balanced) - 默认推荐

**适用场景**：通用配置、大多数市场和时间框架

```
Position Size (%): 10
Risk/Reward Ratio (Min): 1.5

MFI Period: 14
MFI Smooth: 3
RSI Period: 14
Quantization Step: 1.0
Overbought Level: 40
Oversold Level: -40
Pivot Lookback Left: 5
Pivot Lookback Right: 5
Use Zone Filter: true

MACD Fast: 8
MACD Slow: 17
MACD Signal: 9

Stop Loss (points): 50
Use Trailing Stop: false
```

**预期表现**：
- ✅ 风险与收益平衡
- ✅ 中等胜率（45%-55%）
- ✅ 适应多种市场环境
- ✅ 交易频率适中

---

## 预设 4：激进 (Aggressive)

**适用场景**：追求高收益、高风险承受、经验丰富的交易者

```
Position Size (%): 15
Risk/Reward Ratio (Min): 1.2

MFI Period: 10
MFI Smooth: 2
RSI Period: 10
Quantization Step: 0.8
Overbought Level: 35
Oversold Level: -35
Pivot Lookback Left: 4
Pivot Lookback Right: 4
Use Zone Filter: true

MACD Fast: 6
MACD Slow: 15
MACD Signal: 8

Stop Loss (points): 30
Use Trailing Stop: true
Trailing Stop (%): 2.0
```

**预期表现**：
- ✅ 更多的交易机会
- ✅ 更高的收益潜力
- ⚠️ 较多的虚假信号
- ⚠️ 较低的胜率（40%-50%）
- ⚠️ 更高的回撤

---

## 预设 5：超激进 (Ultra Aggressive)

**适用场景**：高频交易、波动市场、对冲交易者

```
Position Size (%): 20
Risk/Reward Ratio (Min): 1.0

MFI Period: 7
MFI Smooth: 1
RSI Period: 7
Quantization Step: 0.5
Overbought Level: 30
Oversold Level: -30
Pivot Lookback Left: 3
Pivot Lookback Right: 3
Use Zone Filter: false

MACD Fast: 5
MACD Slow: 13
MACD Signal: 5

Stop Loss (points): 20
Use Trailing Stop: true
Trailing Stop (%): 1.5
```

**预期表现**：
- ✅ 最多的交易次数
- ✅ 最高的收益潜力
- ❌ 许多虚假信号
- ❌ 最低的胜率（30%-40%）
- ❌ 最大的回撤风险

---

## 预设 6：趋势跟踪 (Trend Following)

**适用场景**：明确的趋势市场、较长时间框架

```
Position Size (%): 8
Risk/Reward Ratio (Min): 2.0

MFI Period: 20
MFI Smooth: 5
RSI Period: 20
Quantization Step: 2.0
Overbought Level: 50
Oversold Level: -50
Pivot Lookback Left: 10
Pivot Lookback Right: 5
Use Zone Filter: true

MACD Fast: 10
MACD Slow: 25
MACD Signal: 10

Stop Loss (points): 80
Use Trailing Stop: true
Trailing Stop (%): 2.5
```

---

## 预设 7：反转专家 (Reversal Expert)

**适用场景**：专注反转交易、短期波段、小时图以下

```
Position Size (%): 12
Risk/Reward Ratio (Min): 1.3

MFI Period: 9
MFI Smooth: 2
RSI Period: 9
Quantization Step: 0.7
Overbought Level: 38
Oversold Level: -38
Pivot Lookback Left: 3
Pivot Lookback Right: 3
Use Zone Filter: true

MACD Fast: 6
MACD Slow: 15
MACD Signal: 8

Stop Loss (points): 35
Use Trailing Stop: true
Trailing Stop (%): 1.8
```

---

## 预设 8：日内短线 (Day Trading)

**适用场景**：日内交易、波动性高的品种、5分钟-15分钟图表

```
Position Size (%): 5
Risk/Reward Ratio (Min): 1.2

MFI Period: 7
MFI Smooth: 1
RSI Period: 7
Quantization Step: 0.5
Overbought Level: 32
Oversold Level: -32
Pivot Lookback Left: 3
Pivot Lookback Right: 2
Use Zone Filter: false

MACD Fast: 5
MACD Slow: 13
MACD Signal: 5

Stop Loss (points): 15
Use Trailing Stop: true
Trailing Stop (%): 1.5
```

---

## 预设 9：摇摆交易 (Swing Trading)

**适用场景**：4小时图、日图交易、中期持仓

```
Position Size (%): 10
Risk/Reward Ratio (Min): 1.8

MFI Period: 18
MFI Smooth: 4
RSI Period: 18
Quantization Step: 1.2
Overbought Level: 42
Oversold Level: -42
Pivot Lookback Left: 7
Pivot Lookback Right: 7
Use Zone Filter: true

MACD Fast: 9
MACD Slow: 19
MACD Signal: 10

Stop Loss (points): 60
Use Trailing Stop: true
Trailing Stop (%): 2.0
```

---

## 预设 10：位置交易 (Position Trading)

**适用场景**：日图以上、长期持仓、大级别反转

```
Position Size (%): 15
Risk/Reward Ratio (Min): 2.5

MFI Period: 25
MFI Smooth: 5
RSI Period: 25
Quantization Step: 2.0
Overbought Level: 55
Oversold Level: -55
Pivot Lookback Left: 12
Pivot Lookback Right: 12
Use Zone Filter: true

MACD Fast: 12
MACD Slow: 26
MACD Signal: 12

Stop Loss (points): 150
Use Trailing Stop: true
Trailing Stop (%): 3.0
```

---

## 参数调整的通用原则

### 增加信号可靠性
1. ↑ 增加平滑周期（Smooth）
2. ↑ 增加量化步长（Quantization Step）
3. ↑ 调整超买/超卖阈值远离中线
4. ↓ 减少枢轴回溯周期（更严格）
5. ✓ 启用区域过滤（Zone Filter）

### 增加信号频率
1. ↓ 减少平滑周期
2. ↓ 减少量化步长
3. ↓ 调整超买/超卖阈值接近中线
4. ↑ 增加枢轴回溯周期
5. ✗ 禁用区域过滤

### 改善特定市场
**强势上升趋势**：
- 调整 RSI Period ↓（更敏感）
- 调整 Oversold Level ↑（更容易触发）

**强势下降趋势**：
- 调整 RSI Period ↓（更敏感）
- 调整 Overbought Level ↓（更容易触发）

**震荡市场**：
- 调整 Quantization Step ↑（减少噪音）
- 启用 Zone Filter（只在极值交易）
- 调整 MACD 周期 ↑（平滑化）

---

## 如何创建自己的预设

1. **从平衡预设开始**：使用预设 3 作为基础
2. **单一参数调整**：每次只改变一个参数，观察效果
3. **记录变化**：记下每个参数的影响
4. **组合优化**：将有效的调整组合在一起
5. **回测验证**：在历史数据中充分验证
6. **实盘测试**：先在模拟账户中小规模测试

---

## 参数关键字段速查表

| 字段 | 影响 | 说明 |
|------|------|------|
| Position Size | 风险大小 | 越大越激进，越小越保守 |
| RR Ratio | 交易频率 | 越低越多，越高越少 |
| MFI/RSI Period | 指标敏感度 | 越小越敏感，越大越滞后 |
| Quantization Step | 信号稳定性 | 越大越稳定，越小越敏感 |
| Overbought/Oversold | 极值定义 | 越极端越少信号 |
| Pivot Lookback | 止损范围 | 越大越宽松，越小越严格 |
| Zone Filter | 信号质量 | 启用=更少但更优信号 |
| MACD Period | 动量敏感度 | 周期越小越快速反应 |
| Trailing Stop | 利润保护 | 启用=更好的利润保护 |

---

**建议**：
1. 初期使用预设 3（平衡）进行学习和测试
2. 根据个人风险承受度选择适合的预设
3. 在实盘前至少进行 2-4 周的模拟测试
4. 定期评估策略表现并调整参数
5. 不要过度优化参数（过度拟合的风险）
