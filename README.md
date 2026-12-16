# Inflation-Deflation 加噪拓展实验

机器学习期末项目 · [原论文](https://jmlr.org/papers/v24/21-0235.html) · [队友的复现基线 PR #6](https://github.com/001eander/Inflation-Deflation/pull/6)

我们在同一个球面密度估计任务上，分别考察**什么时候加、在哪里加、沿什么方向加**。目前收录两份初步报告、21 个正式模型的评估结果和 14 张图。

## 实验导航

| 维度 | 研究问题 | 进度 | 报告 | 记录和结果 |
| --- | --- | --- | --- | --- |
| [时间](time/) | 先加大噪声再逐步减小，能学得更准吗？ | 初步报告 · 9 次 | [固定、递减与打乱](time/01-noise-schedule/) | [训练记录](time/01-noise-schedule/records/) · [结果表](time/01-noise-schedule/results/) · [图表](time/01-noise-schedule/figures/) |
| [空间](spatial/) | 同样的平均方差，应该分给稀疏处还是密集处？ | 初步报告 · 12 次 | [按局部疏密分配强度](spatial/01-local-scale/) | [训练记录](spatial/01-local-scale/records/) · [结果表](spatial/01-local-scale/results/) · [图表](spatial/01-local-scale/figures/) |
| [方向](direction/) | 改变噪声方向会怎样影响密度估计？ | 待归档 | — | — |

### 时间维度

固定组的平均 KS 最低（**0.004976**）。递减组为 0.006548，打乱组为 0.014088。递减在三轮中都优于打乱，和固定组相比只赢了一轮。另一个指标 L1 上，递减组在三轮中都更低。

[![时间实验中点网格三联图](time/01-noise-schedule/figures/temporal_panel_midpoint.png)](time/01-noise-schedule/)

### 空间维度

稀疏处加厚的平均 KS 最低（**0.004478**），比同批固定组的 0.004661 低 3.9%，三个种子中赢了两次。稀疏区自身的相对 L1 却高了 8.9%，说明整体改善与局部改善可以不同步。

[![空间实验中点网格三联图](spatial/01-local-scale/figures/model_panel_midpoint.png)](spatial/01-local-scale/)

## 如何比较

两批实验都用 sphere / correlated、BNAF、随机种子 3、4、5，每个模型更新 49,999 次，在 500 × 500 中点网格上评估末步模型。KS 越小越好。

**只在同一批次内比较。** 两批实验各自重训固定组，训练环境和逐步学习率记录不同。每个方案都有 3 次独立重复，结果用于探索。图中的连线、重复评估点和训练日志都不增加独立样本数。

## 文件怎么找

每次实验都有一个独立目录，打开即可阅读报告。进入 `records/` 查训练设置和日志，进入 `results/` 查全精度结果与复核表，进入 `figures/` 查看或下载原图。时间实验另附[详细报告](time/01-noise-schedule/details.md)。

新增实验可使用[归档模板](templates/experiment.md)。模型权重、运行环境和云平台私密信息不放在这个仓库中。
