# 建筑空间 Agent Benchmark 文献调研

更新：2026-12-10。阶段：四轮文献检索；本轮重点是关键词扩展与候选发现，不新增全文分析结论；未达到文献饱和或全文/代码验证完成。

## 研究边界
原始问题以 [ResearchQuestions.md](ResearchQuestions.md) 为准，共 101 项，不修改原文。本任务无预设文献库，仅有 SpatialMP4ToBIM 作为潜在空间数据基础。当前不开发 Agent，不预设创新结论。

## 当前进度
- P001–P109：109 项有原始论文、出版记录或项目来源的初筛文献（含 Benchmark、数据集、方法、人员实验、综述，不等同 109 个 Benchmark）；P045–P109 为第四轮新增，尚待精读。
- C001–C125：125 条待逐篇核实的候选线索，尚未完成严格 DOI/版本去重，不计入 109 项。
- E001–E055：55 条累计证据/研究推断记录。
- 101 个问题均有初步归纳回答：91 项具文献部分证据，9 项具源码部分证据，1 项研究空白仍待验证（RQ10.01）。覆盖不等同完成。
- 已核查 Habitat 导航指标源码；未运行 Benchmark、未下载全量数据；部分出版商全文入口无法访问，已标记摘要级证据。

## 文件索引
|文件|说明|
|---|---|
|[ResearchQuestions.md](ResearchQuestions.md)|原始 101 个问题|
|[ResearchProtocol.md](ResearchProtocol.md)|检索与筛选协议|
|[LiteratureIndex.md](LiteratureIndex.md)|109 项文献及来源、检索记录|
|[Round01-Analysis.md](Round01-Analysis.md)|P001–P012 分析|
|[Round02-Analysis.md](Round02-Analysis.md)|P013–P033 分析及 BIM 评价深入核查|
|[Round03-Construction.md](Round03-Construction.md)|P034–P044 建筑现场专项检索与局限|
|[Search/Round04.md](Search/Round04.md)|八方向关键词、65 项新增初筛文献及用途|
|[Search/CandidateQueue.md](Search/CandidateQueue.md)|125 条待核实的发现线索、来源和初筛流程|
|[EvidenceMatrix.md](EvidenceMatrix.md)|累计 55 条记录与 RQ 对应|
|[QuestionCoverage.csv](QuestionCoverage.csv)|101 个问题逐项证据状态|
|[QuestionAnswers.md](QuestionAnswers.md)|101 个问题初步归纳及第三轮补充|
|[ResearchGap.md](ResearchGap.md)|相关先验工作与待验证差异|
|[Implementation/Habitat-SPL.md](Implementation/Habitat-SPL.md)|导航成功、SPL、碰撞的源码说明|

## 证据状态
Reported：论文/项目/数据说明明确报告。Partial：摘要级或仅部分回答。Code-verified：实际源码核实。Data-verified：实际数据文件核实。Reproduced：运行验证。Inferred：调研者推断。本文献库未完成全文系统综述。QuestionCoverage.csv 的部分证据状态不代表整个问题已回答。

## 下一步优先顺序
0. 逐项核查 C001–C125，确认原始来源、题名、DOI、版本关系与纳入/排除；继续对八方向关键词和引用链做补充检索。
1. P034–P038、P041、P042：建筑巡检、XR Agent、现场人机协同；特别核查与拟议 Benchmark 的重合。
2. P009、P028、P029、P031：实际 IFC/GUI 任务、评价器、标注及数据版本。
3. P006、P013、P015、P017：协作、导航约束、里程碑、禁止事件及共享状态实现。
4. 对各核心研究完整执行前后向引用追踪、记录排除理由、核查全文并补充交叉证据。
5. 逐项明确数据与评价器版本；可复现条件允许时验证最少一个任务，不把未运行的实现当作已复现。
6. 研究空白充分验证后再设计自有 Benchmark；此前不锁定创新点和工程误差阈值。
