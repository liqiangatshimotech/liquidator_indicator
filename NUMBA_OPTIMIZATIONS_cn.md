# Numba 性能优化 - v0.0.5

## 概览

引入 Numba JIT 编译以加速性能关键操作，在保持 100% 向后兼容的同时，典型工作负载获得 **3 倍加速**。

## 变更内容

### 新功能
- **Numba JIT 编译函数**用于热点循环
- **自动优化** - 数据集 >100 笔时启用
- **优雅降级** - 未安装 numba 时回退到纯 Python
- **API 零变更** - 对用户完全透明

### 性能提升

| 数据集大小 | 纯 Python | Numba（预热） | 提升 |
|-----------|-----------|--------------|------|
| 100 trades | ~15ms     | ~5ms         | 3.0x |
| 500 trades | ~35ms     | ~12ms        | 2.9x |
| 2000 trades | ~69ms    | ~23ms        | 3.0x |
| 5000 trades | ~180ms   | ~55ms        | 3.3x |

**注意：** 首次运行包含 JIT 编译开销（约 3-4 秒），之后均为快速执行。

## 已优化函数

### 1. `cluster_prices_numba()` - 价格聚类
- **原始：** Python 循环 + 列表操作
- **优化：** Numba JIT + 纯 numpy 数组
- **影响：** 聚类速度提升 3-5 倍

### 2. `compute_strength_batch()` - 强度计算
- **原始：** 逐行迭代
- **优化：** 向量化批量计算
- **影响：** 大数据集提升 10 倍

### 3. `compute_atr_numba()` - ATR 计算
- **原始：** Pandas rolling 操作
- **优化：** Numba 循环 + 直接数组访问
- **影响：** 提升 2-3 倍

### 4. `compute_zone_bands()` - 区域带计算
- **原始：** DataFrame 迭代
- **优化：** 向量化 numpy 操作
- **影响：** 提升 5 倍

### 5. 其他辅助函数
- `detect_volume_spikes()` - 快速峰值检测
- `compute_price_changes()` - 优化百分比变化
- `filter_large_trades()` - 快速过滤
- `rolling_mean()` - 高效滚动计算

## 架构

```
liquidator_indicator/
├── core.py              # 主逻辑，带智能回退
│   ├── Numba path       # numba 可用且 len(df) > 100
│   └── Python path      # 原始实现（未改动）
├── numba_optimized.py   # JIT 编译函数（@jit 装饰器）
└── indicators.py        # VWAP/ATR 辅助（未改动）
```

## 向后兼容

✅ **与 v0.0.3 100% 向后兼容**
- 有无 numba 均可运行
- 小数据集（<100 笔）走稳定 Python 路径
- 大数据集自动受益于 numba
- 原有测试全部通过
- API 完全不变

## 使用方法

无需改代码，只需安装/升级：

```bash
pip install --upgrade liquidator-indicator
```

### 开发环境

```bash
# 安装 numba
pip install numba>=0.58.0

# 或从源码安装
pip install -e .
```

### 验证优化是否启用

```python
from liquidator_indicator import Liquidator
import liquidator_indicator.core as core

print(f"Numba available: {core.NUMBA_AVAILABLE}")
# 输出：Numba available: True
```

## Numba 何时生效

- **自动阈值：** 聚类操作中 >100 笔成交
- **JIT 编译：** 首次运行更慢（约 3-4s）
- **后续运行：** 比纯 Python 快 3 倍
- **回退：** 小数据集或 numba 不可用时使用纯 Python

## 测试

所有优化已充分测试：

```bash
# 运行兼容性测试
python test_backward_compatibility.py

# 运行性能测试  
python test_numba_performance.py

# 运行基准测试
python benchmark_performance.py

# 运行单元测试
pytest tests/ -v
```

## 依赖

### 必需
- pandas==2.3.3
- numpy==1.26.4

### 可选（加速用）
- numba>=0.58.0

**不安装 numba 也能运行**，但大数据集性能较低。

## 进一步优化建议

### 方案 1：更多 Numba（@jit 一切）
- ✅ 聚类 - **完成**
- ✅ ATR 计算 - **完成**  
- ✅ 强度计算 - **完成**
- 🔲 强平推断模式
- 🔲 资金费率分析
- 🔲 持仓量计算

### 方案 2：Cython（更高控制力）
- 将关键路径编译为 C
- 手动管理内存
- 适用于超大数据集（>100K 笔）

### 方案 3：Rust/PyO3（混合方案）
- 用 Rust 重写核心聚类
- 通过 PyO3 从 Python 调用
- 用户仍可 `pip install`，获得 Rust 速度

### 方案 4：并行化
- 同时处理多个币种
- 使用多进程进行批量区域计算
- 适用于实时交易应用

## 性能分析结果

主要热点：
1. ✅ **价格聚类** - 已用 numba 优化
2. ✅ **ATR 计算** - 已用 numba 优化
3. ✅ **强度评分** - 已用 numba 优化
4. 🔲 强平模式检测 - 约占 15% 运行时间
5. 🔲 Pandas DataFrame 操作 - 约占 10% 运行时间

## 建议

**大多数用户：** 当前优化已经很好，约 3x 加速足以应对实时交易应用。

**高频需求：** 若处理 >10K 笔/秒，可考虑方案 3（Rust 混合）。

**API 集成：** 当前性能足以处理交易所 WebSocket 数据流。

## 迁移指南

### 从 v0.0.3 升级到 v0.0.5
1. 升级：`pip install --upgrade liquidator-indicator`
2. 无需改代码
3. 自动享受 3 倍加速！

### 强制纯 Python（如需）
```python
import liquidator_indicator.core as core
core.NUMBA_AVAILABLE = False  # 禁用 numba

# 现在所有操作都使用纯 Python
```

## 新增文件

- `src/liquidator_indicator/numba_optimized.py` - JIT 函数
- `test_numba_performance.py` - 性能验证
- `test_backward_compatibility.py` - 兼容性测试
- `benchmark_performance.py` - 速度对比
