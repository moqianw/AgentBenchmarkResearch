# 筛选结果

2026-12-14，从 [统一资格表](../Screening/Eligibility.csv) 与 [优先级清单](../Screening/PriorityReading.csv) 提取。源提交 `5efdf33a51c731d99908eb75f4e3b04930689e96`。

|状态|P1|P2|合计|
|---|---:|---:|---:|
|FULL_ELIGIBLE|48|88|136|
|ABSTRACT_PASS|1|3|4|
|SOURCE_PASS|1|1|2|
|PENDING|7|7|14|
|合计|57|99|156|

|清单|数量|阅读版|完整字段版|
|---|---:|---|---|
|P1 正文资格通过|48|[P1.md](P1.md)|[P1.csv](P1.csv)|
|P2 正文资格通过|88|[P2.md](P2.md)|[P2.csv](P2.csv)|
|未完成正文资格核查|20|[Pending.md](Pending.md)|[Pending.csv](Pending.csv)|

136条包括P005完整官方挑战协议（非论文），FULL_ELIGIBLE表示足够原始方法/实验正文或完整官方协议支持至少一项RQ，可以进入证据提取，不等于最终纳入。待核20条不混入通过清单，不因访问失败而排除。

权威状态源为 [Eligibility.csv](../Screening/Eligibility.csv)，优先级来自 [PriorityReading.csv](../Screening/PriorityReading.csv)。本目录为派生快照，后续状态更新须同步生成三组Markdown与CSV，确保互斥且合计156条。全库初筛、CORE候选及核查历史保留在 [Screening](../Screening/README.md)，原始文献库见 [Literature](../Literature/README.md)。
