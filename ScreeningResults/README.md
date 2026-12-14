# 筛选结果

2026-12-14，从本次更新的 [统一资格表](../Screening/Eligibility.csv) 与 [优先级清单](../Screening/PriorityReading.csv) 提取。

|状态|P1|P2|合计|
|---|---:|---:|---:|
|FULL_ELIGIBLE|49|91|140|
|ABSTRACT_PASS|6|3|9|
|SOURCE_PASS|0|3|3|
|PENDING|2|2|4|
|合计|57|99|156|

|清单|数量|阅读版|完整字段版|
|---|---:|---|---|
|P1 正文资格通过|49|[P1.md](P1.md)|[P1.csv](P1.csv)|
|P2 正文资格通过|91|[P2.md](P2.md)|[P2.csv](P2.csv)|
|未完成正文资格核查|16|[Pending.md](Pending.md)|[Pending.csv](Pending.csv)|

140条包括P005完整官方挑战协议（非论文）。FULL_ELIGIBLE仅表示可进入证据提取，不等于最终纳入或复现。待核16条不混入通过清单，不因访问失败而排除。

权威状态源为 [Eligibility.csv](../Screening/Eligibility.csv)，优先级来自 [PriorityReading.csv](../Screening/PriorityReading.csv)。本目录为派生快照，后续状态更新须同步生成三组Markdown与CSV，确保互斥且合计156条。全库初筛、CORE候选及核查历史保留在 [Screening](../Screening/README.md)，原始文献库见 [Literature](../Literature/README.md)。

## 期刊分区二次筛选

当前严格保留清单：[中科院大类一区、二区（16条）](JournalZone2/Included.md)。[筛选规则及完整判定](JournalZone2/README.md)。P1/P2资格表仍保留历史和正文通过状态。

## 多标准质量筛选（当前）

[QualityScreening/](QualityScreening/README.md)：当前保留87条，采用CAS/JCR及CCF标准并集，原JournalZone2为单一中科院口径历史对照。

## 研究价值与阅读优先级（当前）

[ReadingSelection](ReadingSelection/README.md)：87篇逐条阅读判定，必读30、选读30、暂缓27，含阅读理由、关键正文位置和第一批阅读顺序。
