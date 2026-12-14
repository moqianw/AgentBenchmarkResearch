# Agent Benchmark Research

面向建筑空间、BIM、SpatialMP4ToBIM 与人机协同的 Agent Benchmark 文献调研。

更新：2026-12-14。**当前执行阶段：原始来源及全文资格筛选。** 已完成全库初筛、优先级分配和重点文献资格状态记录；尚未完成全部全文审查。保留原始文献库及P编号，筛选结果另存，不删除记录。

## 当前状态

|项目|数量|
|---|---:|
|原始发现记录|1439|
|核心候选 CORE|497|
|补充候选 SUPPORT|701|
|待复核 REVIEW|223|
|暂排除 EXCLUDE|18|
|重点优先核查候选（CORE子集）|156|
|P1 第一优先|57|
|P2 第二优先|99|

497条核心候选中，156条构成重点优先队列，其余341条仍保留。701条补充候选用于按问题补充数据、环境、技术和方法；223条待复核不作为排除。18条暂排除仍保留记录和理由。18条重点候选进行原始摘要入口检查，11条确认摘要相关，7条入口不可达。未完成所有论文的摘要与全文筛选，不能把初筛数量当作最终纳入篇数。

## 原始来源及全文资格核查（当前）

2026-12-14：156条重点候选均已尝试原始来源核查，见 [Eligibility.md](Screening/Eligibility.md) 与 [Eligibility.csv](Screening/Eligibility.csv)。累计39条正文资格通过、62条摘要通过、25条官方资源通过、30条待解决。P1正文通过25/57，P2正文通过14/99。本次新增11条正文资格记录，23条再次尝试正文未成功。尚未完成全文资格、正式纳入、精读或复现。

## 筛选成果（当前阅读入口）

|文件|用途|
|---|---|
|[Screening/README.md](Screening/README.md)|筛选报告、判定条件、分类统计及限制|
|[Screening/ScreeningDecisions.csv](Screening/ScreeningDecisions.csv)|1439条逐项状态、原因、证据、来源、疑似重复及潜在RQ|
|[Screening/CoreCandidates.md](Screening/CoreCandidates.md)|497条核心候选|
|[Screening/PriorityReading.md](Screening/PriorityReading.md)|156条优先核查候选及其主题|
|[Screening/PriorityReading.csv](Screening/PriorityReading.csv)|可筛选的P1/P2清单|
|[Screening/AbstractChecks.md](Screening/AbstractChecks.md)|历史18条原始摘要核查记录|
|[Screening/EligibilityP1.md](Screening/EligibilityP1.md)|57条P1资格判断、来源与关键正文方法|
|[Screening/EligibilityP1.csv](Screening/EligibilityP1.csv)|57条P1机器可读资格状态（已更新）|
|[Screening/Eligibility.md](Screening/Eligibility.md)|当前P1/P2正文及摘要核查|
|[Screening/Eligibility.csv](Screening/Eligibility.csv)|156条统一资格状态|

## 原有研究与检索文件

|文件|用途|
|---|---|
|[ResearchQuestions.md](ResearchQuestions.md)|原始101项问题|
|[ResearchProtocol.md](ResearchProtocol.md)|当前筛选协议|
|[LiteratureIndex.md](LiteratureIndex.md)|冻结的1439条发现记录；开头保留收集阶段历史状态|
|[LiteratureAnalysis.md](LiteratureAnalysis.md)|既有44项初步分析|
|[EvidenceMatrix.md](EvidenceMatrix.md)|既有55条证据|
|[QuestionCoverage.csv](QuestionCoverage.csv)|既有问题证据状态|
|[QuestionAnswers.md](QuestionAnswers.md)|既有101项初步回答|
|[ResearchGap.md](ResearchGap.md)|既有研究空白假设|
|[Search/KeywordSearch.md](Search/KeywordSearch.md)|检索历史|
|[Search/DiscoverySources.md](Search/DiscoverySources.md)|发现来源、目录快照与导入记录|
|[Search/SourceScreening.md](Search/SourceScreening.md)|历史来源核查|
|[Search/CandidateQueue.md](Search/CandidateQueue.md)|历史候选|
|[Implementation/Habitat-SPL.md](Implementation/Habitat-SPL.md)|既有源码分析|

## 筛选边界

按题名、类型、任务描述和潜在RQ进行初筛；1045条新增具身索引记录已关联公开目录中的任务摘要式描述（非论文原始摘要）。核查相同DOI/arXiv标识未发现新增完全重复记录，32条记录标记疑似同名或版本关系，仍需严格核对。未采用年份、引用量、发表层级或开源作为硬性淘汰条件。下阶段进行原始摘要与全文资格判断，确认可用任务、数据、环境、评价指标及实验方法，继续处理待复核和暂排除记录。没有修改已有问题、研究证据或研究空白结论。
