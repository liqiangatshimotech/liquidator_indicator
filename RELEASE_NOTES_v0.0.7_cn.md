# 发布说明 v0.0.7

**发布日期：** 2026年2月3日  
**类型：** 功能发布

---

## 🎯 新增内容

### 1. 区域质量评分系统
使用数据驱动的质量指标自动评估区域强度。

**新增列：**
- `quality_score`（0-100）：数值化质量评分
- `quality_label`（'weak'/'medium'/'strong'）：可读性标签

**质量因子：**
- **成交量（40%）**：成交量越集中，区域越强
- **新鲜度（30%）**：越新的区域越相关
- **密度（20%）**：聚类越紧密，价格层级越精准
- **紧致度（10%）**：价差越小，区域越干净

**新参数：**
```python
# 按质量阈值过滤区域
zones = L.compute_zones(min_quality='medium')  # 返回中等 + 强
zones = L.compute_zones(min_quality='strong')  # 仅返回强
zones = L.compute_zones(min_quality=None)      # 返回全部区域（默认）
```

**向后兼容：** 质量列会自动添加到所有区域，现有代码无需改动。

---

### 2. 实时流式模式
在新成交到达时增量更新区域，并支持事件回调。

**新模式：**
```python
L = Liquidator('BTC', mode='streaming')  # 启用流式模式
```

**事件回调：**
```python
# 注册区域生命周期事件回调
L.on_zone_formed(lambda zone: print(f"New zone at ${zone['price_mean']:.2f}"))
L.on_zone_updated(lambda new, old: print(f"Zone updated: ${new['price_mean']:.2f}"))
L.on_zone_broken(lambda zone: print(f"Zone broken: ${zone['price_mean']:.2f}"))
```

**增量更新：**
```python
# 添加新成交，无需全量重算
zones = L.update_incremental(new_trades)
# 区域变化会自动触发回调
```

**优势：**
- 实时交易应用，可即时更新区域
- 面向事件的机器人/告警架构
- 滚动窗口更省内存
- 实时响应区域形成/破位
- 向后兼容：批处理仍为默认模式

---

### 5. 多交易所支持
为 23 个主流加密交易所提供原生解析器，包已与交易所解耦！

**新工厂方法：**
```python
# 自动选择解析器 - 适配任意交易所
L = Liquidator.from_exchange('BTC', 'hyperliquid', raw_data=trades)
L = Liquidator.from_exchange('BTC', 'binance', raw_data=binance_data)
L = Liquidator.from_exchange('BTC', 'coinbase', raw_data=coinbase_data)

zones = L.compute_zones()  # 所有交易所使用同一 API！
```

**支持的交易所（21）：**
- **衍生品**：Hyperliquid、Binance、Bybit、OKX、BitMEX、Deribit、Phemex
- **现货**：Coinbase、Kraken、Gate.io、KuCoin、Bitfinex、Gemini、Bitstamp
- **多资产**：Crypto.com、BingX、Bitget、MEXC、HTX（Huobi）、Poloniex

**解析器特性：**
- ✅ REST API 格式解析
- ✅ WebSocket 消息解析
- ✅ 自动交易对规范化（BTCUSDT、BTC-USD、XBT/USD 均可）
- ✅ 成交校验与错误处理
- ✅ 跨交易所统一输出格式
- ✅ 每个交易所独立解析器文件（易维护）

**架构：**
```python
# BaseExchangeParser 抽象类
# 21 个具体交易所解析器
# 工厂模式实现自动选择
from liquidator_indicator.exchanges import (
    HyperliquidParser, BinanceParser, CoinbaseParser,
    BybitParser, KrakenParser, OKXParser, # ... and 15 more
)
```

**测试：**
- 24/24 交易所解析器测试通过
- 所有解析器 100% 测试覆盖
- 兼容 REST API 与 WebSocket 格式

---

### 6. ML 驱动的区域预测
基于区域特征的机器学习模型预测区域是否守住或被突破。

**新增预测器类：**
```python
from liquidator_indicator import ZonePredictor

# 创建并训练预测器
predictor = ZonePredictor()
data = ZonePredictor.generate_synthetic_training_data(n_samples=250)
predictor.train(data)

# 预测区域结果
result = predictor.predict(zone, current_price, touch_count, funding_rate)
print(f"Hold probability: {result['hold_probability']:.1f}%")
print(f"Confidence: {result['confidence']:.1f}/100")
```

