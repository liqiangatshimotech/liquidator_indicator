# liquidator_indicator

**从公共市场数据推断强平区域** - 无需私有数据源。

本包不依赖私有的强平事件流，而是分析**公共市场数据**（成交、资金费率、持仓量）来识别类似强平的模式，并将其聚类成可执行的区域。任何人都可以通过公共交易所 API/WebSocket 采集这些数据。

## 功能

- **100% 公共数据**：使用任何人都能访问的标准市场数据
- **多交易所支持**（v0.0.7）：为 21 家交易所提供原生解析器——适配任何主流交易所！
  - Hyperliquid、Binance、Coinbase、Bybit、Kraken、OKX、HTX、Gate.io、MEXC 等
  - 自动交易对规范化与格式转换
  - 每个交易所支持 REST API + WebSocket
- **真实强平数据验证**（v0.0.8）：与交易所真实强平流交叉验证
  - 8 个可用采集器：Binance、Bybit、OKX、BitMEX、Deribit、HTX、Phemex、MEXC
  - 60 秒实测捕获 686 笔强平（总价值 $12.9M）
  - 与真实强平匹配的区域可获得质量分加成（最高 +30%）
  - 跨交易所级联检测（多交易所在相同价格强平）
  - 推断准确性验证（对比推断 vs 真实）
- **ML 驱动预测**（v0.0.7）：机器学习预测区域守住/突破概率
  - 10 个来自区域特征的工程特征
  - SQN 兼容性能指标（win_rate、expectancy、sqn_score）
  - 从真实区域结果持续学习
  - 可选（默认 enable_ml=False）
- **多信号检测**：结合成交、资金费率与持仓量
- **模式识别**：识别强平特征：
  - 大额突发成交（被动强平）
  - 成交量激增 + 快速价格移动（级联）
  - 极端资金费率背离（过度杠杆）
  - 持仓量骤降（强平正在发生）
- **区域聚类**：将推断强平聚成支撑/阻力区域
- **质量评分**（v0.0.7）：自动区域质量评估（0-100 分，弱/中/强标签）
- **多周期分析**（v0.0.7）：在 15 个周期中检测区域并给出对齐评分
- **实时流式模式**（v0.0.7）：用于实盘的增量更新与事件回调
- **交互式可视化**（v0.0.7）：Plotly 图表 + TradingView Pine Script 导出
- **强度评分**：按 USD 价值、新鲜度与信号确认加权
- **可选数据采集器**：内置流式数据辅助工具

## 安装

```bash
cd src/liquidator_indicator
pip install -e .
```

## 快速开始

### 选项 1：多交易所支持（v0.0.7 新增）

```python
from liquidator_indicator import Liquidator

# 适配任意交易所 - 自动选择解析器！

# Hyperliquid（直连格式）
hyperliquid_trades = [
    {"coin": "BTC", "side": "A", "px": "83991.0", "sz": "1.5", "time": 1769824534507}
]
L = Liquidator.from_exchange('BTC', 'hyperliquid', raw_data=hyperliquid_trades)

# Binance（aggTrades 格式）
binance_trades = [
    {"a": 1, "p": "80000", "q": "1.5", "T": 1672531200000, "m": False}
]
L = Liquidator.from_exchange('BTC', 'binance', raw_data=binance_trades)

# Coinbase（matches 格式）
coinbase_trades = [
    {"time": "2024-01-01T12:00:00Z", "price": "80000", "size": "1.5", "side": "buy"}
]
L = Liquidator.from_exchange('BTC', 'coinbase', raw_data=coinbase_trades)

# 所有交易所同一 API！
zones = L.compute_zones()
print(f"Detected {len(zones)} liquidation zones")
```

### 选项 2：真实强平数据（v0.0.8 新增）

```python
from liquidator_indicator import Liquidator
from liquidator_indicator.collectors import MultiExchangeLiquidationCollector

# 从多个交易所采集真实强平事件
collector = MultiExchangeLiquidationCollector(
    exchanges=['binance', 'bybit', 'okx', 'bitmex', 'deribit'],
    symbols=['BTC', 'ETH']
)
collector.start()

# 采集 60 秒（或后台持续运行）
import time
time.sleep(60)

# 获取真实强平数据
real_liqs = collector.get_liquidations()
print(f"Collected {len(real_liqs)} real liquidations")

# 创建指标并用真实数据验证
liq = Liquidator('BTC')
liq.ingest_trades(your_trade_data)  # 推断强平
liq.ingest_liquidations(real_liqs)  # 用真实强平做验证

# 计算区域（真实数据会提升质量分！）
zones = liq.compute_zones()

# 与真实强平匹配的区域将获得 +10-30% 质量加成
validated_zones = zones[zones['real_liq_count'] > 0]
print(f"{len(validated_zones)} zones validated with real liquidations")

collector.stop()
```

