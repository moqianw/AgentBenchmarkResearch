# 多标准质量筛选

2026-12-14。输入为上一轮140条FULL_ELIGIBLE记录，源提交 `e0559974256f74b79d81f296daa3601f9804e9aa`。本轮放宽期刊分区口径：中科院2025大类一区/二区或2025 JIF JCR Q1/Q2（2026发布，至少一个相关学科）；另外纳入2026年第七版CCF A/B类正式会议论文。属于并集，按P编号去重。不换算CCF等级与期刊分区；不将SJR/CiteScore当JCR。会议按本轮目录而不是论文发表当年目录。Datasets and Benchmarks正式轨允许，Findings和Workshop不自动继承主会等级；CoRL/RSS领域重要性单独保留补充。未确认正式发表与分区的条目不纳入当前清单，但不永久排除。

CCF：[官方发布](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml)；[人工智能](https://www.ccf.org.cn/Academic_Evaluation/AI/)、[图形学](https://www.ccf.org.cn/Academic_Evaluation/CGAndMT/)、[数据挖掘](https://www.ccf.org.cn/Academic_Evaluation/DM_CS/)；目录正文参考[第七版公开转录](https://github.com/haozhou-wong/ccf-recommended-list-2026-markdown/blob/main/ccf-2026-quick.md)。JCR补查来源详见逐条CSV。

|纳入依据（互斥计数）|数量|
|---|---:|
|沿用中科院一区/二区|16|
|JCR Q2新增|9|
|CCF A会议|52|
|CCF B会议|10|
|合计|87|

P1 27条，P2 60条；未纳入53条。上一轮中科院清单独立保留。

|未纳入状态|数量|
|---|---:|
|NON_JOURNAL|1|
|VENUE_UNVERIFIED|35|
|CONFERENCE_UNRANKED|8|
|REVIEW_TRACK|2|
|SPECIALIST|4|
|ZONE_UNVERIFIED|1|
|BELOW_CCF_B|2|

[保留清单](Included.md) · [保留CSV](Included.csv) · [全部140条判定](Decisions.csv) · [未纳入/待核](ExcludedOrUnverified.csv)

限制：上一轮16条CAS期刊记录直接沿用，未逐条重新验证；会议多数依赖原资格及索引元数据，本轮仅对发现的若干版本和出版类型进行补核，尚未逐条穷尽正式期刊/会议版本及轨道，也未排查同研究跨P编号的所有版本重合。该清单为当前候选质量筛选结果，不代表最终纳入或质量评价。16条未达到正文资格的记录及1439条发现库均不变。
