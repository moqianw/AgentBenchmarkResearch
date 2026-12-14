# 文献调研协议 v0.4

日期：2026-12-10。

**当前执行阶段：筛选。** 原始1439条发现记录冻结保存（[LiteratureIndex.md](../Literature/LiteratureIndex.md)），后续筛选独立记录于 [Screening](../Screening/README.md)。先按题名、研究类型、既有描述及第三方索引任务描述分为 CORE、SUPPORT、REVIEW、EXCLUDE；再按研究问题和实际建筑任务相关性安排优先级；后续须完成原始摘要、版本关系和全文资格核查。不得将初筛判定视为最终全文纳入，也不得因原始来源暂不可达而直接排除。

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

### 3.1 本次初筛实施

- CORE：直接关联建筑空间、BIM、AR作业、Agent核心任务或可迁移的评价协议。
- SUPPORT：数据、环境、综述、单项能力、底层方法或通用工具参考。
- REVIEW：元数据不足、仅索引名称或疑似版本重复。
- EXCLUDE：相同标准标识重复或明确范围外且无直接可迁移任务机制；保留记录与理由，范围外为暂定判定。

原始记录P编号不变。对核心候选另设P1/P2优先核查清单；不按固定数量强制纳排，不以期刊、年份、引用或开源设硬阈值。相关性优先级不等于论文质量评分。

### 3.2 原始来源及全文资格筛选

FULL_ELIGIBLE：已阅读足够的原始方法/实验正文，符合至少一个RQ，可进入证据提取（不代表逐段精读或复现）。ABSTRACT_PASS：原始论文摘要支持相关性；SOURCE_PASS：作者官方项目、数据或技术协议支持相关性；两者均需全文或完整技术文档复核。PENDING：仅有检索摘要、访问受阻或版本重合待核。EXCLUDE须记录足够证据及理由，不因暂时无法访问而排除。方法论文、数据集、实验协议和完整Benchmark分别标注。记录版本、原始入口与具体章节，不对不同条件成绩直接比较。当前P1记录见 [EligibilityP1.md](../Screening/EligibilityP1.md) 和 [CSV](../Screening/EligibilityP1.csv)。独立结果见 [ScreeningResults](../ScreeningResults/README.md)。

## 4. 信息提取与质量
每条证据记录 RQ、文献 ID、事实、来源章节/字段、验证状态、适用范围。记录实际检索式与实际筛查数；当前工具未提供完整命中/筛查计数，不虚构数字。不同论文分数只有在输入、任务、指标、预算一致时才直接比较。人机实验区分真实人员、模拟人类代理和纯离线数据。对每篇重点论文核查样本、目标谓词、动作接口、评价器和失败处理。不存在唯一正确计划时优先用目标状态/约束评价，而非逐字匹配轨迹（本项目设计建议）。

## 5. 结束条件
各方向完成预设关键词检索与核心文献双向引用追踪；未核候选归零，连续两次独立补查不产生符合纳入标准的新记录（操作性饱和，不代表全球不存在其他相关论文）；每个 RQ 给出有来源答案或缺失证据说明；重点评价器与数据版本可追溯；针对候选研究空白重新检索。最终任务分类和评估阈值须经导师确认及实验可行性验证。

## 6. 期刊分区二次筛选（2026-12-14）

按用户新增要求，仅从现有140条FULL_ELIGIBLE中保留已核实2025年3月中科院大类一区、二区的正式期刊论文。原正文资格、初筛和发现库不变。会议/预印本不按期刊分区换算；未确认期刊版或分区的条目不纳入严格清单但保留待复核状态。公开查询平台为临时依据，学校认可版和期刊版本差异需复核。[结果与判定](../ScreeningResults/JournalZone2/README.md)。

### 6.1 多标准补充（2026-12-14）

用户允许非中科院标准，期刊接受CAS大类一区/二区或相关学科JCR Q1/Q2，会议接受2026 CCF A/B正式轨，不混同等级；以P编号去重，未确认项保留。[多标准筛选](../ScreeningResults/QualityScreening/README.md)。

### 6.2 研究价值与阅读优先级（2026-12-14）

在87条质量通过记录上，按建筑空间、BIM、现场人员协同的相关性、可迁移任务与评价协议、证据可追溯性和边际贡献区分A必读/B选读/C暂缓；不将暂缓视为排除，也不以原P1/P2直接判定阅读级别。记录逐条理由及已有证据位置。[筛选结果](../ScreeningResults/ReadingSelection/README.md)。
