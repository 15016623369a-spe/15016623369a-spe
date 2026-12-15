# Jace

我在四川大学读应用统计，研究方向是信息融合。最近在做信贷风控和因果推断，也写一些用来调试和评测 Agent 的工具。

## 统计建模

**[UpliftOpt](https://github.com/15016623369a-spe/upliftopt-e2e)** · [实验报告](https://github.com/15016623369a-spe/upliftopt-e2e/blob/main/reports/causal_uplift_report.md)

如果广告只能投给 30% 的用户，按增量效果排序，能比按访问概率排序多带来多少访问？

在 Criteo 的离线实验里，X-Learner 的 Qini 更高，但两种策略的全体访问率估计只差 **+0.0047 个百分点**，95% 置信区间为 [−0.0228, +0.0322] 个百分点。这个预算下，我还不能断言换策略有收益。

**[CreditRisk](https://github.com/15016623369a-spe/creditrisk-e2e)** · [建模报告](https://github.com/15016623369a-spe/creditrisk-e2e/blob/main/reports/risk_modeling_report.md)

用 DuckDB 把 92 周的信贷申请和历史征信记录拼成特征表，留出最后 15 周做时间外验证。我关心的是，评分卡换成树模型后，在相同通过率下，哪些申请会被改判？这两批人的实际违约率相差多少？

## 工具与应用

| 项目 | 实现 |
| --- | --- |
| [RepoLedger](https://github.com/15016623369a-spe/repoledger) | 从 Git 仓库生成带源码引用的 Wiki。[运行时](https://github.com/15016623369a-spe/repoledger/blob/main/docs/runtime.md)从事件日志恢复中断的工具调用和审批状态。 |
| [whetstone](https://github.com/15016623369a-spe/whetstone) | 固定模型和任务，每次只改一个运行时组件，比较上下文压缩、工具按需加载等设计的影响。 |
| [FitCheck](https://github.com/15016623369a-spe/bojililun) | 我参与开发的健身手账。训练页和日历共用[同一份训练记录](https://github.com/15016623369a-spe/bojililun/blob/main/lib/training-log.ts)，避免一次训练被重复统计。 |

还有一组[少样本分类实验](https://github.com/15016623369a-spe/fsclip-consistency)，研究冻结 CLIP 后，按类别调整一致性约束会怎样影响新类别的识别。
