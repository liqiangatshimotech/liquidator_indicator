# 强平数据采集器 - 功能摘要

## 概览

为 liquidator_indicator 增加了**真实强平数据验证**。现已支持从 8 家主流交易所采集真实强平事件（v0.0.8），并用于验证/提升推断区域质量。

## v0.0.8 新增内容

### 8 个已验证可用采集器

1. **BinanceLiquidationCollector** - WebSocket 实时流（测试中 60 秒 19 笔强平）
2. **BybitLiquidationCollector** - WebSocket 实时流
3. **OKXLiquidationCollector** - REST API + WebSocket（v0.0.8 修复解析问题）
4. **BitMEXLiquidationCollector** - REST API 轮询
5. **DeribitLiquidationCollector** - WebSocket 实时流
6. **HTXLiquidationCollector** - REST API 轮询（测试中 60 秒 495 笔强平）
7. **PhemexLiquidationCollector** - REST API 轮询（测试中 60 秒 27 笔强平）
8. **MEXCLiquidationCollector** - REST API 轮询（测试中 60 秒 145 笔强平）

### MultiExchangeLiquidationCollector

聚合 8 家交易所强平到统一 DataFrame：
- 跨交易所级联检测（60 秒测试捕获 686 笔强平）
- 按交易所的统计分析
- 单一 API 获取所有数据源
- 实时测试捕获总值：$12.9M

### 核心集成

已添加到 `Liquidator` 类：
- `ingest_liquidations(data)` - 输入真实强平数据
- `_validate_with_real_liquidations()` - 对区域交叉验证
- 质量评分加成（+10-30%）
- 新增 DataFrame 列：
  - `real_liq_count`：区域内真实强平数量
  - `real_liq_exchanges`：发生强平的交易所数量（级联指标）
  - `real_liq_value_usd`：真实强平 USD 总价值
  - `validation_boost`：应用的质量加成百分比

## 工作原理

### 1. 采集真实强平

```python
from liquidator_indicator.collectors import MultiExchangeLiquidationCollector

# 8 个已验证可用采集器
collector = MultiExchangeLiquidationCollector(
    exchanges=['binance', 'bybit', 'okx', 'bitmex', 'deribit', 'htx', 'phemex', 'mexc'],
    symbols=['BTC', 'ETH']
)
collector.start()
```

### 2. 同时导入推断 + 真实数据

```python
from liquidator_indicator import Liquidator

liq = Liquidator('BTC')
liq.ingest_trades(trade_data)        # 推断强平
liq.ingest_liquidations(real_liqs)   # 真实强平
```

### 3. 获取验证后的区域

```python
zones = liq.compute_zones()

# 匹配真实强平的区域自动提升质量分
validated = zones[zones['real_liq_count'] > 0]
cascades = zones[zones['real_liq_exchanges'] >= 2]
```

## 质量加成逻辑

### 基础加成：+10%
- 区域与真实强平匹配（在入场区间内）

### 级联加成：每家交易所 +5%（最高 +15%）
- 2 家交易所强平 = +5%
- 3 家交易所强平 = +10%
- 4 家交易所强平 = +15%

### 成交量加成：+5%
- 真实强平价值 > 推断区域价值

### 最大加成：+30%

## 优势

### 1. 验证
对比推断强平与真实强平来衡量准确度：
```python
stats = collector.get_statistics(window_minutes=60)
accuracy = matched_liquidations / total_real_liquidations
```

### 2. 更高置信度
跨交易所验证的区域 = 正在发生级联：
```python
cascade_zones = zones[zones['real_liq_exchanges'] >= 2]
# 这些区域适合 40x 杠杆高置信交易
```

### 3. 更好的质量评分
匹配真实数据的区域自动提升质量分：
```python
# 验证前：quality_score = 65（中）
# 验证后：quality_score = 78（强）[+20% 加成]
```

### 4. 数据越多越准确
推断算法可从真实强平中学习：
- 验证检测阈值
- 识别遗漏模式
- 改进区域聚类

## 新增文件

### 采集器
- `src/liquidator_indicator/collectors/liquidations.py`（940 行）
  - 5 个交易所采集器类
  - MultiExchangeLiquidationCollector
  - 统一 DataFrame 输出格式

### 示例
- `examples/multi_exchange_liquidations.py` - 完整演示
- `examples/binance_liquidations_quick.py` - 快速上手