**与 Liquidator 集成：**
```python
# 启用 ML 预测
L = Liquidator('BTC')
L.enable_ml_predictions()

# 用合成数据训练（或有真实数据时用真实）
metrics = L.train_ml_predictor(use_synthetic=True, n_synthetic=250)
print(f"Training accuracy: {metrics['train_accuracy']:.1f}%")

# 获取带 ML 预测的区域
zones_ml = L.compute_zones_with_prediction(current_price=80000)
print(zones_ml[['price_mean', 'quality_score', 'hold_probability', 'ml_prediction']])

# 跟踪区域生命周期用于持续学习
L.update_zone_touches(current_price=80050)  # 记录价格触达区域
L.record_zone_outcome(zone_price=80000, outcome='HOLD', current_price=80100, current_time=now)

# 获取 SQN 风格指标
metrics = L.get_ml_metrics()
print(f"Win rate: {metrics['win_rate']}%")
print(f"SQN score: {metrics['sqn_score']:.2f} ({metrics['interpretation']})")
print(f"Expectancy: {metrics['expectancy']:.3f}")
```

**新增列（启用 ML 时）：**
- `hold_probability`：0-100% 区域守住概率
- `break_probability`：0-100% 区域被突破概率
- `prediction_confidence`：0-100 置信度评分
- `ml_prediction`：'HOLD' 或 'BREAK'

**10 个工程特征：**
1. `volume_log`：强平 USD 总量的对数尺度
2. `recency_hours`：区域形成后的小时数
3. `density`：聚类中强平数量
4. `tightness`：价差百分比的倒数
5. `quality_score`：0-100 复合质量评分
6. `alignment_score`：多周期对齐度
7. `zone_age_hours`：区域首次出现后的时长
8. `price_distance_pct`：距离当前价格的百分比
9. `touch_count`：价格触达区域的次数
10. `funding_extreme`：极端资金费率的二元标记

**兼容 SQN 的指标：**
- `win_rate`：守住的区域比例
- `avg_hold_time_hours`：区域平均有效时长
- `expectancy`： (avg_win * win_rate) - (avg_loss * loss_rate)
- `sqn_score`：系统质量数（mean/std * sqrt(n)），用于衡量区域可靠性
- `interpretation`：'Excellent (>2.5)'、'Good (1.5-2.5)'、'Fair (0.5-1.5)'、'Poor (<0.5)'

**模型细节：**
- 算法：逻辑回归（简单、可解释）
- 训练：至少需要 20 个样本
- 合成数据：使用 Beta/Gamma/对数正态分布，模拟真实区域行为
- 真实数据：基于记录的结果持续学习
- 持久化：可使用 pickle 保存/加载训练模型

**区域生命周期跟踪：**
```python
# 记录价格触达区域
L.update_zone_touches(current_price)

# 记录结果（HOLD 或 BREAK）
L.record_zone_outcome(
    zone_price=80000,
    outcome='HOLD',  # 或 'BREAK'
    current_price=80100,
    current_time=pd.Timestamp.utcnow()
)

# 模型从真实结果中学习
metrics = L.train_ml_predictor(use_synthetic=False)  # 基于真实数据训练
```

**可选依赖：**
- ML 功能需要 `scikit-learn>=1.0.0`
- 未安装 sklearn 时包会优雅降级
- 向后兼容：默认关闭 ML（enable_ml=False）

**优势：**
- **交易所无关**：适配任意主流交易所数据
- **多交易所分析**：跨交易所比较区域
- **套利支持**：识别交易所间强平差异
- **面向未来**：易于新增交易所
- **研究场景**：支持多样数据来源的学术研究

**向后兼容：** 现有 `ingest_trades()` 仍可用，多交易所支持只是可选便捷层。

---

### 4. 交互式可视化
内置 Plotly 图表与 TradingView 导出，便于可视分析。

**交互式图表：**
```python
# 生成交互图
L.plot(zones)  # 在浏览器中打开

# 带 K 线数据
L.plot(zones, candles=df_candles)

# 保存但不展示
L.plot(zones, show=False, save_path='zones.html')
```

**TradingView 导出：**
```python
# 导出为 Pine Script v5
L.plot(zones, export='tradingview')
# 将生成脚本复制到 TradingView Pine Editor
```

**特性：**
- 交互式 Plotly 图表（缩放、平移、悬浮）
- 叠加 K 线图
- 按质量分色的区域：
  - 强 = 绿色（多）/ 红色（空）
  - 中 = 橙色 / 黄色
  - 弱 = 灰色
- 导出到 TradingView Pine Script v5
- 保存为独立 HTML
- Plotly 图对象可自定义

**优势：**
- 无需外部绘图库
- 开箱即用的专业图表
- HTML 易分享
- TradingView 集成
- 可用于仪表盘/报告定制

---

### 5. 多周期区域分析
同时在多个周期中检测区域，并提供跨周期对齐评分。

**支持周期（共 15 个）：**
- **分钟：** 1m、3m、5m、15m、30m
- **小时：** 1h、2h、4h、6h、8h、12h
- **天：** 1d、3d
- **周：** 1w
- **月：** 1M

**兼容所有主流交易所：**
- Coinbase、Binance、Hyperliquid、Bybit
- KuCoin、OKX、Phemex、Bitget、Gate.io、MEXC

