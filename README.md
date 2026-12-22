<img width="100%" src="./assets/jace-mark.svg" alt="Jace. Applied Statistics · Machine Learning · AI Systems — Sichuan University">

<p align="center">
<a href="#user-content-统计建模"><img src="./assets/index-modeling.svg" alt="Modeling" width="20%"></a><a href="#user-content-视觉与信息融合"><img src="./assets/index-vision.svg" alt="Vision" width="20%"></a><a href="#user-content-agent-系统"><img src="./assets/index-agents.svg" alt="Agents" width="20%"></a><a href="#user-content-应用与工具"><img src="./assets/index-apps.svg" alt="Apps" width="20%"></a><a href="#user-content-学习与复现"><img src="./assets/index-notes.svg" alt="Notes" width="20%"></a>
</p>

我是 Jace，在川大读应用统计硕士，研究信息融合。喜欢折腾新技术，更喜欢动手把它们做成用得顺手、跑得稳定的产品。

学了这么久统计，我估得最不准的还是「就试半小时」。

## 统计建模

### [CreditRisk](https://github.com/15016623369a-spe/creditrisk-e2e)　跨周期信贷风险

我用 DuckDB 聚合 Home Credit 约 152 万笔申请的历史记录，按审批时间划分 92 周数据，前 64 周训练，接下来 13 周验证，最后 15 周留作时间外测试。分箱和 WOE 只在训练期拟合，漂移筛查与概率校准在留出期之前完成。

在 80% 通过率的离线模拟中，多表评分卡和调参后 LightGBM 对应的坏账率分别为 **1.08% 和 0.65%**。我把两种模型意见相反的申请单独拿出来，检查换入和换出人群的违约率。另一个发现是，删掉漂移特征可以降低分数 PSI，但在这组治理实验里，全特征基线的 Gini Stability 最高。