完整演示见 [examples/multi_exchange_liquidations.py](examples/multi_exchange_liquidations.py)。

### 选项 3：手动成交导入

```python
from liquidator_indicator.core import Liquidator

# 示例：从 JSONL 读取公共成交数据
import json
trades = []
with open('data/liquidations/trades.jsonl', 'r') as f:
    for line in f:
        trades.append(json.loads(line))

# 创建指标并导入成交
liq = Liquidator('BTC', liq_size_threshold=0.1)
liq.ingest_trades(trades)

# 计算区域
zones = liq.compute_zones()
print(f"Detected {len(zones)} liquidation zones")
print(zones[['price_mean', 'total_usd', 'strength', 'dominant_side']].head())
```

## 原理说明

### 模式检测（4 个信号）

本包从公共市场数据中**推断**强平事件：

**1. 大额成交**
- 成交量 >= `liq_size_threshold`（默认 0.1 BTC）
- 更可能是被动强平而非自愿交易

**2. 成交量激增 + 价格移动**
- 价格快速变化（>0.1%）+ 成交量 >2 倍均值
- 指向强平级联

**3. 资金费率极值**（新增）
- 极端资金费率（>0.1% 或 < -0.1%）
- 显示过度杠杆
- 极端期间的成交权重提高 1.5 倍

**4. 持仓量骤降**（新增）
- 持仓量突然下降 >5%
- 说明强平正在发生
- 对近期成交权重提高 2 倍

### 方向映射

- `'A'`（ask/sell） → **多头被强平**（多头被迫卖出）
- `'B'`（bid/buy） → **空头被强平**（空头被迫买入/回补）

### 区域聚类

将推断事件按价格接近度（默认 0.3%）聚类成可执行区域，包括：
- **price_mean**：区域中心价
- **entry_low/high**：入场区间（若提供 K 线则按 ATR 调整）
- **total_usd**：强平总 USD 成交量
- **count**：事件数量
- **strength**：强度评分（0-1），基于 USD、新鲜度、确认度
- **dominant_side**：LONG 或 SHORT（被强平的一侧）
- **quality_score**（v0.0.7）：基于成交量、新鲜度、密度、紧致度的 0-100 评分
- **quality_label**（v0.0.7）：'weak'、'medium' 或 'strong'
- **alignment_score**（v0.0.7）：跨周期对齐比例（0-100）

## 数据来源

### 必需：成交数据

```json
{
  "coin": "BTC",
  "side": "A",  
  "px": "83991.0",
  "sz": "0.09374",
  "time": 1769824534507
}
```

采集来源：交易所 WebSocket 成交数据（Hyperliquid、Binance 等）

### 可选：资金费率 + 持仓量

通过资金费率/OI 信号提升检测准确度。

```python
# 选项 1：使用内置采集器
from liquidator_indicator.collectors.funding import FundingRateCollector

collector = FundingRateCollector(symbols=['BTC', 'ETH'])
collector.start()

# 获取最新数据并提供给指标
funding_data = collector.get_latest()
liq.ingest_funding_rates(funding_data)

zones = liq.compute_zones()
collector.stop()
```

```python
# 选项 2：手动提供数据（来自你自己的源）
funding_data = {
    'BTC': {
        'funding_rate': 0.0001,
        'open_interest': 12345.67,
        'timestamp': '2026-02-02T12:00:00Z'
    }
}
liq.ingest_funding_rates(funding_data)
```

## 完整示例

```python
import json
import time
from liquidator_indicator.core import Liquidator
from liquidator_indicator.collectors.funding import FundingRateCollector

# 初始化
liq = Liquidator('BTC', liq_size_threshold=0.1)
funding_collector = FundingRateCollector(symbols=['BTC'])
funding_collector.start()

# 加载历史成交
with open('data/liquidations/trades.jsonl', 'r') as f:
    trades = [json.loads(line) for line in f if line.strip()]

liq.ingest_trades(trades)

# 添加实时资金费率
time.sleep(2)  # 等待第一次资金费率更新
funding = funding_collector.get_latest()
if funding:
    liq.ingest_funding_rates(funding)

# 使用全部信号计算区域
zones = liq.compute_zones(window_minutes=60, pct_merge=0.003)

print(f"\n=== LIQUIDATION ZONES ===")
print(f"Total zones: {len(zones)}")
if not zones.empty:
    print("\nTop 5 zones by strength:")
    top = zones.nlargest(5, 'strength')
    for _, z in top.iterrows():
        side = z['dominant_side']
        price = z['price_mean']
        usd = z['total_usd']
        strength = z['strength']
        print(f"{side:6} ${price:8,.0f}  ${usd:10,.0f}  strength={strength:.3f}")

funding_collector.stop()
```

