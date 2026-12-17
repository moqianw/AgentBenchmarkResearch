# Agent Benchmark Research

面向建筑空间、BIM、SpatialMP4ToBIM 与人机协同的 Agent Benchmark 文献调研。

更新：2026-12-14。当前阶段为原始来源及正文资格筛选。

## 当前筛选结果

**直接阅读：[ScreeningResults/](ScreeningResults/README.md)**

|清单|数量|入口|
|---|---:|---|
|P1 正文/完整协议资格通过|49/57|[P1](ScreeningResults/P1.md) · [CSV](ScreeningResults/P1.csv)|
|P2 正文/完整协议资格通过|91/99|[P2](ScreeningResults/P2.md) · [CSV](ScreeningResults/P2.csv)|
|尚未完成正文资格|16|[待核清单](ScreeningResults/Pending.md) · [CSV](ScreeningResults/Pending.csv)|

共140/156条（89.74%）资格通过，含P005官方挑战协议；另9条摘要通过、3条官方资料通过、4条待解决。资格通过不等同最终纳入或精读。

## 目录

|目录|用途|
|---|---|
|[ScreeningResults](ScreeningResults/README.md)|单独提取的当前资格通过与待核清单|
|[Screening](Screening/README.md)|全库初筛、优先级、统一资格表及核查历史|
|[Literature](Literature/README.md)|冻结的原始文献索引及检索记录|
|[Research](Research/README.md)|调研问题与协议|
|[Analysis](Analysis/README.md)|既有分析、证据、问题回答和研究空白|
|[Implementation](Implementation/Habitat-SPL.md)|已有评价实现分析|

## 全库初筛

|项目|数量|
|---|---:|
|原始发现记录|1439|
|CORE|497|
|SUPPORT|701|
|REVIEW|223|
|EXCLUDE（暂排除）|18|
|重点候选（CORE子集）|156|

剩余341条CORE不在当前重点队列中，其他初筛记录亦全部保留。权威状态源：[Eligibility.csv](Screening/Eligibility.csv)，后续更新须同步维护独立结果快照。

## 期刊分区二次筛选（当前严格保留清单）

从140条正文资格通过记录中，按2025年中科院大类一区/二区保守纳入16条（一区11、二区5）。[直接查看保留清单](ScreeningResults/JournalZone2/Included.md) · [筛选依据及逐项判定](ScreeningResults/JournalZone2/README.md)。会议与尚未核实期刊版的文献不纳入此次清单，原资格状态不变。

## 多标准质量筛选（当前推荐阅读入口）

在140条正文资格记录上采用CAS一区/二区、JCR Q1/Q2或CCF A/B正式会议并集；当前保留87条（P1 27，P2 60）。[保留清单](ScreeningResults/QualityScreening/Included.md) · [筛选依据及限制](ScreeningResults/QualityScreening/README.md)。原中科院严格清单保留用于对照。

## 研究价值筛选（当前阅读入口）

从87条多标准质量通过记录中按项目研究价值筛选：核心必读30篇、按需选读30篇、暂缓27篇。[阅读筛选及第一批顺序](ScreeningResults/ReadingSelection/README.md) · [必读清单](ScreeningResults/ReadingSelection/MustRead.md)。原质量筛选和资格结果保留。

## 建筑巡检专项补充（2026-12-17）

[建筑巡检专项文献索引](Literature/BuildingInspection.md)：累计187条专项发现记录（含数据记录、目录条目；非全部为论文），覆盖自主巡检、AR辅助、视觉语言安全检查、现场数据及BIM记录。与冻结的1439条主索引分开管理，尚未纳入既有筛选统计。专项检索尚未饱和，详见索引中的饱和性核查记录。

## 建筑巡检专项筛选（2026-12-17）

187条专项发现记录按2023年起及发表等级初筛：97条预保留（JCR Q1 74，Q2 23），54条年份不符，36条其他未纳入/待核。[保留清单](ScreeningResults/BuildingInspection/Included.md) · [筛选说明](ScreeningResults/BuildingInspection/README.md) · [全部判定](ScreeningResults/BuildingInspection/Decisions.csv)。另有8条原P库已关联文献单独列为预保留，不计入97条；原库与历史筛选结果不变。

## 建筑巡检科研相关性筛选（2026-12-17）

对97条BI与8条关联P质量预保留记录共105条逐项判定：核心必读34（BI29/P5）、支撑选读59（BI56/P3）、暂缓12。14条补查原始来源或官方资源，其余基于现有元数据，非全文最终纳入。[筛选说明](ScreeningResults/BuildingInspection/Relevance/README.md) · [核心必读](ScreeningResults/BuildingInspection/Relevance/MustRead.md) · [第一批18篇阅读待办](ScreeningResults/BuildingInspection/Relevance/ReadingOrder.md) · [逐项判定](ScreeningResults/BuildingInspection/Relevance/Decisions.csv)。

## 建筑巡检数据集专项（2026-12-17）

以97条专项质量预保留文献为输入（不含8条原P关联），已建97条逐篇数据核查记录。19篇确认具名数据集，共21个去重资源、11个公开数据/项目入口；6篇确认数据存在但名称/版本待核，2篇确认实验输入但具体数据集待核，其余70篇尚待核查。非全文核验完成状态。[数据集目录](ScreeningResults/BuildingInspection/Datasets/DatasetCatalog.md) · [97篇逐篇核查](ScreeningResults/BuildingInspection/Datasets/PaperDatasetAudit.md) · [数据集CSV](ScreeningResults/BuildingInspection/Datasets/DatasetCatalog.csv) · [说明](ScreeningResults/BuildingInspection/Datasets/README.md)。