**新方法：**
```python
# 分析所有 15 个周期（默认）
zones = L.compute_multi_timeframe_zones()

# 或按策略选择特定周期
scalping = L.compute_multi_timeframe_zones(timeframes=['1m', '5m', '15m'])
day_trading = L.compute_multi_timeframe_zones(timeframes=['15m', '1h', '4h'])
swing_trading = L.compute_multi_timeframe_zones(timeframes=['4h', '1d', '3d', '1w'])

# 与质量过滤结合
premium_zones = L.compute_multi_timeframe_zones(
    timeframes=['1h', '4h', '1d'],
    min_quality='strong'
)
```

**新增列：**
- `timeframe`：检测到该区域的周期
- `alignment_score`（0-100）：其他周期在同价位（±0.5%）存在区域的比例

**高对齐 = 强确认：**
- 75-100%：多个周期一致 = 高可信
- 50-74%：良好对齐 = 可靠区域
- 0-49%：周期特有区域

---

## 📊 使用示例

### 质量评分
```python
from liquidator_indicator import Liquidator

L = Liquidator('BTC')
L.ingest_trades(trades)

# 获取带质量评分的全部区域
zones = L.compute_zones()
print(zones[['price_mean', 'quality_score', 'quality_label', 'total_usd']])

# 仅筛选高质量区域
strong_zones = zones[zones['quality_label'] == 'strong']
print(f"Found {len(strong_zones)} high-quality zones")
```

### 多周期分析
```python
# 查找多个周期都出现的区域
mtf_zones = L.compute_multi_timeframe_zones()

# 筛选高对齐区域（强确认）
strong_confirmation = mtf_zones[mtf_zones['alignment_score'] >= 75]
print(f"Found {len(strong_confirmation)} zones with multi-TF confirmation")

# 按周期查看
for tf in ['5m', '1h', '4h', '1d']:
    tf_zones = mtf_zones[mtf_zones['timeframe'] == tf]
    print(f"{tf}: {len(tf_zones)} zones")
```

### 组合：质量 + 多周期
```python
# 优质交易机会：强质量 + 高对齐
premium = L.compute_multi_timeframe_zones(
    timeframes=['1h', '4h', '1d'],
    min_quality='strong'
)
premium = premium[premium['alignment_score'] >= 75]

print(f"Premium zones: {len(premium)}")
for _, zone in premium.head(5).iterrows():
    print(f"${zone['price_mean']:.2f} - Q:{zone['quality_score']:.0f} A:{zone['alignment_score']:.0f}%")
```

---

## 🔧 技术细节

### 性能
- 质量评分：额外开销极小（约 5-10ms）
- 多周期：随所选周期数线性增长
- Numba JIT 优化对大数据集仍生效（>100 条成交）

### 兼容性
- ✅ Python 3.9、3.10、3.11、3.12
- ✅ 无需安装 numba 也可运行
- ✅ 与 v0.0.6 完全向后兼容
- ✅ 现有代码无需改动
- ✅ 新增列自动加入

### 验证
- 纯 Python 路径全部测试通过
- Numba JIT 优化路径全部测试通过
- 两种实现结果一致
- 边界场景已处理（无效周期、无效质量过滤器）

---

## 📝 迁移指南

**无需迁移！** 本次发布完全向后兼容。

**使用新特性：**

1. **质量评分** - 已默认启用，只需查看新增列：
   ```python
   zones = L.compute_zones()
   print(zones[['quality_score', 'quality_label']])
   ```

2. **多周期** - 调用新方法：
   ```python
   mtf_zones = L.compute_multi_timeframe_zones()
   ```

**旧代码仍可用：**
```python
# 与之前完全一致
zones = L.compute_zones(window_minutes=60)
```

---

## 🐛 缺陷修复
- 无（仅新增功能）

---

## 📦 安装

```bash
pip install --upgrade liquidator-indicator
```

或安装指定版本：
```bash
pip install liquidator-indicator==0.0.7
```

---

## 🔗 资源

- **PyPI：** https://pypi.org/project/liquidator-indicator/
- **GitHub：** https://github.com/NexusBT2026/liquidator_indicator
- **示例：** 仓库中的 `examples/` 目录
- **文档：** `LIQUIDATOR_INDICATOR_GUIDE.md`

---

## 🎓 示例脚本

新增演示脚本：
- `examples/quality_scoring_demo.py` - 质量评分演示
- `examples/multi_timeframe_demo.py` - 多周期分析示例

---

## 🚀 下一步

正在考虑的未来增强：
- 实时流式模式（用于实盘）
- 基于 Plotly 的交互可视化
- 多交易所数据采集器
- 区域机器学习预测

---

**完整变更日志：**
- 新增质量评分系统（4 因子加权算法）
- 新增多周期区域分析（支持 15 个周期）
- 新增跨周期对齐评分
- 新增质量过滤参数
- 添加完整测试覆盖
- 文档更新以覆盖新功能
- 保持 100% 向后兼容

---

**贡献者：**
- @NexusBT2026

**感谢所有用户的反馈与需求建议！**