<sub>[建模报告](https://github.com/15016623369a-spe/creditrisk-e2e/blob/main/reports/risk_modeling_report.md)　·　[评分卡逐周数据](https://github.com/15016623369a-spe/creditrisk-e2e/blob/main/artifacts/scorecard_metrics.json)　·　[树模型逐周数据](https://github.com/15016623369a-spe/creditrisk-e2e/blob/main/artifacts/gbdt_metrics.json)</sub>

### [UpliftOpt](https://github.com/15016623369a-spe/upliftopt-e2e)　营销增量与预算分配

预算有限时，该触达谁、发哪种优惠？我先用 Criteo 的 1,398 万条随机实验数据估计每个人的广告增量，再用整数求解器在总预算内给每个人选定一个动作。

按模型排序只触达 **30%** 的人，就能保留全量投放 **97%** 的增量访问，95% 区间为 94% 到 102%。这一档普通响应模型也能做到约 97%，两者差值的区间跨零。触达收紧到 10% 时差距才拉开，增量模型保留 81%，响应模型 66%，这是看过多个档位后的探索性结果。

多种优惠的分配在五种动作的半合成数据上评价，方案达到理论最优增量的 96% 到 98%。原来的求解器每试一个价格就把所有人重算一遍，改成只重算选择还可能变的人后，一百万人从约 4 秒降到约 **0.4 秒**，名单不变。以上均为离线评估，优惠成本为设定值，线上效果需 A/B 实验验证。

<sub>[真实数据报告](https://github.com/15016623369a-spe/upliftopt-e2e/blob/main/reports/causal_uplift_report.md)　·　[多种优惠的分配报告](https://github.com/15016623369a-spe/upliftopt-e2e/blob/main/reports/v4/full/v4f01-r1/report.md)　·　[求解器提速](https://github.com/15016623369a-spe/upliftopt-e2e/blob/main/docs/v4/solver_speed.md)</sub>

## 视觉与信息融合

### [FSCLIP](https://github.com/15016623369a-spe/fsclip-consistency)　少样本图像分类

如果 CLIP 用手写提示识别某种花时经常出错，训练时还要让学到的提示贴近它吗？我冻结 ViT-B/16，只训练 **2,048 个共享提示参数**。用基础类训练图估计每类提示的可靠性，保持平均约束强度不变，再比较固定权重、自适应权重和打乱权重的结果。

| 数据集 | 观察 |
| --- | --- |
| Flowers102 · 4-shot | 10 个训练种子。相比固定权重，低可靠组准确率平均提高 **8.03** 个百分点，基础类与新类准确率的调和均值从 80.69% 升至 81.45%，9 个种子提升。对测试类别重抽样时，区间下限只有 +0.01；与打乱权重相比，区间仍跨零。 |
| Oxford-IIIT Pet · 1/4/8-shot | 冻结模型本身已经很准，4-shot 和 8-shot 下每个种子只有 0–1 个低可靠基础类，三个设置都没有稳定优势。 |

<details>
<summary>查看 Flowers102 的类别结果与配对实验图</summary>

<a href="https://github.com/15016623369a-spe/fsclip-consistency"><img width="76%" src="https://raw.githubusercontent.com/15016623369a-spe/fsclip-consistency/main/outputs/v2_1/flowers102_k4_s10/fig_reliability_vs_base_delta.png" alt="Flowers102 各类别的可靠性与准确率变化"></a>

每个点代表一个基础类。左侧低可靠类别的提升最大，13 个低可靠类别里有 1 个下降。

<a href="https://github.com/15016623369a-spe/fsclip-consistency"><img width="100%" src="https://raw.githubusercontent.com/15016623369a-spe/fsclip-consistency/main/outputs/v2_1/flowers102_k4_s10/fig_paired_hm.png" alt="不同随机种子下调和均值的配对比较"></a>

</details>

### [Multi-target tracking](https://github.com/15016623369a-spe/Message-Passing-Algorithms-for-Scalable-Multitarget-Tracking-test)　多传感器目标跟踪

同一个仓库里有两条独立的实验路线。一个从带杂波的量测中推断关联关系，另一个直接预测目标集合。

- **[粒子置信传播 · BP](https://github.com/15016623369a-spe/Message-Passing-Algorithms-for-Scalable-Multitarget-Tracking-test/blob/main/docs/IMPLEMENTATION.md)**　把 Meyer 等人的 MATLAB 实现移植到 Python，保留粒子重采样和传感器更新顺序，增加 BP 收敛记录、近零分母保护与 OSPA 诊断。
- **[Transformer · MT3](https://github.com/15016623369a-spe/Message-Passing-Algorithms-for-Scalable-Multitarget-Tracking-test/blob/main/experiments/mt3/docs/EXPERIMENT_REPORT.md)**　把 Pinto 等人的代码整理成可逐格运行的 Notebook，验证训练、权重重载与 GOSPA 评估。短程训练后两组预测都未通过 0.9 的存在概率阈值，误差全部来自漏检，尚未复现论文精度。

## Agent 系统

### [RepoLedger](https://github.com/15016623369a-spe/repoledger)　可以中断的仓库助手

RepoLedger 把 Git 仓库编成带源码出处的 Wiki，代码变更后只更新受影响的页面。我把模型请求、工具结果和人工审批写进同一份[追加式日志](https://github.com/15016623369a-spe/repoledger/blob/main/agent/events.py)。如果进程在写到半行时崩溃，重启后先备份残缺的字节，再根据完整事件[判断下一步](https://github.com/15016623369a-spe/repoledger/blob/main/agent/loop.py)。`replay` 可以回查当时读过哪些代码。

我在同一份代码上测试了 30 道问答。27 对可比结果中，纯源码组严格判分 **27/27**，开放 Wiki 的组是 **25/27**。复查发现两次失分都出在 JSON 格式上。这也是我保留原始回答和评分规则的原因。

<sub>[运行时设计](https://github.com/15016623369a-spe/repoledger/blob/main/docs/runtime.md)　·　[配对评测与失分复查](https://github.com/15016623369a-spe/repoledger/blob/main/docs/week4.md)</sub>

### [whetstone](https://github.com/15016623369a-spe/whetstone)　编程 Agent 的消融实验

怎样把模型能力和运行时配置的影响分开？我把代码修复任务按上下文压力分层，分别改变工具定义加载方式、上下文裁剪和子任务委派，保存执行轨迹供回放。

一次排查中，我把工具按需加载和裁剪预算拆成 **2 × 2** 对照。在 `multi-bug-a` 上，预算为 12,000 时两种加载方式都通过 3/3，收紧到 2,500 后都变成 0/3。这个任务上，裁剪预算解释了原先看似由工具加载造成的差异。

<sub>[实验日志与撤回记录](https://github.com/15016623369a-spe/whetstone/blob/main/docs/lab-notebook.md)　·　[裁剪预算对照](https://github.com/15016623369a-spe/whetstone/blob/main/docs/rerun-2026-11-29/trim-isolation.md)　·　[CLI](https://github.com/15016623369a-spe/whetstone/blob/main/src/cli.ts)</sub>

### 见数　从查表到核对业务口径

**[Text2SQL Agent](https://github.com/15016623369a-spe/text2sql-agent)**　用户问「9 月营收」时，系统先确认是否扣除退款。追问「只看华南」会沿用已经确认的月份与口径。支持 Excel、SQLite 和只读 PostgreSQL，每轮都能展开 SQL、查看筛选条件并导出结果。[逐步演示](https://github.com/15016623369a-spe/text2sql-agent/blob/main/docs/demo.md)

**[Agentic RAG](https://github.com/15016623369a-spe/jianshu-react)**　如果两个月执行不同的退款政策，同一条 SQL 也可能算错。这个版本先检索生效公告和产品手册，核对版本后再执行只读查询。证据不足时补查或拒答。在自建的 150 题评测中，确定性流程通过 146 题，加入模型兜底后通过 150 题。[评测条件与结果](https://github.com/15016623369a-spe/jianshu-react/blob/main/docs/v3-m5-release-report.md)

## 应用与工具

<p align="center">
<a href="https://github.com/15016623369a-spe/synapse-zhimai"><img width="46%" src="https://raw.githubusercontent.com/15016623369a-spe/synapse-zhimai/main/docs/screenshots/03-graph.png" alt="Synapse 知脉 · 分区知识图谱"></a>
<a href="https://github.com/15016623369a-spe/reglyph-pdf"><img width="51%" src="https://raw.githubusercontent.com/15016623369a-spe/reglyph-pdf/main/docs/assets/workspace.png" alt="ReGlyph PDF · 扫描文档编辑工作区"></a>
</p>

**[Synapse · 知脉](https://github.com/15016623369a-spe/synapse-zhimai)**　个人文档检索与知识图谱。BM25 和本地向量检索先合并候选，再按文档分配片段名额，减少单篇长文占满上下文的情况。答案能回到原文，文档、概念和标签也能在分区图谱里浏览。联网补充的资料经过确认才入库。

**[ReGlyph PDF](https://github.com/15016623369a-spe/reglyph-pdf)**　给扫描件和扁平化 PDF 做局部文字编辑。PaddleOCR 定位文字，用户逐页确认替换范围，程序只修复选中区域的背景，再叠加可编辑文字层。项目保留原页供对照，支持导出 PDF 和 PowerPoint。[编辑器架构](https://github.com/15016623369a-spe/reglyph-pdf/blob/main/docs/architecture.md)

**[FitCheck](https://github.com/15016623369a-spe/bojililun)**　计划做五组，实际做了三组，周报里就该只算三组。我把训练页和回顾页接到[同一份训练日志](https://github.com/15016623369a-spe/bojililun/blob/main/lib/training-log.ts)，避免重复计数。我负责的[记忆层](https://github.com/15016623369a-spe/bojililun/blob/main/lib/memory.ts)把需要长期保留的约束和每次训练事件分开管理，写入长期记忆前先确认。

**[学以成片](https://github.com/15016623369a-spe/xue-yi-cheng-pian-agent)**　把课后笔记做成教学视频。模型按原文出处规划讲稿和分镜，人工审阅后，Python 调度本地语音、Remotion 和 FFmpeg。制作任务会保存状态，改动讲稿后可复用未受影响的素材。[任务恢复与渲染流程](https://github.com/15016623369a-spe/xue-yi-cheng-pian-agent/blob/main/docs/public/ARCHITECTURE.md)

**[Prism · 棱镜](https://github.com/15016623369a-spe/paper-prism)**　我读英文论文时用的 [Agent Skill](https://github.com/15016623369a-spe/paper-prism/blob/main/SKILL.md)。按方法、证据和适用条件整理阅读卡，标注关键结论在原文中的位置。跨论文复用术语编号，遇到相近方法时对照旧卡，记录实验设置和结论分歧，供组会使用。

## 学习与复现

**[上海房价回归](https://github.com/15016623369a-spe/ml-project)**　从 2019 年上海挂牌记录中抽取 3,000 条，用挂牌单价的对数比较线性回归、随机森林与梯度提升。随机森林在 600 条测试样本上的 R² 为 0.8026，[Notebook](https://github.com/15016623369a-spe/ml-project/blob/main/%E4%B8%AD%E5%9B%BD%E5%9F%8E%E5%B8%82%E6%88%BF%E4%BB%B7%E5%9B%9E%E5%BD%92%E9%A1%B9%E7%9B%AE_%E4%BB%A3%E7%A0%81%E4%B8%8E%E8%A7%A3%E9%87%8A.ipynb) 也保留了训练与测试误差差距和变量口径说明。

**[Transformer Learning](https://github.com/15016623369a-spe/transformer-learning)**　用小词表和随机权重逐步实现位置编码、多头注意力、因果掩码与残差连接。最后把各层组装成 [TinyPreNormBlock](https://github.com/15016623369a-spe/transformer-learning/blob/main/C02/lesson05.py)，检查填充位置和张量形状。

**[Hugging Learning](https://github.com/15016623369a-spe/hugging-learning)**　在真实分词器和预训练模型上跟踪一次生成过程。[推理脚本](https://github.com/15016623369a-spe/hugging-learning/blob/main/hugging_learn/lesson08.py)比较贪心解码与采样，打开和关闭 KV 缓存核对输出 token，并用固定种子检查重复采样。

**[Agent Learn](https://github.com/15016623369a-spe/agent-learn)**　从 FastAPI 的请求处理、异常和日志开始，搭建一个生成会议议程、报告提纲和邮件草稿的练习服务。[上下文工程笔记](https://github.com/15016623369a-spe/agent-learn/blob/main/llm/README.md)单独记录输入缺失检查、消息构造与输出验证。

### 上游项目阅读

| 仓库 | 阅读重点 | 原项目 |
| --- | --- | --- |
| [Ragent](https://github.com/15016623369a-spe/ragent) | Java RAG 系统如何并行召回关键词、向量和图谱结果，再用 RRF 合并排序。 | [nageoffer/ragent](https://github.com/nageoffer/ragent) |
| [DocsGPT](https://github.com/15016623369a-spe/DocsGPT) | 多来源文档如何接入知识库，以及数据连接器、检索和问答服务如何协作。 | [arc53/DocsGPT](https://github.com/arc53/DocsGPT) |

<p align="right"><sub><a href="#start-of-content">↑ Back to top</a></sub></p>
