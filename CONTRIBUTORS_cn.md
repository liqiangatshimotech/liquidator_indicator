# 贡献者

特别感谢所有为本项目做出贡献的人！

## 核心开发
- **[@NexusBT2026](https://github.com/NexusBT2026)** - 项目创建者与维护者

## 社区贡献者

### [@arosstale](https://github.com/arosstale)（Artale）
- **未来项目创意**：提供指标扩展的创新概念
- **生产验证**：使用 V8 策略测试 v0.0.7 并取得优异结果：
  - 夏普比率：4.5+（从 4.13 提升）
  - 胜率：80%+（从 73% 提升）  
  - 年化收益：500%+（从 400% 提升）
- **代码质量审查**：全面 PyLint 审查，将分数从 9.79 提升至 9.98
  - 异常处理改进（6 处修复）
  - 未使用变量清理（3 处修复）
  - 代码文档增强
- 独立验证生产级可靠性

---

## 如何贡献

欢迎贡献！以下是开始的方法：

### 1. Fork 并克隆
```bash
git clone https://github.com/YOUR_USERNAME/liquidator_indicator.git
cd liquidator_indicator
```

### 2. 配置开发环境
```bash
# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 以开发模式安装
pip install -e .
pip install pytest pytest-timeout pylint
```

### 3. 开始修改
```bash
# 创建特性分支
git checkout -b feature/amazing-feature

# 开始修改
# ...

# 运行测试
pytest tests/ -v -m "not live"

# 运行 linter
pylint src/liquidator_indicator --disable=C,R
```

### 4. 提交 Pull Request
```bash
# 提交修改
git add .
git commit -m "Add amazing feature"

# 推送到你的 fork
git push origin feature/amazing-feature

# 在 GitHub 上创建 Pull Request
```

### 贡献指南

**代码质量**
- 保持 PyLint 分数高于 9.5
- 使用具体异常类型（不要用宽泛的 `except Exception`）
- 适当添加类型提示
- 公共方法添加 docstring

**测试**
- 所有测试必须通过（61/61）
- 为新功能添加测试
- 保持向后兼容
- 在有/无 numba 的情况下测试

**文档**
- 新增功能需更新 README.md
- 为新功能添加示例
- 更新 CHANGELOG.md
- 复杂逻辑添加行内注释

**代码风格**
- 遵循 PEP 8
- 使用有意义的变量名
- 尽量保持函数长度 <50 行
- 优先清晰而非炫技

### 贡献类型

**Bug 修复**
- 修复失败测试
- 处理边界情况
- 改进错误处理

**新功能**
- 增加交易所支持
- 新的区域检测模式
- 性能优化

**文档**
- 完善指南
- 添加用法示例
- 修复错别字或澄清说明

**测试**
- 提升测试覆盖率
- 添加边界用例
- 性能基准

**代码质量**
- 重构以提升清晰度
- 性能改进
- 安全增强

### 评审流程

1. **自动检查**：GitHub Actions 运行测试与 lint
2. **代码评审**：维护者审查质量与设计
3. **测试**：验证所有测试通过（含向后兼容）
4. **合并**：审核通过后合并 PR

### 认可方式

贡献者会被记录在：
- CONTRIBUTORS.md（本文件）
- CHANGELOG.md 发布说明
- GitHub 发布描述
- 包元数据

### 有问题？

- **一般问题**：提交 GitHub issue
- **安全问题**：参阅 SECURITY.md 私密报告
- **想法**：发起 GitHub discussion

---

## 行为准则

请保持尊重、建设性与专业。我们构建的是处理真实交易资金的工具——质量与可靠性至关重要。

**仓库**：https://github.com/NexusBT2026/liquidator_indicator  
**许可证**：MIT
