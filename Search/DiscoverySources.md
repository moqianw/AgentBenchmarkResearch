# 文献发现来源与导入记录

2026-12-10。任务阶段：广泛文献发现，不开展相关性筛选。新增记录直接写入主文献库，标注待核；不把第三方索引宣称的论文数量当作已核实论文数量。

## 具身智能索引批量收集

来源：[MXITeam/awesome-embodied-benchmarks](https://github.com/MXITeam/awesome-embodied-benchmarks)，仓库 LICENSE 为 CC0 1.0；通过 GitHub 读取目录文本，提取题名、年份、类型与论文链接。选择与原有调研关键词相关的七个主题目录，目录内不作相关性判断；含室外、机器人、物理交互等邻近方向，留待下一阶段处理。仅跳过已存在完全相同的论文链接/标准标识，无法确证的版本继续保留。来源中的元数据未逐项核验。

|来源文件（blob SHA）|读取条目|新增|相同标识已存在|
|---|---:|---:|---:|
|[03-long-horizon-memory](https://github.com/MXITeam/awesome-embodied-benchmarks/blob/main/benchmarks/03-long-horizon-memory.md) (d3223f083e4f7eeedbe18612ec7df62e687080d7)|35|32|3|
|[07-real2sim-world-models](https://github.com/MXITeam/awesome-embodied-benchmarks/blob/main/benchmarks/07-real2sim-world-models.md) (3ce908e8f72c293d6dee1741c411e2575f57e844)|32|32|0|
|[08-mobile-manipulation-household](https://github.com/MXITeam/awesome-embodied-benchmarks/blob/main/benchmarks/08-mobile-manipulation-household.md) (64c9d05f44629cde58b7266ee64f6eb754074153)|65|61|4|
|[11-navigation](https://github.com/MXITeam/awesome-embodied-benchmarks/blob/main/benchmarks/11-navigation.md) (1512e03bce99a9d621b15880660d5026100d0d23)|178|171|7|
|[13-embodied-reasoning-planning](https://github.com/MXITeam/awesome-embodied-benchmarks/blob/main/benchmarks/13-embodied-reasoning-planning.md) (a804a46977035b6716fc8adde6c61870401a7ad8)|146|137|9|
|[14-multi-agent-hri](https://github.com/MXITeam/awesome-embodied-benchmarks/blob/main/benchmarks/14-multi-agent-hri.md) (9a3702334adf58ed57608a28c530a3cc2e1b8f6d)|86|82|4|
|[15-safety](https://github.com/MXITeam/awesome-embodied-benchmarks/blob/main/benchmarks/15-safety.md) (15a302ed399112957f88b10d855213a5310d9c5d)|40|33|7|

新增 548，相同标识 34，未能解析的表格行 0。以下为重复标识映射，保留发现来源而不重复分配编号。

|既有编号|索引题名|发现目录|论文链接|
|---|---|---|---|
|P135|RoboCerebra|03-long-horizon-memory|https://arxiv.org/abs/2506.06677|
|P134|OGBench|03-long-horizon-memory|https://arxiv.org/abs/2410.20092|
|P201|CookBench|03-long-horizon-memory|https://arxiv.org/abs/2508.03232|
|P118|TDW Transport Challenge|08-mobile-manipulation-household|https://arxiv.org/abs/2103.14025|
|P110|Mini-BEHAVIOR|08-mobile-manipulation-household|https://arxiv.org/abs/2310.01824|
|P125|EMMOE|08-mobile-manipulation-household|https://arxiv.org/abs/2503.08604|
|P219|MoMa-Kitchen|08-mobile-manipulation-household|https://arxiv.org/abs/2503.11081|
|P390|AAAI Find Life on Mars|11-navigation|https://doi.org/10.1061/40337(205|
|P160|Embodied Navigation Evaluation (SPL)|11-navigation|https://arxiv.org/abs/1807.06757|
|P162|Interactive Gibson Benchmark (iGibson 0.5)|11-navigation|https://arxiv.org/abs/1910.14442|
|P159|ObjectNav Revisited|11-navigation|https://arxiv.org/abs/2006.13171|
|P075|HM3D-OVON|11-navigation|https://arxiv.org/abs/2409.14296|
|P217|LHPR-VLN|11-navigation|https://arxiv.org/abs/2412.09082|
|P228|PersONAL|11-navigation|https://arxiv.org/abs/2509.19843|
|P058|SQA3D|13-embodied-reasoning-planning|https://arxiv.org/abs/2210.07474|
|P155|EgoThink|13-embodied-reasoning-planning|https://arxiv.org/abs/2311.15596|
|P004|VSI-Bench ("Thinking in Space")|13-embodied-reasoning-planning|https://arxiv.org/abs/2412.14171|
|P104|EmbSpatial-Bench|13-embodied-reasoning-planning|https://arxiv.org/abs/2406.05756|
|P154|OST-Bench|13-embodied-reasoning-planning|https://arxiv.org/abs/2507.07984|
|P213|MMSI-Video-Bench|13-embodied-reasoning-planning|https://arxiv.org/abs/2512.10863|
|P001|Embodied Agent Interface|13-embodied-reasoning-planning|https://arxiv.org/abs/2410.07166|
|P122|MFE-ETP|13-embodied-reasoning-planning|https://arxiv.org/abs/2407.05047|
|P068|EmbodiedEval|13-embodied-reasoning-planning|https://arxiv.org/abs/2501.11858|
|P391|FIRA 1999 Championship|14-multi-agent-hri|https://doi.org/10.1016/s0921-8890(00|
|P006|PARTNR|14-multi-agent-hri|https://arxiv.org/abs/2411.00081|
|P229|SHREC|14-multi-agent-hri|https://arxiv.org/abs/2504.13898|
|P108|DialNav|14-multi-agent-hri|https://arxiv.org/abs/2509.12894|
|P233|EARBench|15-safety|https://arxiv.org/abs/2408.04449|
|P231|SafePlan-Bench|15-safety|https://arxiv.org/abs/2504.14650|
|P107|IS-Bench|15-safety|https://arxiv.org/abs/2506.16402|
|P234|AgentSafe|15-safety|https://arxiv.org/abs/2506.14697|
|P106|HomeSafeBench|15-safety|https://arxiv.org/abs/2509.23690|
|P235|SafeMindBench|15-safety|https://arxiv.org/abs/2509.25885|
|P232|SENTINEL|15-safety|https://arxiv.org/abs/2510.12985|

## 未解析行

无。

## 源目录表格格式补收

源表格的部分研究带 🆕、🔥 等前缀，初次提取只匹配无前缀粗体题名，故本次补读全部其他表格行，不作相关性排除。

|目录|补读行|新增|相同标识|
|---|---:|---:|---:|
|03-long-horizon-memory|56|56|0|
|07-real2sim-world-models|64|64|0|
|08-mobile-manipulation-household|13|13|0|
|11-navigation|87|86|1|
|13-embodied-reasoning-planning|160|156|4|
|14-multi-agent-hri|58|57|1|
|15-safety|65|65|0|

新增 497，重复标识 6；未解析 0 行。

|既有编号|索引题名|发现目录|论文链接|
|---|---|---|---|
|P220|UcON|11-navigation|https://arxiv.org/abs/2602.06459|
|P023|LIVIN|13-embodied-reasoning-planning|https://arxiv.org/abs/2610.12069|
|P046|LongAct|13-embodied-reasoning-planning|https://arxiv.org/abs/2605.14504|
|P048|Embodied Playground|13-embodied-reasoning-planning|https://arxiv.org/abs/2610.27039|
|P033|SciHorizon-eLab|13-embodied-reasoning-planning|https://arxiv.org/abs/2609.30971|
|P047|HRIBench|14-multi-agent-hri|https://arxiv.org/abs/2607.13056|