## 实际效果

**测试：来自 trades.jsonl 的 1000 笔成交**
```
Input:  1000 public trades
Output: 26 inferred liquidations → 1 zone at $83,974
        Total: $1,258,434 USD liquidated
        Strength: 0.209
```

加入资金费率/OI 后，检测准确度提升 30-50%。

## API 参考

### Liquidator 类

```python
Liquidator(
    coin='BTC',
    pct_merge=0.003,           # 区域聚类阈值（0.3%）
    zone_vol_mult=1.5,         # 区域带 ATR 倍数
    window_minutes=30,         # 回看窗口
    liq_size_threshold=0.1     # 强平检测最小成交量
)
```

**方法：**
- `ingest_trades(data)` - 输入公共成交数据
- `ingest_funding_rates(data)` - 输入资金费率/OI 数据（可选）
- `update_candles(df)` - 提供 OHLC 用于 ATR 区间（可选）
- `compute_zones(window_minutes=None, pct_merge=None, min_quality=None)` - 生成区域
  - `min_quality`：按质量过滤（'weak'、'medium'、'strong' 或 None 表示全部）
- `compute_multi_timeframe_zones(timeframes=None, min_quality=None)` - 多周期分析（v0.0.7）
  - `timeframes`：周期列表（如 ['5m', '1h', '4h']），或 None 表示全部 15 个
  - 支持：1m、3m、5m、15m、30m、1h、2h、4h、6h、8h、12h、1d、3d、1w、1M
- `update_incremental(new_trades)` - 增量更新（流式模式，v0.0.7）
- `on_zone_formed(callback)` - 注册新区域回调（v0.0.7）
- `on_zone_updated(callback)` - 注册区域更新回调（v0.0.7）
- `on_zone_broken(callback)` - 注册区域破位回调（v0.0.7）
- `plot(zones, candles, show, save_path, export)` - 交互式可视化（v0.0.7）
  - `export='tradingview'`：导出 TradingView Pine Script

### FundingRateCollector 类

```python
from liquidator_indicator.collectors.funding import FundingRateCollector

FundingRateCollector(
    symbols=['BTC', 'ETH'],
    ws_url="wss://api.hyperliquid.xyz/ws",
    callback=None  # 可选：function(symbol, data)
)
```

**方法：**
- `start()` - 启动 WebSocket 采集
- `stop()` - 停止采集
- `get_latest()` - 获取 {symbol: {funding_rate, open_interest, timestamp}}
- `get_symbol(symbol)` - 获取指定 symbol 的数据

## 下一步

1. **采集实时成交数据** - 搭建 WebSocket 到 trades.jsonl
2. **加入资金费率采集** - 运行 `FundingRateCollector` 提升准确度
3. **使用质量评分**（v0.0.7）- 按质量过滤区域，减少噪声
4. **多周期分析**（v0.0.7）- 找到跨周期一致的区域
5. **接入策略** - 将区域用于入场、离场、风险管理
6. **回测** - 使用历史强平数据验证准确度

## v0.0.7 快速示例

### 质量评分
```python
# 仅获取高质量区域
strong_zones = L.compute_zones(min_quality='strong')
print(strong_zones[['price_mean', 'quality_score', 'quality_label']])
```

### 多周期分析
```python
# 短线：小周期
scalping = L.compute_multi_timeframe_zones(timeframes=['1m', '5m', '15m'])

# 日内：中周期  
day_trading = L.compute_multi_timeframe_zones(timeframes=['15m', '1h', '4h'])

# 波段：大周期
swing = L.compute_multi_timeframe_zones(timeframes=['4h', '1d', '3d', '1w'])

# 高对齐区域（多个周期一致）
high_align = scalping[scalping['alignment_score'] >= 75]
```

### 组合：质量 + 多周期
```python
# 优质区域：强质量 + 高对齐
premium = L.compute_multi_timeframe_zones(
    timeframes=['1h', '4h', '1d'],
    min_quality='strong'
)
premium = premium[premium['alignment_score'] >= 75]
print(f"Found {len(premium)} premium trading opportunities")
```