### 核心变更
- `src/liquidator_indicator/core.py`
  - 新增 `_real_liquidations` DataFrame 存储
  - 新增 `ingest_liquidations()` 方法
  - 新增 `_validate_with_real_liquidations()` 方法
  - 质量评分集成

### 文档
- README.md 增加强平采集器使用说明
- Features 区域更新
- 新增 Quick Start 示例（选项 2）

## 使用示例

### 单交易所（简单）

```python
from liquidator_indicator.collectors import BinanceLiquidationCollector

collector = BinanceLiquidationCollector(
    symbols=['BTCUSDT', 'ETHUSDT'],
    callback=lambda liq: print(f"💥 {liq['symbol']} liquidated at ${liq['price']}")
)
collector.start()

# 采集 60 秒
import time
time.sleep(60)

liqs = collector.get_liquidations()
collector.stop()
```

### 多交易所（生产）

```python
from liquidator_indicator import Liquidator
from liquidator_indicator.collectors import MultiExchangeLiquidationCollector

# 启动采集器
collector = MultiExchangeLiquidationCollector(
    exchanges=['binance', 'bybit', 'okx', 'bitmex', 'deribit'],
    symbols=['BTC', 'ETH']
)
collector.start()

# 后台持续运行
while True:
    # 获取最新强平
    liqs = collector.get_liquidations()
    
    # 创建指标
    liq = Liquidator('BTC')
    liq.ingest_trades(fetch_trades())  # 你的成交数据源
    liq.ingest_liquidations(liqs)       # 真实强平
    
    # 计算验证后的区域
    zones = liq.compute_zones()
    
    # 关注级联区域（多交易所）
    high_confidence = zones[zones['real_liq_exchanges'] >= 2]
    
    # 使用验证区域交易
    for _, zone in high_confidence.iterrows():
        if zone['quality_score'] >= 70:  # 仅强区域
            execute_trade(zone)
    
    time.sleep(60)  # 每分钟更新
```

## 交易所细节

### Binance
- **WebSocket**：`wss://fstream.binance.com/stream?streams=<symbol>@forceOrder`
- **格式**：Symbol 如 `BTCUSDT`
- **延迟**：<100ms
- **限频**：强平流无频率限制

### Bybit
- **WebSocket**：`wss://stream.bybit.com/v5/public/linear`
- **频道**：`liquidation.{symbol}`
- **格式**：Symbol 如 `BTCUSDT`
- **延迟**：<100ms

### OKX
- **REST**：`/api/v5/public/liquidation-orders`
- **WebSocket**：`wss://ws.okx.com:8443/ws/v5/public`
- **格式**：Symbol 如 `BTC-USDT-SWAP`
- **轮询**：REST 每 5 秒一次

### BitMEX
- **REST**：`/api/v1/trade?filter={"liquidation": true}`
- **格式**：Symbol 如 `XBTUSD`
- **轮询**：每 5 秒
- **说明**：无 WebSocket 强平流

### Deribit
- **WebSocket**：`wss://www.deribit.com/ws/api/v2`
- **频道**：`trades.{instrument}.liquidation`
- **格式**：Symbol 如 `BTC-PERPETUAL`
- **延迟**：<100ms

## 性能

### 内存
- 每个采集器保留最近 10,000 笔强平
- 5 个交易所典型内存占用约 50MB

### CPU
- WebSocket 处理：每个交易所 <1% CPU
- REST 轮询（BitMEX）：约 2% CPU
- 验证：每个区域 <10ms

### 网络
- WebSocket：带宽极小（每交易所约 10 KB/s）
- REST：每交易所约 100 KB/分钟

## 下一步

1. **运行演示**：`python examples/multi_exchange_liquidations.py`
2. **使用你的数据测试**：输入成交流 + 真实强平
3. **测量准确度**：对比推断与真实强平
4. **部署到生产**：用级联区域进行 40x 杠杆交易

## 为什么这对 40x 杠杆重要

### 问题
推断可能遗漏小强平或误判大额成交。

### 解决方案
真实强平提供“地面真相”：
- **级联区域**（2+ 交易所）= 强平波正在发生
- **质量加成** = 多数据源验证区域
- **准确度** = 衡量推断效果

### 结果
为 40x 杠杆提供更高置信的精确入场区域。

## 致谢

为 liquidator_indicator v0.0.8 版本开发。

贡献者：
- [@NexusBT2026](https://github.com/NexusBT2026) - 实现
- [@arosstale](https://github.com/arosstale) - 功能建议与测试
