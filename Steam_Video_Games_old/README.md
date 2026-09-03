# Steam 游戏推荐系统（Steam_Video_Games_old）

> 旧版：基于协同过滤的 Steam 游戏推荐系统完整探索，覆盖 EDA、推荐引擎、统计检验与六大改进方向（20 章）。

## 项目简介

本子项目是 Steam 推荐系统题目的**旧版**实现，是一份体系完整的推荐系统探索 Notebook。从数据理解、预处理、EDA，到协同过滤推荐引擎、模型评估、业务指标、冷启动问题，再到统计显著性检验与六大改进方向（隐式反馈 ALS-WR、混合推荐、用户分层、加权融合、超参数优化、执行验证），覆盖推荐系统从理论到工程落地的完整链路。

## 目录结构

```
Steam_Video_Games_old/
├── steam_recommendation_system.ipynb   # 主分析 Notebook
└── steam-200k.csv                      # 原始行为数据
```

## 数据集说明

| 字段 | 描述 |
|------|------|
| `user_id` | 用户 ID |
| `game_name` | 游戏名称 |
| `action_type` | 行为类型（purchase / play） |
| `hours_played` | 游玩时长（小时） |

200,000 条记录，12,393 名用户，5,155 款游戏。数据文件位于本目录根路径。

## 环境依赖

- Python 3.x
- 核心库：`pandas`、`numpy`、`matplotlib`、`seaborn`、`scipy`
- 机器学习/推荐：`scikit-learn`、`surprise`
- 标准库：`os`、`collections`、`random`、`warnings`

## 运行方式

1. 安装依赖：`pip install pandas numpy matplotlib seaborn scipy scikit-learn scikit-surprise`
2. 使用 Jupyter Notebook 打开 `steam_recommendation_system.ipynb`，依次执行。
3. 数据文件（`steam-200k.csv`）与 Notebook 位于同一目录（已满足）。

## 结果结论

- **数据洞察**：数据高度稀疏、购买未玩比例高、长尾游戏缺乏曝光。
- **算法性能**：基于模型的 SVD 优于基于记忆的 KNN，SVD++ 融合隐式反馈取得最优精度。
- **业务指标**：离线排序指标存在流行度偏差，需配合新颖度/覆盖率与在线 A/B 验证。

## 项目章节

1. 导入库与环境配置（含分析流程路线图、核心依赖库）
2. 数据加载与初步探索
3. 数据预处理与特征工程
4. 探索性数据分析（EDA）
5. 协同过滤推荐系统（方法论概述）
6. 模型评估与对比
7. 推荐结果展示（示例用户个性化推荐）
8. 模型深入分析
9. 推荐系统业务指标分析
10. 冷启动问题分析与缓解策略
11. 结论与展望（核心发现总结、改进方向、最终建议）
12. 项目报告摘要
13. 统计显著性检验
14. 方向一：隐式反馈建模（ALS-WR + BPR）
15. 方向二：基于 SVD 隐向量的混合推荐
16. 方向三：用户分层推荐策略
17. 方向四：多模型加权融合
18. 方向五：超参数优化
19. 方向六：稀疏数据增强
20. 执行验证与结论修正
