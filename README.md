# Agent Benchmark Research

面向室内建筑空间、BIM、SpatialMP4ToBIM 与人机协同的 Agent Benchmark 文献调研。

更新：2026-12-10。当前处于检索扩展、来源筛查及证据提取阶段。**尚未达到检索饱和，尚未完成系统性全文分析。**

## 当前进度

- 主索引：264 条来源初筛记录（P001–P264），含论文、数据集、项目、挑战、综述及版本扩展，并非 264 个独立 Benchmark。
- 原始候选：125 条（122 条已纳入或关联主索引，1 条按范围排除，2 条原始来源仍待核）。
- 已有初步分析：44 项；其余 220 项待逐项全文分析。
- 证据矩阵：55 条已有证据；原始 101 个问题保留，问题覆盖为初步状态。
- 不把编号唯一性等同 DOI/版本完全去重；不把来源初筛等同精读或复现。

## 文献分类

|方向|主分类记录数|
|---|---:|
|D01 综合具身智能|17|
|D02 空间理解与空间数据|54|
|D03 空间导航与环境|31|
|D04 任务规划|26|
|D05 任务执行、工具与安全|44|
|D06 人机协同|22|
|D07 AR/VR 与人员作业|19|
|D08 建筑工程与 BIM|51|
|合计|264|

每条文献只有一个主方向，可含多个次方向标签。P 编号稳定。

## 文件结构与阅读入口

|文件|用途|
|---|---|
|[ResearchQuestions.md](ResearchQuestions.md)|原始101项问题，不修改|
|[ResearchProtocol.md](ResearchProtocol.md)|检索、纳排与停止标准|
|[LiteratureIndex.md](LiteratureIndex.md)|统一主索引，按八个研究方向组织|
|[LiteratureAnalysis.md](LiteratureAnalysis.md)|44项已有分析及专题比较，按主题组织|
|[EvidenceMatrix.md](EvidenceMatrix.md)|证据与问题映射，含证据状态|
|[QuestionCoverage.csv](QuestionCoverage.csv)|101项问题的覆盖与后续动作|
|[QuestionAnswers.md](QuestionAnswers.md)|已有问题回答与待验证说明|
|[ResearchGap.md](ResearchGap.md)|研究空白假设及边界|
|[Search/KeywordSearch.md](Search/KeywordSearch.md)|累计关键词与检索记录|
|[Search/SourceScreening.md](Search/SourceScreening.md)|原始来源核查、版本合并、筛选理由|
|[Search/CandidateQueue.md](Search/CandidateQueue.md)|候选历史及当前待核线索|
|[Implementation/Habitat-SPL.md](Implementation/Habitat-SPL.md)|已核实的部分指标源码实现|

## 停止条件与剩余工作

依照研究协议：完成规定关键词查询和核心文献前后向引用追踪，解决待核候选，并连续两次独立补充检索无新增合格研究，才可称限定范围内检索饱和。当前仍有新增结果，且未完成数据库导出与系统去重。C044 WhatIsWhere 与 C121 Jiang/Dong 建筑Agent线索仍待核原始来源；保留线索而不猜测题名。后续全文分析优先D08、D07、D06、D02与D03，并逐条填入证据矩阵，更新问题覆盖和研究空白。不得以现有索引直接声称不存在建筑空间Agent Benchmark。

文件以研究方向与用途组织，原有分析、检索历史与编号已迁移到对应统一文件；变更历史由Git保存。
