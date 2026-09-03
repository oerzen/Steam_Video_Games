# Steam 游戏用户行为分析与推荐增长策略（Steam_Video_Games_new）

> 重构版：以算法精度对比 + 用户分层覆盖 + 精度-覆盖甜区为主线，构建可落地的 Steam 游戏推荐增长策略。

## 项目简介

本子项目是 Steam 推荐系统题目的**重构版**，聚焦三个核心问题：如何在极度稀疏（99.83%）的数据上选出最优推荐算法、如何将个性化推荐从重度用户扩展到全量用户、如何在精度与覆盖率之间取得最优权衡。采用流行度基线 + User-KNN + Item-KNN + SVD/SVD++ 算法对比，并配合统计显著性检验与帕累托前沿分析。

## 目录结构

```
Steam_Video_Games_new/
├── Steam游戏用户行为分析与推荐增长策略.ipynb   # 主分析 Notebook
├── 可视化分析报告.md                              # 图文分析报告
├── data/steam-200k.csv                           # 原始行为数据
└── figures/
    ├── 01_playtime_distribution.png              # 游玩时长分布
    ├── 02_user_behavior.png                      # 用户行为
    ├── 03_game_popularity.png                    # 游戏流行度
    ├── 04_purchase_play.png                      # 购买-游玩转化
    ├── 05_sparsity.png                           # 稀疏性
    ├── 06_model_comparison.png                   # 模型对比
    ├── 07_statistical_test.png                   # 统计检验
    └── 08_pareto_frontier.png                    # 帕累托前沿
```

## 数据集说明

| 字段 | 描述 |
|------|------|
| `user_id` | 用户 ID |
| `game_name` | 游戏名称 |
| `action_type` | 行为类型（purchase / play） |
| `hours_played` | 游玩时长（小时） |

200,000 条记录，12,393 名用户，5,155 款游戏，无缺失值。

## 环境依赖

- Python 3.x
- 核心库：`pandas`、`numpy`、`matplotlib`、`seaborn`、`scipy`
- 机器学习/推荐：`scikit-learn`、`surprise`
- 标准库：`os`、`sys`、`collections`、`random`、`warnings`

## 运行方式

1. 安装依赖：`pip install pandas numpy matplotlib seaborn scipy scikit-learn scikit-surprise`
2. 使用 Jupyter Notebook 打开 `Steam游戏用户行为分析与推荐增长策略.ipynb`，依次执行。
3. 图表输出到 `figures/`，数据从 `data/steam-200k.csv` 读取。

## 结果结论

- **最优算法**：SVD++ 以 RMSE 1.1699 最优，SVD+Item-KNN 集成次优（1.1739）。
- **统计检验**：SVD vs Item-KNN 差异统计显著（p=0.0006）但 Cohen's d=0.034 可忽略，生产应优先考虑 Item-KNN 的可解释性。
- **分层策略**：4 层用户分层将覆盖率从 19.7% 提升至 94.1%；过滤阈值降至 3 时覆盖率 +8.3pp、RMSE 仅 +0.014。

## 项目章节

| 章节 | 主题 | 关键产出 |
|------|------|----------|
| 第 1 章 | 参与度与流行度分布 | 游玩时长长尾、581 款游戏覆盖 80% 玩家 |
| 第 2 章 | 购买-游玩转化 | 45.3% 购买从未游玩 |
| 第 3 章 | 稀疏性分析 | 矩阵稀疏度 99.83%，75% 用户评价 ≤3 条 |
| 第 4 章 | 推荐算法对比 | Popularity/User-KNN/Item-KNN/SVD/SVD++ RMSE 对比 |
| 第 5 章 | 统计显著性检验 | 配对 t 检验、Bootstrap、Cohen's d、Holm-Bonferroni |
| 第 6 章 | 覆盖率-精度甜区 | 过滤阈值 5→3 的帕累托前沿权衡 |
| 第 7 章 | 离线排序指标 | NDCG@10 的流行度偏差 |
| 第 8 章 | 分层与改进落地 | ALS-WR 隐式反馈、SVD++、4 层分层策略 |
