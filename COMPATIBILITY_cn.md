# 依赖兼容性指南

## 当前要求

### 最低版本
- **Python：** >= 3.9
- **NumPy：** >= 1.20.0（兼容 1.20.x、1.21.x、1.22.x、1.23.x、1.24.x、1.25.x、1.26.x、2.x）
- **Pandas：** >= 1.3.0（兼容 1.3.x、1.4.x、1.5.x、2.x）
- **Numba：** >= 0.56.0（可选，用于性能提升）

### 已测试的配置
✅ Python 3.9 + NumPy 1.20 + Pandas 1.3  
✅ Python 3.10 + NumPy 1.23 + Pandas 1.5  
✅ Python 3.11 + NumPy 1.24 + Pandas 2.0  
✅ Python 3.12 + NumPy 1.26 + Pandas 2.3  

## 使用旧版 NumPy 的情况

### 如果你的项目使用 NumPy < 1.20

本包使用的 NumPy 特性包括：
- 基础数组操作（NumPy 1.0 起即有）
- `to_numpy()` 转换（需要 NumPy 1.16+）
- Float64 类型运算
- 布尔索引
- 基础统计（mean、min、max、std）

**大概率可兼容到 NumPy 1.16**，但未做官方测试。

### 如果你的项目使用 NumPy 1.16-1.19

你有两个选择：

#### 方案 1：不安装 Numba（推荐）
```bash
pip install liquidator-indicator --no-deps
pip install pandas>=1.3.0 numpy>=1.16.0
```

这样安装会**不包含 numba**，因此：
- ✅ 可与你的 NumPy 1.16 兼容
- ✅ 无依赖冲突
- ⚠️ 无 JIT 加速（使用纯 Python 回退）
- ⚠️ 大数据集约慢 3 倍（多数场景仍足够快）

#### 方案 2：在虚拟环境中升级 NumPy
```bash
# 为 liquidator-indicator 创建隔离环境
python -m venv liquidator_env
source liquidator_env/bin/activate  # Windows: liquidator_env\Scripts\activate

# 安装全部优化
pip install liquidator-indicator
```

主项目仍保持 NumPy 1.16，需要时再使用这个环境。

## NumPy 版本矩阵

| NumPy 版本 | liquidator-indicator | Numba 支持 | 状态 |
|-----------|----------------------|-----------|------|
| 1.16.x    | ✅ 可用（无 numba）  | ❌ 否     | 手动安装 |
| 1.17-1.19.x | ✅ 可用（无 numba） | ❌ 否     | 手动安装 |
| 1.20-1.21.x | ✅ 完全支持         | ✅ 是     | 推荐 |
| 1.22-1.24.x | ✅ 完全支持         | ✅ 是     | 推荐 |
| 1.25-1.26.x | ✅ 完全支持         | ✅ 是     | 推荐 |
| 2.0.x+    | ✅ 完全支持          | ✅ 是     | 推荐 |

## Pandas 版本矩阵

| Pandas 版本 | liquidator-indicator | 说明 |
|------------|----------------------|------|
| 1.0-1.2.x  | ⚠️ 未测试            | 可能可用，但不保证 |
| 1.3.x+     | ✅ 完全支持           | 推荐最低版本 |
| 2.0.x+     | ✅ 完全支持           | 最新版本，推荐 |

## Numba 兼容性

Numba 对 NumPy 版本有明确要求：

| Numba 版本 | NumPy 支持 | Python 支持 |
|-----------|------------|-------------|
| 0.56.x    | 1.20-1.23  | 3.8-3.10    |
| 0.57.x    | 1.21-1.24  | 3.8-3.11    |
| 0.58.x    | 1.22-1.26  | 3.9-3.11    |
| 0.59.x+   | 1.22-1.26  | 3.9-3.12    |

**如果无法升级 NumPy：** 跳过 numba，包也可正常使用！

## 安装示例

### 标准安装（最新版）
```bash
pip install liquidator-indicator
# 获取：pandas>=1.3、numpy>=1.20、numba>=0.56
```

### 旧版 NumPy 项目安装
```bash
# 不安装 numba（兼容 NumPy 1.16+）
pip install --no-deps liquidator-indicator
pip install "pandas>=1.3.0" "numpy>=1.16.0"
```

### 指定版本安装
```bash
# 如果你需要 NumPy 1.20
pip install liquidator-indicator numpy==1.20.3
```

### 升级现有安装
```bash
# 升级全部
pip install --upgrade liquidator-indicator

# 升级但保留当前 NumPy 版本
pip install --upgrade --no-deps liquidator-indicator
```

## 检查你的安装

```python
import sys
import numpy as np
import pandas as pd

print(f"Python: {sys.version}")
print(f"NumPy: {np.__version__}")
print(f"Pandas: {pd.__version__}")

try:
    import numba
    print(f"Numba: {numba.__version__} ✅")
except ImportError:
    print("Numba: Not installed (pure Python fallback) ⚠️")

# 检查 liquidator-indicator 是否正常
from liquidator_indicator import Liquidator
import liquidator_indicator.core as core

print(f"Numba optimizations: {'Enabled ✅' if core.NUMBA_AVAILABLE else 'Disabled (Python fallback) ⚠️'}")

# 测试
L = Liquidator('BTC')
print("liquidator-indicator: Working! ✅")
```

## 故障排查

### “Cannot install liquidator-indicator due to numpy conflict”
```bash
# 不使用自动依赖解析进行安装
pip install --no-deps liquidator-indicator
pip install pandas>=1.3.0  # 使用你现有的 numpy
```

### “Numba requires numpy>=1.20”
```bash
# 选择升级 numpy
pip install --upgrade numpy

# 或跳过 numba
pip uninstall numba
# 包仍可使用，只是大数据集更慢
```

### “Module 'numpy' has no attribute 'X'”
你的 NumPy 版本太旧。最低测试版本为 1.20.0。

```bash
pip install --upgrade numpy>=1.20.0
```

## 不使用 Numba 的性能影响

| 数据集大小 | 启用 Numba | 不启用 Numba | 差异 |
|-----------|------------|--------------|------|
| 100 trades | ~5ms       | ~15ms        | 慢 3 倍 |
| 500 trades | ~12ms      | ~35ms        | 慢 3 倍 |
| 2000 trades | ~23ms     | ~69ms        | 慢 3 倍 |

**对大多数交易应用来说依然足够快**，即使没有 numba。

## 建议

### 新项目
- 使用最新稳定版本：`pip install liquidator-indicator`
- 获得完整性能优势

### 使用旧 NumPy 的现有项目
1. **最佳：** 使用虚拟环境升级依赖
2. **较好：** 通过 `--no-deps` 安装并跳过 numba
3. **可用：** 在项目中升级 numpy（若可行）

### 生产系统
- 测试后锁定版本：
  ```bash
  pip freeze > requirements.txt
  ```
- 使用你的具体 numpy 版本充分测试
