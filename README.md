# 建筑空间 Agent Benchmark 文献调研

更新：2026-12-10；阶段：首轮种子文献与证据提取已提交。

## 研究边界
原始问题以 [ResearchQuestions.md](ResearchQuestions.md) 为准，共 101 项。本任务无预设文献库，仅有 SpatialMP4ToBIM 项目作为潜在空间数据基础。当前不开发 Agent，不预设创新结论。

## 当前成果
- [ResearchProtocol.md](ResearchProtocol.md)：检索、筛选与证据提取协议。
- [LiteratureIndex.md](LiteratureIndex.md)：首轮候选研究、原始论文与项目入口。
- [Round01-Analysis.md](Round01-Analysis.md)：首轮研究对比与建筑适用性分析。
- [EvidenceMatrix.md](EvidenceMatrix.md)：21 条初始证据与问题映射。
- [QuestionCoverage.csv](QuestionCoverage.csv)：101 项问题逐条覆盖状态；54 项文献部分证据、9 项源码部分证据、4 项假设、34 项未检查。
- [Implementation/Habitat-SPL.md](Implementation/Habitat-SPL.md)：导航成功、SPL、碰撞统计的实际源码分析。

## 状态约定
Reported = 原始论文摘要、项目页面或数据说明明确报告；Code-verified = 实际源码核实；Data-verified = 实际数据文件核实；Reproduced = 实际运行；Not checked = 未检查；Inferred = 调研推断。本轮不将 README 阅读标成源码验证，也不将在线样本预览标成完整数据验证。

## 下一轮优先项
1. 对 EAI、PARTNR、BIM-Edit、IFC-Bench 进行全文、附录、评价器与实际样本核查。
2. 补充建筑巡检、AR 作业指导、真实人员实验及多楼层导航研究。
3. 逐项汇总 101 个问题的证据，标记缺失证据，不以未找到证明研究空白。
4. 验证 SpatialMP4ToBIM 可提供的观测及精度，独立建立真值后再制定任务阈值。
