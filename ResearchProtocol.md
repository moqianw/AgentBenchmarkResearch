# 文献调研协议 v0.2

日期：2026-12-10。

**当前执行阶段：仅广泛文献发现与收集。** 将与八个研究方向有潜在关联的题名、来源、关键词及综述索引纳入文献总索引；未核原始来源的线索也保留，标明待核；此阶段不执行下文纳排、质量评价、全文分析或研究空白判断。相同题名/论文标识仅避免重复建档，不视为相关性筛选，可能重复的版本暂保留。待后续明确进入筛选阶段，再执行纳排协议。

方法：范围综述式检索 + 双向引用追踪 + Benchmark 数据及评价实现分析。此为内部研究协议，不宣称已完成系统综述或符合全部 PRISMA-ScR 条目。

## 1. 问题编号
原始问题文件不修改。按章节和题号引用，例如 RQ02.04 表示第二章第四问。
|编号|主题|数量|
|---|---|---:|
|RQ01|研究现状与目标|5|
|RQ02|任务设计|11|
|RQ03|实验环境|8|
|RQ04|数据集|12|
|RQ05|能力评估|11|
|RQ06|人机协同|11|
|RQ07|评价指标|12|
|RQ08|实验方法|12|
|RQ09|实现与使用|9|
|RQ10|局限性与空白|10|

## 2. 检索策略
优先 2024–2026，保留经典导航、真实人员实验等早期研究。分方向检索，不要求每篇回答全部问题。
|方向|后续可复用检索式|
|---|---|
|D01 综合具身|embodied agent benchmark; multimodal embodied agent evaluation|
|D02 空间理解|3D spatial reasoning benchmark; egocentric video spatial reasoning|
|D03 导航|object goal navigation benchmark; BIM indoor navigation evaluation|
|D04 规划|embodied task planning benchmark; long horizon subgoal decomposition|
|D05 执行|agent tool use benchmark; interactive task execution evaluation|
|D06 协同|human agent collaboration benchmark; human-in-the-loop embodied planning|
|D07 AR/VR|augmented reality task guidance evaluation; egocentric interactive assistant dataset|
|D08 建筑|BIM agent benchmark; IFC editing benchmark; construction inspection agent evaluation|

平台：Google Scholar/Semantic Scholar 用于扩展与引用追踪；arXiv、会议论文库、期刊主页用于核验；GitHub/Hugging Face 用于实现与数据。当次检索实际使用公开网页检索，未执行完整 Scholar 数据库导出。

## 3. 纳入排除
纳入：能回答至少一项核心问题且有可追溯论文或原始技术文档；优先具备任务、环境、指标或人员实验的研究。没有开源不自动排除。应用论文可为真实任务需求或人员实验提供证据，但不能标为完整 Benchmark。
排除：重复版本、纯宣传、与问题不相关、仅训练而无可借鉴任务或评价、无法获取足够证据。预印本和正式发表版本合并记录，优先正式版本，版本差异单列。

## 4. 信息提取与质量
每条证据记录 RQ、文献 ID、事实、来源章节/字段、验证状态、适用范围。记录实际检索式与实际筛查数；当前工具未提供完整命中/筛查计数，不虚构数字。不同论文分数只有在输入、任务、指标、预算一致时才直接比较。人机实验区分真实人员、模拟人类代理和纯离线数据。对每篇重点论文核查样本、目标谓词、动作接口、评价器和失败处理。不存在唯一正确计划时优先用目标状态/约束评价，而非逐字匹配轨迹（本项目设计建议）。

## 5. 结束条件
各方向完成预设关键词检索与核心文献双向引用追踪；未核候选归零，连续两次独立补查不产生符合纳入标准的新记录（操作性饱和，不代表全球不存在其他相关论文）；每个 RQ 给出有来源答案或缺失证据说明；重点评价器与数据版本可追溯；针对候选研究空白重新检索。最终任务分类和评估阈值须经导师确认及实验可行性验证。
