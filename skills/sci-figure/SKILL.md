---
name: sci-figure
description: 科研数据可视化与论文出版级出图（Python/R，中英文期刊）。当用户给数据问怎么画/用什么图、要论文配图或 figure、提 matplotlib/seaborn/ggplot/plotly、误差棒、显著性标注、色盲配色、矢量导出、中文论文图表、Nature/Science/IEEE/中文核心期刊图、多面板组合图时使用。
---

# sci-figure

数据图的两个子工作流，按任务进：

| 任务 | 进 |
|---|---|
| 只丢数据/不知道用什么图、要 EDA 剖析、中文期刊、拦截经典画图错误（小样本均值柱、双 Y 轴、饼图等） | `references/scipilot/SKILL.md` |
| 已定图型出出版级整图：Nature/SCI 版式、多面板复合图、R/ggplot2、示意图+数据混合版式 | `references/nature-figure/SKILL.md` |

- 判断不了就先进 scipilot（选图是前置步骤），图型定了要投稿级打磨再进 nature-figure。
- 两棵子树原样 vendor、内部链接自包含，不在本文件复述内容。
- 纯数据图走 scipilot 的 profile→选图→自检闭环；它不做示意图/流程图——可编辑矢量图用 `academic-figures-drawer`，轻量 SVG 示意图用工作区 `svg-figure`。
