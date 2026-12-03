# ta · 中文使用说明

> 基于 Pandas 与 NumPy 的 Python 技术分析库，用于从金融时间序列做特征工程，本仓库为上游项目的 fork/镜像副本。
>
> 来源仓库：https://github.com/zexiwenyi/ta ｜ 可见性：公开 ｜ 主分支：master
> 最后同步：2026-06-21 ｜ 文件数：89

## 一、这是什么

`ta`（Technical Analysis Library in Python）是一个用 Pandas 和 NumPy 构建的技术分析库，用于从 OHLCV（Open、High、Low、Close、Volume）金融时间序列中生成技术指标特征。原 README 列出 43 个指标，按 Volume、Volatility、Trend、Momentum、Others 五类组织，每个指标同时提供类式接口与函数式定义。本仓库是上游开源项目的 fork/镜像，用于本地参考与二次研究，并非作者原创实现。

## 二、核心机制

- **特征工程定位**：库本身不交易、不回测，只把原始行情 DataFrame 转换为可直接喂给机器学习模型的技术指标列。
- **指标体系**：共 43 个指标，分为 Volume（如 MFI、ADI、OBV、CMF、Force Index、Ease of Movement）、Volatility、Trend、Momentum、Others 五大类。
- **双调用风格**：每个指标提供 `XxxIndicator` 类（可逐项取特征）与同名函数式定义（如 `money_flow_index`），便于不同使用习惯。
- **一键全量特征**：`add_all_ta_features` 可一次性把全部指标列追加进 DataFrame，适合快速构建特征矩阵。
- **数据前置要求**：输入需包含 `Timestamp`、`Open`、`High`、`Low`、`Close`、`Volume` 列，且调用前应清理或填充 NaN。
- **工具函数**：`ta.utils.dropna` 用于清洗缺失值，`examples_to_use` 目录提供示例与可视化 notebook。

## 三、目录结构

```
ta/
├── .circleci/              # CircleCI 持续集成配置
├── .github/                # GitHub 工作流与模板
├── docs/                   # 项目文档（Read the Docs 来源）
├── examples_to_use/        # 使用示例与可视化 notebook
├── static/                 # 文档静态资源（如布林带示例图）
├── ta/                     # 核心库代码（volume/momentum/trend/volatility 等模块）
├── test/                   # 测试代码与测试数据
├── README.md               # 原英文说明（含 43 个指标清单）
├── RELEASE.md              # 发布说明
├── setup.py / setup.cfg    # 打包与安装配置
├── requirements*.txt       # 运行/测试/文档等依赖清单
├── Makefile                # 构建与测试入口
└── LICENSE                 # 许可证文件
```

## 四、快速开始

### 安装

```bash
pip install --upgrade ta
```

### 一键添加全部指标

```python
import pandas as pd
from ta import add_all_ta_features
from ta.utils import dropna

# 数据需含 Open / High / Low / Close / Volume 列
df = pd.read_csv("ta/tests/data/datas.csv", sep=",")

# 清理 NaN
df = dropna(df)

# 添加全部技术指标特征
df = add_all_ta_features(
    df, open="Open", high="High", low="Low", close="Close", volume="Volume_BTC"
)
```

### 单独添加某个指标（以布林带为例）

```python
import pandas as pd
from ta.utils import dropna
from ta.volatility import BollingerBands

df = dropna(pd.read_csv("ta/tests/data/datas.csv", sep=","))

indicator_bb = BollingerBands(close=df["Close"], window=20, window_dev=2)
df["bb_bbm"] = indicator_bb.bollinger_mavg()   # 中轨
df["bb_bbh"] = indicator_bb.bollinger_hband()  # 上轨
df["bb_bbl"] = indicator_bb.bollinger_lband()  # 下轨
df["bb_bbhi"] = indicator_bb.bollinger_hband_indicator()
df["bb_bbli"] = indicator_bb.bollinger_lband_indicator()
```

更多示例见 `examples_to_use/` 目录，其中 `visualize_features.ipynb` 演示特征可视化。

## 五、注意事项

- **上游关系**：本仓库为 fork/镜像，上游为 TA 项目（https://github.com/bukosabino/ta）；引用与再发布请遵循上游 LICENSE 并保留原作者署名。
- **数据要求**：输入必须包含 `Timestamp`、`Open`、`High`、`Low`、`Close`、`Volume` 列；未在添加特征前清理 NaN 会导致结果异常。
- **列名映射**：`add_all_ta_features` 的 `open`、`high`、`low`、`close`、`volume` 参数需指向实际列名（示例中成交量列名为 `Volume_BTC`），列名不匹配会直接报错。
- **指标非信号**：库只做特征工程，不提供买卖建议；指标值必须结合策略、风控与回测使用。
- **实盘警告**：技术指标仅供学习研究，谨慎实盘；任何特征都不构成投资建议，真实交易前请自行充分验证。
- **文档完整性**：原 README 约 22 KB，主要是 43 个指标的链接清单；本说明基于其前段分类与"How to use"段落提炼，完整清单请查阅原 README 与 `docs/`。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/ta
- 上游项目：https://github.com/bukosabino/ta
- 在线文档：https://technical-analysis-library-in-python.readthedocs.io/
- 示例目录：https://github.com/bukosabino/ta/tree/master/examples_to_use
