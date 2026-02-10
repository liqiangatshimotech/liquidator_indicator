# LIQUIDATOR INDICATOR - 快速开始指南

## 你将获得什么

### 1. 图表可视化区域 ✅
你的 Dash 应用将显示：
- **绿色半透明矩形** = 多头强平区域（多头被强平的位置）
- **红色半透明矩形** = 空头强平区域（空头被强平的位置）  
- **价格标签** = 区域中心价 + 方向
- **展示最强 3 个区域**

你的截图示例：
```
Chart now shows: Green zone at $83,868 labeled "LONG 83,868.53"
                 (Previously: only text in left panel)
```

### 2. 多信号检测 ✅
包通过 **4 种模式** 识别强平：

| 模式 | 检测内容 | 权重倍数 |
|------|----------|----------|
| 大额成交 | 数量 >= 0.1 BTC（被动强平） | 1.0x |
| 成交量激增 | >2x 均量 + 价格移动 >0.1%（级联） | 1.0x |
| 资金费率极值 | 资金费率 >0.1%（过度杠杆） | 1.5x |
| 持仓量下降 | OI 下降 >5%（强平正在发生） | 2.0x |

### 3. 质量评分（v0.0.7） ✅
自动区域质量评估：
- **quality_score**：0-100 数值评分
- **quality_label**：'weak'、'medium'、'strong'
- 过滤区域：`compute_zones(min_quality='medium')`

### 4. 多周期分析（v0.0.7） ✅
在 15 个周期中检测区域：
- **支持**：1m、3m、5m、15m、30m、1h、2h、4h、6h、8h、12h、1d、3d、1w、1M
- **alignment_score**：跨周期确认度（0-100）
- 可按策略自由组合周期

### 5. 实时流式模式（v0.0.7） ✅
增量更新区域并提供事件回调：
- **流式模式**：成交到达即更新区域
- **事件回调**：响应区域形成/更新/破位
- **实盘就绪**：即时通知

### 6. 交互式可视化（v0.0.7） ✅
Plotly 交互图表与导出：
- **交互图表**：缩放、平移、悬停查看细节
- **HTML 导出**：可嵌入仪表盘或报告
- **TradingView Pine Script**：导出用于 TradingView 告警
- **K 线叠加**：结合价格走势显示区域
- **质量分色**：强 = 绿/红，中 = 橙，弱 = 灰

### 7. 多交易所支持（v0.0.7） ✅
适配任意主流加密交易所：
- **支持 21 家交易所**：Hyperliquid、Binance、Coinbase、Bybit、Kraken、OKX、HTX、Gate.io、MEXC、BitMEX、Deribit、Bitfinex、KuCoin、Phemex、Bitget、Crypto.com、BingX、Bitstamp、Gemini、Poloniex
- **自动解析**：REST API + WebSocket 格式
- **交易对规范化**：处理不同交易所格式（BTCUSDT、BTC-USD、XBT/USD）
- **一行使用**：`Liquidator.from_exchange('BTC', 'binance', raw_data=trades)`

### 8. ML 驱动预测（v0.0.7） ✅
机器学习预测区域守住或被突破：
- **预测列**：hold_probability、break_probability、prediction_confidence、ml_prediction
- **10 个工程特征**：成交量、时效、密度、紧致度、质量、对齐、年龄、距离、触达、资金费率
- **SQN 指标**：win_rate、avg_hold_time、expectancy、sqn_score（兼容交易系统质量评估）
- **持续学习**：跟踪真实结果以提升预测
- **可选**：默认关闭（enable_ml=False），不安装 scikit-learn 也可使用

### 9. 数据采集器 ✅
**包内包含**：
- `FundingRateCollector` - WebSocket 实时资金费率 + 持仓量
- 21 个交易所解析器 - 自动格式转换

**你提供**（任意来源）：
- 成交数据（任何交易所的公共 WebSocket/REST API）

## 使用方法

### 快速测试（你的现有数据）
```bash
cd C:\Users\Warshawski\QUANT_APP
python test_enhanced_liquidator.py
```

