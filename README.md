# -Kronos-DS-AVWAP-RL[project_structure.txt](https://github.com/user-attachments/files/22677178/project_structure.txt)
# MomentumBreakout-Kronos-RL

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

高频动量突破交易系统：结合 Kronos 深度学习预测、Dynamic Swing Anchored VWAP (DS-AVWAP) 基线与强化学习执行优化。

## 🎯 核心特性

- **动量突破策略**: 基于 DS-AVWAP 的可解释突破信号
- **AI 预测增强**: Kronos 模型提供方向概率与不确定度门控
- **智能执行**: 从 Contextual Bandit 到离线 RL (CQL/IQL) 的渐进式优化
- **多品种支持**: 铜、硅、锂等期货品种
- **亚秒级频率**: 支持毫秒级订单簿数据处理

## 📁 项目结构

```
momentum-breakout-rl/
├── README.md
├── requirements.txt
├── setup.py
├── .gitignore
├── configs/
│   ├── breakout.yaml          # 策略配置
│   ├── exec_bandit.yaml       # Bandit执行配置
│   └── exec_rl.yaml           # RL执行配置
├── data/
│   ├── raw/                   # 原始L2/Tick数据
│   ├── processed/             # 处理后的特征
│   └── replay/                # 执行回放数据集
├── src/
│   ├── __init__.py
│   ├── features/
│   │   ├── __init__.py
│   │   ├── build_features.py  # 特征工程
│   │   └── microstructure.py  # LOB微结构特征
│   ├── strategy/
│   │   ├── __init__.py
│   │   ├── ds_avwap.py        # Dynamic Swing AVWAP
│   │   ├── breakout.py        # 突破信号生成
│   │   └── position.py        # 仓位管理
│   ├── prediction/
│   │   ├── __init__.py
│   │   ├── kronos_adapter.py  # Kronos模型接口
│   │   └── calibration.py     # 概率校准
│   ├── execution/
│   │   ├── __init__.py
│   │   ├── exec_bandit.py     # Contextual Bandit
│   │   ├── exec_rl_cql.py     # CQL离线RL
│   │   ├── replay_env.py      # 历史回放环境
│   │   └── safety.py          # 风控约束
│   ├── backtest/
│   │   ├── __init__.py
│   │   ├── engine.py          # 回测引擎
│   │   └── metrics.py         # 性能指标
│   └── utils/
│       ├── __init__.py
│       ├── config.py          # 配置加载
│       └── logger.py          # 日志系统
├── scripts/
│   ├── prepare_data.py        # 数据预处理
│   ├── train_kronos.py        # Kronos训练
│   ├── train_exec_rl.py       # RL执行训练
│   └── run_backtest.py        # 回测运行
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_ds_avwap_analysis.ipynb
│   └── 03_exec_optimization.ipynb
└── tests/
    ├── __init__.py
    ├── test_features.py
    ├── test_strategy.py
    └── test_execution.py
```

## 🚀 快速开始

### 安装依赖

```bash
# 克隆仓库
git clone https://github.com/yourusername/momentum-breakout-rl.git
cd momentum-breakout-rl

# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 安装依赖
pip install -r requirements.txt
pip install -e .
```

### 数据准备

```bash
# 准备训练数据
python scripts/prepare_data.py --config configs/breakout.yaml
```

### 训练流程

```bash
# 1. 训练Kronos预测模型
python scripts/train_kronos.py --data data/processed/features.parquet

# 2. 生成DS-AVWAP基线信号
python -m src.strategy.ds_avwap --config configs/breakout.yaml

# 3. 训练执行RL模型
python scripts/train_exec_rl.py --config configs/exec_rl.yaml
```

### 回测验证

```bash
# 运行完整回测
python scripts/run_backtest.py --config configs/breakout.yaml \
    --start 2024-01-01 --end 2024-12-31
```

## 📊 系统架构

```
Raw Data → Feature Engineering → Kronos Prediction
                ↓                       ↓
         DS-AVWAP Baseline      Confidence Gating
                ↓                       ↓
         Breakout Signal ← ─ ─ ─ ─ ─ ─ ┘
                ↓
         Position Sizing
                ↓
    Execution Agent (Bandit/RL)
                ↓
         Order Placement → Broker
```

## 🎛️ 配置示例

### 突破策略配置 (configs/breakout.yaml)

```yaml
anchor:
  method: zigzag
  atr_mult: 2.0
  confirm_bars: 2

band:
  k_sigma: 1.2

kronos:
  p_threshold: 0.58
  u_threshold: 0.35

positioning:
  beta: 0.7
  pos_cap: 1.2
```

### 执行RL配置 (configs/exec_rl.yaml)

```yaml
algo: CQL
state_features:
  - spread
  - depth5
  - ofi
  - qi
  - trade_rate
  - p_up
  - p_down
  - q50
  - u
  - regime

actions:
  price_offset: 5
  participation: 5
  order_type: 4

reward:
  is_weight: 1.0
  impact_weight: 0.2
  unfilled_penalty: 0.5
```

## 📈 性能指标

系统跟踪以下关键指标：

- **策略层**: 胜率、夏普比率、最大回撤、MFE/MAE
- **预测层**: AUC、Brier Score、分位数覆盖率
- **执行层**: 实施短缺(IS)、滑点、成交率、撤单率

## 🛠️ 开发路线图

- [x] DS-AVWAP 基线实现
- [x] Kronos 模型集成
- [x] Contextual Bandit 执行
- [ ] CQL/IQL 离线RL训练
- [ ] 在线微调框架
- [ ] 多品种支持扩展
- [ ] 实盘交易接口

## 📚 文档

详细文档请参考 [Wiki](https://github.com/yourusername/momentum-breakout-rl/wiki)

- [策略设计文档](docs/strategy_design.md)
- [Kronos集成指南](docs/kronos_integration.md)
- [RL执行优化](docs/rl_execution.md)
- [API参考](docs/api_reference.md)

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 📧 联系方式


---

**⚠️ 风险提示**: 本项目仅供研究和教育用途，实盘交易需自行承担风险。
