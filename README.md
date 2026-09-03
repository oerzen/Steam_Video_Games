# Steam 游戏用户行为分析与推荐增长策略（Steam_Video_Games）

> 基于 Steam-200k 数据集（200,000 条记录 / 12,393 用户 / 5,155 游戏），构建协同过滤推荐系统，探索从稀疏数据到全量用户覆盖的增长策略。

## 项目简介

Steam 平台拥有海量游戏目录，用户面临「选择过载」。本项目基于用户购买/游玩行为数据构建推荐系统，核心挑战在于：数据极度稀疏、45.3% 购买从未被游玩、长尾游戏缺乏曝光。

本目录包含同一题目的两个版本实现：

| 子项目 | 定位 | 内容 |
|--------|------|------|
| `Steam_Video_Games_old/` | 旧版探索 | 单一 Notebook，协同过滤推荐系统的完整探索（20 章，含统计检验与六大改进方向） |
| `Steam_Video_Games_new/` | 重构版 | 单一 Notebook，聚焦算法对比 + 分层覆盖 + 精度-覆盖甜区，含数据与图表目录 |

## 目录结构

```
03/
├── Steam_Video_Games_old/                        # 旧版：推荐系统完整探索
│   ├── steam_recommendation_system.ipynb
│   ├── steam-200k.csv
│   └── README.md
└── Steam_Video_Games_new/                        # 新版：推荐算法与增长策略
    ├── Steam游戏用户行为分析与推荐增长策略.ipynb
    ├── 可视化分析报告.md
    ├── data/steam-200k.csv
    ├── figures/       # 8 张分析图表（*.png）
    └── README.md
```

## 数据集说明

| 字段 | 描述 |
|------|------|
| `user_id` | 用户 ID |
| `game_name` | 游戏名称 |
| `action_type` | 行为类型（purchase / play） |
| `hours_played` | 游玩时长（小时） |

数据规模：200,000 条记录（去重后 199,293），12,393 名用户，5,155 款游戏，无缺失值。

## 环境依赖

- Python 3.x
- 核心库：`pandas`、`numpy`、`matplotlib`、`seaborn`、`scipy`
- 机器学习/推荐：`scikit-learn`、`surprise`（协同过滤）
- 标准库：`os`、`sys`、`collections`、`random`、`warnings`

## 运行方式

1. 安装依赖：`pip install pandas numpy matplotlib seaborn scipy scikit-learn scikit-surprise`
2. 使用 Jupyter Notebook 打开对应 `.ipynb` 文件，按顺序执行单元格。
3. 新版图表输出到 `figures/` 目录；数据文件旧版位于根目录、新版位于 `data/` 子目录。

## 结果结论

- **数据瓶颈**：交互矩阵稀疏度 99.83%，581 款游戏覆盖 80% 玩家，45.3% 购买从未游玩。
- **最优算法**：SVD++ 以 RMSE 1.1699 最优；SVD 与 Item-KNN 差异统计显著但 Cohen's d=0.034 可忽略。
- **分层策略**：4 层用户分层将推荐覆盖率从 19.7% 提升至 94.1%；过滤阈值降至 3 时覆盖率 +8.3pp、RMSE 仅 +0.014，存在精度-覆盖甜区。