输出：
```
1000 trades → 26 liquidations → 1 zone at $83,975 (strength 0.209)
```

### 查看可视化区域（Dash 应用）
```bash
python start_dash_with_liq.py
```

打开 http://127.0.0.1:8059 → 查看图表上的红/绿区域

### 在代码中使用

**选项 1：基础（仅成交）**
```python
from liquidator_indicator.core import Liquidator

liq = Liquidator('BTC', liq_size_threshold=0.1)
liq.ingest_trades(trades)  # 你的成交数据
zones = liq.compute_zones()

# zones 包含：price_mean, entry_low, entry_high, total_usd, strength, dominant_side
```

**选项 2：增强（成交 + 资金费率）**
```python
from liquidator_indicator.core import Liquidator
from liquidator_indicator.collectors.funding import FundingRateCollector

# 启动资金费率采集器
collector = FundingRateCollector(symbols=['BTC', 'ETH'])
collector.start()

# 创建指标
liq = Liquidator('BTC')

# 导入成交
liq.ingest_trades(trades)

# 添加资金费率数据（提升检测效果）
funding = collector.get_latest()
liq.ingest_funding_rates(funding)

# 使用全部信号计算区域
zones = liq.compute_zones()

# 停止采集器
collector.stop()
```

**选项 3：质量评分（v0.0.7）**
```python
# 仅获取高质量区域
strong_zones = liq.compute_zones(min_quality='strong')
medium_plus = liq.compute_zones(min_quality='medium')

# 查看质量评分
print(zones[['price_mean', 'quality_score', 'quality_label']])
```

**选项 4：多周期分析（v0.0.7）**
```python
# 多周期分析
scalping = liq.compute_multi_timeframe_zones(timeframes=['1m', '5m', '15m'])
swing = liq.compute_multi_timeframe_zones(timeframes=['4h', '1d', '3d', '1w'])

# 全部 15 个周期（默认）
all_tf = liq.compute_multi_timeframe_zones()

# 高对齐区域（多个周期一致）
premium = all_tf[all_tf['alignment_score'] >= 75]

# 组合质量 + 多周期
best_zones = liq.compute_multi_timeframe_zones(
    timeframes=['1h', '4h', '1d'],
    min_quality='strong'
)
best_zones = best_zones[best_zones['alignment_score'] >= 75]
```

**选项 5：实时流式模式（v0.0.7）**
```python
# 启用流式模式用于实盘
L_stream = Liquidator('BTC', mode='streaming')

# 注册事件回调
def on_new_zone(zone):
    print(f"🟢 New zone at ${zone['price_mean']:.2f}")
    if zone['quality_label'] == 'strong':
        send_alert(f"Strong zone formed at ${zone['price_mean']:.2f}")

def on_zone_update(new_zone, old_zone):
    volume_change = new_zone['total_usd'] - old_zone['total_usd']
    print(f"🔵 Zone ${new_zone['price_mean']:.2f} updated: {volume_change:+,.0f}")

def on_zone_break(zone):
    print(f"🔴 Zone ${zone['price_mean']:.2f} broken")

L_stream.on_zone_formed(on_new_zone)
L_stream.on_zone_updated(on_zone_update)
L_stream.on_zone_broken(on_zone_break)

# 增量处理成交（例如 WebSocket）
for trade_batch in websocket_stream:
    zones = L_stream.update_incremental(trade_batch)
    # 回调会自动触发！
```

**选项 6：交互式可视化（v0.0.7）**
```python
# 创建 Plotly 交互图
fig = liq.plot(zones, candles, title='BTC Liquidation Zones')
fig.show()  # 在浏览器打开

# 保存为 HTML 用于仪表盘
liq.plot(zones, candles, save_path='zones_chart.html', show=False)

# 导出到 TradingView Pine Script
fig = liq.plot(zones, export='tradingview')  # 打印 Pine Script 代码

# 自定义图表样式
fig = liq.plot(
    zones,
    candles,
    title='My Trading Zones',
    template='plotly_dark',  # 或 'plotly_white'
    height=800,
    show_volume=True
)
```