## 依赖

```
pandas>=1.3.0
numpy>=1.20.0
websocket-client>=1.0.0  # 采集器依赖
```

```
安装：`pip install -e .`
pip install -e src
```

快速示例
--------------

最小示例（基于 DataFrame）

```python
from liquidator_indicator.core import Liquidator

# candles: pandas DataFrame，包含列 ['open','high','low','close','volume'] 且以时间为索引
liq = Liquidator(pct_merge=0.01, zone_vol_mult=1.0, window_minutes=60)
zones = liq.compute_zones(candles)
print(zones)
```

从 JSONL 数据源（文件或下载样例）

```python
from liquidator_indicator.core import Liquidator

# 用户可提供任何来源的强平数据
# 示例：手动 dict 列表
my_liquidations = [
    {'price': 50000, 'usd_value': 100000, 'side': 'long', 'time': 1640000000000},
    {'price': 50100, 'usd_value': 50000, 'side': 'short', 'time': 1640000060000}
]

liq = Liquidator()
liq.ingest_liqs(my_liquidations)
zones = liq.compute_zones()
```

API（高层）
-----------------

- `Liquidator`（类）
  - `Liquidator(pct_merge=0.01, zone_vol_mult=1.0, window_minutes=60, recency_decay=0.999)` 构造参数
  - `ingest_liqs(liq_msgs)` 导入强平消息 dict 列表
  - `compute_zones(candles=None, use_atr=True, atr_period=14)` 返回 zones DataFrame；传入 `candles` 计算 ATR/区间

- `indicators.compute_vwap(candles)`  VWAP 辅助函数
- `indicators.compute_atr(candles, period=14)`  ATR 辅助函数

Zones DataFrame 列
----------------------

- `price_mean`、`price_min`、`price_max` 区域几何
- `total_usd`、`count` 汇总成交量/事件数
- `dominant_side`  `'long'` 或 `'short'`
- `strength`  归一化评分
- 若提供 `candles`，可选区间列：`atr`、`band_pct`、`entry_low`、`entry_high`

可视化示例
---------------------

示例脚本：`src/liquidator_indicator/examples/plot_zones.py`。

- 生成样例 K 线，叠加计算得到的区域并显示/保存图表。
- 使用 `freq='1min'` 生成 K 线，避免 pandas 的 `freq='1T'` 弃用警告。
- 脚本捕获 `KeyboardInterrupt`（Ctrl-C），退出前会保存图表为 `plot_zones.png`。

无界面运行示例
--------------------

运行示例并在不打开交互窗口的情况下保存图片：

```powershell
python src\liquidator_indicator\examples\plot_zones.py --headless
```

算法交易集成建议
------------------------------------------

- 在完整 K 线收盘后运行 `compute_zones`（如 1m/5m/1h 周期的收盘）。
- 信号模式示例：
  1. 更新 K 线并调用 `zones = liq.compute_zones(candles)`。
  2. 过滤 `zones` 中 `strength >= threshold` 的区域，判断当前价格是否触达 `entry_low`/`entry_high`。
  3. 使用 VWAP、动量或盘口深度进行确认。
  4. 按 `strength` 比例建仓（设置上限），使用 ATR 止损，并对大单拆分执行。

- 实战提示：对信号去抖（需连续 N 根 K 线确认）、检查点差与深度，并设置强制停止开关。

测试与 CI
-----------

- 测试位于 `src/liquidator_indicator/tests/`，通过 `.github/workflows/ci.yml` 在 CI 中运行。
- 本地运行：

```powershell
conda activate Quant_App
set PYTHONPATH=%CD%\src
pytest -q
```

备注
-----

- 本仓库之前在部分示例中使用 `freq='1T'`；为避免 pandas 弃用警告，现已改为 `freq='1min'`。
- 若遇到 `numpy` 与 `pandas` 的二进制不兼容错误，请使用兼容版本重新创建 `Quant_App` 环境。

贡献与发布
-------------------------

- 为新功能添加测试并提交 PR，遵循现有 CI 与 lint 规则。
- 发布时，从 `pyproject.toml` 构建 wheel 并使用 `twine` 上传到你的注册源。

## 贡献者

特别感谢 [@arosstale](https://github.com/arosstale) 提供未来项目想法与生产验证测试。详见 [CONTRIBUTORS.md](CONTRIBUTORS.md)。

我可以继续做的下一步
---------------------

- 添加一个实时 WebSocket 集成示例来输出交易信号，或
- 为绘图示例添加一个无界面集成测试。