**选项 7：多交易所支持（v0.0.7）**
```python
# 适配任意交易所 - 自动选择解析器

# Hyperliquid（你的主交易所）
hyperliquid_data = fetch_hyperliquid_trades()  # 你的数据源
L_hl = Liquidator.from_exchange('BTC', 'hyperliquid', raw_data=hyperliquid_data)

# Binance
binance_data = fetch_binance_aggTrades('BTCUSDT')
L_bn = Liquidator.from_exchange('BTC', 'binance', raw_data=binance_data)

# Coinbase
coinbase_data = fetch_coinbase_matches('BTC-USD')
L_cb = Liquidator.from_exchange('BTC', 'coinbase', raw_data=coinbase_data)

# Bybit
bybit_data = fetch_bybit_trades('BTCUSDT')
L_by = Liquidator.from_exchange('BTC', 'bybit', raw_data=bybit_data)

# 支持全部 21 家交易所！
# 同一 API，适配任意交易所
zones = L_hl.compute_zones()

# 跨交易所套利：对比不同交易所的区域
hl_zones = L_hl.compute_zones(min_quality='strong')
bn_zones = L_bn.compute_zones(min_quality='strong')

# 多周期可视化
mtf_zones = liq.compute_multi_timeframe_zones(timeframes=['1h', '4h', '1d'])
fig = liq.plot(mtf_zones, candles, title='Multi-Timeframe Zones')
```

## 你需要的数据

### 必需：成交数据
从任意交易所 WebSocket 采集（Hyperliquid、Binance 等）

格式：
```json
{"coin": "BTC", "side": "A", "px": "83991.0", "sz": "0.09374", "time": 1769824534507}
```

你现有的文件可直接使用：`data/liquidations/trades.jsonl`

### 可选：资金费率（提升准确度）
使用内置采集器：
```python
collector = FundingRateCollector(symbols=['BTC'])
collector.start()
# ... 使用 collector.get_latest()
collector.stop()
```

或手动提供：
```python
funding = {'BTC': {'funding_rate': 0.0001, 'open_interest': 12345, 'timestamp': '...'}}
liq.ingest_funding_rates(funding)
```

## 包内包含内容

```
src/liquidator_indicator/
├── core.py                      # 主 Liquidator 类
├── collectors/
│   ├── __init__.py
│   └── funding.py              # FundingRateCollector（WebSocket）
├── examples/
│   └── plot_zones.py           # Matplotlib 可视化
├── tests/
│   └── test_core.py            # 单元测试
├── README.md                    # 完整文档
└── pyproject.toml              # 包配置
```

**安装**：`pip install -e src/liquidator_indicator`

## 下一步

### 用于包分发
包已**可分享**。用户可以：
1. `pip install -e .`
2. 提供成交数据（任意交易所）
3. 可选使用 `FundingRateCollector`
4. 获取强平区域

### 用于你的交易
1. **搭建实时成交采集** - WebSocket 写入 `data/liquidations/trades.jsonl`
2. **运行资金费率采集器** - `FundingRateCollector(['BTC']).start()`  
3. **运行 Dash 应用** - 图表展示实时区域
4. **策略使用区域** - 在区域边缘入场，区域边界止损

## 常见问题

**Q：用户需要自己搭建数据流吗？**  
A：是的，用户提供成交数据。包提供分析逻辑 + 可选资金费率采集器。

**Q：要提供采集器还是只写文档？**  
A：两者都有——内置 `FundingRateCollector` + 完整文档。

**Q：还要包含哪些数据源？**  
A：分析完成：
- ✅ 成交 - 已实现
- ✅ 资金费率/OI - 已包含
- 📄 盘口 - 文档说明
- 🔒 用户成交 - 文档说明但未包含（私有数据）

**Q：为什么图表上没有可视化区域？**  
A：已修复 - 区域现在以绿/红半透明矩形 + 标签显示。

---

**状态**：✅ 完成并可生产使用
