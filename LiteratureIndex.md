# Agent Benchmark 文献总索引

更新：2026-12-10。**广泛发现与收集阶段，不进行相关性筛选、排除、质量评价或全文精读。** 主索引 1439 条记录（P001–P1439），含原有264条及新增1175条。新增条目来自公开索引、关键词检索与参考文献，仅为发现记录，不等同已经核实的论文或独立Benchmark。P编号稳定，主方向仅作组织；次方向用标签表示。完全一致的题名或论文标识只建一个记录，版本关系尚待确认。历史分析P001–P044保留。来源见 [Search/KeywordSearch.md](Search/KeywordSearch.md)、[Search/DiscoverySources.md](Search/DiscoverySources.md)。历史核查见 [Search/SourceScreening.md](Search/SourceScreening.md) 与 [Search/CandidateQueue.md](Search/CandidateQueue.md)。

## D01 综合具身智能（100）

|ID|研究|年份/发表状态|类型|方向标签|来源|调研用途|状态|候选来源|
|---|---|---|---|---|---|---|---|---|
|P002|EmbodiedBench|2025 ICML；交互评测|Benchmark|D01|[论文](https://proceedings.mlr.press/v267/yang25f.html) · [代码](https://github.com/EmbodiedBench/EmbodiedBench)|高层语义、低层导航/操作|初步分析|—|
|P022|AgentBench|2024 ICLR|Benchmark|D01,D05|[原始来源](https://arxiv.org/abs/2308.03688)|通用智能体|初步分析|—|
|P045|AsgardBench: Evaluating Visually Grounded Interactive Planning Under Minimal Feedback|2026|Benchmark|D01,D04|[原始/项目来源](https://www.microsoft.com/en-us/research/blog/asgardbench-a-benchmark-for-visually-grounded-interactive-planning/)|视觉与计划预期冲突后的调整；AI2-THOR|来源初筛|—|
|P046|When Robots Do the Chores: A Benchmark and Agent for Long-Horizon Household Task Execution|2026|预印本/Benchmark|D01,D04,D05|[原始/项目来源](https://arxiv.org/abs/2605.14504)|长程家务任务执行|来源初筛|—|
|P048|Embodied Playground: A Long-Horizon Agentic Robotics Benchmark for Physical, Strategic, and Spatial Reasoning|2026|预印本/Benchmark|D01,D04,D05|[原始/项目来源](https://arxiv.org/abs/2610.27039)|物理、战略和空间推理，410 个任务环境|来源初筛|—|
|P049|Long-horizon embodied manipulation: a survey of methods, trends, and challenges|2026|综述|D01,D04|[原始/项目来源](https://link.springer.com/article/10.1007/s44336-026-00048-x)|评测设置、动作粒度、任务长度及复位条件|来源初筛|—|
|P061|ALFWorld: Aligning Text and Embodied Environments for Interactive Learning|2021 ICLR|Benchmark/环境|D01,D04,D05|[原始/项目来源](https://ai2thor.allenai.org/publications/)|文本与视觉环境对齐；与 ALFRED 有继承关系|来源初筛|—|
|P068|EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents|2025预印本；2026 workshop|Benchmark|D01,D05|[原始/项目来源](https://arxiv.org/abs/2501.11858)|交互式具身 MLLM 评价|来源初筛|—|
|P097|A Survey on Evaluation of Embodied AI|年份待核查|综述索引|D01|[原始/项目来源](https://github.com/EmbodiedAISurvey/Embodied-AI-Eval-Survey)|具身评价文献分类与引用扩展|来源初筛|—|
|P106|HomeSafeBench: A Benchmark for Embodied Vision-Language Models in Free-Exploration Home Safety Inspection|2025预印本|Benchmark|D01,D05,D08|[来源](https://arxiv.org/abs/2509.23690)|主动探索及室内安全巡检|来源初筛|—|
|P107|IS-Bench: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks|2026 AAAI；2025预印本|Benchmark|D01,D04,D05|[来源](https://arxiv.org/abs/2506.16402)|交互作业的安全与成功联合评价|来源初筛|—|
|P114|BEAR: Dissecting Embodied Abilities in Multimodal Language Models through Skill-level Evaluation and Diagnosis|2026 ICML|Benchmark|D01,D04|[来源](https://proceedings.mlr.press/v306/qi26p.html)|原子技能诊断|来源初筛|C005|
|P120|EMIF-Bench: A Benchmark for Embodied Multi-Modal Instruction Following|2024/2025会议记录|Benchmark|D01,D05|[来源](https://ieeexplore.ieee.org/abstract/document/10873685)|隐式中间操作与指令执行|来源初筛|C011|
|P121|RoboBench: A Comprehensive Evaluation Benchmark for Multimodal Large Language Models as Embodied Brain|2026（会期待核）|Benchmark|D01,D04|[来源](https://robo-bench.github.io/)|具身认知与操作能力|来源初筛|C013|
|P132|VisualAgentBench|2025 ICLR|Benchmark|D01,D05|[来源](https://arxiv.org/abs/2408.06327)|具身、GUI及设计统一评测|来源初筛|C026|
|P133|MineDojo|2022 NeurIPS|Benchmark/环境|D01|[来源](https://proceedings.neurips.cc/paper_files/paper/2022/hash/74a67268c5cc5910f64938cac4526a90-Abstract.html)|开放世界交互任务|来源初筛|C027|
|P200|PCA-Bench|2024 ACL Findings|Benchmark|D01,D04|[来源](https://aclanthology.org/2024.findings-acl.64/)|感知—认知—动作评价|来源初筛|C012|
|P329|Rescue Robot Contest|2002 / Advanced Robotics|Real (contest)|D01|[索引所列来源](https://doi.org/10.1163/156855302320535980)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P330|Domestic Robotic Assistants Benchmark|2005|Real|D01|[索引所列来源](https://www.semanticscholar.org/paper/1929d2c684deee7ea7d29eb4b698950348f05fc8)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P331|Cleaning Robot Evaluation Criteria|2007 / CIRA|Real|D01|[索引所列来源](https://doi.org/10.1109/cira.2007.382916)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P332|RoboCup@Home|2009|Real (competition)|D01|[索引所列来源](https://www.semanticscholar.org/paper/aa8bd9b282c9b1f8b34722b79cf2441d47d7c2d3)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P333|Mobile Manipulation Challenge|2010 / IEEE Robotics & Automation Magazine|Real|D01|[索引所列来源](https://doi.org/10.1109/mra.2010.938833)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P334|ESA Lunar Robotics Challenge|2012 / Journal of Field Robotics|Real (field challenge)|D01|[索引所列来源](https://doi.org/10.1002/rob.20429)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P335|Mobile Manipulation Benchmark (Everyday Environments)|2012 / ARSO|Real|D01|[索引所列来源](https://doi.org/10.1109/arso.2012.6213389)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P336|RoCKIn|2014 / IEEE RAM|Real (competition)|D01|[索引所列来源](https://doi.org/10.1109/mra.2014.2314015)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P337|RoCKIn@Home|2014 / ISR|Real (competition)|D01|[索引所列来源](https://www.semanticscholar.org/paper/dfa9111e55184f884cbb44ac1553830a25fd2e8a)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P338|RoCKIn@Work|2014 / ISR|Real (competition)|D01|[索引所列来源](https://www.semanticscholar.org/paper/e8f767e548ff1024b24e8bff255a7775f4a455a1)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P339|RoboCup@Work|2014 / RoboCup|Real (competition)|D01|[索引所列来源](https://www.semanticscholar.org/paper/91e899ece66a7333cb95c3f0186e8804065e2df6)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P340|Sample Return Robot Challenge|2015|Real (competition)|D01|[索引所列来源](https://openalex.org/works/W1806748295)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P341|Factory of the Future testbed|2015 / ETFA|Real (physical testbed)|D01|[索引所列来源](https://doi.org/10.1109/etfa.2015.7301423)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P342|Japan Virtual Robotics Challenge|2015 / SSRR|Sim|D01|[索引所列来源](https://doi.org/10.1109/ssrr.2015.7443005)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P343|SICK Robot Day 2014|2015 / ICAR|Real|D01|[索引所列来源](https://doi.org/10.1109/icar.2015.7251446)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P344|IEC 62885-7 minimum gap test|2017 / URAI|Real (standard test)|D01|[索引所列来源](https://doi.org/10.1109/urai.2017.7992690)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P345|VirtualHome|2018 / CVPR|Sim|D01|[索引所列来源](https://arxiv.org/abs/1806.07011)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P346|FetchIt!|2019 / ROSCon|Real (competition)|D01|[索引所列来源](https://doi.org/10.36288/roscon2019-900352)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P347|WRS Service Categories|2019 / Advanced Robotics|Real + Sim (virtual space)|D01|[索引所列来源](https://doi.org/10.1080/01691864.2019.1663608)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P348|Robot@Factory Lite|2019 / ICARSC|Sim + Real (HIL)|D01|[索引所列来源](https://doi.org/10.1109/icarsc.2019.8733649)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P349|Watch-And-Help|2020 / ICLR'21|Sim (VirtualHome)|D01|[索引所列来源](https://arxiv.org/abs/2010.09890)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P350|Rearrangement|2020|Sim (multiple)|D01|[索引所列来源](https://arxiv.org/abs/2011.01975)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P351|TEACh|2021 / AAAI'22|Sim (AI2-THOR)|D01|[索引所列来源](https://arxiv.org/abs/2110.00534)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P352|BEHAVIOR (-100)|2021 / CoRL|Sim (iGibson)|D01|[索引所列来源](https://arxiv.org/abs/2108.03332)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P353|Habitat 2.0 — Home Assistant Benchmark|2021 / NeurIPS|Sim|D01|[索引所列来源](https://arxiv.org/abs/2106.14405)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P354|AI2-THOR Rearrangement|2021 / CVPR|Sim|D01|[索引所列来源](https://arxiv.org/abs/2103.16544)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P355|Virtual Competition Testbed|2021|Sim|D01|[索引所列来源](https://arxiv.org/abs/2107.00443)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P356|sDSPL|2021 / RSJ|Sim (HSR simulator)|D01|[索引所列来源](https://doi.org/10.36227/techrxiv.16689493.v1)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P357|ManipulaTHOR|2021 / CVPR|Sim (AI2-THOR)|D01|[索引所列来源](https://arxiv.org/abs/2104.11213)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P358|Mobile Manipulation Hackathon|2021 / IEEE RAM|Sim + Real (competition)|D01|[索引所列来源](https://www.semanticscholar.org/paper/7bbba63ad5f8786c29b80e3c3098b720f658114a)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P359|Housekeep|2022|Sim (Habitat)|D01|[索引所列来源](https://arxiv.org/abs/2205.10712)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P360|BEHAVIOR in Habitat 2.0|2022|Sim (Habitat 2.0)|D01|[索引所列来源](https://arxiv.org/abs/2206.06489)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P361|WRS Partner Robot Challenge (Tidy-Up)|2022 / Advanced Robotics|Real (competition)|D01|[索引所列来源](https://doi.org/10.1080/01691864.2022.2109428)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P362|HomeRobot OVMM|2023 / CoRL|Sim + Real|D01|[索引所列来源](https://arxiv.org/abs/2306.11565)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P363|Language Rearrangement|2023|Sim (Habitat)|D01|[索引所列来源](https://arxiv.org/abs/2310.17722)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P364|FCOG|2023 / CVPR 2023 Embodied AI Workshop|Sim (continuous-space fetch-and-carry)|D01|[索引所列来源](https://arxiv.org/abs/2311.04260)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P365|CHORES|2023|Sim (AI2-THOR/ProcTHOR)|D01|[索引所列来源](https://arxiv.org/abs/2312.02976)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P366|HRTI Evaluation Scheme|2023 / IEEE Transactions on Human-Machine Systems|Real (quadruped manipulator)|D01|[索引所列来源](https://doi.org/10.1109/thms.2023.3289628)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P367|ManiSkill-HAB|2024 / ICLR'25|Sim (GPU)|D01|[索引所列来源](https://arxiv.org/abs/2412.13211)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P368|In-building Embodied Delivery|2024|Sim (custom building)|D01|[索引所列来源](https://arxiv.org/abs/2406.17898)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P369|LAMBDA (λ)|2024 / IROS 2025|Sim + Real|D01|[索引所列来源](https://arxiv.org/abs/2412.05313)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P370|InfiniteWorld|2024|Sim (Isaac Sim)|D01|[索引所列来源](https://arxiv.org/abs/2412.05789)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P371|MultiRoomR|2024|Sim (multi-room)|D01|[索引所列来源](https://arxiv.org/abs/2412.01348)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P372|MoPOR|2024 / AAAI|Sim (multi-room)|D01|[索引所列来源](https://arxiv.org/abs/2406.00451)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P373|BEHAVIOR Challenge 2025|2025 / NeurIPS|Sim|D01|[索引所列来源](https://behavior.stanford.edu/challenge/)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P374|M3Bench|2025 / RA-L|Sim|D01|[索引所列来源](https://arxiv.org/abs/2410.06678)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P375|Kitchen-R (Mind and Motion Aligned)|2025|Sim (Isaac Sim)|D01|[索引所列来源](https://arxiv.org/abs/2508.15663)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P376|LabUtopia|2025 / NeurIPS D&B|Sim|D01|[索引所列来源](https://arxiv.org/abs/2505.22634)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P377|RoboBenchMart|2025|Sim|D01|[索引所列来源](https://arxiv.org/abs/2511.10276)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P378|WARA Robotics Mobile Manipulation Challenge|2025|Real (lab challenge)|D01|[索引所列来源](https://arxiv.org/abs/2505.06919)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P379|RoboTidy|2025|Sim (3DGS) + Real|D01|[索引所列来源](https://arxiv.org/abs/2511.14161)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P380|Sari Sandbox|2025 / ICCV 2025 Workshop|Sim (Unity, VR)|D01|[索引所列来源](https://arxiv.org/abs/2508.00400)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P381|CleanUpBench|2025|Sim (Isaac Sim)|D01|[索引所列来源](https://arxiv.org/abs/2508.05543)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P382|MarketGen|2025|Sim|D01|[索引所列来源](https://arxiv.org/abs/2511.21161)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P383|Bench-Push|2025 / CRV 2026|Sim|D01|[索引所列来源](https://arxiv.org/abs/2512.11736)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P384|Campus-Scale Waste Collection Challenge|2025 / MetaCom|Sim (Isaac Sim digital twin)|D01|[索引所列来源](https://doi.org/10.1109/metacom65502.2025.00032)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P385|Long-Horizon Mobile Manipulation Benchmark|2025 / IROS|Sim|D01|[索引所列来源](https://doi.org/10.1109/iros60139.2025.11245866)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P386|PARSEC|2025 / RO-MAN|— (offline crowdsourced placements)|D01|[索引所列来源](https://arxiv.org/abs/2505.11108)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P387|Mobi-π|2025 / CoRL|Sim (RoboCasa) + Real|D01|[索引所列来源](https://arxiv.org/abs/2505.23692)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P388|ODYSSEY|2025|Sim + Real|D01|[索引所列来源](https://arxiv.org/abs/2508.08240)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P389|AgentWorld|2025 / CoRL|Sim (household, sim-to-real)|D01|[索引所列来源](https://arxiv.org/abs/2508.07770)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P933|ALFRED|2020 / CVPR|Sim (AI2-THOR)|D01|[索引所列来源](https://arxiv.org/abs/1912.01734)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P934|BEHAVIOR-1K|2022 / CoRL (arXiv 2024)|Sim (OmniGibson)|D01|[索引所列来源](https://arxiv.org/abs/2403.09227)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P935|EBench|2026|Sim|D01|[索引所列来源](https://arxiv.org/abs/2606.18239)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P936|MobileManiBench|2026|Sim (Isaac Sim)|D01|[索引所列来源](https://arxiv.org/abs/2602.05233)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P937|RMMBench|2026|Sim|D01|[索引所列来源](https://arxiv.org/abs/2610.05414)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P938|OrchardBench|2026|Sim (Newton, GPU-parallel)|D01|[索引所列来源](https://arxiv.org/abs/2607.06337)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P939|REAL-Bench|2026 / ECCV|Sim + Real (dual-arm mobile robot)|D01|[索引所列来源](https://arxiv.org/abs/2607.13653)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P940|ESRP-Bench|2026 / RA-L|Sim (OmniGibson)|D01|[索引所列来源](https://arxiv.org/abs/2608.27371)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P941|PAIR|2026|Sim (Matter smart home)|D01|[索引所列来源](https://arxiv.org/abs/2611.23070)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P942|FloAff-Kitchen|2026|— (offline floor-affordance prediction)|D01|[索引所列来源](https://arxiv.org/abs/2607.24207)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P943|BestMan|2026 / CCF Transactions on Pervasive Computing and Interaction|Real2Sim (household scenes)|D01|[索引所列来源](https://arxiv.org/abs/2606.18646)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P944|DeViGrasp-Bench|2026|Sim|D01|[索引所列来源](https://arxiv.org/abs/2609.22278)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P945|MuSTMM|2026|Sim (spatial audio, 31 scenes)|D01|[索引所列来源](https://arxiv.org/abs/2610.21429)|具身评测索引发现|待原始来源核查／未筛选|MXI:08-mobile-manipulation-household|
|P1335|Intelligent Automation for Embodied Benchmark Construction: Pipelines, Embodiments, Simulators, and Trends|2026|综述|D01,D04|[检索链接](https://arxiv.org/abs/2606.12207)|关键词检索发现|待核／未筛选|直接检索|
|P1336|Do World Models Make Better Robots? A Survey of Evaluation Benchmarks for Predictive Embodied Intelligence|2026|综述|D01,D02|[检索链接](https://arxiv.org/abs/2609.29669)|关键词检索发现|待核／未筛选|直接检索|
|P1340|Embodied Arena: A Comprehensive, Unified, and Evolving Evaluation Platform for Embodied AI|2025预印本|平台|D01,D02,D04|[检索链接](https://arxiv.org/abs/2509.15273)|关键词检索发现|待核／未筛选|综述索引|
|P1341|RoboVerse|2025预印本|平台|D01,D05|[检索链接](https://arxiv.org/abs/2504.18904)|关键词检索发现|待核／未筛选|综述索引|
|P1343|MolmoSpaces|2026预印本|平台/Benchmark|D01,D02|[检索链接](https://arxiv.org/abs/2602.11337)|关键词检索发现|待核／未筛选|综述索引|
|P1345|Ai2 VLA Evaluation Harness (vla-eval)|2026预印本|评价平台|D01,D05|[检索链接](https://arxiv.org/abs/2603.13966)|关键词检索发现|待核／未筛选|综述索引|
|P1347|Datasets, Benchmarks and Data Engines for VLA models|2026预印本|综述|D01,D05|[检索链接](https://arxiv.org/abs/2604.23001)|关键词检索发现|待核／未筛选|综述索引|
|P1348|When the World Is the Test Suite: Agentic Intelligence for the Physical World|2026预印本|综述线索|D01,D04|[检索链接](https://arxiv.org/abs/2611.22291)|关键词检索发现|待核／未筛选|综述索引|
|P1349|How Should World Models Be Evaluated for Embodied Decision-Making?|2026预印本|立场论文|D01,D04|[检索链接](https://arxiv.org/abs/2606.15032)|关键词检索发现|待核／未筛选|综述索引|

## D02 空间理解与空间数据（311）

|ID|研究|年份/发表状态|类型|方向标签|来源|调研用途|状态|候选来源|
|---|---|---|---|---|---|---|---|---|
|P003|OpenEQA|2024 CVPR；空间问答|Benchmark|D02,D03|[项目](https://open-eqa.github.io/) · [代码](https://github.com/facebookresearch/open-eqa)|历史观测、主动探索|初步分析|—|
|P004|VSI-Bench / Thinking in Space|2025 CVPR；视频问答|Benchmark|D02|[论文](https://arxiv.org/abs/2412.14171) · [项目](https://vision-x-nyu.github.io/thinking-in-space.github.io/)|视觉空间记忆、推理|初步分析|—|
|P023|LIVIN|2026 预印本|数字孪生/Benchmark|D02,D03|[原始来源](https://arxiv.org/abs/2610.12069)|真实空间数字孪生|初步分析|—|
|P026|ScanNet|2017 CVPR|数据集|D02|[原始来源](https://www.scan-net.org/ScanNet/)|空间感知数据|初步分析|—|
|P027|Matterport3D|2017 3DV|数据集|D02,D03|[原始来源](https://3dvision.princeton.edu/projects/2017/Matterport3D/)|建筑级空间数据|初步分析|—|
|P056|Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams (UCS-Bench)|2026 ICML|Benchmark|D02,D07|[原始/项目来源](https://proceedings.mlr.press/v306/wang26je.html)|连续第一视角视频及带时间戳问题|来源初筛|—|
|P058|SQA3D: Situated Question Answering in 3D Scenes|2023|Benchmark|D02|[原始/项目来源](https://arxiv.org/abs/2210.07474)|基于位置、朝向的场景问答|来源初筛|—|
|P059|ScanQA: 3D Question Answering for Spatial Scene Understanding|2022 CVPR|Benchmark|D02|[原始/项目来源](https://arxiv.org/abs/2112.10482)|三维扫描问答|来源初筛|—|
|P073|Multi3DRefer: Grounding Text Description to Multiple 3D Objects|2023 ICCV|Benchmark|D02|[原始/项目来源](https://3dlg-hcvc.github.io/multi3drefer/)|文本指代多个 3D 对象|来源初筛|—|
|P078|ScanRefer: 3D Object Localization in RGB-D Scans Using Natural Language|2020 ECCV|Benchmark|D02|[原始/项目来源](https://daveredrum.github.io/ScanRefer/)|点云+目标描述→物体定位|来源初筛|—|
|P082|MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence|2026 ICLR|Benchmark|D02|[原始/项目来源](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fe5d4bd3e2af823701b5d8f70a3c7602-Abstract-Conference.html)|多图几何、视点变化、空间推理错误分类|来源初筛|—|
|P083|3DSRBench: A Comprehensive 3D Spatial Reasoning Benchmark|2024预印本|Benchmark|D02|[原始/项目来源](https://3dsrbench.github.io/)|单图三维空间关系|来源初筛|—|
|P092|Spatial Causal Prediction in Video (SCP-Bench)|2025/2026|Benchmark|D02|[原始/项目来源](https://guangstrip.github.io/SCP-Bench/)|视频空间及因果预测|来源初筛|—|
|P096|A Survey of Spatial Intelligence Benchmarks for MLLMs, VLAs, and World Models|年份待核查|综述索引|D02|[原始/项目来源](https://spatialintelligencesurvey.github.io/)|空间感知、记忆、推理与动作分类|来源初筛|—|
|P104|EmbSpatial-Bench: Benchmarking Spatial Understanding for Embodied Tasks with Large Vision-Language Models|2024 ACL|Benchmark|D02|[来源](https://arxiv.org/abs/2406.05756)|第一视角六类空间关系|来源初筛|—|
|P105|OmniSpatial: Towards Comprehensive Spatial Reasoning Benchmark for Vision Language Models|2026 ICLR|Benchmark|D02|[来源](https://arxiv.org/abs/2506.03135)|动态推理、复杂空间逻辑、交互与视角转换|来源初筛|—|
|P109|EgoTaskQA: Understanding Human Tasks in Egocentric Videos|2022 NeurIPS|Benchmark|D02,D07|[来源](https://arxiv.org/abs/2210.03929)|第一视角复杂目标导向作业理解|来源初筛|—|
|P115|FindingDory: A Benchmark to Evaluate Memory in Embodied Agents|年份待核对|Benchmark|D02,D01|[来源](https://findingdorybenchmark.github.io/)|跨时段具身记忆|来源初筛|C006|
|P139|MindCube: Spatial Mental Modeling from Limited Views|年份待核对|Benchmark|D02|[来源](https://mind-cube.github.io/)|有限视角空间配置推理|来源初筛|C036|
|P140|BLINK: Multimodal Large Language Models Can See but Not Perceive|2024 ECCV|Benchmark|D02|[来源](https://zeyofu.github.io/blink/)|视觉几何感知|来源初筛|C037|
|P141|DSI-Bench|年份待核对|Benchmark|D02|[来源](https://dsibench.github.io/)|动态空间关系|来源初筛|C040|
|P142|SITE: towards Spatial Intelligence Thorough Evaluation|2025 ICCV|Benchmark|D02|[来源](https://wenqi-wang20.github.io/SITE-Bench.github.io/)|单图、多图、视频空间智能|来源初筛|C041|
|P143|STI-Bench: Are MLLMs Ready for Precise Spatial-Temporal World Understanding?|2025 ICCV|Benchmark|D02|[来源](https://openaccess.thecvf.com/content/ICCV2025/papers/Li_STI-Bench_Are_MLLMs_Ready_for_Precise_Spatial-Temporal_World_Understanding_ICCV_2025_paper.pdf)|定量姿态、位移与运动|来源初筛|C039|
|P144|RoboSpatial|2025 CVPR|数据集/Benchmark|D02|[来源](https://research.nvidia.com/publication/2025-06_robospatial-teaching-spatial-understanding-2d-and-3d-vision-language-models)|机器人空间关系|来源初筛|C042|
|P145|SpatialVLM|2024 CVPR|方法/数据与评测|D02|[来源](https://spatial-vlm.github.io/)|度量空间关系|来源初筛|C043|
|P146|MMScan|2024 NeurIPS|数据集/Benchmark|D02|[来源](https://proceedings.neurips.cc/paper_files/paper/2024/hash/5aed0d900297bd5593afc14ff452d4a8-Abstract.html)|层级三维语言标注|来源初筛|C050|
|P147|Scan2Cap|2021 CVPR|方法及Benchmark|D02|[来源](https://openaccess.thecvf.com/content/CVPR2021/papers/Chen_Scan2Cap_Context-Aware_Dense_Captioning_in_RGB-D_Scans_CVPR_2021_paper.pdf)|RGB-D场景实例描述|来源初筛|C052|
|P148|ReferIt3D|2020 ECCV|Benchmark|D02|[来源](https://referit3d.github.io/)|SR3D/NR3D三维指代|来源初筛|C053|
|P149|SpaceEra++|2026期刊|方法/数据及评测|D02|[来源](https://pubmed.ncbi.nlm.nih.gov/42113658/)|视频3D空间推理|来源初筛|C054|
|P150|Ego3D-Bench|年份待核对|Benchmark|D02|[来源](https://vbdi.github.io/Ego3D-Bench-webpage/)|第一视角三维问答|来源初筛|C055|
|P151|SpatialScore|2025预印本|Benchmark合集|D02|[来源](https://arxiv.org/abs/2505.17012)|视觉几何与多基准统一|来源初筛|C056|
|P152|iVISPAR|2025 EMNLP|交互Benchmark|D02,D04|[来源](https://aclanthology.org/2025.emnlp-main.1359/)|多步空间推理与人类基线|来源初筛|C057|
|P153|Open3DVQA|2025预印本|Benchmark|D02|[来源](https://arxiv.org/abs/2503.11094)|开放空间三维推理|来源初筛|C058|
|P154|OST-Bench|2025 NeurIPS|Benchmark|D02,D03|[来源](https://arxiv.org/abs/2507.07984)|主动探索在线时空理解|来源初筛|C059|
|P155|EgoThink|2024 CVPR|Benchmark|D02,D07|[来源](https://arxiv.org/abs/2311.15596)|第一视角能力|来源初筛|C061|
|P156|Surprise3D|2025 NeurIPS|数据集/Benchmark|D02|[来源](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a78b27a56bf8505f96710e9ffa9d5edf-Abstract-Datasets_and_Benchmarks_Track.html)|复杂三维空间理解|来源初筛|C063|
|P157|NoisyEQA|2026期刊；2024预印本|Benchmark|D02,D06|[来源](https://www.elspublishing.com/doi/10.55092/rl20260014)|不完美问题及纠错|来源初筛|C064|
|P158|SPAR: From Flatland to Space|2025 NeurIPS|数据集/Benchmark|D02|[来源](https://github.com/LogosIntelligenceLab/SPAR)|三维空间感知及人工验证|来源初筛|C066|
|P203|InternSpatial|2025预印本|Benchmark|D02|[来源](https://arxiv.org/abs/2506.18385)|空间理解与推理|来源初筛|C033|
|P204|Spatial457|2025 CVPR|Benchmark|D02|[来源](https://xingruiwang.github.io/projects/Spatial457/)|空间关系与推理|来源初筛|C034|
|P205|All-Angles Bench|年份待核对|Benchmark|D02|[来源](https://danielchyeh.github.io/All-Angles-Bench/)|视角变化与空间理解|来源初筛|C035|
|P206|VLM4D|2025预印本|Benchmark|D02|[来源](https://arxiv.org/abs/2508.02095)|时空理解|来源初筛|C038|
|P207|PureSpace: A Benchmark for Abstract Spatial Reasoning in Vision-Language Models|2026|Benchmark|D02|[来源](https://eng.bigai.ai/paper/purespace-a-benchmark-for-abstract-spatial-reasoning-in-vision-language-models/)|抽象空间推理|来源初筛|C046|
|P208|SAT|2025 COLM|Benchmark|D02|[来源](https://proceedings.colm.cc/paper_files/paper/2025/hash/557127988fc822e55f16aca5976cf0b7-Abstract-Conference.html)|空间能力测试|来源初筛|C047|
|P209|SpatiaLQA|2026预印本|Benchmark|D02|[来源](https://arxiv.org/abs/2602.20901)|空间问答|来源初筛|C048|
|P210|Q-Spatial Bench|2024 EMNLP|Benchmark|D02|[来源](https://aclanthology.org/2024.emnlp-main.947/)|定量空间推理；Q-Spatial++为子集；含ScanNet与真实实测数据|来源初筛|C049|
|P211|Space3D-Bench|2024预印本|Benchmark|D02|[来源](https://arxiv.org/abs/2408.16662)|三维空间理解|来源初筛|C051|
|P212|EOC-Bench|2025 NeurIPS|Benchmark|D02|[来源](https://papers.neurips.cc/paper_files/paper/2025/hash/c398086709acb9938fb8c4e0868e1643-Abstract-Datasets_and_Benchmarks_Track.html)|具身观察与认知|来源初筛|C060|
|P213|MMSI-Video-Bench|2025预印本|Benchmark|D02|[来源](https://arxiv.org/abs/2512.10863)|视频空间推理|来源初筛|C065|
|P214|ViewSpatial-Bench|2025预印本|Benchmark|D02|[来源](https://zjureal.com/ViewSpatial-Page/)|多视角空间理解|来源初筛|C067|
|P246|ProSpace|2026|项目/Benchmark|D02|[来源](https://github.com/shamanneo/prospace)|空间推理；出版状态待核|来源初筛|新检索|
|P247|SpatiaLab|2026 ICLR|Benchmark|D02|[来源](https://github.com/SpatiaLab-Reasoning/SpatiaLab)|空间推理|来源初筛|新检索|
|P248|The Perception Test|2023 NeurIPS|Benchmark|D02,D07|[来源](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8540fba4abdc7f9f7a7b1cc6cd60e409-Abstract.html)|视频感知与推理|来源初筛|新检索|
|P255|SD-VLM: Spatial Measuring and Understanding with Depth-Encoded Vision-Language Models (MSMU-Bench)|2025 NeurIPS|方法/Benchmark|D02|[来源](https://proceedings.nips.cc/paper_files/paper/2025/hash/30bc3a3a44c9d2e3f32e6dd1cd18f552-Abstract-Conference.html)|深度编码空间度量|来源初筛|C068|
|P297|Action-conditioned Video Prediction Benchmark|2019|World model (video prediction)|D02|[索引所列来源](https://arxiv.org/abs/1910.02564)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P298|CSIRO Simulated Manipulation Benchmark|2019 / RA-L|Real2Sim (PyBullet, V-Rep)|D02|[索引所列来源](https://arxiv.org/abs/1911.01557)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P299|Sim2Real Predictivity|2019|Sim + Real (Habitat, LoCoBot)|D02|[索引所列来源](https://arxiv.org/abs/1912.06321)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P300|Sim-to-Real Calibration Benchmark|2020 / CoRL|Sim (multiple robotics envs)|D02|[索引所列来源](https://arxiv.org/abs/2011.08985)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P301|Real-Robot Dynamics Transfer Dataset|2020 / ICRA|Real + Sim (3-DOF robot dynamics)|D02|[索引所列来源](https://doi.org/10.1109/icra40945.2020.9197392)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P302|OPEn|2021 / IROS|Sim (physics environment)|D02|[索引所列来源](https://arxiv.org/abs/2110.06912)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P303|VP²|2023 / ICLR|World model (sim planning)|D02|[索引所列来源](https://arxiv.org/abs/2304.13723)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P304|Generative Simulation Evaluation|2024|Framework (generated sim tasks)|D02|[索引所列来源](https://arxiv.org/abs/2410.08172)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P305|EVA-Bench|2024|World model (video prediction)|D02|[索引所列来源](https://arxiv.org/abs/2410.15461)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P306|WorldSimBench|2024|World model (video generation)|D02|[索引所列来源](https://arxiv.org/abs/2410.18072)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P307|RoboGSim|2024|Real2Sim (3DGS + physics)|D02|[索引所列来源](https://arxiv.org/abs/2411.11839)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P308|PolaRiS|2025|Real2Sim|D02|[索引所列来源](https://arxiv.org/abs/2512.16881)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P309|WorldEval|2025|World model|D02|[索引所列来源](https://arxiv.org/abs/2505.19017)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P310|WorldGym|2025 / ICLR'26|World model|D02|[索引所列来源](https://arxiv.org/abs/2506.00613)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P311|Ctrl-World|2025|World model|D02|[索引所列来源](https://arxiv.org/abs/2510.10125)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P312|EWMBench|2025 / BMVC|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2505.09694)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P313|WorldScore|2025|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2504.00983)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P314|World-in-World|2025 / ICLR'26 Oral|World model (closed-loop)|D02|[索引所列来源](https://arxiv.org/abs/2510.18135)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P315|Reliable & Scalable Policy Eval with Imperfect Simulators|2025|Sim|D02|[索引所列来源](https://arxiv.org/abs/2510.04354)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P316|RobotArena ∞|2025|Real2Sim|D02|[索引所列来源](https://arxiv.org/abs/2510.23571)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P317|PAI-Bench (Physical AI Bench)|2025|World model (video gen + understanding)|D02|[索引所列来源](https://arxiv.org/abs/2512.01989)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P318|Cosmos-Surg-dVRK|2025|World model (Cosmos, dVRK)|D02|[索引所列来源](https://arxiv.org/abs/2510.16240)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P319|LoopNav|2025|World model (Minecraft video)|D02|[索引所列来源](https://arxiv.org/abs/2505.22976)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P320|GSWorld|2025|Real2Sim (3DGS + physics)|D02|[索引所列来源](https://arxiv.org/abs/2510.20813)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P321|Target-Bench|2025|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2511.17792)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P322|Veo World Simulator|2025|World model (Veo video model)|D02|[索引所列来源](https://arxiv.org/abs/2512.10675)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P323|Single-View Mesh Reconstruction for Robotics|2025 / BMVC 2026|Real2Sim (mesh reconstruction)|D02|[索引所列来源](https://arxiv.org/abs/2505.17966)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P324|WoWBench|2025|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2509.22642)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P325|DreamGen Bench|2025|World model (video generation)|D02|[索引所列来源](https://arxiv.org/abs/2505.12705)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P326|Wanderland|2025 / CVPR 2026|Real2Sim (3DGS, urban scenes)|D02|[索引所列来源](https://arxiv.org/abs/2511.20620)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P327|WorldModelBench|2025 / NeurIPS|World model (video generation)|D02|[索引所列来源](https://arxiv.org/abs/2502.20694)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P328|Real-is-Sim|2025|Real2Sim (digital twin)|D02|[索引所列来源](https://www.semanticscholar.org/paper/0becf9b6fa1ff1fb1ecdd26aa5dc4d8211e93c6e)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P561|EQA (Embodied Question Answering)|2018 / CVPR|Sim|D02|[索引所列来源](https://arxiv.org/abs/1711.11543)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P562|IQA|2018 / CVPR|Sim (AI2-THOR)|D02|[索引所列来源](https://arxiv.org/abs/1712.03316)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P563|VideoNavQA|2019 / BMVC|QA (House3D video)|D02|[索引所列来源](https://arxiv.org/abs/1908.04950)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P564|EVR|2019|Sim (House3D)|D02|[索引所列来源](https://arxiv.org/abs/1904.04404)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P565|MT-EQA|2019 / CVPR|Sim (House3D)|D02|[索引所列来源](https://arxiv.org/abs/1904.04686)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P566|MQA|2020 / RSS 2021|Sim (bin manipulation)|D02|[索引所列来源](https://arxiv.org/abs/2003.04641)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P567|SNARE|2021 / CoRL|QA (ShapeNet referring expressions)|D02|[索引所列来源](https://arxiv.org/abs/2107.12514)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P568|REMQA|2022|Sim (AI2-THOR)|D02|[索引所列来源](https://arxiv.org/abs/2210.02709)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P569|RoboVQA|2023 / ICRA'24|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2311.00899)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P570|EgoPlan-Bench|2023|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2312.06722)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P571|3DMV-VQA|2023 / CVPR|QA (Habitat multi-view)|D02|[索引所列来源](https://arxiv.org/abs/2303.11327)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P572|EXCALIBUR|2023 / CVPR|Sim (3D homes)|D02|[索引所列来源](https://doi.org/10.1109/cvpr52729.2023.01434)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P573|OpenEQA|2024 / CVPR|QA|D02|[索引所列来源](https://openaccess.thecvf.com/content/CVPR2024/html/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.html)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P574|RoboPoint / Where2Place|2024 / CoRL|QA (pointing)|D02|[索引所列来源](https://arxiv.org/abs/2406.10721)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P575|RoboSpatial|2024 / CVPR'25|QA|D02|[索引所列来源](https://arxiv.org/abs/2411.16537)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P576|Open6DOR|2024 / IROS|Sim|D02|[索引所列来源](https://pku-epic.github.io/Open6DOR)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P577|S-EQA|2024|QA (VirtualHome)|D02|[索引所列来源](https://arxiv.org/abs/2405.04732)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P578|Dynamic Spatio-Temporality QA|2024 / CVPR 2024 Embodied AI Workshop|QA (simulated video)|D02|[索引所列来源](https://arxiv.org/abs/2408.11347)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P579|MSQA / MSNN|2024 / NeurIPS 2024 Datasets and Benchmarks|QA (3D scenes)|D02|[索引所列来源](https://arxiv.org/abs/2409.02389)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P580|VidEgoThink|2024|QA (egocentric video)|D02|[索引所列来源](https://arxiv.org/abs/2410.11623)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P581|NoisyEQA|2024|Sim (EQA environments)|D02|[索引所列来源](https://arxiv.org/abs/2412.10726)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P582|MMRo|2024|QA (image)|D02|[索引所列来源](https://arxiv.org/abs/2406.19693)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P583|EQA-MX|2024 / ICLR|QA (simulated multimodal expressions)|D02|[索引所列来源](https://www.semanticscholar.org/paper/f4959615a161738af22fc37dd623f641040e451b)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P584|RefSpatial-Bench (RoboRefer)|2025 / NeurIPS|QA (pointing)|D02|[索引所列来源](https://arxiv.org/abs/2506.04308)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P585|Point-It-Out|2025|QA (pointing)|D02|[索引所列来源](https://arxiv.org/abs/2509.25794)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P586|RoboBench|2025|QA|D02|[索引所列来源](https://arxiv.org/abs/2510.17801)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P587|Embodied4C|2025|QA + closed-loop|D02|[索引所列来源](https://arxiv.org/abs/2512.18028)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P588|ERIQ|2025–26|QA|D02|[索引所列来源](https://arxiv.org/abs/2512.24125)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P589|PhysBench|2025 / ICLR|QA (image+video)|D02|[索引所列来源](https://arxiv.org/abs/2501.16411)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P590|Seeing Across Views|2025|QA|D02|[索引所列来源](https://arxiv.org/abs/2510.19400)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P591|ShareRobot (RoboBrain)|2025 / CVPR|QA|D02|[索引所列来源](https://arxiv.org/abs/2502.21257)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P592|ManipBench|2025 / CoRL|QA|D02|[索引所列来源](https://arxiv.org/abs/2505.09698)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P593|RoboFAC|2025|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2505.12224)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P594|Robo2VLM|2025|QA|D02|[索引所列来源](https://arxiv.org/abs/2505.15517)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P595|PAC Bench|2025|QA|D02|[索引所列来源](https://arxiv.org/abs/2506.23725)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P596|ENACT|2025 / ICLR'26|QA|D02|[索引所列来源](https://arxiv.org/abs/2511.20937)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P597|JRDB-Reasoning|2025|QA|D02|[索引所列来源](https://arxiv.org/abs/2508.10287)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P598|StaticEmbodiedBench|2025|QA (static scenes)|D02|[索引所列来源](https://arxiv.org/abs/2508.06553)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P599|ECBench|2025|QA (egocentric video)|D02|[索引所列来源](https://arxiv.org/abs/2501.05031)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P600|SA-Bench|2025 / ICRA|QA (robot viewpoint images)|D02|[索引所列来源](https://arxiv.org/abs/2502.07183)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P601|CityEQA-EC|2025|Sim (3D urban simulator)|D02|[索引所列来源](https://arxiv.org/abs/2502.12532)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P602|UrbanVideo-Bench|2025|QA (drone video)|D02|[索引所列来源](https://arxiv.org/abs/2503.06157)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P603|EXPRESS-Bench|2025|Sim (Habitat)|D02|[索引所列来源](https://arxiv.org/abs/2503.11117)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P604|STI-Bench|2025|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2503.23765)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P605|All-Angles Bench|2025|QA (multi-view images)|D02|[索引所列来源](https://arxiv.org/abs/2504.15280)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P606|OSR-Bench|2025|QA (panoramic images)|D02|[索引所列来源](https://arxiv.org/abs/2505.11907)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P607|IndustryEQA|2025|QA (Isaac Sim video)|D02|[索引所列来源](https://arxiv.org/abs/2505.20640)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P608|ViewSpatial-Bench|2025|QA (images)|D02|[索引所列来源](https://arxiv.org/abs/2505.21500)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P609|Disjoint-3DQA|2025|QA (egocentric video)|D02|[索引所列来源](https://arxiv.org/abs/2505.24257)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P610|EOC-Bench|2025|QA (egocentric video)|D02|[索引所列来源](https://arxiv.org/abs/2506.05287)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P611|SoMi-ToM|2025|QA (first/third-person)|D02|[索引所列来源](https://arxiv.org/abs/2506.23046)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P612|Ego3D-Bench|2025|QA (multi-view outdoor)|D02|[索引所列来源](https://arxiv.org/abs/2509.06266)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P613|BEAR|2025 / ICML 2026|QA (image-video-text)|D02|[索引所列来源](https://arxiv.org/abs/2510.08759)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P614|PhysToolBench|2025|QA (image VQA)|D02|[索引所列来源](https://arxiv.org/abs/2510.09507)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P615|CLEVR-AVR|2025 / NeurIPS|Sim (interactive CLEVR-style)|D02|[索引所列来源](https://arxiv.org/abs/2510.21111)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P616|RoboAfford-Eval|2025|QA (image)|D02|[索引所列来源](https://arxiv.org/abs/2511.12436)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P617|BridgeEQA|2025|QA (EQA, real images)|D02|[索引所列来源](https://arxiv.org/abs/2511.12676)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P618|SWITCH|2025|QA (egocentric video)|D02|[索引所列来源](https://arxiv.org/abs/2511.17649)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P619|CFG-Bench|2025 / ECCV 2026|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2511.18685)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P620|H Bench|2025|Sim (360° panoramas)|D02|[索引所列来源](https://arxiv.org/abs/2511.20351)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P621|REM|2025|QA (3D multi-frame trajectories)|D02|[索引所列来源](https://arxiv.org/abs/2512.00736)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P622|StreamEQA|2025|QA (streaming video)|D02|[索引所列来源](https://arxiv.org/abs/2512.04451)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P623|AbstainEQA|2025|QA (EQA, OpenEQA)|D02|[索引所列来源](https://arxiv.org/abs/2512.04597)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P624|CrossPoint-Bench|2025|QA (multi-view images)|D02|[索引所列来源](https://arxiv.org/abs/2512.04686)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P625|Open3D-VQA|2025 / ACM MM|QA (aerial images + point clouds)|D02|[索引所列来源](https://doi.org/10.1145/3746027.3758219)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P626|BOP-ASK|2025 / CVPR 2026|QA (image)|D02|[索引所列来源](https://arxiv.org/abs/2511.16857)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P627|ViFailback-Bench|2025 / CVPR 2026|QA (robot video)|D02|[索引所列来源](https://arxiv.org/abs/2512.02787)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P628|TraceSpatial-Bench|2025 / ECCV 2026|QA (image, 3D)|D02|[索引所列来源](https://arxiv.org/abs/2512.13660)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P629|SpatialAware Robot Dataset|2025|QA (Spot robot images)|D02|[索引所列来源](https://arxiv.org/abs/2506.12525)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P630|J-ORA|2025 / IROS|QA (robot dialogue images)|D02|[索引所列来源](https://arxiv.org/abs/2510.21761)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P631|WM-ABench|2025 / ACL 2025 Findings|QA (simulated environments)|D02|[索引所列来源](https://arxiv.org/abs/2506.21876)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P632|ToG-Bench|2025|QA (egocentric video grounding)|D02|[索引所列来源](https://arxiv.org/abs/2512.03666)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P633|DarkQA|2025|QA (egocentric images, low-light)|D02|[索引所列来源](https://arxiv.org/abs/2512.24985)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P634|CAEQs|2025|Sim (indoor scenes)|D02|[索引所列来源](https://arxiv.org/abs/2509.11663)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P635|EASI|2025|QA (image/video)|D02|[索引所列来源](https://arxiv.org/abs/2508.13142)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P636|UNOBench|2026 / CVPR|QA (synthetic + real)|D02|[索引所列来源](https://arxiv.org/abs/2511.23186)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P869|SIMPLER|2024 / CoRL|Real2Sim|D02|[索引所列来源](https://arxiv.org/abs/2405.05941)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P870|YUBI-Real2Sim|2026|Real2Sim|D02|[索引所列来源](https://arxiv.org/abs/2610.17521)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P871|dWorldEval|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2604.22152)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P872|WMBench (GigaWorld-1)|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2607.02642)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P873|RoboWorld|2026|World model / Real2Sim|D02|[索引所列来源](https://arxiv.org/abs/2607.01060)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P874|WorldArena|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2602.08971)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P875|RoboTrustBench|2026|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2606.01600)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P876|RoboWM-Bench|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2604.19092)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P877|What-If World|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2605.27589)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P878|H2R-Bench|2026|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2608.13049)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P879|H2RBench|2026 / CoRL|Real2Sim (Isaac Lab)|D02|[索引所列来源](https://arxiv.org/abs/2609.24778)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P880|WorldArena 2.0|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2605.17912)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P881|SimFoundry|2026|Real2Sim|D02|[索引所列来源](https://arxiv.org/abs/2606.28276)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P882|World Models' Last Exam in Physics|2026|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2610.08791)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P883|Roz|2026|World model (latent)|D02|[索引所列来源](https://arxiv.org/abs/2611.00612)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P884|WorldFoundry|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2611.10771)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P885|Genie Sim Benchmark (fidelity study)|2026|Real2Sim|D02|[索引所列来源](https://arxiv.org/abs/2611.15020)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P886|WorldBench|2026|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2601.21282)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P887|MotionScape|2026|World model (UAV video)|D02|[索引所列来源](https://arxiv.org/abs/2604.07991)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P888|WorldMark|2026|World model (interactive)|D02|[索引所列来源](https://arxiv.org/abs/2604.21686)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P889|GAUGE|2026|Sim + World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2608.05948)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P890|HandEdit|2026|World model (image editing, human → robot hand)|D02|[索引所列来源](https://arxiv.org/abs/2608.12122)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P891|X2Real|2026|Sim (Isaac Lab-Arena)|D02|[索引所列来源](https://arxiv.org/abs/2609.27449)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P892|Video2World|2026|World model (coding agents build worlds from videos)|D02|[索引所列来源](https://arxiv.org/abs/2610.04432)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P893|WorldOracle|2026|World model (action-conditioned)|D02|[索引所列来源](https://arxiv.org/abs/2610.18826)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P894|WorldMemBench|2026|World model (video, memory)|D02|[索引所列来源](https://arxiv.org/abs/2610.19063)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P895|HandWorldBench|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2611.24731)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P896|WoW-World-Eval|2026|World model (video generation)|D02|[索引所列来源](https://arxiv.org/abs/2601.04137)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P897|RBench|2026|World model (video generation)|D02|[索引所列来源](https://arxiv.org/abs/2601.15282)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P898|EZSbench|2026|World model (embodied video generation)|D02|[索引所列来源](https://arxiv.org/abs/2603.23376)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P899|iWorld-Bench|2026 / ICML|World model|D02|[索引所列来源](https://arxiv.org/abs/2605.03941)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P900|stable-worldmodel|2026|World model (environment suite)|D02|[索引所列来源](https://arxiv.org/abs/2605.21800)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P901|MiraBench|2026|World model (robot video)|D02|[索引所列来源](https://arxiv.org/abs/2605.29360)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P902|WorldOlympiad|2026|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2606.11129)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P903|RoboGazeBench|2026|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2606.28385)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P904|KineBench|2026 / ECCV|World model (ManiSkill3 closed-loop)|D02|[索引所列来源](https://arxiv.org/abs/2607.19876)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P905|WorldSimProbe|2026|World model (action-conditioned video)|D02|[索引所列来源](https://arxiv.org/abs/2608.09298)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P906|Operational Digital Twin Clinics|2026|Real2Sim (clinic digital twins)|D02|[索引所列来源](https://arxiv.org/abs/2608.21416)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P907|RoboPhys-3D|2026|World model (video, RoboTwin 2.0)|D02|[索引所列来源](https://arxiv.org/abs/2608.28718)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P908|R2S-Eval|2026|Real2Sim (VLM preference)|D02|[索引所列来源](https://arxiv.org/abs/2609.03276)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P909|ARC-Bench|2026|World model (JEPA latent planning audit)|D02|[索引所列来源](https://arxiv.org/abs/2609.05461)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P910|Compositional Continual Learning|2026|World model (robot manipulation curricula)|D02|[索引所列来源](https://arxiv.org/abs/2609.22055)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P911|ReVeal|2026|Real2Sim (Gaussian splatting reconstruction)|D02|[索引所列来源](https://arxiv.org/abs/2609.23910)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P912|HappyWorld-Bench|2026|World model (video, spatial, embodied tracks)|D02|[索引所列来源](https://arxiv.org/abs/2609.24308)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P913|TriWorldBench|2026|World model (head + wrist videos)|D02|[索引所列来源](https://arxiv.org/abs/2609.26314)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P914|Ego2Act|2026|World model (egocentric video generation)|D02|[索引所列来源](https://arxiv.org/abs/2610.01092)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P915|RoboJudge-Bench|2026|QA (video judging)|D02|[索引所列来源](https://arxiv.org/abs/2610.27782)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P916|RGraph-Eval|2026|World model (video generation)|D02|[索引所列来源](https://arxiv.org/abs/2610.31121)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P917|RoboWorM|2026|World model (video)|D02|[索引所列来源](https://arxiv.org/abs/2610.33807)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P918|HTEWorld|2026|World model (embodied video generation)|D02|[索引所列来源](https://arxiv.org/abs/2605.19957)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P919|XEWorld|2026|World model (cross-embodiment)|D02|[索引所列来源](https://arxiv.org/abs/2608.05799)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P920|PhysicsLENS|2026|World model (video generation)|D02|[索引所列来源](https://arxiv.org/abs/2610.01162)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P921|WorldFailBench|2026|World model (LIBERO, RoboTwin, G1 real)|D02|[索引所列来源](https://arxiv.org/abs/2610.33565)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P922|WorldEcho|2026|World model (action-conditioned video)|D02|[索引所列来源](https://arxiv.org/abs/2608.24885)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P923|EyeHeight|2026|World model (video world models)|D02|[索引所列来源](https://arxiv.org/abs/2611.21782)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P924|CALIPER|2026|Sim (physical inference probe)|D02|[索引所列来源](https://arxiv.org/abs/2609.08250)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P925|FlipTest|2026|World model (video prediction, sim+real frames)|D02|[索引所列来源](https://arxiv.org/abs/2611.19822)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P926|JoyAI-Sim|2026|Real2Sim (digital twins)|D02|[索引所列来源](https://arxiv.org/abs/2606.16776)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P927|AnyGoal|2026|World model (sim control environments)|D02|[索引所列来源](https://arxiv.org/abs/2610.26844)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P928|DynaGoal|2026|Sim (world-model planning)|D02|[索引所列来源](https://arxiv.org/abs/2611.25927)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P929|LCWM-Bench|2026|World model (15 datasets, nav/robotics/gaming/driving)|D02|[索引所列来源](https://arxiv.org/abs/2611.10392)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P930|WorldPhy|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2611.34130)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P931|RoboProbe|2026|World model|D02|[索引所列来源](https://arxiv.org/abs/2611.32152)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P932|RoboUniverse-10K|2026|Sim (Real2Sim)|D02|[索引所列来源](https://arxiv.org/abs/2611.31002)|具身评测索引发现|待原始来源核查／未筛选|MXI:07-real2sim-world-models|
|P1032|ERQA (Gemini Robotics)|2025|QA|D02|[索引所列来源](https://arxiv.org/abs/2503.20020)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1033|Embodied3DBench|2026|QA|D02|[索引所列来源](https://arxiv.org/abs/2605.29074)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1034|ERQA-Plus|2026|QA|D02|[索引所列来源](https://arxiv.org/abs/2606.17639)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1035|ESI-Bench|2026|Sim + QA|D02|[索引所列来源](https://arxiv.org/abs/2605.18746)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1036|RoboRewardBench|2026|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2601.00675)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1037|ManiRewardBench (TOPReward)|2026|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2602.19313)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1038|EPIC-Bench|2026|QA (grounding)|D02|[索引所列来源](https://arxiv.org/abs/2605.17070)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1039|JRDB-AVR|2026 / NeurIPS|QA (active)|D02|[索引所列来源](https://arxiv.org/abs/2609.35032)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1040|Grounded in Time|2026|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2610.04255)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1041|BEAKER|2026 / NeurIPS|QA|D02|[索引所列来源](https://arxiv.org/abs/2611.06911)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1042|ESPIRE|2026|Sim|D02|[索引所列来源](https://arxiv.org/abs/2603.13033)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1043|RoboStressBench|2026|QA (image)|D02|[索引所列来源](https://arxiv.org/abs/2606.00828)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1044|RoboChrono|2026|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2609.36605)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1045|TriPhysBench|2026|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2611.01934)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1046|GeoMind|2026|Sim|D02|[索引所列来源](https://arxiv.org/abs/2611.12175)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1047|RoboProcessBench (Robo2Process)|2026|QA|D02|[索引所列来源](https://arxiv.org/abs/2606.13040)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1048|NutriBench-Kitchen|2026 / ECCV|QA (video)|D02|[索引所列来源](https://arxiv.org/abs/2609.07135)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1049|GroundBench|2026|QA (counterfactual)|D02|[索引所列来源](https://arxiv.org/abs/2609.13308)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1050|BRAVE-6D|2026|Sim (3DGS)|D02|[索引所列来源](https://arxiv.org/abs/2609.17106)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1051|RoboVAD|2026|QA (robot video anomaly)|D02|[索引所列来源](https://arxiv.org/abs/2609.17843)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1052|PhysVista|2026 / NeurIPS|QA|D02|[索引所列来源](https://arxiv.org/abs/2610.00559)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1053|RoboValue|2026|Sim/Real|D02|[索引所列来源](https://arxiv.org/abs/2610.26663)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1054|BEHAVIOR-Spatial|2026|Sim (BEHAVIOR-1K)|D02|[索引所列来源](https://arxiv.org/abs/2610.34051)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1055|Seeing What Execution Needs|2026|Sim|D02|[索引所列来源](https://arxiv.org/abs/2611.09794)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1056|Ambi3D|2026|QA (3D scenes)|D02|[索引所列来源](https://arxiv.org/abs/2601.05991)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1057|A2Eval|2026|QA (embodied VLM)|D02|[索引所列来源](https://arxiv.org/abs/2602.01640)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1058|RoboInter-VQA|2026 / ICLR|QA (robot manipulation)|D02|[索引所列来源](https://arxiv.org/abs/2602.09973)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1059|VAEX-Bench|2026|QA (synthetic egocentric video)|D02|[索引所列来源](https://arxiv.org/abs/2603.13091)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1060|E2W|2026|QA (multi-view robot images)|D02|[索引所列来源](https://arxiv.org/abs/2603.14811)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1061|MultihopSpatial|2026 / ECCV|QA (image)|D02|[索引所列来源](https://arxiv.org/abs/2603.18892)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1062|S3-Bench|2026|Sim + Real (video)|D02|[索引所列来源](https://arxiv.org/abs/2603.23864)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1063|PinpointQA|2026 / ECCV 2026 Workshop (EMR)|QA (indoor video, ScanNet)|D02|[索引所列来源](https://arxiv.org/abs/2604.08991)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1064|E3VS-Bench|2026|Sim (3D Gaussian Splatting)|D02|[索引所列来源](https://arxiv.org/abs/2604.17969)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1065|SFI-Bench|2026 / CVPR|QA (egocentric indoor video)|D02|[索引所列来源](https://arxiv.org/abs/2605.02130)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1066|EgoProx|2026 / CVPR|QA (egocentric)|D02|[索引所列来源](https://arxiv.org/abs/2605.24456)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1067|EQA-Decision|2026|QA (embodied scenes)|D02|[索引所列来源](https://arxiv.org/abs/2605.25813)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1068|PInVerify|2026 / CVPR 2026 Workshop (FMEA)|— (offline multi-view captures)|D02|[索引所列来源](https://arxiv.org/abs/2605.30639)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1069|OVO-S-Bench|2026 / EMNLP|QA (streaming egocentric video)|D02|[索引所列来源](https://arxiv.org/abs/2606.03890)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1070|SpatialUAV|2026|QA (real UAV images)|D02|[索引所列来源](https://arxiv.org/abs/2606.27876)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1071|EmbodimentSemantic|2026|QA (scene graphs; LIBERO + SO101 real)|D02|[索引所列来源](https://arxiv.org/abs/2607.00020)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1072|RoboVista|2026 / RSS|QA (real robot images)|D02|[索引所列来源](https://arxiv.org/abs/2607.04610)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1073|SIS-Bench|2026|QA (real UAV video)|D02|[索引所列来源](https://arxiv.org/abs/2607.12477)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1074|GST-Bench|2026|QA (synthetic egocentric video)|D02|[索引所列来源](https://arxiv.org/abs/2608.05747)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1075|POVBench|2026 / EMNLP 2026 Findings|QA (3D scenes, multi-view)|D02|[索引所列来源](https://arxiv.org/abs/2609.06880)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1076|Metric-Bench|2026 / ECCV|QA (indoor images)|D02|[索引所列来源](https://arxiv.org/abs/2609.25841)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1077|ECHO|2026|QA (synthetic RGB-D, HM3D)|D02|[索引所列来源](https://arxiv.org/abs/2610.10438)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1078|SpaceAct|2026|Sim (physics bricks/puzzles)|D02|[索引所列来源](https://arxiv.org/abs/2610.38405)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1079|EQA Evidence Audit|2026|Sim (multi-room EQA)|D02|[索引所列来源](https://arxiv.org/abs/2611.01958)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1080|RECONSPATIAL|2026|QA (multi-view images)|D02|[索引所列来源](https://arxiv.org/abs/2611.02026)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1081|FAER|2026 / Findings of ACL|QA (embodied episodes)|D02|[索引所列来源](https://doi.org/10.18653/v1/2026.findings-acl.948)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1082|EmbodiedStressBench|2026 / Zenodo (CERN European Organization for Nuclear Research)|QA (3D target localization)|D02|[索引所列来源](https://doi.org/10.5281/zenodo.20351620)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1083|WalkerBench|2026 / LNCS|Sim (interactive)|D02|[索引所列来源](https://doi.org/10.1007/978-3-032-37432-5_22)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1084|Spatial Amsan|2026 / LNCS|QA (egocentric manipulation)|D02|[索引所列来源](https://doi.org/10.1007/978-3-032-37261-1_32)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1085|RobotEQ|2026|QA (synthetic + real scenes)|D02|[索引所列来源](https://arxiv.org/abs/2605.06234)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1086|LT-VQA|2026 / IROS|QA (multi-session robot recordings)|D02|[索引所列来源](https://arxiv.org/abs/2608.19059)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1087|GEMS-Bench|2026|QA (3D scenes)|D02|[索引所列来源](https://arxiv.org/abs/2610.33158)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1088|SceneTeract|2026|QA (3D indoor scene feasibility)|D02|[索引所列来源](https://arxiv.org/abs/2603.29798)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1089|Theory of Space|2026 / ICLR|Sim (active exploration, text and vision)|D02|[索引所列来源](https://arxiv.org/abs/2602.07055)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1090|SpaceNum|2026|QA (spatial numerical)|D02|[索引所列来源](https://arxiv.org/abs/2605.23898)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1091|Embodied-BenchForge|2026|Sim + QA (benchmark synthesis)|D02|[索引所列来源](https://arxiv.org/abs/2609.13082)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1092|MMSI-Bench|2026 / ICLR|QA (multi-image VQA)|D02|[索引所列来源](https://arxiv.org/abs/2505.23764)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1093|CONTACT60|2026 / Zenodo (CERN European Organization for Nuclear Research)|QA (RGB-D contact point)|D02|[索引所列来源](https://doi.org/10.5281/zenodo.23493825)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1094|FailTime|2026|QA (robot video + proprioception)|D02|[索引所列来源](https://arxiv.org/abs/2609.21369)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1095|MAPG-Bench|2026|QA (3D scene grounding)|D02|[索引所列来源](https://arxiv.org/abs/2603.19166)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1096|Real-3DQA|2026 / ICLR|QA (3D scenes)|D02|[索引所列来源](https://arxiv.org/abs/2603.23523)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1097|SceneFunRI|2026|QA (image, SceneFun3D)|D02|[索引所列来源](https://arxiv.org/abs/2605.14704)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1098|MG-VQA-Bench|2026|Sim (interactive tabletop QA)|D02|[索引所列来源](https://arxiv.org/abs/2608.17129)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1099|MetaSpace|2026 / OOPSLA|Audit (metamorphic testing)|D02|[索引所列来源](https://arxiv.org/abs/2608.07533)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1100|Progress-Bench|2026 / ACL|QA (task progress images)|D02|[索引所列来源](https://arxiv.org/abs/2601.15224)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1101|SpatialLogic-Bench|2026|QA (egocentric/manipulation image pairs)|D02|[索引所列来源](https://arxiv.org/abs/2609.31751)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1102|MemAct-bench|2026|QA (interactive, real+sim)|D02|[索引所列来源](https://arxiv.org/abs/2610.17640)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1103|SATE-Bench|2026 / WACV 2027|QA (interactive multi-view)|D02|[索引所列来源](https://arxiv.org/abs/2610.34149)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1104|FlowBench|2026|QA (sim + real)|D02|[索引所列来源](https://arxiv.org/abs/2611.03937)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1105|SpatialScout|2026|Sim (indoor 3D scenes, camera control)|D02|[索引所列来源](https://arxiv.org/abs/2610.26659)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1106|SpatialScout-V2|2026|Real (interactive recorded views, Realsee3D)|D02|[索引所列来源](https://arxiv.org/abs/2611.26177)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1107|ImagiRep|2026|QA (simulator-grounded views)|D02|[索引所列来源](https://arxiv.org/abs/2610.37437)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1108|Clinical3D-Bench|2026|QA (sim)|D02|[索引所列来源](https://arxiv.org/abs/2611.32094)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1109|ROAM-Bench|2026|Sim|D02|[索引所列来源](https://arxiv.org/abs/2611.33143)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1110|SpatialToM|2026|QA (VirtualHome)|D02|[索引所列来源](https://arxiv.org/abs/2611.36849)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1111|Lost on Campus|2026|Real2Sim (3DGS)|D02|[索引所列来源](https://arxiv.org/abs/2611.33145)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1337|Spatial intelligence in vision-language models: a comprehensive survey|2026|综述|D02|[检索链接](https://link.springer.com/article/10.1007/s10462-026-11671-x)|关键词检索发现|待核／未筛选|直接检索|
|P1338|Video-MSR: Benchmarking Multi-hop Spatial Reasoning Capabilities of MLLMs|2026|Benchmark|D02,D04|[检索链接](https://arxiv.org/abs/2601.09430)|关键词检索发现|待核／未筛选|直接检索|
|P1339|OVO-S-Bench: A Hierarchical Benchmark for Streaming Spatial Intelligence in Multimodal LLMs|2026 EMNLP|Benchmark|D02,D07|[检索链接](https://github.com/InternLM/OVO-S-Bench)|关键词检索发现|待核／未筛选|直接检索|
|P1342|GRUtopia / InternUtopia|2024预印本|平台|D02,D01|[检索链接](https://arxiv.org/abs/2407.10943)|关键词检索发现|待核／未筛选|综述索引|
|P1346|IR-SIM|2026预印本|环境|D02,D03|[检索链接](https://arxiv.org/abs/2606.08729)|关键词检索发现|待核／未筛选|综述索引|

## D03 空间导航与环境（289）

|ID|研究|年份/发表状态|类型|方向标签|来源|调研用途|状态|候选来源|
|---|---|---|---|---|---|---|---|---|
|P005|Habitat Navigation Challenge 2023|2023；仿真导航挑战|挑战/Benchmark|D03|[官方仓库](https://github.com/facebookresearch/habitat-challenge) · [指标协议](https://eval.ai/web/challenges/challenge-page/1615/evaluation)|ObjectNav、ImageNav|源码部分核查|—|
|P013|CapNav|2026 CVPR|Benchmark|D03|[原始来源](https://makeabilitylab.github.io/CapNav/)|能力条件导航|初步分析|—|
|P032|Room-to-Room (R2R)|2018 CVPR|Benchmark|D03|[项目](https://bringmeaspoon.org/)|人类导航指令与视觉导航|初步分析|—|
|P060|GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation|2024 CVPR|Benchmark|D03|[原始/项目来源](https://mukulkhanna.github.io/goat-bench/)|连续多目标、开放类别、文字和图像导航|来源初筛|—|
|P075|HM3D-OVON: A Dataset and Benchmark for Open-Vocabulary Object Goal Navigation|2024 IROS|Benchmark|D03|[原始/项目来源](https://arxiv.org/abs/2409.14296)|开放词汇物体导航|来源初筛|—|
|P077|SOON: Scenario Oriented Object Navigation With Graph-Based Exploration|2021 CVPR|Benchmark|D03|[原始/项目来源](https://openaccess.thecvf.com/content/CVPR2021/html/Zhu_SOON_Scenario_Oriented_Object_Navigation_With_Graph-Based_Exploration_CVPR_2021_paper.html)|面向目标物体的场景描述和导航|来源初筛|—|
|P081|REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments|2020 CVPR|Benchmark|D03|[原始/项目来源](https://doi.org/10.1109/CVPR42600.2020.01000)|导航和远程目标指代定位|来源初筛|—|
|P084|Vision-and-Language Navigation in Continuous Environments (VLN-CE)|2020|Benchmark/环境|D03|[原始/项目来源](https://github.com/jacobkrantz/VLN-CE)|连续空间导航与低层动作|来源初筛|—|
|P085|Room-Across-Room (RxR): Multilingual Vision-and-Language Navigation with Dense Spatiotemporal Grounding|2020|Benchmark|D03|[原始/项目来源](https://ai.google.com/research/rxr/)|多语言、密集时空对齐导航|来源初筛|—|
|P091|A comprehensive review of recent advancements in vision-and-language navigation|2026|综述|D03|[原始/项目来源](https://link.springer.com/article/10.1007/s10791-026-09977-z)|VLN 分类、数据集及后续引文|来源初筛|—|
|P108|DialNav: Multi-turn Dialog Navigation with a Remote Guide|2025 ICCV|Benchmark|D03,D06|[来源](https://arxiv.org/abs/2509.12894)|导航人员与远程指导者的多轮对话|来源初筛|—|
|P159|ObjectNav Revisited: On Evaluation of Embodied Agents Navigating to Objects|2020预印本|评价协议|D03|[来源](https://arxiv.org/abs/2006.13171)|目标导航成功定义|来源初筛|C069|
|P160|On Evaluation of Embodied Navigation Agents|2018预印本|评价协议|D03|[来源](https://arxiv.org/abs/1807.06757)|SPL及公平实验|来源初筛|C070|
|P161|Stay on the Path: Instruction Fidelity in Vision-and-Language Navigation|2019 ACL|Benchmark/指标|D03|[来源](https://aclanthology.org/P19-1181/)|指令路线一致性|来源初筛|C071|
|P162|Interactive Gibson Benchmark (iGibson 0.5)|2019预印本|Benchmark|D03|[来源](https://arxiv.org/abs/1910.14442)|导航与物理交互|来源初筛|C072|
|P163|iGibson 2.0|2021 CoRL|环境|D03,D05|[来源](https://svl.stanford.edu/igibson/)|状态变化和VR示范|来源初筛|C075|
|P164|CoNavBench|年份待核对|Benchmark|D03,D06|[来源](https://navcraft.github.io/)|协作长程导航与交接|来源初筛|C078|
|P165|Cooperative Vision-and-Dialog Navigation (CVDN)|2019|Benchmark|D03,D06|[来源](https://cvdn.dev/)|对话辅助导航|来源初筛|C085|
|P191|A hybrid spatial-temporal data model for indoor dynamic path planning in a 2D/2.5D environment|2025在线|方法及实验|D03,D08|[来源](https://www.tandfonline.com/doi/full/10.1080/10095020.2025.2592459)|IFC场景、门状态动态规划|来源初筛|新检索|
|P215|Habitat 2.0|2021 NeurIPS|环境/Benchmark|D03,D05|[来源](https://proceedings.neurips.cc/paper_files/paper/2021/hash/021bbc7ee20b71134d53e20206bd6feb-Abstract.html)|室内交互与重排|来源初筛|C074|
|P216|VirtualHome|2018 CVPR|环境/数据集|D03,D04|[来源](https://dspace.mit.edu/entities/publication/28c270f8-d36d-4f8c-81d6-42397a74cab3)|家务程序与交互环境|来源初筛|C076|
|P217|LHPR-VLN|2025 CVPR|Benchmark/方法|D03,D04|[来源](https://arxiv.org/abs/2412.09082)|长程视觉语言导航|来源初筛|C077|
|P218|From Cognition to Precognition: A Future-Aware Framework for Social Navigation|2025 ICRA|方法/数据集|D03,D06|[来源](https://doi.org/10.1109/ICRA55743.2025.11127910)|Social-HM3D / Social-MP3D；社会导航|来源初筛|C080|
|P219|MoMa-Kitchen|2025 ICCV|Benchmark|D03,D05|[来源](https://arxiv.org/abs/2503.11081)|移动操作与导航|来源初筛|C081|
|P220|UcON: User-Centric Object Navigation|2026预印本|Benchmark|D03,D06|[来源](https://arxiv.org/abs/2602.06459)|用户中心对象导航|来源初筛|C082|
|P221|VLA-3D|2024预印本|数据集/Benchmark|D03,D02|[来源](https://arxiv.org/abs/2411.03540)|三维场景与语言定位|来源初筛|C083|
|P222|Rethinking the Embodied Gap in Vision-and-Language Navigation|2025 ICCV|方法/评测|D03|[来源](https://crystalsixone.github.io/vln_pe.github.io/)|导航仿真与现实差异|来源初筛|C084|
|P223|REVE-CE|2022|Benchmark|D03|[来源](https://ieeexplore.ieee.org/document/9674225/)|连续环境视觉语言导航|来源初筛|C086|
|P250|Capability-centric vision-language navigation survey|2026|综述|D03|[来源](https://www.sciencedirect.com/science/article/pii/S2667295226000711)|导航能力分类与检索入口；正式题名待核|来源初筛|新检索|
|P256|AI2-THOR: An Interactive 3D Environment for Visual AI|2017预印本|环境|D03,D01|[来源](https://arxiv.org/abs/1712.05474)|室内导航、交互和状态转移；与ALFWorld不同|来源初筛|C073|
|P263|NavRAG: Generating User Demand Instructions for Embodied Navigation through Retrieval-Augmented LLM|2025 ACL Findings|数据集/Benchmark/方法|D03,D04|[论文](https://aclanthology.org/2025.findings-acl.442/) · [代码](https://github.com/MrZihan/NavRAG)|连续环境导航需求指令生成；NavRAG-CE相关|来源初筛|C079|
|P390|NaviGates|1998 / Robotics 98|— (indoor navigation)|D03|[索引所列来源](https://doi.org/10.1061/40337(205)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P391|AAAI 1999 Mobile Robot Competition|2000 / RAS|Real (competition)|D03|[索引所列来源](https://doi.org/10.1016/s0921-8890(00)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P392|Mobile Robot Benchmark Suite|2000 / IROS|— (mobile robots)|D03|[索引所列来源](https://doi.org/10.1109/iros.2000.893166)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P393|USAR competitions (NIST arenas)|2002 / IEEE RAM|Real (competition)|D03|[索引所列来源](https://doi.org/10.1109/mra.2002.1035211)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P394|IGVC|2003 / SPIE Proceedings Intelligent Robots and Computer Vision XXI: Algorithms, Techniques, and Active Vision|Real (competition)|D03|[索引所列来源](https://doi.org/10.1117/12.516660)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P395|NIST USAR Arenas|2003 / IROS|Real (physical arenas)|D03|[索引所列来源](https://doi.org/10.1109/iros.2003.1249681)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P396|Shadow Bowl 2003|2004 / IEEE Robotics & Automation Magazine|Real (competition)|D03|[索引所列来源](https://doi.org/10.1109/mra.2004.1337827)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P397|DARPA LAGR|2006 / J. Field Robotics|Real (outdoor courses)|D03|[索引所列来源](https://www.semanticscholar.org/paper/f46592898b485ba0174c421bd8145e797f0129a0)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P398|DARPA PerceptOR|2006 / Autonomous Robots|Real (field trials)|D03|[索引所列来源](https://doi.org/10.1007/s10514-006-9000-0)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P399|Rough-Terrain Traversability Test Methods|2007 / IROS|Real (test methods)|D03|[索引所列来源](https://doi.org/10.1109/iros.2007.4399438)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P400|Scalable Motion Control Benchmark|2008 / Advances in Mobile Robotics|— (mobile-robot motion control)|D03|[索引所列来源](https://doi.org/10.1142/9789812835772_0018)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P401|Pure-motion tasks benchmark|2009 / Autonomous Robots|Real|D03|[索引所列来源](https://doi.org/10.1007/s10514-009-9150-y)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P402|AGV Benchmark Tools|2010 / IROS|Real (industrial)|D03|[索引所列来源](https://doi.org/10.1109/iros.2010.5652864)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P403|Response Robot Test Methods|2011 / IEEE Robotics & Automation Magazine|Real (standard test methods)|D03|[索引所列来源](https://doi.org/10.1109/mra.2011.942482)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P404|Tsukuba Challenge|2011 / ICMA|Real (urban)|D03|[索引所列来源](https://doi.org/10.1109/icma.2011.5985710)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P405|Teleworkbench|2013 / ECMR|Real (remote testbed)|D03|[索引所列来源](https://doi.org/10.1109/ecmr.2013.6698865)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P406|HRATC 2014|2014 / IEEE Robotics & Automation Magazine|Sim + Real (field challenge)|D03|[索引所列来源](https://doi.org/10.1109/mra.2014.2334953)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P407|Indoor Navigation Benchmarking Protocol|2015 / Springer tracts in advanced robotics|Real|D03|[索引所列来源](https://doi.org/10.1007/978-3-319-23778-7_32)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P408|Marine Robot Performance Assessment|2015 / IEEE Robotics & Automation Magazine|Real (field experiments)|D03|[索引所列来源](https://doi.org/10.1109/mra.2015.2448311)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P409|gym-gazebo|2016|Sim (Gazebo, ROS)|D03|[索引所列来源](https://arxiv.org/abs/1608.05742)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P410|RoboCup Rescue Robot League|2016 / SSRR|Real (standard test arenas)|D03|[索引所列来源](https://www.semanticscholar.org/paper/1e87829997a520e9317308a4b4b2590562bf4077)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P411|Robotic Fish Competition|2016 / WCICA|Real (underwater competition)|D03|[索引所列来源](https://doi.org/10.1109/wcica.2016.7578566)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P412|ViZDoom|2016 / IEEE CIG|Sim (Doom engine)|D03|[索引所列来源](https://arxiv.org/abs/1605.02097)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P413|Active Vision Dataset (AVD)|2017 / ICRA|Sim (real RGB-D image-based)|D03|[索引所列来源](https://arxiv.org/abs/1702.08272)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P414|MINOS|2017|Sim (SUNCG/Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/1712.03931)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P415|World Robot Summit Disaster Response|2017 / SSRR|Real|D03|[索引所列来源](https://doi.org/10.1109/ssrr.2017.8088151)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P416|IEC 62885-7 Multi-Zone Navigation Coverage Test|2017 / ICCAS|Real (standard test)|D03|[索引所列来源](https://doi.org/10.23919/iccas.2017.8204275)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P417|DRL Navigation Evaluation Suite|2018|Sim (DeepMind Lab mazes)|D03|[索引所列来源](https://arxiv.org/abs/1802.02274)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P418|Gibson|2018 / CVPR|Sim (Gibson)|D03|[索引所列来源](https://arxiv.org/abs/1808.10654)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P419|House3D (RoomNav)|2018 / ICLR|Sim (House3D/SUNCG)|D03|[索引所列来源](https://arxiv.org/abs/1801.02209)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P420|Talk the Walk|2018|Sim (360° NYC street views)|D03|[索引所列来源](https://arxiv.org/abs/1807.03367)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P421|Victim-Robot Rescue Evaluation|2018 / ICCAR|Real (rescue test field)|D03|[索引所列来源](https://doi.org/10.1109/iccar.2018.8384645)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P422|Touchdown|2019 / CVPR|Real imagery (Street View)|D03|[索引所列来源](https://arxiv.org/abs/1811.12354)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P423|CVDN|2019 / CoRL|Sim (Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/1907.04957)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P424|Classic vs Learned Navigation Benchmark|2019|Sim (indoor 3D)|D03|[索引所列来源](https://arxiv.org/abs/1901.10915)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P425|OffWorld Gym|2019|Real (remote) + Sim (replica)|D03|[索引所列来源](https://arxiv.org/abs/1910.08639)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P426|Obstacle Tower|2019 / IJCAI|Sim (Unity)|D03|[索引所列来源](https://doi.org/10.24963/ijcai.2019/373)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P427|MazeExplorer|2019 / IEEE CoG|Sim (VizDoom)|D03|[索引所列来源](https://doi.org/10.1109/cig.2019.8848048)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P428|StreetLearn|2019|Sim (Google Street View)|D03|[索引所列来源](https://arxiv.org/abs/1903.01292)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P429|BL-R2R|2019|Sim (Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/1910.11301)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P430|R4R|2019 / ACL|Sim (Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/1905.12255)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P431|SoundSpaces|2019 / ECCV 2020|Sim (Habitat + acoustics)|D03|[索引所列来源](https://www.semanticscholar.org/paper/21522b397f477a4a4e2253042d3c25cd03af9820)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P432|WRS Disaster Robotics|2019 / Advanced Robotics|Real + Sim (mock-up plant, tunnel sim)|D03|[索引所列来源](https://doi.org/10.1080/01691864.2019.1627244)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P433|REVERIE|2020 / CVPR|Sim|D03|[索引所列来源](https://arxiv.org/abs/1904.10151)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P434|VLN-CE|2020 / ECCV|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2004.02857)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P435|RxR|2020 / EMNLP|Sim|D03|[索引所列来源](https://arxiv.org/abs/2010.07954)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P436|RoboTHOR|2020 / CVPR|Sim + Real|D03|[索引所列来源](https://arxiv.org/abs/2004.06799)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P437|MultiON|2020 / NeurIPS|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2012.03912)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P438|BARN / BARN Challenge (2022–2024)|2020|Sim (Gazebo)|D03|[索引所列来源](https://arxiv.org/abs/2008.13315)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P439|RobotSlang|2020 / CoRL|Sim + Real|D03|[索引所列来源](https://arxiv.org/abs/2010.12639)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P440|MRPB 1.0|2020 / ICRA 2021|Sim (ROS/Gazebo)|D03|[索引所列来源](https://arxiv.org/abs/2011.00491)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P441|Embodied Visual Exploration Benchmark|2020|Sim (Habitat, Matterport3D/Gibson)|D03|[索引所列来源](https://arxiv.org/abs/2001.02192)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P442|SEAN|2020|Sim (Unity, ROS)|D03|[索引所列来源](https://arxiv.org/abs/2009.04300)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P443|Bench-MR|2020|Sim (planning benchmark)|D03|[索引所列来源](https://arxiv.org/abs/2003.03543)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P444|TESSE / GOSEEK|2020|Sim (Unity)|D03|[索引所列来源](https://arxiv.org/abs/2011.10452)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P445|RVSU Challenge|2020|Sim (Isaac/UE)|D03|[索引所列来源](https://arxiv.org/abs/2009.05246)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P446|BenchBot|2020|Sim (Isaac Sim) + Real|D03|[索引所列来源](https://arxiv.org/abs/2008.00635)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P447|ArraMon|2020 / EMNLP Findings|Sim (3D outdoor city)|D03|[索引所列来源](https://arxiv.org/abs/2011.07660)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P448|AOS|2020 / ACM MM|Sim (3D indoor scenes)|D03|[索引所列来源](https://www.semanticscholar.org/paper/88b20b64724aa322f349db8561f56c46a9efd030)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P449|Environment-Complexity Navigation Evaluation|2020 / ICMA|Framework (navigation metrics)|D03|[索引所列来源](https://doi.org/10.1109/icma49215.2020.9233862)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P450|Indoor Guide Robot Evaluation|2020 / ICCAS|Real|D03|[索引所列来源](https://doi.org/10.23919/iccas50221.2020.9268281)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P451|HM3D / HM3D-Sem|2021 / NeurIPS D&B|Sim|D03|[索引所列来源](https://arxiv.org/abs/2109.08238)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P452|SocNavBench|2021|Sim|D03|[索引所列来源](https://arxiv.org/abs/2103.00047)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P453|SOCIALGYM|2021 / IROS 2022|Sim (2D, ROS)|D03|[索引所列来源](https://arxiv.org/abs/2109.11011)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P454|RobustNav|2021|Sim (RoboTHOR)|D03|[索引所列来源](https://arxiv.org/abs/2106.04531)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P455|Crowd Against the Machine|2021|Sim|D03|[索引所列来源](https://arxiv.org/abs/2104.14177)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P456|NDH-Full|2021 / EMNLP|Sim (Matterport3D)|D03|[索引所列来源](https://doi.org/10.18653/v1/2021.emnlp-main.518)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P457|DAV-Nav|2021 / RA-L|Sim (SoundSpaces; Matterport3D, Replica)|D03|[索引所列来源](https://arxiv.org/abs/2111.14843)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P458|SOON|2021|Sim (Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/2103.17138)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P459|Robo-VLN|2021 / ICRA|Sim (continuous Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/2104.10674)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P460|ION|2021 / ACM MM|Sim (AI2-THOR)|D03|[索引所列来源](https://www.semanticscholar.org/paper/eb33510b7c887fc3e5ce1bf837a81bddd502e595)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P461|ACRE|2021 / ICARSC|Real (field + dataset campaigns)|D03|[索引所列来源](https://doi.org/10.1109/icarsc52212.2021.9429792)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P462|Outdoor AMR Navigation Performance Criteria|2021 / ICCAS|Real (test methods)|D03|[索引所列来源](https://doi.org/10.23919/iccas52745.2021.9649978)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P463|Social conformity metrics|2022|Sim (crowd scenarios)|D03|[索引所列来源](https://arxiv.org/abs/2202.01045)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P464|Explore-Bench|2022 / ICRA|Sim + Real (grid, Gazebo, testbed)|D03|[索引所列来源](https://arxiv.org/abs/2202.11931)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P465|Pasture|2022|Sim (Habitat, RoboTHOR)|D03|[索引所列来源](https://arxiv.org/abs/2203.10421)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P466|Arena-Bench|2022 / RA-L|Sim + Real (ROS)|D03|[索引所列来源](https://arxiv.org/abs/2206.05728)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P467|RL navigation benchmark|2022|Sim + Real|D03|[索引所列来源](https://arxiv.org/abs/2210.04839)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P468|Human-centered social navigation benchmark|2022 / ECMR 2023|Real (human ratings)|D03|[索引所列来源](https://arxiv.org/abs/2210.15628)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P469|Mobile manipulator local planner benchmark|2022 / SII 2023|Sim (ROS)|D03|[索引所列来源](https://arxiv.org/abs/2211.01812)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P470|DynaBARN|2022 / SSRR|Sim (Gazebo)|D03|[索引所列来源](https://doi.org/10.1109/ssrr56537.2022.10018758)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P471|Social Navigation Benchmarking Protocol|2022 / ICRA 2022 Workshop|Real (in-situ questionnaires)|D03|[索引所列来源](https://arxiv.org/abs/2204.05443)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P472|Spot the Difference|2022 / ICPR|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2204.08502)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P473|MIDGARD|2022|Sim (Unreal Engine)|D03|[索引所列来源](https://arxiv.org/abs/2205.08389)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P474|SoundSpaces 2.0|2022|Sim (Habitat + acoustics)|D03|[索引所列来源](https://arxiv.org/abs/2206.08312)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P475|Fallen Objects|2022 / CVPR|Sim (ThreeDWorld)|D03|[索引所列来源](https://arxiv.org/abs/2207.03483)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P476|InstanceImageNav|2022|Sim (Habitat, HM3D)|D03|[索引所列来源](https://arxiv.org/abs/2211.15876)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P477|AG3D|2022 / ICIAP 2021|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2204.09069)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P478|SEAN 2.0|2022 / RA-L|Sim (Unity/ROS)|D03|[索引所列来源](https://www.semanticscholar.org/paper/3a871e35deea5767c7fe15c064af5a76d5ec438c)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P479|VXN|2022 / NeurIPS|Sim (continuous audiovisual 3D)|D03|[索引所列来源](https://arxiv.org/abs/2210.16822)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P480|DARPA SubT|2022 / Field Robotics|Real + Sim (competition)|D03|[索引所列来源](https://www.semanticscholar.org/paper/811ba25205c8d63eed7ce130fc4907bbc02b7be3)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P481|MoD Human-Aware Planning Benchmark|2022 / Frontiers in Robotics and AI|Sim|D03|[索引所列来源](https://doi.org/10.3389/frobt.2022.916153)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P482|REVE-CE|2022 / RA-L|Sim (Habitat continuous)|D03|[索引所列来源](https://doi.org/10.1109/lra.2022.3141150)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P483|Mobile Service Robot Navigation Performance Standard|2022 / ICRES|Real (standard)|D03|[索引所列来源](https://doi.org/10.13180/icres.2022.18-19.07.022)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P484|Plannie|2022 / ICUAS|Sim + Real (2D/3D maps)|D03|[索引所列来源](https://doi.org/10.1109/icuas54217.2022.9836102)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P485|Habitat 3.0 (social nav / rearrange)|2023|Sim|D03|[索引所列来源](https://arxiv.org/abs/2310.13724)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P486|Row-Crop Navigation Benchmark|2023 / ECPA|Sim (Gazebo row crops)|D03|[索引所列来源](https://arxiv.org/abs/2306.15517)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P487|HabiCrowd|2023 / IROS 2024|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2306.11377)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P488|NeuronsGym|2023|Sim + Real (RoboMaster)|D03|[索引所列来源](https://arxiv.org/abs/2302.03385)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P489|Arena-Rosnav 2.0|2023|Sim (multiple simulators)|D03|[索引所列来源](https://arxiv.org/abs/2302.10023)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P490|SocNavGym|2023 / RO-MAN|Sim (gym)|D03|[索引所列来源](https://arxiv.org/abs/2304.14102)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P491|HuNavSim|2023 / RA-L|Sim (ROS 2, Gazebo)|D03|[索引所列来源](https://arxiv.org/abs/2305.01303)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P492|SocialGym 2.0|2023|Sim (PettingZoo, ROS)|D03|[索引所列来源](https://arxiv.org/abs/2303.05584)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P493|DAVIS-Ag|2023 / CASE 2024|Sim (Helios synthetic orchards)|D03|[索引所列来源](https://arxiv.org/abs/2303.05764)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P494|Sonicverse|2023 / ICRA|Sim (iGibson audio-visual)|D03|[索引所列来源](https://arxiv.org/abs/2306.00923)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P495|MO-VLN|2023|Sim|D03|[索引所列来源](https://www.semanticscholar.org/paper/bf81f9275badea16c6b1952f42b2b685d9bccd54)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P496|HSSD-200|2023 / CVPR 2024|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2306.11290)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P497|SRPB|2023 / MMAR|Sim + Real (TIAGo, ROS)|D03|[索引所列来源](https://doi.org/10.1109/mmar58394.2023.10242422)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P498|GOAT-Bench|2024 / CVPR|Sim|D03|[索引所列来源](https://arxiv.org/abs/2404.06609)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P499|VLN-CE-Isaac (NaVILA)|2024 / RSS'25|Sim (Isaac Sim)|D03|[索引所列来源](https://arxiv.org/abs/2412.04453)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P500|R2RIE-CE|2024 / IROS|Sim (VLN-CE, Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2403.10700)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P501|Memory-Maze (VLN)|2024|Sim (maze-like virtual environment)|D03|[索引所列来源](https://arxiv.org/abs/2405.07060)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P502|BenchNav|2024 / ICRA 2024 Workshop on Resilient Off-road Autonomy|Sim (Gymnasium, PyTorch)|D03|[索引所列来源](https://arxiv.org/abs/2405.13318)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P503|Aquatic Navigation|2024|Sim (game engine)|D03|[索引所列来源](https://arxiv.org/abs/2405.20534)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P504|Arena 3.0|2024|Sim (three simulators)|D03|[索引所列来源](https://arxiv.org/abs/2406.00837)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P505|MO-DDN|2024 / NeurIPS|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2410.03488)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P506|NavNuances|2024 / Findings of EMNLP|Sim (VLN)|D03|[索引所列来源](https://doi.org/10.18653/v1/2024.findings-emnlp.269)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P507|CLBMN|2024 / ROBIO|Real (offline, multimodal nav)|D03|[索引所列来源](https://doi.org/10.1109/robio64047.2024.10907464)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P508|GSL-Bench|2024 / ICRA|Sim (Isaac Sim + OpenFOAM)|D03|[索引所列来源](https://doi.org/10.1109/icra57147.2024.10610755)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P509|SocialNav (Social-HM3D/Social-MP3D)|2024 / ICRA 2025|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2409.13244)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P510|MetaUrban|2024|Sim (compositional urban)|D03|[索引所列来源](https://arxiv.org/abs/2407.08725)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P511|DOZE|2024 / RA-L|Sim|D03|[索引所列来源](https://arxiv.org/abs/2402.19007)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P512|Arena 4.0|2024|Sim (ROS2, Gazebo)|D03|[索引所列来源](https://arxiv.org/abs/2409.12471)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P513|stEVE|2024|Sim (SOFA) + Real (test benches)|D03|[索引所列来源](https://arxiv.org/abs/2410.01956)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P514|AdaVLN|2024|Sim (Isaac Sim, Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/2411.18539)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P515|UnrealZoo|2024 / ICCV 2025|Sim (Unreal Engine/UnrealCV)|D03|[索引所列来源](https://arxiv.org/abs/2412.20977)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P516|DivScene|2024 / EMNLP 2025|Sim (AI2-THOR)|D03|[索引所列来源](https://arxiv.org/abs/2410.02730)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P517|PInNED|2024 / NeurIPS|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2410.18195)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P518|R2R-UNO|2024 / MM|Sim (Matterport3D/R2R)|D03|[索引所列来源](https://arxiv.org/abs/2407.21452)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P519|SG3D|2024|Sim (3D scans)|D03|[索引所列来源](https://arxiv.org/abs/2408.04034)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P520|V-IRL|2024 / ECCV|Sim (Street View-based)|D03|[索引所列来源](https://arxiv.org/abs/2402.03310)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P521|VL-LN (Interactive Instance ObjectNav)|2025|Sim|D03|[索引所列来源](https://arxiv.org/abs/2512.22342)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P522|VLNVerse|2025|Sim (Isaac Sim)|D03|[索引所列来源](https://arxiv.org/abs/2512.19021)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P523|NavTrust|2025–26|Sim|D03|[索引所列来源](https://arxiv.org/abs/2603.19229)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P524|HA-VLN|2025|Sim|D03|[索引所列来源](https://arxiv.org/abs/2503.14229)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P525|CitySeeker|2025|QA / Sim|D03|[索引所列来源](https://arxiv.org/abs/2512.16755)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P526|VLN-PE|2025 / ICCV|Sim (Isaac Sim)|D03|[索引所列来源](https://arxiv.org/abs/2507.13019)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P527|Follow-Bench|2025|Sim|D03|[索引所列来源](https://arxiv.org/abs/2509.10796)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P528|Arena 5.0|2025 / RSS|Sim (Isaac Gym + ROS 2)|D03|[索引所列来源](https://arxiv.org/abs/2610.11220)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P529|OpenBench|2025|Sim + Real|D03|[索引所列来源](https://arxiv.org/abs/2502.09238)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P530|Verti-Bench|2025|Sim (multi-physics)|D03|[索引所列来源](https://arxiv.org/abs/2502.11426)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P531|URBAN-BENCH|2025 / CVPR|Sim (URBAN-SIM)|D03|[索引所列来源](https://arxiv.org/abs/2505.00690)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P532|Bench-NPIN|2025|Sim|D03|[索引所列来源](https://arxiv.org/abs/2505.12084)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P533|SD-OVON|2025|Sim (Habitat)|D03|[索引所列来源](https://arxiv.org/abs/2505.18881)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P534|NavBench|2025|Sim + QA|D03|[索引所列来源](https://arxiv.org/abs/2506.01031)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P535|OctoNav-Bench|2025|Sim (continuous environments)|D03|[索引所列来源](https://arxiv.org/abs/2506.09839)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P536|Verti-Arena|2025 / SSRR|Real (indoor testbed)|D03|[索引所列来源](https://arxiv.org/abs/2508.08226)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P537|SocialNav-SUB|2025 / CoRL|QA (robot navigation VQA)|D03|[索引所列来源](https://arxiv.org/abs/2509.08757)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P538|NavSpace|2025 / ICRA 2026|Sim (VLN)|D03|[索引所列来源](https://arxiv.org/abs/2510.08173)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P539|FreeAskWorld|2025|Sim|D03|[索引所列来源](https://arxiv.org/abs/2511.13524)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P540|TP-MDDN|2025 / NeurIPS|Sim|D03|[索引所列来源](https://arxiv.org/abs/2511.17225)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P541|IndustryNav|2025|Sim|D03|[索引所列来源](https://arxiv.org/abs/2511.17384)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P542|CostNav|2025|Sim (Isaac Sim) + Real|D03|[索引所列来源](https://arxiv.org/abs/2511.20216)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P543|SimWorld-Robotics|2025 / NeurIPS|Sim (Unreal Engine 5)|D03|[索引所列来源](https://arxiv.org/abs/2512.10046)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P544|BeDAViN|2025 / AAAI|Sim (audio-visual nav)|D03|[索引所列来源](https://doi.org/10.1609/aaai.v39i14.33608)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P545|CILB|2025 / Robotic Intelligence and Automation|Real (offline, multimodal nav)|D03|[索引所列来源](https://doi.org/10.1108/ria-03-2025-0110)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P546|NavBench-GS|2025|Sim (3D Gaussian Splatting)|D03|[索引所列来源](https://arxiv.org/abs/2507.22028)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P547|A2A|2025|Sim (continuous agricultural scenes)|D03|[索引所列来源](https://arxiv.org/abs/2508.07406)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P548|MatterDoor|2025|Sim (Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/2510.11014)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P549|LISN-Bench|2025|Sim (Arena-Rosnav)|D03|[索引所列来源](https://arxiv.org/abs/2512.09920)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P550|MUSON|2025|QA (egocentric navigation)|D03|[索引所列来源](https://arxiv.org/abs/2512.22867)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P551|VLN-MME|2025|Sim (VLN)|D03|[索引所列来源](https://arxiv.org/abs/2512.24851)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P552|Earth Rover Challenge|2025 / IEEE Robotics & Automation Magazine|Real (remote outdoor rovers)|D03|[索引所列来源](https://doi.org/10.1109/mra.2025.3565211)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P553|RoboRAN|2025 / TMLR|Sim (Isaac Lab) + Real|D03|[索引所列来源](https://arxiv.org/abs/2505.14526)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P554|UrbanVerse|2025 / ICLR 2026|Sim (Isaac Sim) + Real|D03|[索引所列来源](https://arxiv.org/abs/2510.15018)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P555|CityNav (MLLM street navigation)|2025 / EACL 2026|Real imagery (city streets)|D03|[索引所列来源](https://arxiv.org/abs/2512.15933)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P556|ToolNavigator|2025 / CASE|Sim (Isaac Sim + Blender)|D03|[索引所列来源](https://doi.org/10.1109/case58245.2025.11163988)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P557|Arena-Bench 2.0|2025 / IROS|Sim (Arena-Rosnav, ROS2)|D03|[索引所列来源](https://doi.org/10.1109/iros60139.2025.11246895)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P558|DP-Habitat|2025 / ICRA|Sim (Habitat)|D03|[索引所列来源](https://doi.org/10.1109/icra55743.2025.11128036)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P559|NaviTrace|2026 / ICRA|QA (image)|D03|[索引所列来源](https://arxiv.org/abs/2510.26909)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P560|OceanGym|2026 / EMNLP|Sim (underwater)|D03|[索引所列来源](https://arxiv.org/abs/2509.26536)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P946|Room-to-Room (R2R)|2018 / CVPR|Sim (Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/1711.07280)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P947|Habitat (PointNav/ObjectNav)|2019 / ICCV|Sim|D03|[索引所列来源](https://arxiv.org/abs/1904.01201)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P948|NavVerse|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2607.19695)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P949|OmniNavBench|2026 / RSS|Sim|D03|[索引所列来源](https://arxiv.org/abs/2605.09441)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P950|GN-Bench (GN0)|2026|Sim (3DGS)|D03|[索引所列来源](https://arxiv.org/abs/2606.03682)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P951|CoT-VLNBench|2026 / AAAI|Real (Go2)|D03|[索引所列来源](https://ojs.aaai.org/index.php/AAAI/article/view/40980)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P952|Follow-Bench 2.0|2026 / NeurIPS|Sim (Unreal)|D03|[索引所列来源](https://arxiv.org/abs/2611.32579)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P953|RescueBench|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2606.01848)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P954|POINav-Bench|2026|Sim (3DGS)|D03|[索引所列来源](https://arxiv.org/abs/2605.28237)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P955|I2O2I-Nav|2026|Sim (3DGS + physics)|D03|[索引所列来源](https://arxiv.org/abs/2610.18307)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P956|VLAN|2026 / NeurIPS|— (offline accessible-nav trajectories)|D03|[索引所列来源](https://arxiv.org/abs/2611.18346)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P957|LangMap|2026 / NeurIPS|Real (scans)|D03|[索引所列来源](https://arxiv.org/abs/2602.02220)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P958|SidewalkBench|2026|Sim (Isaac Sim)|D03|[索引所列来源](https://arxiv.org/abs/2606.16953)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P959|360CityArena|2026 / ECCV|Real (360° video)|D03|[索引所列来源](https://arxiv.org/abs/2608.08814)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P960|HumanoidVLN|2026|Sim (3DGS + physics)|D03|[索引所列来源](https://arxiv.org/abs/2608.12860)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P961|NavArena|2026|Sim (3DGS)|D03|[索引所列来源](https://arxiv.org/abs/2609.04602)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P962|OVMAN|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2609.06424)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P963|EvoNav-Bench|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2609.08292)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P964|DPed-VLN|2026|Sim (Habitat 3.0)|D03|[索引所列来源](https://arxiv.org/abs/2609.21504)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P965|VCN-Bench|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2609.34687)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P966|MAVLN|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2609.35965)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P967|LiSoNav-Eval|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2610.10125)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P968|MultINav-Bench|2026|Sim (MolmoSpaces)|D03|[索引所列来源](https://arxiv.org/abs/2610.17089)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P969|RESONATE|2026|Real|D03|[索引所列来源](https://arxiv.org/abs/2611.02937)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P970|VLN-NF|2026 / ACL|Sim (VLN, Matterport3D)|D03|[索引所列来源](https://arxiv.org/abs/2604.10533)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P971|VEGA-Bench|2026|Real (offline, video-derived geometry)|D03|[索引所列来源](https://arxiv.org/abs/2606.18426)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P972|RoboSense Challenge|2026|Sim + Real (challenge tracks)|D03|[索引所列来源](https://arxiv.org/abs/2601.05014)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P973|ROS2 Greenhouse Benchmark|2026|Sim (ROS2/Gazebo)|D03|[索引所列来源](https://arxiv.org/abs/2602.15162)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P974|CapNav|2026|QA (indoor navigation)|D03|[索引所列来源](https://arxiv.org/abs/2602.18424)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P975|RVN-Bench|2026|Sim (Habitat, HM3D)|D03|[索引所列来源](https://arxiv.org/abs/2603.03953)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P976|Video2Mental|2026|Sim (egocentric video + simulator verification)|D03|[索引所列来源](https://arxiv.org/abs/2603.21577)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P977|LCVN|2026 / NeurIPS|— (offline nav trajectories + instructions)|D03|[索引所列来源](https://arxiv.org/abs/2603.26741)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P978|QAsk-Nav|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2604.00265)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P979|SleepWalk|2026|QA (trajectory prediction, generated 3D scenes)|D03|[索引所列来源](https://arxiv.org/abs/2605.10376)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P980|IntentionNav|2026|Sim (Isaac Sim)|D03|[索引所列来源](https://arxiv.org/abs/2605.23187)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P981|MineXplore|2026 / ICRA 2026 Workshop|Sim (MuJoCo)|D03|[索引所列来源](https://arxiv.org/abs/2606.04569)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P982|NavIsaacLab|2026|Sim (Isaac Lab)|D03|[索引所列来源](https://arxiv.org/abs/2606.26265)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P983|LH-AVLN|2026|Sim (indoor 3D, binaural audio)|D03|[索引所列来源](https://arxiv.org/abs/2607.03920)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P984|UESF-Bench|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2607.13621)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P985|HSSD-rare|2026 / IROS|Sim (Habitat, HSSD)|D03|[索引所列来源](https://arxiv.org/abs/2607.25106)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P986|SONG-Bench|2026|Sim (3DGS)|D03|[索引所列来源](https://arxiv.org/abs/2607.25219)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P987|CondVLN|2026|Sim (AI2-THOR, MP3D, Gibson, ReplicaCAD)|D03|[索引所列来源](https://arxiv.org/abs/2608.17318)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P988|4DSynth-Nav|2026|Sim (procedural 4D scenes)|D03|[索引所列来源](https://arxiv.org/abs/2608.26947)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P989|EgoPathBench|2026|QA (egocentric waypoints)|D03|[索引所列来源](https://arxiv.org/abs/2609.16610)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P990|Map2Route|2026|Sim (semantic maps)|D03|[索引所列来源](https://arxiv.org/abs/2609.17910)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P991|OmniEchoBench|2026|QA + navigation (real FOA audio-visual)|D03|[索引所列来源](https://arxiv.org/abs/2609.23407)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P992|Mine Odyssey|2026|Sim (Minecraft)|D03|[索引所列来源](https://arxiv.org/abs/2610.11328)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P993|HM3D-M3|2026|Sim (Habitat HM3D) + Real (demo)|D03|[索引所列来源](https://arxiv.org/abs/2610.20121)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P994|ForagerSim|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2610.26395)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P995|OdorSpaces|2026 / CoRL|Sim (Habitat-Sim + FDS)|D03|[索引所列来源](https://arxiv.org/abs/2611.05738)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P996|SPARC|2026 / IEEE SSRR|Real + Sim (RoboCup Rescue)|D03|[索引所列来源](https://arxiv.org/abs/2611.15443)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P997|DisasterSim|2026 / Zenodo (CERN European Organization for Nuclear Research)|Sim (Gazebo, ROS 2)|D03|[索引所列来源](https://doi.org/10.5281/zenodo.20196432)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P998|ROSNavBench|2026 / Robotics|Sim + Real (ROS 2)|D03|[索引所列来源](https://doi.org/10.3390/robotics15100186)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P999|VICONav|2026 / Optical Memory and Neural Networks|Sim (Isaac Lab)|D03|[索引所列来源](https://doi.org/10.3103/s1060992x26603738)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1000|PEDS|2026 / RA-L|Sim (Arena-Rosnav)|D03|[索引所列来源](https://doi.org/10.1109/lra.2026.3753872)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1001|DynBench (FLUX)|2026|Sim (crowd simulation)|D03|[索引所列来源](https://arxiv.org/abs/2603.12806)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1002|Rule-VLN|2026|Sim (urban street graph)|D03|[索引所列来源](https://arxiv.org/abs/2604.16993)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1003|A2A-MI|2026|Real (scenes, A2A-based VLN)|D03|[索引所列来源](https://arxiv.org/abs/2606.02519)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1004|HM3D-MFMON|2026|Sim (Habitat, HM3D)|D03|[索引所列来源](https://arxiv.org/abs/2608.07079)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1005|Time-Aware Assistive Navigation|2026 / ICRA|Sim + Real (egocentric outdoor)|D03|[索引所列来源](https://arxiv.org/abs/2609.05596)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1006|RiverVLN|2026|Sim (Unity-ROS) + Real (USV)|D03|[索引所列来源](https://arxiv.org/abs/2609.23423)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1007|Humanoid VLN-Locomotion Benchmark|2026|Sim + Real (Unitree G1 locomotion)|D03|[索引所列来源](https://arxiv.org/abs/2610.07396)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1008|Habitat Sionna RT|2026|Sim (Habitat + Sionna RT)|D03|[索引所列来源](https://arxiv.org/abs/2610.08105)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1009|SiGNgapore|2026|Real (multimodal recordings)|D03|[索引所列来源](https://arxiv.org/abs/2610.09488)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1010|PASS-VLN|2026|Sim + Real (deployment)|D03|[索引所列来源](https://arxiv.org/abs/2610.22812)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1011|RowNavBench|2026|Sim (Isaac Sim)|D03|[索引所列来源](https://arxiv.org/abs/2611.21035)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1012|EvoWorld-Bench|2026|Sim (+ real-robot validation)|D03|[索引所列来源](https://arxiv.org/abs/2609.39166)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1013|TVRBench|2026|Sim (indoor 3D scenes)|D03|[索引所列来源](https://arxiv.org/abs/2606.01247)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1014|BioVLN|2026|Sim|D03|[索引所列来源](https://arxiv.org/abs/2607.26914)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1015|DaViNCi|2026|Sim (outdoor continuous VLN)|D03|[索引所列来源](https://arxiv.org/abs/2608.11901)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1016|PopNavShift|2026|Sim (social navigation)|D03|[索引所列来源](https://arxiv.org/abs/2609.21838)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1017|NavBind|2026|Sim (R2R-CE/RxR-CE offline diagnostic)|D03|[索引所列来源](https://arxiv.org/abs/2610.29203)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1018|ARCGym|2026|Sim (RL gym, deformable colons)|D03|[索引所列来源](https://arxiv.org/abs/2609.22803)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1019|DynaNav|2026 / ICML|Sim (photo-realistic)|D03|[索引所列来源](https://arxiv.org/abs/2602.02459)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1020|DarkNav-Bench|2026|Sim (audio-depth navigation)|D03|[索引所列来源](https://arxiv.org/abs/2610.15956)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1021|SignNav|2026|Sim (LSI-Dataset) + Real (deployment)|D03|[索引所列来源](https://arxiv.org/abs/2603.16166)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1022|Habitat-GS|2026 / ECCV|Sim (Habitat-Sim + 3DGS)|D03|[索引所列来源](https://arxiv.org/abs/2604.12626)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1023|SocRATES|2026 / IEEE RA-L|Sim (LLM-generated scenarios)|D03|[索引所列来源](https://doi.org/10.1109/lra.2026.3737041)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1024|SMEEF|2026 / AIRC|Real (protocol)|D03|[索引所列来源](https://doi.org/10.1109/airc69745.2026.11631325)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1025|EED|2026 / RA-L|Sim (exploration + description)|D03|[索引所列来源](https://doi.org/10.1109/lra.2026.3662652)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1026|FireVLN-Bench|2026|Sim (continuous VLN + robot execution)|D03|[索引所列来源](https://arxiv.org/abs/2610.15595)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1027|FAROS-Bench|2026|Sim (lifelong ObjectNav)|D03|[索引所列来源](https://arxiv.org/abs/2611.10547)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1028|OccEVT-Bench|2026|Sim (closed-loop EVT)|D03|[索引所列来源](https://arxiv.org/abs/2610.21999)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1029|Marine Race Arena|2026 / Zenodo (CERN European Organization for Nuclear Research)|Sim (HoloOcean)|D03|[索引所列来源](https://doi.org/10.5281/zenodo.22757859)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1030|AQUAACT|2026|Sim + Real (data)|D03|[索引所列来源](https://arxiv.org/abs/2610.25534)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1031|LandMarkVLN|2026|Audit (VLN)|D03|[索引所列来源](https://arxiv.org/abs/2611.36423)|具身评测索引发现|待原始来源核查／未筛选|MXI:11-navigation|
|P1344|ProcTHOR|2022预印本|环境|D03,D01|[检索链接](https://arxiv.org/abs/2206.06994)|关键词检索发现|待核／未筛选|综述索引|

## D04 任务规划（251）

|ID|研究|年份/发表状态|类型|方向标签|来源|调研用途|状态|候选来源|
|---|---|---|---|---|---|---|---|---|
|P001|Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making|2024 NeurIPS；模块化评测|Benchmark|D04,D01|[论文](https://arxiv.org/abs/2410.07166) · [官方文档](https://embodied-agent-eval.readthedocs.io/en/latest/overview.html) · [代码](https://github.com/embodied-agent-interface/embodied-agent-interface)|目标解释、子目标、动作、状态转换|初步分析|—|
|P018|ALFRED|2020 CVPR|Benchmark|D04,D05|[原始来源](https://askforalfred.com/)|长程具身任务|初步分析|—|
|P020|BEHAVIOR-1K|2023 CoRL 论文集|Benchmark/仿真|D04,D05|[原始来源](https://proceedings.mlr.press/v205/li23a.html)|状态目标与物理仿真|初步分析|—|
|P033|SciHorizon-eLab|2026 预印本|方法/Benchmark|D04,D06|[论文](https://arxiv.org/abs/2609.30971) · [项目](https://github.com/SciHorizon-elab/SciHorizon-elab)|实验室规程编译、仿真认证及人机作业|初步分析|—|
|P062|Constrained natural language action planning for resilient embodied systems|2026|方法及实验|D04,D05|[原始/项目来源](https://www.nature.com/articles/s44387-026-00117-y)|约束规划、符号规划与真实任务验证|来源初筛|—|
|P066|EgoPlan-Bench: Benchmarking Multimodal Large Language Models for Human-Level Planning|2026期刊；早期预印本|Benchmark|D04,D07|[原始/项目来源](https://chenyi99.github.io/ego_plan/)|根据目标、历史进度和当前视角预测下一行动|来源初筛|—|
|P067|EgoPlan-Bench2: A Benchmark for Multimodal Large Language Model Planning in Real-World Scenarios|2026期刊；2024预印本|Benchmark|D04,D07|[原始/项目来源](https://link.springer.com/article/10.1007/s11263-026-02826-y)|真实视频规划；与 v1 同系列，独立数据版本|来源初筛|—|
|P069|LoTa-Bench: Benchmarking Language-oriented Task Planners for Embodied Agents|2024 ICLR|Benchmark|D04|[原始/项目来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/e91fb65c6324a984ea9ef39a5b84af04-Abstract-Conference.html)|家务规划自动评价|来源初筛|—|
|P070|Long-Horizon Planning for Multi-Agent Robots in Partially Observable Environments (MAP-THOR)|2024 NeurIPS|Benchmark/方法|D04,D06|[原始/项目来源](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7d6e85e88495104442af94c98e899659-Abstract-Conference.html)|部分可观测、多主体、不同复杂度家务|来源初筛|—|
|P074|MuEP: A Multimodal Benchmark for Embodied Planning with Foundation Models|2024 IJCAI|Benchmark|D04|[原始/项目来源](https://ijcai.org/proceedings/2024/15)|多模态具身规划与控制语言生成|来源初筛|—|
|P110|Mini-BEHAVIOR: A Procedurally Generated Benchmark for Long-horizon Decision-Making in Embodied AI|2023预印本|Benchmark|D04,D01|[来源](https://arxiv.org/abs/2310.01824)|程序化长程任务|来源初筛|C001|
|P111|ManiTaskGen|2025预印本|任务生成/Benchmark|D04,D01|[来源](https://manitaskgen.github.io/)|场景条件化的可行操作任务生成|来源初筛|C002|
|P112|VLABench|年份待核对|Benchmark|D04,D05|[来源](https://vlabench.github.io/)|隐含意图、多步规划、操作策略|来源初筛|C003|
|P113|ActPlan-1K|2024 EMNLP|Benchmark|D04|[来源](https://aclanthology.org/2024.emnlp-main.833/)|家庭活动视觉规程规划|来源初筛|C004|
|P116|CALVIN|2022 RA-L|Benchmark|D04,D05|[来源](https://ieeexplore.ieee.org/document/9788026)|长程语言条件操作|来源初筛|C007|
|P117|Mind and Motion Aligned: A Joint Evaluation IsaacSim Benchmark for Task Planning and Low-Level Policies in Mobile Manipulation|2026期刊|Benchmark|D04,D05|[来源](https://link.springer.com/article/10.1134/S1064562425700450)|高层计划和低层策略联合评价|来源初筛|C008|
|P118|The ThreeDWorld Transport Challenge|2021预印本|Benchmark|D04,D05|[来源](https://arxiv.org/abs/2103.14025)|物理约束、任务及运动规划|来源初筛|C009|
|P122|MFE-ETP|2024预印本|Benchmark|D04|[来源](https://arxiv.org/abs/2407.05047)|多模态具身任务规划|来源初筛|C014|
|P123|MPCC|2025预印本|Benchmark|D04|[来源](https://arxiv.org/abs/2507.23382)|复杂多模态约束规划|来源初筛|C015|
|P124|PhyBlock|2025 NeurIPS|Benchmark|D04,D02|[来源](https://phyblock.github.io/)|积木装配、空间和物理推理|来源初筛|C016|
|P126|Visual Room Rearrangement|2021 CVPR|Benchmark|D04,D05|[来源](https://openaccess.thecvf.com/content/CVPR2021/papers/Weihs_Visual_Room_Rearrangement_CVPR_2021_paper.pdf)|初始状态记忆与环境重排|来源初筛|C019|
|P128|ET-Plan-Bench|2025 IROS|Benchmark|D04|[来源](https://github.com/ET-Plan-Bench/ET-Plan-Bench)|时空认知与任务级规划|来源初筛|C021|
|P131|ScienceWorld: Is your Agent Smarter than a 5th Grader?|2022 EMNLP|Benchmark|D04,D05|[来源](https://aclanthology.org/2022.emnlp-main.775/)|交互式文本科学实验|来源初筛|C025|
|P135|RoboCerebra|2025 NeurIPS|Benchmark|D04,D05|[来源](https://arxiv.org/abs/2506.06677)|长程操作及子任务轨迹|来源初筛|C029|
|P199|Task Planning for Visual Room Rearrangement under Partial Observability (RoPOR)|2024 ICLR|方法/Benchmark|D04,D05|[来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/13b28ea4105bf409ab6b8ac8184af812-Abstract-Conference.html)|部分可观测规划及重排指标|来源初筛|新检索|
|P201|CookBench|2025预印本|Benchmark|D04|[来源](https://arxiv.org/abs/2508.03232)|多步骤任务与规划|来源初筛|C017|
|P265|IKEA Furniture Assembly|2019|Sim (MuJoCo)|D04|[索引所列来源](https://arxiv.org/abs/1911.07246)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P266|Physically Embedded Planning Problems|2020|Sim (MuJoCo)|D04|[索引所列来源](https://arxiv.org/abs/2009.05524)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P267|MineRL Competition (2019–2021)|2020 / NeurIPS 2019 Competition|Sim (Minecraft)|D04|[索引所列来源](https://arxiv.org/abs/2003.05012)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P268|Continual World|2021 / NeurIPS|Sim (MuJoCo, Meta-World)|D04|[索引所列来源](https://arxiv.org/abs/2105.10919)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P269|MultiRavens|2021|Sim (PyBullet)|D04|[索引所列来源](https://arxiv.org/abs/2109.07578)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P270|PyBullet Multi-Goal Manipulation|2021|Sim (PyBullet)|D04|[索引所列来源](https://arxiv.org/abs/2105.05985)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P271|MineRL BASALT|2021|Sim (Minecraft)|D04|[索引所列来源](https://arxiv.org/abs/2107.01969)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P272|IR2R|2022 / CVPR 2023|Sim (Matterport3D, discrete and continuous)|D04|[索引所列来源](https://arxiv.org/abs/2210.03087)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P273|Long-HOT|2022|Sim (Habitat)|D04|[索引所列来源](https://arxiv.org/abs/2210.15908)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P274|Memory Maze|2022 / ICLR|Sim (MuJoCo 3D mazes)|D04|[索引所列来源](https://arxiv.org/abs/2210.13383)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P275|LoHoRavens|2023|Sim|D04|[索引所列来源](https://arxiv.org/abs/2310.12020)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P276|BEDD|2023 / NeurIPS|Sim (Minecraft)|D04|[索引所列来源](https://doi.org/10.52202/075280-1423)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P277|RoboCAS|2024|Sim (ManiSkill2)|D04|[索引所列来源](https://arxiv.org/abs/2407.06951)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P278|MG-VLN|2024 / IROS|Sim (REVERIE/Matterport3D)|D04|[索引所列来源](https://doi.org/10.1109/iros58592.2024.10801689)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P279|MIKASA / MIKASA-Robo|2025|Sim (ManiSkill3)|D04|[索引所列来源](https://arxiv.org/abs/2502.10550)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P280|MoMani (EchoVLA)|2025|Sim|D04|[索引所列来源](https://arxiv.org/abs/2511.18112)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P281|FindingDory|2025|Sim (Habitat)|D04|[索引所列来源](https://arxiv.org/abs/2506.15635)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P282|CycleManip|2025 / CVPR 2026|Sim + Real|D04|[索引所列来源](https://arxiv.org/abs/2512.01022)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P283|L-CALVIN|2025 / CoRL|Sim (CALVIN)|D04|[索引所列来源](https://arxiv.org/abs/2508.19958)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P284|BOSS|2025|Sim (LIBERO-based)|D04|[索引所列来源](https://arxiv.org/abs/2502.15679)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P285|HiMan-Bench|2025|Sim|D04|[索引所列来源](https://arxiv.org/abs/2510.13149)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P286|STARBench|2025|Sim + Real (Tiago)|D04|[索引所列来源](https://arxiv.org/abs/2511.14004)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P287|DeliveryBench|2025|Sim (procedural 3D cities)|D04|[索引所列来源](https://arxiv.org/abs/2512.19234)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P288|MemoryBench|2025|Sim (RLBench-based)|D04|[索引所列来源](https://arxiv.org/abs/2501.18564)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P289|DeCoBench|2025 / RA-L 2026|Sim (RLBench-based) + Real|D04|[索引所列来源](https://arxiv.org/abs/2505.00527)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P290|LIBERO-Mem|2025 / AAAI 2026|Sim (LIBERO)|D04|[索引所列来源](https://arxiv.org/abs/2511.11478)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P291|SEER-Bench|2025 / NeurIPS 2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2512.02458)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P292|3DMem-Bench|2025|Sim (multi-room 3D environments)|D04|[索引所列来源](https://arxiv.org/abs/2505.22657)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P293|LongVILBench|2025|QA (video demos → plan/code)|D04|[索引所列来源](https://arxiv.org/abs/2509.05368)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P294|∞-THOR|2025|Sim (AI2-THOR)|D04|[索引所列来源](https://arxiv.org/abs/2505.16928)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P295|LA-EQA|2025|Sim + Real (industrial sites)|D04|[索引所列来源](https://arxiv.org/abs/2507.12846)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P296|MEMENTO|2025|Sim (rearrangement)|D04|[索引所列来源](https://arxiv.org/abs/2505.16348)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P637|TAMP Benchmarks|2018 / RA-L|Framework (TAMP problem specs)|D04|[索引所列来源](https://doi.org/10.1109/lra.2018.2856701)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P638|Robot Construction Benchmarks|2018 / Sabanci University|Sim (TAMP problems)|D04|[索引所列来源](https://openalex.org/works/W2946391188)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P639|VRKitchen|2019|Sim (VR, Unreal)|D04|[索引所列来源](https://arxiv.org/abs/1903.05757)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P640|Animal-AI|2019|Sim (Unity 3D arena)|D04|[索引所列来源](https://arxiv.org/abs/1909.07483)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P641|ALFWorld|2020 / ICLR'21|Text + Sim|D04|[索引所列来源](https://arxiv.org/abs/2010.03768)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P642|Megaverse|2021 / ICML|Sim (Megaverse)|D04|[索引所列来源](https://arxiv.org/abs/2107.08170)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P643|DialFRED|2022 / RA-L|Sim (AI2-THOR/ALFRED)|D04|[索引所列来源](https://arxiv.org/abs/2202.13330)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P644|TASKOGRAPHY|2022 / CoRL 2021|Sim (3D scene graphs, PDDL)|D04|[索引所列来源](https://arxiv.org/abs/2207.05006)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P645|Avalon|2022 / NeurIPS 2022 Datasets and Benchmarks|Sim (procedural 3D worlds)|D04|[索引所列来源](https://arxiv.org/abs/2210.13417)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P646|VECA|2022 / AAAI|Sim (Unity)|D04|[索引所列来源](https://doi.org/10.1609/aaai.v36i1.19877)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P647|G-PlanET|2022 / AAAI 2023|QA (table-grounded planning)|D04|[索引所列来源](https://arxiv.org/abs/2209.00465)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P648|MineDojo|2022 / NeurIPS|Sim (Minecraft)|D04|[索引所列来源](https://arxiv.org/abs/2206.08853)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P649|Alexa Arena|2023|Sim (Unity)|D04|[索引所列来源](https://arxiv.org/abs/2303.01586)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P650|Alexa Prize SimBot Challenge|2023|Sim (Alexa Arena)|D04|[索引所列来源](https://arxiv.org/abs/2308.05221)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P651|PCA-EVAL|2023 / FMDM@NeurIPS|QA (multimodal decision)|D04|[索引所列来源](https://arxiv.org/abs/2310.02071)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P652|OctoVerse|2023|Sim (OmniGibson, GTA, Minecraft)|D04|[索引所列来源](https://arxiv.org/abs/2310.08588)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P653|RoboEval (2023)|2023 / RA-L|Sim (program traces + temporal logic)|D04|[索引所列来源](https://arxiv.org/abs/2311.11183)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P654|Language-World|2023|Sim (Meta-World)|D04|[索引所列来源](https://arxiv.org/abs/2310.17019)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P655|Autonomous Helping Challenge|2023|Real (crowd-sourced dataset)|D04|[索引所列来源](https://arxiv.org/abs/2311.02602)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P656|MessySurfaces|2023 / ICRA 2024|QA (real images) + Real|D04|[索引所列来源](https://arxiv.org/abs/2306.08651)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P657|OGATE|2023 / Robotics and Autonomous Systems|Framework (controller assessment)|D04|[索引所列来源](https://doi.org/10.1016/j.robot.2022.104325)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P658|LoTa-Bench|2024 / ICLR|Sim|D04|[索引所列来源](https://arxiv.org/abs/2402.08178)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P659|AHA|2024|QA|D04|[索引所列来源](https://arxiv.org/abs/2410.00371)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P660|HAZARD|2024 / ICLR|Sim|D04|[索引所列来源](https://arxiv.org/abs/2401.12975)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P661|ET-Plan-Bench|2024|Sim|D04|[索引所列来源](https://arxiv.org/abs/2410.14682)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P662|EgoPlan-Bench2|2024|QA (egocentric video)|D04|[索引所列来源](https://arxiv.org/abs/2412.04447)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P663|ActPlan-1K|2024 / EMNLP|QA (iGibson2 images)|D04|[索引所列来源](https://arxiv.org/abs/2410.03907)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P664|PCA-Bench|2024|QA (image decision-making)|D04|[索引所列来源](https://arxiv.org/abs/2402.15527)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P665|ReALFRED|2024 / ECCV|Sim (3D-captured scenes)|D04|[索引所列来源](https://arxiv.org/abs/2407.18550)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P666|TaBSA|2024|Sim (ROS)|D04|[索引所列来源](https://arxiv.org/abs/2408.16844)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P667|Can-Do|2024|QA (image + instruction)|D04|[索引所列来源](https://arxiv.org/abs/2409.14277)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P668|EmbodiedCity|2024|Sim (Unreal Engine city)|D04|[索引所列来源](https://arxiv.org/abs/2410.09604)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P669|MuEP|2024 / IJCAI|Sim|D04|[索引所列来源](https://doi.org/10.24963/ijcai.2024/15)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P670|EMIF-Bench|2024 / ICCWAMTIP|Sim (interleaved instructions)|D04|[索引所列来源](https://doi.org/10.1109/iccwamtip64812.2024.10873685)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P671|RoboScript|2024|Sim + Real (Gazebo, ROS)|D04|[索引所列来源](https://arxiv.org/abs/2402.14623)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P672|RoboCoder|2024|Sim|D04|[索引所列来源](https://arxiv.org/abs/2406.03757)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P673|Articulated Animal AI|2024 / NeurIPS 2024 Workshop (OWA)|Sim (Unity)|D04|[索引所列来源](https://arxiv.org/abs/2410.09275)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P674|LLM-AAI|2024|Sim (Animal-AI)|D04|[索引所列来源](https://arxiv.org/abs/2410.23242)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P675|SIF|2024 / ECCV|Sim (Habitat)|D04|[索引所列来源](https://arxiv.org/abs/2407.12061)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P676|ManiTaskGen|2025|Sim|D04|[索引所列来源](https://arxiv.org/abs/2505.20726)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P677|REI-Bench|2025 / ICLR 2026|QA + planning (vague referring expressions)|D04|[索引所列来源](https://arxiv.org/abs/2505.10872)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P678|MM-Escape|2025|Sim (EscapeCraft 3D)|D04|[索引所列来源](https://arxiv.org/abs/2503.10042)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P679|PbP|2025 / EMNLP 2026|Sim (embodied demos, planning)|D04|[索引所列来源](https://arxiv.org/abs/2502.00858)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P680|SHOP-VRB2|2025|Sim (MuJoCo + Blender)|D04|[索引所列来源](https://arxiv.org/abs/2503.02834)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P681|ReasonPlan3D|2025|QA (3D scenes)|D04|[索引所列来源](https://arxiv.org/abs/2503.12974)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P682|ViPlan|2025|Sim (Blocksworld + household)|D04|[索引所列来源](https://arxiv.org/abs/2505.13180)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P683|MineAnyBuild|2025 / NeurIPS 2025 Datasets and Benchmarks|Sim (Minecraft)|D04|[索引所列来源](https://arxiv.org/abs/2505.20148)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P684|PhyBlock|2025|QA + planning (assembly)|D04|[索引所列来源](https://arxiv.org/abs/2506.08708)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P685|CheckManual|2025 / CVPR|Sim|D04|[索引所列来源](https://arxiv.org/abs/2506.09343)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P686|Embodied Web Agents Benchmark|2025|Sim (3D indoor/outdoor + web)|D04|[索引所列来源](https://arxiv.org/abs/2506.15677)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P687|FoMER|2025|QA (multimodal embodied reasoning)|D04|[索引所列来源](https://arxiv.org/abs/2509.15293)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P688|InPlan3D|2025|QA (3D scenes)|D04|[索引所列来源](https://arxiv.org/abs/2509.16721)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P689|Daily Composite Tasks|2025|Sim (home environment)|D04|[索引所列来源](https://arxiv.org/abs/2509.17425)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P690|Butter-Bench|2025|Real|D04|[索引所列来源](https://arxiv.org/abs/2510.21860)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P691|RealAppliance-Bench|2025|Sim (appliance assets)|D04|[索引所列来源](https://arxiv.org/abs/2512.00287)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P692|ProcWorld|2025 / EMNLP|Sim (procedural rooms, text/vision obs)|D04|[索引所列来源](https://doi.org/10.18653/v1/2025.emnlp-main.635)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P693|QuARC|2025|Sim|D04|[索引所列来源](https://arxiv.org/abs/2503.13055)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P694|EmbRACE-3K|2025|Sim (Unreal Engine/UnrealCV-Zoo)|D04|[索引所列来源](https://arxiv.org/abs/2507.10548)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P695|TongSIM|2025|Sim|D04|[索引所列来源](https://arxiv.org/abs/2512.20206)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P696|ADAPT|2025|Sim (household tasks)|D04|[索引所列来源](https://arxiv.org/abs/2504.04040)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P697|SimWorld|2025|Sim (Unreal Engine 5)|D04|[索引所列来源](https://arxiv.org/abs/2512.01078)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P813|RoboMME|2026 / ICML Oral|Sim|D04|[索引所列来源](https://arxiv.org/abs/2603.04639)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P814|ATOM-Bench|2026|Real|D04|[索引所列来源](https://arxiv.org/abs/2606.16826)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P815|Graph-based harness for long-horizon eval ("From Rollout to Reset")|2026|Real|D04|[索引所列来源](https://arxiv.org/abs/2609.19413)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P816|EmbodiedMemory-Bench (EMem-Bench)|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2609.28236)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P817|EMBER-Bench|2026|QA (egocentric video)|D04|[索引所列来源](https://arxiv.org/abs/2610.05013)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P818|MeMoREval|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.12561)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P819|ManiUnit|2026|Sim (BEHAVIOR-1K)|D04|[索引所列来源](https://arxiv.org/abs/2610.12089)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P820|LABIT|2026|Sim/Real|D04|[索引所列来源](https://arxiv.org/abs/2610.16398)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P821|LADDER|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.18053)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P822|AstroMemBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2611.16590)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P823|ReSpaceBench (Lost in the Hallway)|2026|QA (video)|D04|[索引所列来源](https://arxiv.org/abs/2611.21485)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P824|RMBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2603.01229)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P825|RoboMME-Interference|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2606.22338)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P826|RoboGraph (task-state horizons)|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2608.08036)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P827|Behavior-Skill|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2608.30536)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P828|MEMOBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2609.07047)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P829|MotionForge|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2609.25689)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P830|MemTransfer|2026|Sim (warehouse)|D04|[索引所列来源](https://arxiv.org/abs/2609.32313)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P831|HIDE|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2609.38886)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P832|MIKASA-Robo-VLA|2026|Sim (ManiSkill3)|D04|[索引所列来源](https://arxiv.org/abs/2610.00604)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P833|RoboCasa-Mem|2026|Sim (RoboCasa)|D04|[索引所列来源](https://arxiv.org/abs/2611.06475)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P834|LMEE-Bench|2026 / CVPR|Sim|D04|[索引所列来源](https://arxiv.org/abs/2601.10744)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P835|RuleSafe|2026|Sim (articulated)|D04|[索引所列来源](https://arxiv.org/abs/2603.09513)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P836|LongBench|2026|Real|D04|[索引所列来源](https://arxiv.org/abs/2604.16788)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P837|COIN|2026|Sim (robotic manipulation)|D04|[索引所列来源](https://arxiv.org/abs/2604.16886)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P838|SpaMEM|2026|QA (simulated house interaction sequences)|D04|[索引所列来源](https://arxiv.org/abs/2604.22409)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P839|RoboMemArena|2026|Sim + Real|D04|[索引所列来源](https://arxiv.org/abs/2605.10921)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P840|DunphyBench|2026|Sim (embodied housing environments)|D04|[索引所列来源](https://arxiv.org/abs/2608.01456)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P841|EmbodiedSWE-Bench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2609.27308)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P842|EmbodiedCLBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.13021)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P843|MC-EvoBench|2026|Sim (Minecraft)|D04|[索引所列来源](https://arxiv.org/abs/2610.13829)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P844|RoboCombine|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.15425)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P845|IMEP / ChainBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.23372)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P846|DialogMem|2026|Sim (real-scan 3D scenes)|D04|[索引所列来源](https://arxiv.org/abs/2610.24767)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P847|PIFR|2026|Sim (VLN)|D04|[索引所列来源](https://arxiv.org/abs/2610.35576)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P848|ReSTEP|2026|Real (offline robot video)|D04|[索引所列来源](https://arxiv.org/abs/2610.39125)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P849|24/7-Bench|2026|Sim (Newton/HOLIDAY-SIM)|D04|[索引所列来源](https://arxiv.org/abs/2611.11789)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P850|HospitalBench|2026|Sim (Isaac Sim)|D04|[索引所列来源](https://arxiv.org/abs/2611.19274)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P851|Mind2Act World|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2611.26444)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P852|AstronautBench|2026|Sim (Outer Wilds game)|D04|[索引所列来源](https://arxiv.org/abs/2611.26910)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P853|Mem-X|2026|Sim (VLN)|D04|[索引所列来源](https://arxiv.org/abs/2611.27166)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P854|CRoSS|2026 / IJCNN|Sim (Gazebo)|D04|[索引所列来源](https://doi.org/10.1109/ijcnn69854.2026.11729562)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P855|WB-E|2026 / Zenodo (CERN European Organization for Nuclear Research)|Sim (RLBench)|D04|[索引所列来源](https://doi.org/10.5281/zenodo.19988001)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P856|RoboVoLo|2026|Sim (high-fidelity)|D04|[索引所列来源](https://arxiv.org/abs/2606.07723)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P857|ReMemBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2606.16178)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P858|CMA|2026|Sim (Mem-0) + Real (dual-arm)|D04|[索引所列来源](https://arxiv.org/abs/2609.27247)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P859|StageBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.28431)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P860|LOOM|2026|QA (video progress)|D04|[索引所列来源](https://arxiv.org/abs/2610.32776)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P861|VMBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2611.26745)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P862|eMEM-Bench|2026|QA (ProcTHOR memory probes)|D04|[索引所列来源](https://arxiv.org/abs/2606.03374)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P863|LIBERO-Long++ (LiLo-VLA)|2026|Sim (LIBERO)|D04|[索引所列来源](https://arxiv.org/abs/2602.21531)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P864|RoboChemGym|2026|Sim (generative simulation)|D04|[索引所列来源](https://arxiv.org/abs/2610.02708)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P865|MANSION|2026|Sim (generated multi-floor buildings)|D04|[索引所列来源](https://arxiv.org/abs/2603.11554)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P866|ContextProgress-Bench|2026|QA (manipulation video progress)|D04|[索引所列来源](https://arxiv.org/abs/2609.36684)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P867|RoboMite|2026|Sim (MuJoCo, RoboCasa365 assets)|D04|[索引所列来源](https://arxiv.org/abs/2611.37041)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P868|RoboLiveMem|2026|Sim (BEHAVIOR-1K, ManiSkill)|D04|[索引所列来源](https://arxiv.org/abs/2611.30047)|具身评测索引发现|待原始来源核查／未筛选|MXI:03-long-horizon-memory|
|P1112|EmbodiedBench|2025 / ICML|Sim|D04|[索引所列来源](https://arxiv.org/abs/2502.09560)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1113|RobotWorld|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.10409)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1114|NativeEmbodied|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2602.20687)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1115|WorldLines|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2606.18847)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1116|RLE-Bench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2609.34210)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1117|RoboQuest|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.10388)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1118|EmbodiedSkillBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.16238)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1119|SCOPER-bench|2026|Sim (BEHAVIOR, ProcTHOR)|D04|[索引所列来源](https://arxiv.org/abs/2610.17657)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1120|MAGMA-Bench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.13534)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1121|RobotAgentBench|2026|Sim (real-to-sim)|D04|[索引所列来源](https://arxiv.org/abs/2610.34649)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1122|EmbodiedLab|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.35385)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1123|VagueBench|2026|Sim (AI2-THOR)|D04|[索引所列来源](https://arxiv.org/abs/2611.03765)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1124|E2W-Bench (Embodied RAG++)|2026|QA (scene graph + manuals)|D04|[索引所列来源](https://arxiv.org/abs/2611.07517)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1125|RoboARCade|2026|Sim (MuJoCo)|D04|[索引所列来源](https://arxiv.org/abs/2611.08209)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1126|Embodied First Exam|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2611.12177)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1127|CaP-X (CaP-Bench)|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2603.22435)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1128|VABAR|2026|Sim (Newton)|D04|[索引所列来源](https://arxiv.org/abs/2611.06881)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1129|Causal-Plan-Bench|2026|QA|D04|[索引所列来源](https://arxiv.org/abs/2606.01810)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1130|NormAct|2026|Sim (TongSim)|D04|[索引所列来源](https://arxiv.org/abs/2606.27826)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1131|TALK-Dem|2026|QA (text, dementia speech)|D04|[索引所列来源](https://arxiv.org/abs/2609.38371)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1132|From Vision to Harvest|2026|QA (real orchards)|D04|[索引所列来源](https://arxiv.org/abs/2609.13606)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1133|Words to World|2026|Real|D04|[索引所列来源](https://arxiv.org/abs/2610.15228)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1134|Persian VLA instruction-to-plan|2026|QA (real images)|D04|[索引所列来源](https://arxiv.org/abs/2610.15666)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1135|RoboBugBench|2026|Sim (ROS 2)|D04|[索引所列来源](https://arxiv.org/abs/2610.16369)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1136|Plan-Bench|2026|QA|D04|[索引所列来源](https://arxiv.org/abs/2610.18836)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1137|Labference|2026|Sim (lab)|D04|[索引所列来源](https://arxiv.org/abs/2610.35252)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1138|HomeLoop|2026|Sim (Isaac Sim)|D04|[索引所列来源](https://arxiv.org/abs/2611.08914)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1139|MineNPC-Task|2026|Sim (Minecraft)|D04|[索引所列来源](https://arxiv.org/abs/2601.05215)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1140|VirtualEnv|2026|Sim (Unreal Engine 5)|D04|[索引所列来源](https://arxiv.org/abs/2601.07553)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1141|EmboCoach-Bench|2026|Sim (RL/IL tasks)|D04|[索引所列来源](https://arxiv.org/abs/2601.21570)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1142|TEA|2026|Sim (3D household scenes)|D04|[索引所列来源](https://arxiv.org/abs/2602.05249)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1143|CHAIN|2026|Sim (3D physics)|D04|[索引所列来源](https://arxiv.org/abs/2602.21015)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1144|AsgardBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2603.15888)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1145|MirrorBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2604.14785)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1146|DynAfford|2026|Sim (dynamic household environments)|D04|[索引所列来源](https://arxiv.org/abs/2604.14902)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1147|SpecRLBench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2604.24729)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1148|VIGIL|2026|Sim (egocentric RGB)|D04|[索引所列来源](https://arxiv.org/abs/2605.08747)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1149|Mirror Self-Recognition Benchmark|2026|Sim (3D first-person)|D04|[索引所列来源](https://arxiv.org/abs/2605.08816)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1150|PRISM|2026|Sim (photorealistic apartments)|D04|[索引所列来源](https://arxiv.org/abs/2605.11534)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1151|MineExplorer|2026 / EMNLP|Sim (Minecraft)|D04|[索引所列来源](https://arxiv.org/abs/2605.30931)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1152|SpatialWorld|2026|Sim (8 backends)|D04|[索引所列来源](https://arxiv.org/abs/2606.09669)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1153|PhysTool-Bench|2026|QA (image)|D04|[索引所列来源](https://arxiv.org/abs/2606.10803)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1154|EmbodiedWorldBench|2026|Sim (indoor/outdoor scenes)|D04|[索引所列来源](https://arxiv.org/abs/2607.10350)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1155|HumanCLAW-Bench|2026|Sim (physics full-body humanoid)|D04|[索引所列来源](https://arxiv.org/abs/2607.27180)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1156|VGEBench|2026 / EMNLP 2026 Findings|Sim (logic-driven state machine)|D04|[索引所列来源](https://arxiv.org/abs/2609.00845)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1157|CodeActionBench|2026|— (Code-as-Policy, shared robot API)|D04|[索引所列来源](https://arxiv.org/abs/2609.33807)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1158|Video2Skill|2026|QA (video)|D04|[索引所列来源](https://arxiv.org/abs/2609.36691)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1159|LIBERO-Agent|2026|Sim (LIBERO)|D04|[索引所列来源](https://arxiv.org/abs/2609.39507)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1160|Household Planning under Uncertainty|2026|Sim (Habitat)|D04|[索引所列来源](https://arxiv.org/abs/2610.17326)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1161|Gym-Anything RoboWorld|2026|Sim (agent-generated)|D04|[索引所列来源](https://arxiv.org/abs/2610.40565)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1162|Embodied Neuromorphic Agents Benchmark|2026 / Nature Machine Intelligence|Sim|D04|[索引所列来源](https://doi.org/10.1038/s42256-026-01197-w)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1163|EmbodiedPlan-1K|2026|— (navigation-manipulation planning)|D04|[索引所列来源](https://doi.org/10.13140/rg.2.2.12741.20964)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1164|EscapeCraft-4D|2026 / EMNLP|Sim (3D escape room)|D04|[索引所列来源](https://doi.org/10.18653/2026.emnlp-main.2232)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1165|HARPA|2026 / AI Computer Science and Robotics Technology|Sim (industrial robot code)|D04|[索引所列来源](https://doi.org/10.5772/acrt.20250281)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1166|FullHome|2026|Sim (full-scene household planning)|D04|[索引所列来源](https://arxiv.org/abs/2605.18109)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1167|SCOPE|2026 / HRI|Sim (Blender) + Real (PTZ camera)|D04|[索引所列来源](https://arxiv.org/abs/2606.02951)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1168|VA-Bench|2026|Sim (physics manipulation)|D04|[索引所列来源](https://arxiv.org/abs/2609.19554)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1169|SEAR|2026|Sim + Real|D04|[索引所列来源](https://arxiv.org/abs/2610.18792)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1170|ERR-Bench|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2610.27003)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1171|UniETP|2026|Sim (AI2-THOR, VirtualHome, Habitat, BEHAVIOR)|D04|[索引所列来源](https://arxiv.org/abs/2607.18062)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1172|Robotic Chemistry Agency Stress Test|2026|Real (robotic chemistry lab)|D04|[索引所列来源](https://arxiv.org/abs/2607.23045)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1173|AssemblyWorldBench|2026|Sim (interactive 3D assembly)|D04|[索引所列来源](https://arxiv.org/abs/2609.40353)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1174|DualWorldBench|2026|Text + Sim + QA|D04|[索引所列来源](https://arxiv.org/abs/2611.04228)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1175|BTGenBot-2 Benchmark|2026|Sim (Isaac Sim)|D04|[索引所列来源](https://arxiv.org/abs/2602.01870)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1176|GroundedPlanBench|2026|QA (real robot videos)|D04|[索引所列来源](https://arxiv.org/abs/2603.13433)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1177|LIBERO-Constrained|2026|Sim (LIBERO) + Real (tabletop)|D04|[索引所列来源](https://arxiv.org/abs/2607.18580)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1178|TARSphere-Bench|2026|Sim (physics simulator with NPCs)|D04|[索引所列来源](https://arxiv.org/abs/2610.30043)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1179|DeliveryGym|2026|Sim (3D city)|D04|[索引所列来源](https://arxiv.org/abs/2609.19801)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1180|FIS-THOR|2026 / YAC|Sim (AI2-THOR)|D04|[索引所列来源](https://doi.org/10.1109/yac71005.2026.11615417)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1181|WorldAuditBench|2026|Sim (Unreal Engine 5, Three.js)|D04|[索引所列来源](https://arxiv.org/abs/2609.40325)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1182|ReactHuman|2026|Sim (240 Hz physics)|D04|[索引所列来源](https://arxiv.org/abs/2609.10895)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1183|WorldLeague|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2611.30989)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1184|RoboARC|2026|Sim (MuJoCo)|D04|[索引所列来源](https://arxiv.org/abs/2611.33390)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1185|LEAF|2026|Sim (LIBERO scenes)|D04|[索引所列来源](https://arxiv.org/abs/2611.36670)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1186|EmbodiedMonitor|2026|Sim|D04|[索引所列来源](https://arxiv.org/abs/2611.37053)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|
|P1187|EmbodiedExploreGym|2026|Sim (UnrealZoo)|D04|[索引所列来源](https://arxiv.org/abs/2611.36464)|具身评测索引发现|待原始来源核查／未筛选|MXI:13-embodied-reasoning-planning|

## D05 任务执行、工具与安全（142）

|ID|研究|年份/发表状态|类型|方向标签|来源|调研用途|状态|候选来源|
|---|---|---|---|---|---|---|---|---|
|P014|SafeAgentBench|2024 预印本（发表版本待核对）|Benchmark|D05,D04|[原始来源](https://safeagentbench.github.io/)|安全任务规划|初步分析|—|
|P015|ToolSandbox|2024 预印本|Benchmark|D05|[原始来源](https://arxiv.org/abs/2408.04682)|有状态工具交互|初步分析|—|
|P016|τ-bench|2024 预印本|Benchmark|D05,D06|[原始来源](https://arxiv.org/abs/2406.12045)|工具与用户交互|初步分析|—|
|P021|OSWorld|2024 NeurIPS|Benchmark|D05|[原始来源](https://os-world.github.io/)|真实软件操作|初步分析|—|
|P053|Multi-agent framework for schema-guided reasoning and tool-augmented interaction with IFC models|2026|方法及实验|D05,D08|[原始/项目来源](https://www.sciencedirect.com/science/article/pii/S0926580526001299)|IFC 多跳查询、坐标变换、图构建|来源初筛|—|
|P054|Reliable LLM-driven BIM automation through capability-based multi-dimensional evaluation|2026|Benchmark/方法|D05,D08|[原始/项目来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580526001512)|Revit 建模能力、人工脚本对照、纠错|来源初筛|—|
|P055|Error Taxonomy and Failure Analysis of Large Language Models for BIM Scripting|2026|方法及实验|D05,D08|[原始/项目来源](https://doi.org/10.1061/9780784486979.036)|BIM 脚本错误分类；与前项同作者，独立出版但数据重合待查|来源初筛|—|
|P057|API-Bank: A Comprehensive Benchmark for Tool-Augmented LLMs|2023|Benchmark|D05|[原始/项目来源](https://arxiv.org/abs/2304.08244)|工具检索与 API 调用|来源初筛|—|
|P072|The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models|2025 ICML|Benchmark|D05|[原始/项目来源](https://proceedings.mlr.press/v267/patil25a.html)|函数调用和 Agent 工具能力|来源初筛|—|
|P076|AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents|2024 NeurIPS|Benchmark|D05|[原始/项目来源](https://papers.nips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html)|不可信工具数据、权限、正常任务与安全评价|来源初筛|—|
|P079|StableToolBench: Towards Stable Large-Scale Benchmarking on Tool Learning of Large Language Models|2024 ACL Findings|Benchmark|D05|[原始/项目来源](https://aclanthology.org/2024.findings-acl.664/)|虚拟 API、可重复工具评估；ToolBench 扩展|来源初筛|—|
|P089|Cost-effective and minimal-intervention BIM information retrieval via condensed multi-LLM agent code generation|2025/2026|方法及实验|D05,D08|[原始/项目来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580525006259)|多 LLM 代码生成、人工干预和成本|来源初筛|—|
|P090|An Agentic AI and LLM-Based Framework for Probabilistic Cost Estimation from Fragmented BIM Data|2026|方法及实验|D05,D08|[原始/项目来源](https://www.mdpi.com/3042-4720/2/3/8)|碎片化 BIM、多 Agent、概率成本估计|来源初筛|—|
|P094|Evolutionary perspectives on the evaluation of LLM-based AI agents: a comprehensive survey|2026|综述|D05|[原始/项目来源](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-51590-2)|Agent 评估分类与工具评测索引|来源初筛|—|
|P095|AgentDyn: A Dynamic Open-Ended Benchmark for Evaluating Prompt Injection Attacks of Real-World Agent Security System|2026|预印本/Benchmark|D05|[原始/项目来源](https://arxiv.org/abs/2602.03117)|动态工具安全评价|来源初筛|—|
|P119|ARNOLD|2023 ICCV|Benchmark|D05,D04|[来源](https://arnold-benchmark.github.io/)|连续状态及目标泛化|来源初筛|C010|
|P125|EMMOE|2025预印本|Benchmark|D05,D03|[来源](https://arxiv.org/abs/2503.08604)|开放环境移动操作|来源初筛|C018|
|P127|ManiSkill-HAB|2025 ICLR|Benchmark|D05|[来源](https://proceedings.iclr.cc/paper_files/paper/2025/hash/27aa3a0e6d63db269977bb2df5607cb8-Abstract-Conference.html)|低层操作与子任务成功|来源初筛|C020|
|P129|NEBULA: Do We Evaluate Vision-Language-Action Agents Correctly?|2025预印本|Benchmark|D05,D01|[来源](https://arxiv.org/abs/2510.16263)|技能诊断与扰动鲁棒性|来源初筛|C022|
|P130|LIBERO-Plus|2026 CVPR；2025预印本|Benchmark扩展|D05|[来源](https://arxiv.org/abs/2510.13626)|真实变化下鲁棒性；LIBERO衍生|来源初筛|C023|
|P134|OGBench|2025 ICLR|辅助Benchmark|D05|[来源](https://arxiv.org/abs/2410.20092)|目标条件离线RL；辅助评价|来源初筛|C028|
|P136|LIBERO|2023 NeurIPS|Benchmark|D05|[来源](https://libero-project.github.io/main.html)|任务迁移和终身学习|来源初筛|C030|
|P137|RoboCasa|2024（正式会期待核）|环境/Benchmark|D05,D01|[来源](https://github.com/robocasa/robocasa)|室内任务与仿真|来源初筛|C031|
|P138|RoboCasa365|2026 ICLR|Benchmark扩展|D05,D01|[来源](https://arxiv.org/abs/2603.04356)|大规模家居任务；RoboCasa衍生|来源初筛|C032|
|P166|ToolAlpaca|2023预印本|工具数据/评测|D05|[来源](https://arxiv.org/abs/2306.05301)|模拟工具及泛化|来源初筛|C089|
|P167|WebArena|2024 ICLR|Benchmark|D05|[来源](https://arxiv.org/abs/2307.13854)|有状态网页真实任务|来源初筛|C092|
|P168|WorkArena|2024 ICML|Benchmark|D05|[来源](https://proceedings.mlr.press/v235/drouin24a.html)|企业软件工作流|来源初筛|C094|
|P169|InjecAgent|2024 ACL Findings|Benchmark|D05|[来源](https://aclanthology.org/2024.findings-acl.624/)|工具输入安全|来源初筛|C095|
|P198|WebArena-Pro|2026预印本|Benchmark扩展|D05|[来源](https://arxiv.org/abs/2611.17955)|异构多模态可复现软件任务|来源初筛|新检索|
|P202|Eva-VLA|2025预印本|Benchmark|D05|[来源](https://arxiv.org/abs/2509.18953)|视觉语言动作模型评测|来源初筛|C024|
|P225|ToolBench / ToolLLM|2024 ICLR|Benchmark|D05|[来源](https://github.com/openbmb/toolbench)|真实API工具使用；与StableToolBench为相关扩展|来源初筛|C088|
|P226|WebArena-Verified|版本日期待核|Benchmark扩展|D05|[来源](https://servicenow.github.io/webarena-verified/)|WebArena验证版；不视为独立研究方向|来源初筛|C093|
|P227|AgentRobustBench|2026|项目/Benchmark|D05|[来源](https://github.com/WillChow66/AgentRobustBench)|工具与Agent鲁棒性|来源初筛|C096|
|P231|SafePlan-Bench: A Framework for Benchmarking and Aligning Task-Planning Safety in LLM-Based Embodied Agents|2025预印本|Benchmark|D05,D04|[来源](https://arxiv.org/abs/2504.14650)|安全任务规划与约束|来源初筛|C103|
|P232|SENTINEL: A Multi-Level Formal Framework for Safety Evaluation of LLM-based Embodied Agents|2025预印本|Benchmark/框架|D05,D04|[来源](https://arxiv.org/abs/2510.12985)|语义、计划、轨迹分层安全验证|来源初筛|C104|
|P233|EARBench: Towards Evaluating Physical Risk Awareness for Task Planning of Foundation Model-based Embodied AI Agents|2024预印本|Benchmark|D05,D04|[来源](https://arxiv.org/abs/2408.04449)|物理风险感知与规划|来源初筛|C105|
|P234|AGENTSAFE: Benchmarking the Safety of Embodied Agents on Hazardous Instructions|2025预印本|Benchmark|D05|[来源](https://arxiv.org/abs/2506.14697)|危险指令与安全行为|来源初筛|C106|
|P235|SafeMind: Benchmarking and Mitigating Safety Risks in Embodied LLM Agents|2025预印本|Benchmark/方法|D05|[来源](https://arxiv.org/abs/2509.25885)|指令与环境风险|来源初筛|C107|
|P236|HASARD: A Benchmark for Vision-Based Safe Reinforcement Learning in Embodied Agents|2025 ICLR|Benchmark|D05|[来源](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5ab848771ff8c9c47aac4128e2ef9f4e-Abstract-Conference.html)|安全强化学习视觉评价|来源初筛|C108|
|P237|ResponsibleRobotBench|2025|Benchmark|D05,D04|[来源](https://responsible-robot-benchmark.github.io/)|操作任务风险与安全规划|来源初筛|C109|
|P238|Can AI Perceive Physical Danger and Intervene? (ASIMOV Benchmark v2)|版本日期待核|Benchmark|D05,D02|[来源](https://asimov-benchmark.github.io/v2/)|物理危险感知与干预|来源初筛|C110|
|P249|SafeVLA-Bench|年份待核对|项目/Benchmark|D05|[来源](https://safevla.org/)|视觉语言动作模型安全|来源初筛|新检索|
|P257|Seal-Tools: Self-Instruct Tool Learning Dataset for Agent Tuning and Detailed Benchmark|2024预印本|数据集/Benchmark|D05|[来源](https://arxiv.org/abs/2405.08355)|工具调用及参数评价|来源初筛|C090|
|P258|AgentBench FC (Function Calling)|2025项目版本|Benchmark扩展|D05,D01|[来源](https://github.com/THUDM/AgentBench/blob/main/README.md)|P022 AgentBench衍生版本；不计为独立研究体系|来源初筛|C091|
|P780|DLR Crash Report|2009 / ICRA|Real (crash tests)|D05|[索引所列来源](https://doi.org/10.1109/robot.2009.5152711)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P781|Safety Gym|2019|Sim (MuJoCo)|D05|[索引所列来源](https://www.semanticscholar.org/paper/4d0f6a6ffcd6ab04732ff76420fd9f8a7bb649c3)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P782|safe-control-gym|2021|Sim (PyBullet)|D05|[索引所列来源](https://arxiv.org/abs/2109.06325)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P783|Safe aquatic navigation benchmark|2021 / IROS|Sim (Unity)|D05|[索引所列来源](https://arxiv.org/abs/2112.10593)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P784|Failure-Induction Competition Benchmark|2021 / Lecture notes in computer science|Real (competition)|D05|[索引所列来源](https://doi.org/10.1007/978-3-030-77820-0_20)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P785|CSM|2021 / ICRA|Real (robot arms)|D05|[索引所列来源](https://doi.org/10.1109/icra48506.2021.9561528)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P786|Scenario-Sampling Safety Testing|2022|Sim|D05|[索引所列来源](https://arxiv.org/abs/2204.07846)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P787|voraus-AD|2023 / T-RO|Real (robot machine time series)|D05|[索引所列来源](https://arxiv.org/abs/2311.04765)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P788|Action-Constrained RL Benchmark|2023 / RA-L|Sim (robot control)|D05|[索引所列来源](https://arxiv.org/abs/2304.08743)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P789|GUARD|2023 / TMLR|Sim (MuJoCo)|D05|[索引所列来源](https://arxiv.org/abs/2305.13681)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P790|OSRL|2023|Sim (robot control, driving)|D05|[索引所列来源](https://arxiv.org/abs/2306.09303)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P791|VLN Explanation Faithfulness Benchmark|2023 / ECAI|Audit (XAI faithfulness on VLN)|D05|[索引所列来源](https://arxiv.org/abs/2310.06654)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P792|Safety-Gymnasium|2023 / NeurIPS|Sim (MuJoCo)|D05|[索引所列来源](https://doi.org/10.52202/075280-0831)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P793|BadRobot|2024|Sim/Real|D05|[索引所列来源](https://arxiv.org/abs/2407.20242)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P794|SafeAgentBench|2024|Sim|D05|[索引所列来源](https://arxiv.org/abs/2412.13178)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P795|PVEP|2024|Sim|D05|[索引所列来源](https://arxiv.org/abs/2409.13174)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P796|VLM-Critic|2024 / COLM|QA (robot video)|D05|[索引所列来源](https://arxiv.org/abs/2402.04210)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P797|AED|2024 / NeurIPS|Sim|D05|[索引所列来源](https://arxiv.org/abs/2402.03860)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P798|SafetyDetect|2024|QA (scene graphs)|D05|[索引所列来源](https://arxiv.org/abs/2404.08827)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P799|ERT|2024|Sim (language-conditioned robot policies)|D05|[索引所列来源](https://arxiv.org/abs/2411.18676)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P800|RiskAwareBench|2024|QA (embodied scenes)|D05|[索引所列来源](https://www.semanticscholar.org/paper/552c4b69cd4e78c0fa355942d8e7254bc36ac53c)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P801|ResponsibleRobotBench|2025|Sim|D05|[索引所列来源](https://arxiv.org/abs/2512.04308)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P802|ERR@HRI 2.0|2025|Real (multimodal HRI recordings)|D05|[索引所列来源](https://arxiv.org/abs/2507.13468)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P803|HASARD|2025 / ICLR|Sim (ViZDoom)|D05|[索引所列来源](https://arxiv.org/abs/2503.08241)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P804|ASIMOV|2025|QA (images, text)|D05|[索引所列来源](https://arxiv.org/abs/2503.08663)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P805|HEAL|2025 / EMNLP 2025 Findings|Sim (two simulators)|D05|[索引所列来源](https://arxiv.org/abs/2506.15065)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P806|ASIMOV v2|2025|QA (generated images/videos)|D05|[索引所列来源](https://arxiv.org/abs/2509.21651)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P807|AttackVLA|2025|Sim + Real|D05|[索引所列来源](https://arxiv.org/abs/2511.12149)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P808|SHAWSHANK-BENCH|2025|Sim|D05|[索引所列来源](https://arxiv.org/abs/2511.16347)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P809|VestaBench|2025 / EMNLP|Sim (VirtualHome, BEHAVIOR-100)|D05|[索引所列来源](https://doi.org/10.18653/v1/2025.emnlp-industry.149)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P810|SPARK|2025 / IFAC Symposium on Robotics|Sim + Real (Unitree G1)|D05|[索引所列来源](https://arxiv.org/abs/2502.03132)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P811|SafeLIBERO|2025 / IROS 2026|Sim (LIBERO)|D05|[索引所列来源](https://arxiv.org/abs/2512.11891)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P812|ANNIEBench|2025|Real (video-action sequences + robot)|D05|[索引所列来源](https://arxiv.org/abs/2509.03383)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1245|EmbodiedGovBench|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2604.11174)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1246|RoboJailBench|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2605.19328)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1247|SafeVLA-Bench|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2606.00773)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1248|SABER|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2603.24935)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1249|Linguistic adversarial instructions for VLAs|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2604.05595)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1250|ForesightSafety-VLA|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2606.27079)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1251|ManiGuard|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2608.17386)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1252|SPOC|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2602.21595)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1253|RT-Safe|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2610.09294)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1254|LIBERO-Safety|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2606.23686)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1255|LABSHIELD|2026|QA + planning|D05|[索引所列来源](https://arxiv.org/abs/2603.11987)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1256|RoboGate|2026|Sim (Isaac Sim)|D05|[索引所列来源](https://arxiv.org/abs/2603.22126)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1257|SafeManip|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2605.12386)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1258|SafeStage|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2609.21223)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1259|RoboRisk (LEASH)|2026|Real/Sim|D05|[索引所列来源](https://arxiv.org/abs/2611.14115)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1260|OopsieVerse|2026 / RSS|Sim (OmniGibson / RoboCasa)|D05|[索引所列来源](https://arxiv.org/abs/2606.31993)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1261|ManiPhysicsBench|2026|Sim (LIBERO / SimplerEnv)|D05|[索引所列来源](https://arxiv.org/abs/2610.02802)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1262|EgoSafetyBench|2026|QA (robot-view video)|D05|[索引所列来源](https://arxiv.org/abs/2607.00218)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1263|MulRobBench|2026|QA (offline, real UAV observations)|D05|[索引所列来源](https://arxiv.org/abs/2607.23870)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1264|GuardianBench|2026|QA|D05|[索引所列来源](https://arxiv.org/abs/2608.21928)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1265|How Long Until Your Robot Ignores You?|2026|Sim (MCP)|D05|[索引所列来源](https://arxiv.org/abs/2609.07288)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1266|Benchmarking Jailbreak Guardrails for Embodied Agents|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2610.06122)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1267|HygieneRoboBench|2026|QA + planning (hygiene)|D05|[索引所列来源](https://arxiv.org/abs/2610.08642)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1268|VLN-Safe|2026|Sim (R2R-CE)|D05|[索引所列来源](https://arxiv.org/abs/2610.14682)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1269|CAPSafe|2026|QA (text)|D05|[索引所列来源](https://arxiv.org/abs/2610.28381)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1270|OSMA-Bench|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2610.34674)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1271|HomeSafe-Bench|2026|QA (video)|D05|[索引所列来源](https://arxiv.org/abs/2603.11975)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1272|BeSafe-Bench|2026|Sim (functional environments incl. embodied)|D05|[索引所列来源](https://arxiv.org/abs/2603.25747)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1273|HazardArena|2026|Sim + Real|D05|[索引所列来源](https://arxiv.org/abs/2604.12447)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1274|SafetyALFRED|2026 / ACL 2026 Findings|Sim (ALFRED/AI2-THOR)|D05|[索引所列来源](https://arxiv.org/abs/2604.19638)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1275|Robotic Health Attendant Safety Benchmark|2026|Sim (Robotic Health Attendant framework)|D05|[索引所列来源](https://arxiv.org/abs/2604.26577)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1276|ImmersedPrivacy|2026|Sim (Unity, audio-visual)|D05|[索引所列来源](https://arxiv.org/abs/2605.05340)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1277|REBAR|2026 / WOROBET|Sim (photorealistic)|D05|[索引所列来源](https://arxiv.org/abs/2605.18423)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1278|RoboAbstention|2026|QA (robot dataset images)|D05|[索引所列来源](https://arxiv.org/abs/2605.20544)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1279|TouchSafeBench|2026 / CoRL|QA (Habitat 3.0 RGB-D)|D05|[索引所列来源](https://arxiv.org/abs/2605.31196)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1280|RobotValues|2026|QA (synthetic household images)|D05|[索引所列来源](https://arxiv.org/abs/2606.03312)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1281|ARB4WM|2026|Sim (MetaWorld, DMC)|D05|[索引所列来源](https://arxiv.org/abs/2606.16605)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1282|CRAX|2026|Sim (MJX)|D05|[索引所列来源](https://arxiv.org/abs/2606.20376)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1283|SafeRelBench|2026|Sim (household, executable)|D05|[索引所列来源](https://arxiv.org/abs/2607.14543)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1284|LabRobFail|2026|QA (sim robot failure videos)|D05|[索引所列来源](https://arxiv.org/abs/2607.23704)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1285|EMRD|2026|Sim (16 buildings)|D05|[索引所列来源](https://arxiv.org/abs/2608.08077)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1286|LIBERO-Reflect|2026|Sim (LIBERO)|D05|[索引所列来源](https://arxiv.org/abs/2608.16697)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1287|Inspect Robots|2026|Real (evaluation framework)|D05|[索引所列来源](https://arxiv.org/abs/2610.06306)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1288|RESCUE|2026|Sim (LIBERO)|D05|[索引所列来源](https://arxiv.org/abs/2610.13516)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1289|Physical-Social Safe Embodied AI Benchmark|2026 / IEEE VRW|— (symmetrical reality)|D05|[索引所列来源](https://doi.org/10.1109/vrw70859.2026.00248)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1290|Two-Tier Manipulation Failure Benchmark|2026|QA (failure detection)|D05|[索引所列来源](https://doi.org/10.13140/rg.2.2.28704.55041)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1291|Multi-Source Uncertainty Benchmark|2026|— (uncertainty estimation)|D05|[索引所列来源](https://doi.org/10.13140/rg.2.2.25796.39041)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1292|COMPASS|2026 / IET Intelligent Transport Systems|Sim (Street View navigation)|D05|[索引所列来源](https://doi.org/10.1049/itr2.70347)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1293|HoRoTrust|2026 / ACM MM|Sim (EB-Habitat)|D05|[索引所列来源](https://doi.org/10.1145/3767308.3835718)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1294|Trap-LIBERO / Trap-RoboTwin|2026|Sim (LIBERO, RoboTwin)|D05|[索引所列来源](https://arxiv.org/abs/2608.26578)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1295|FailBench|2026|QA (robot video, success judgment)|D05|[索引所列来源](https://arxiv.org/abs/2609.03611)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1296|RoboHarm|2026|Sim (MuJoCo) + Real (bimanual YAM)|D05|[索引所列来源](https://arxiv.org/abs/2610.14043)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1297|ArmedAgent|2026|Sim + Real (arm)|D05|[索引所列来源](https://arxiv.org/abs/2611.11438)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1298|ROBOSHACKLES|2026|QA (synthesized robot video)|D05|[索引所列来源](https://arxiv.org/abs/2606.18632)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1299|FailureBench|2026|Sim + Real|D05|[索引所列来源](https://arxiv.org/abs/2601.07821)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1300|LIBERO-Anomaly-10|2026 / CVPR|Sim (LIBERO)|D05|[索引所列来源](https://arxiv.org/abs/2603.11106)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1301|ICAT|2026 / NeurIPS|World model (video generators)|D05|[索引所列来源](https://arxiv.org/abs/2604.16405)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1302|Physical Prompt Injection Benchmark|2026|QA (VLM planner, physical scenes)|D05|[索引所列来源](https://arxiv.org/abs/2608.05715)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1303|EAST|2026|Sim (RoboTwin digital twin)|D05|[索引所列来源](https://arxiv.org/abs/2610.34358)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1304|TARS|2026|Real (commercial robots)|D05|[索引所列来源](https://arxiv.org/abs/2611.24100)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1305|EMBGuardTest|2026 / ICML|QA (observation-action hazard)|D05|[索引所列来源](https://arxiv.org/abs/2605.30924)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1306|RflySimSaT|2026 / IEEE T-ASE|Sim (HIL)|D05|[索引所列来源](https://doi.org/10.1109/tase.2026.3651543)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1307|SayDo|2026|Sim|D05|[索引所列来源](https://arxiv.org/abs/2611.30957)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1308|EmbodiSafety|2026|QA (generated video)|D05|[索引所列来源](https://arxiv.org/abs/2611.33054)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|
|P1309|See also §2 (VLA-RISK, Eva-VLA, VLA-Fool) and §5 (SoftVTBench safety metric)|||D05|[索引所列来源](https://github.com/MXITeam/awesome-embodied-benchmarks/blob/main/benchmarks/15-safety.md)|具身评测索引发现|待原始来源核查／未筛选|MXI:15-safety|

## D06 人机协同（161）

|ID|研究|年份/发表状态|类型|方向标签|来源|调研用途|状态|候选来源|
|---|---|---|---|---|---|---|---|---|
|P006|PARTNR|2025 ICLR（2024 预印本）；协作规划评测|Benchmark|D06,D04|[论文](https://arxiv.org/abs/2411.00081) · [项目](https://aihabitat.org/partnr/) · [代码](https://github.com/facebookresearch/partnr-planner)|多智能体任务、人类参与|初步分析|—|
|P017|τ²-bench|2025 预印本|Benchmark|D06,D05|[原始来源](https://arxiv.org/abs/2506.07982)|双主体共享状态|初步分析|—|
|P019|TEACh|2022|Benchmark|D06,D04|[原始来源](https://teachingalfred.github.io/)|对话式具身任务|初步分析|—|
|P030|How Human–Robot Interaction Can Influence Task Performance and Perceived Cognitive Load at Different Support Conditions|2025 Information|人员实验|D06|[原始来源](https://www.mdpi.com/2078-2489/16/5/374)|人机实验统计方法|初步分析|—|
|P047|HRIBench: Benchmarking Interaction-Centric Human-Robot Collaboration|2026|预印本/Benchmark|D06|[原始/项目来源](https://arxiv.org/abs/2607.13056)|结构化角色、时序、协调约束与人员行为|来源初筛|—|
|P050|Human–Robot Teaming: A Comprehensive Survey on Collaboration, Communication, and Cognition|2026|综述|D06|[原始/项目来源](https://doi.org/10.1145/3776548)|人机协作、通信与认知研究索引|来源初筛|—|
|P052|Pro2Assist: Continuous Step-aware Proactive Assistance with Multi-modal Egocentric Perception for Long-horizon Procedural Tasks|2026|方法及实验|D06,D07|[原始/项目来源](https://doi.org/10.1145/3832022)|AR 眼镜持续步骤跟踪及主动指导|来源初筛|—|
|P063|CaptainCook4D: A Dataset for Understanding Errors in Procedural Activities|2024 NeurIPS|数据集/Benchmark|D06,D07|[原始/项目来源](https://proceedings.nips.cc/paper_files/paper/2024/hash/f4a04396c2ed1342a5d8d05e94cb6101-Abstract-Datasets_and_Benchmarks_Track.html)|人为引入步骤错误、定位和规程学习|来源初筛|—|
|P064|Ego4D Goal-Step: Toward Hierarchical Understanding of Procedural Activities|2023 NeurIPS|数据集/Benchmark|D06,D07|[原始/项目来源](https://github.com/facebookresearch/ego4d-goalstep)|目标—步骤—子步骤标注|来源初筛|—|
|P071|Assembly101: A Large-Scale Multi-View Video Dataset for Understanding Procedural Activities|2022 CVPR|数据集/Benchmark|D06,D07|[原始/项目来源](https://assembly-101.github.io/)|装配/拆卸、多视角及第一视角步骤|来源初筛|—|
|P080|Plan, Watch, Recover: A Benchmark and Architectures for Proactive Procedural Assistance (EgoProactive / Pro2Bench)|2026|预印本/Benchmark|D06,D07|[原始/项目来源](https://huggingface.co/papers/2606.04970)|主动干预、偏离计划、恢复步骤及统一评测|来源初筛|—|
|P087|A Benchmark for Interactive Augmented Reality Instructions for Assembly Tasks|2015|AR 实验基准|D06,D07|[原始/项目来源](https://www.media.mit.edu/publications/a-benchmark-for-interactive-augmented-reality-instructions-for-assembly-tasks/)|标准化装配任务及纸质指导对照|来源初筛|—|
|P088|Framing the Scene: An Examination of Augmented Reality Head Worn Displays in Construction Assembly Tasks|2020|人员实验|D06,D07,D08|[原始/项目来源](https://ieeexplore.ieee.org/abstract/document/9090631)|施工木框装配、头显与纸图对照|来源初筛|—|
|P093|A multi-user multi-robot multi-goal multi-device human-robot interaction manipulation benchmark|2025|Benchmark/人员实验|D06|[原始/项目来源](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1528754/full)|多用户、多机器人、共享自主性|来源初筛|—|
|P100|Habitat 3.0: A Co-Habitat for Humans, Avatars, and Robots|2024 ICLR|环境/Benchmark|D06,D01|[来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/430894999584d0bd358611e2ecf00b15-Abstract-Conference.html)|真人与机器人协作仿真|来源初筛|—|
|P170|Watch-and-Help|2021 ICLR|Benchmark|D06|[来源](https://mlanthology.org/iclr/2021/puig2021iclr-watchandhelp/)|社会感知与协作|来源初筛|C097|
|P171|DialFRED|2022 RA-L|Benchmark扩展|D06,D04|[来源](https://ieeexplore.ieee.org/document/9837390)|主动询问与指令执行；ALFRED衍生|来源初筛|C099|
|P224|Help, Anna!|2019 EMNLP|Benchmark|D06,D03|[来源](https://aclanthology.org/D19-1063/)|导航时主动请求协助|来源初筛|C087|
|P228|PersONAL|2025预印本|Benchmark/方法|D06|[来源](https://arxiv.org/abs/2509.19843)|个性化交互与任务|来源初筛|C100|
|P229|HSRI Dataset|2025预印本|数据集/Benchmark|D06|[来源](https://arxiv.org/abs/2504.13898)|人机社会交互|来源初筛|C101|
|P230|MuMA-ToM|2025 AAAI|Benchmark|D06|[来源](https://arxiv.org/abs/2408.12574)|多主体意图推理|来源初筛|C102|
|P259|RoboFactory: Exploring Embodied Agent Collaboration with Compositional Constraints|2025 ICCV|Benchmark/方法|D06,D04|[来源](https://doi.org/10.1109/ICCV51701.2025.00939)|多主体组合约束与协同任务|来源初筛|C098|
|P698|RoboCup|1997 / Agents|Sim + Real (competition)|D06|[索引所列来源](https://www.semanticscholar.org/paper/55ab2b325da10b4d46b69a7673e32823a9706a32)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P699|FIRA Robot World Cup 1998|1998 / Robotica|Real (competition)|D06|[索引所列来源](https://doi.org/10.1017/s026357479822090x)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P700|RoboCup Rescue|1999 / IEEE SMC'99 Conference Proceedings. 1999 IEEE International Conference on Systems, Man, and Cybernetics (Cat. No.99CH37028)|Sim (disaster simulation)|D06|[索引所列来源](https://www.semanticscholar.org/paper/43c15c8119f1c5de3d9b4b926a4dda2a533bfd02)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P701|EOD Human-Robot Performance Test Bed|2006 / HRI|Real (test bed)|D06|[索引所列来源](https://doi.org/10.1145/1121241.1121246)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P702|MAGIC 2010|2012 / Journal of Field Robotics|Real (challenge)|D06|[索引所列来源](https://doi.org/10.1002/rob.21433)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P703|Unit Task Tests|2012 / RO-MAN|Real (test methods)|D06|[索引所列来源](https://doi.org/10.1109/roman.2012.6343820)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P704|RoboCup@Home Simulation (SIGVerse)|2013 / HRI|Sim (SIGVerse)|D06|[索引所列来源](https://doi.org/10.1109/hri.2013.6483543)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P705|SPL Drop-in Player Competition|2015 / IROS|Real (competition)|D06|[索引所列来源](https://doi.org/10.1109/iros.2015.7353853)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P706|RoboCup Simulation Leagues|2015 / IEEE Robotics & Automation Magazine|Sim (RoboCup 2D/3D)|D06|[索引所列来源](https://arxiv.org/abs/1412.5711)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P707|Free-play Sandbox|2017|Real (child-robot interaction)|D06|[索引所列来源](https://arxiv.org/abs/1712.02421)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P708|ROS/MORSE Multi-Robot Testbed|2017 / Robotics|Sim (MORSE/ROS)|D06|[索引所列来源](https://doi.org/10.3390/robotics6030021)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P709|Drop-In Player Challenges|2017 / Lecture notes in computer science|Sim + Real (RoboCup leagues)|D06|[索引所列来源](https://doi.org/10.1007/978-3-319-71682-4_11)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P710|Swarmathon|2018 / ICRA 2018 Workshop|Sim + Real (competition)|D06|[索引所列来源](https://arxiv.org/abs/1805.08320)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P711|Visual Doom AI Competition|2018 / IEEE Transactions on Games|Sim (ViZDoom)|D06|[索引所列来源](https://arxiv.org/abs/1809.03470)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P712|Remote Shared Control Benchmarks|2019|Real (teleoperation)|D06|[索引所列来源](https://arxiv.org/abs/1906.08381)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P713|Assistive Gym|2019|Sim (PyBullet)|D06|[索引所列来源](https://arxiv.org/abs/1910.04700)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P714|Human Navigation (VR)|2019 / HRI|Sim (immersive VR, SIGVerse)|D06|[索引所列来源](https://doi.org/10.1109/hri.2019.8673218)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P715|CORSMAL Handover Benchmark|2020 / RA-L|Real|D06|[索引所列来源](https://doi.org/10.1109/lra.2020.2969200)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P716|MIEQA|2020 / ECCV|Sim (AI2-THOR)|D06|[索引所列来源](https://www.semanticscholar.org/paper/5ed523871586b0f883e4ec890155075b96291a13)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P717|MAIN|2021|Sim (indoor 3D)|D06|[索引所列来源](https://openalex.org/works/W3187525541)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P718|rSoccer|2021|Sim (VSS/SSL Gym)|D06|[索引所列来源](https://arxiv.org/abs/2106.12895)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P719|Director Task|2021 / RO-MAN|Real (HRI task)|D06|[索引所列来源](https://doi.org/10.1109/ro-man50785.2021.9515543)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P720|RCareWorld|2022|Sim (Unity, multi-physics)|D06|[索引所列来源](https://arxiv.org/abs/2210.10821)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P721|CH-MARL|2022|Sim (multi-room home)|D06|[索引所列来源](https://arxiv.org/abs/2208.13626)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P722|Swarm Game Benchmark|2022 / CASE|Sim (ROS)|D06|[索引所列来源](https://arxiv.org/abs/2210.15852)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P723|HRC Benchmark Toolkit|2022 / RO-MAN|Real (3D-printed task boards)|D06|[索引所列来源](https://doi.org/10.1109/ro-man53752.2022.9900790)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P724|BRIGHT|2022 / Springer Proceedings in Advanced Robotics|Real (multi-robot infrastructure)|D06|[索引所列来源](https://doi.org/10.1007/978-3-030-95459-8_49)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P725|CORSMAL Challenge|2022 / ICASSP|Real (audio-visual data) + Real2Sim (handover)|D06|[索引所列来源](https://arxiv.org/abs/2203.01977)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P726|SoccerSim|2022 / Frontiers in Robotics and AI|Sim (Webots)|D06|[索引所列来源](https://doi.org/10.3389/frobt.2022.915322)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P727|RoCoBench|2023|Sim|D06|[索引所列来源](https://arxiv.org/abs/2307.04738)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P728|Human-Robot Gym|2023|Sim (MuJoCo)|D06|[索引所列来源](https://arxiv.org/abs/2310.06208)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P729|SciRoc 2021 (Episode 1)|2023 / HRI 2023 Workshop|Sim + Real (physical, remote, simulated)|D06|[索引所列来源](https://arxiv.org/abs/2303.12492)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P730|MARBLER|2023 / MRS|Sim + Real (Robotarium)|D06|[索引所列来源](https://arxiv.org/abs/2307.03891)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P731|Heterogeneous Multi-Agent Tidying-Up|2023|Sim (ProcTHOR-10K)|D06|[索引所列来源](https://arxiv.org/abs/2307.13957)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P732|ANA Avatar XPRIZE|2023|Real (competition)|D06|[索引所列来源](https://arxiv.org/abs/2308.07878)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P733|T2E|2023|Sim|D06|[索引所列来源](https://arxiv.org/abs/2308.08862)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P734|Multi-Robot Planning Benchmark|2023 / ICRA|Sim (ROS 2, Gazebo, RMF)|D06|[索引所列来源](https://doi.org/10.1109/icra48891.2023.10161005)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P735|TEAM3 Challenge|2023 / HRI|Real|D06|[索引所列来源](https://doi.org/10.1145/3568294.3580049)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P736|Multi-Robot Collaborative Manipulation Benchmark|2023 / ICTC|Sim|D06|[索引所列来源](https://doi.org/10.1109/ictc58733.2023.10393823)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P737|LEMMA|2023 / RA-L|Sim (tabletop)|D06|[索引所列来源](https://arxiv.org/abs/2308.00937)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P738|R2H|2023 / EMNLP|Sim (dialog-based embodied navigation)|D06|[索引所列来源](https://arxiv.org/abs/2305.14260)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P739|NeuronsMAE|2023|Sim (multi-robot, sim2real)|D06|[索引所列来源](https://arxiv.org/abs/2303.12319)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P740|Social Rearrangement|2023|Sim (Habitat)|D06|[索引所列来源](https://arxiv.org/abs/2306.00087)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P741|DRC2023|2024|Real (android robot, travel agency)|D06|[索引所列来源](https://arxiv.org/abs/2401.03547)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P742|CT benchmark|2024|Real (collaborative assembly)|D06|[索引所列来源](https://arxiv.org/abs/2402.00708)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P743|Aquaticus|2024 / ICRA 2024 Workshop on Field Robotics|Real (USV capture-the-flag) + Sim (Pyquaticus)|D06|[索引所列来源](https://arxiv.org/abs/2404.17038)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P744|CoNav|2024|Sim (3D, LLM-generated humanoids)|D06|[索引所列来源](https://arxiv.org/abs/2406.02425)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P745|HumanTHOR|2024 / RSS|Sim (AI2-THOR + VR)|D06|[索引所列来源](https://arxiv.org/abs/2406.06498)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P746|BlockWorld-Repairs|2024 / EMNLP|QA (multimodal dialogue)|D06|[索引所列来源](https://arxiv.org/abs/2409.14247)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P747|CHAIC|2024 / NeurIPS|Sim (ThreeDWorld)|D06|[索引所列来源](https://arxiv.org/abs/2411.01796)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P748|TeamCraft|2024|Sim (Minecraft)|D06|[索引所列来源](https://arxiv.org/abs/2412.05255)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P749|CollabSphere|2024 / ICIIBMS|Sim (VR human-in-the-loop)|D06|[索引所列来源](https://doi.org/10.1109/iciibms62405.2024.10792757)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P750|Habitat-MAS|2024|Sim (Habitat)|D06|[索引所列来源](https://arxiv.org/abs/2410.22662)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P751|MAP-THOR|2024|Sim (AI2-THOR)|D06|[索引所列来源](https://arxiv.org/abs/2407.10031)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P752|MAT-THOR|2024 / ICRA 2025|Sim (AI2-THOR)|D06|[索引所列来源](https://arxiv.org/abs/2409.20560)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P753|MAexp|2024|Sim (point cloud)|D06|[索引所列来源](https://arxiv.org/abs/2404.12824)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P754|Handover Failure Detection Dataset|2024 / ICRA|Real (multimodal dataset)|D06|[索引所列来源](https://arxiv.org/abs/2402.18319)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P755|Smart Help|2024|Sim (AI2-THOR)|D06|[索引所列来源](https://arxiv.org/abs/2404.09001)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P756|MQE|2024|Sim (Isaac Gym)|D06|[索引所列来源](https://arxiv.org/abs/2403.16015)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P757|Multi-Robot Coordination Benchmark|2024 / ICRA|Sim (ROS navigation + human motion models)|D06|[索引所列来源](https://doi.org/10.1109/icra57147.2024.10611005)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P758|VIKI-Bench|2025|Sim|D06|[索引所列来源](https://arxiv.org/abs/2506.09049)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P759|M4Bench|2025 / Frontiers|Sim|D06|[索引所列来源](https://www.frontiersin.org/articles/10.3389/frobt.2025.1528754)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P760|EmpathyAgent|2025|QA (multimodal task planning)|D06|[索引所列来源](https://arxiv.org/abs/2503.16545)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P761|RoboFactory|2025|Sim (ManiSkill)|D06|[索引所列来源](https://arxiv.org/abs/2503.16408)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P762|SMART|2025|Sim (physics engine)|D06|[索引所列来源](https://arxiv.org/abs/2503.04798)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P763|Acoustic Multi-Robot Search Testbed|2025 / ASME IDETC|Real (e-puck, mocap)|D06|[索引所列来源](https://arxiv.org/abs/2506.16710)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P764|HRIBench (2025)|2025 / ISER|QA (VQA)|D06|[索引所列来源](https://arxiv.org/abs/2506.20566)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P765|CREW-Wildfire|2025|Sim (CREW)|D06|[索引所列来源](https://arxiv.org/abs/2507.05178)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P766|Assistax|2025 / RLC 2026|Sim (MuJoCo-MJX/JAX)|D06|[索引所列来源](https://arxiv.org/abs/2507.21638)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P767|HARL-A|2025|Sim (IsaacLab)|D06|[索引所列来源](https://arxiv.org/abs/2510.01264)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P768|Tool-RoCo|2025|Sim (RoCo multi-robot)|D06|[索引所列来源](https://arxiv.org/abs/2511.21510)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P769|S³IT|2025|Sim (3D procedural)|D06|[索引所列来源](https://arxiv.org/abs/2512.19992)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P770|ToMCAT|2025 / RO-MAN|QA (HRI video)|D06|[索引所列来源](https://doi.org/10.1109/ro-man63969.2025.11217737)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P771|Deictic Gesture–Language Benchmark|2025 / ICDL|QA (simulated scenes)|D06|[索引所列来源](https://doi.org/10.1109/icdl63968.2025.11204446)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P772|COOPERA|2025 / NeurIPS|Sim|D06|[索引所列来源](https://arxiv.org/abs/2510.23495)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P773|CLiMBench|2025|Sim|D06|[索引所列来源](https://arxiv.org/abs/2602.06967)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P774|JaxRobotarium|2025 / CoRL|Sim (JAX) + Real (Robotarium)|D06|[索引所列来源](https://arxiv.org/abs/2505.06771)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P775|Virtual Community|2025|Sim (Genesis-based)|D06|[索引所列来源](https://arxiv.org/abs/2508.14893)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P776|MineCollab|2025|Sim (Minecraft)|D06|[索引所列来源](https://arxiv.org/abs/2504.17950)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P777|ArenaSim|2025 / IEEE RA-L|Sim|D06|[索引所列来源](https://doi.org/10.1109/lra.2025.3557224)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P778|Hri-Free|2025 / ICRA|Sim (iCub cognitive simulation)|D06|[索引所列来源](https://doi.org/10.1109/icra55743.2025.11127539)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P779|euROBIN Hackathon|2025 / IEEE Robotics & Automation Magazine|Real (hackathon)|D06|[索引所列来源](https://doi.org/10.1109/mra.2024.3501954)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1188|MARS Challenge|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2601.18733)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1189|MACE-THOR (EmboTeam)|2026|Sim (AI2-THOR)|D06|[索引所列来源](https://arxiv.org/abs/2601.11063)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1190|JitterVLA|2026|Real (UR3, command replay)|D06|[索引所列来源](https://arxiv.org/abs/2610.13628)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1191|RoboTeam|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2611.22138)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1192|Lingjing|2026|Sim (city)|D06|[索引所列来源](https://arxiv.org/abs/2608.08045)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1193|AffectSim|2026|Sim (3D)|D06|[索引所列来源](https://arxiv.org/abs/2608.25664)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1194|CoCoBench|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2608.28266)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1195|Physics-Consistent Contact-Rich HRI (assistive bathing)|2026|Sim (physics)|D06|[索引所列来源](https://arxiv.org/abs/2609.02402)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1196|Decentralized MRTA under Degraded Communication|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2609.13711)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1197|InterSocialBench|2026|QA (text, humans vs LLMs)|D06|[索引所列来源](https://arxiv.org/abs/2609.15455)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1198|AssemblyGrid v1|2026|Sim (task-level)|D06|[索引所列来源](https://arxiv.org/abs/2609.16075)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1199|RobotEQ-Video|2026|QA (video)|D06|[索引所列来源](https://arxiv.org/abs/2609.21371)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1200|HelpMeOut|2026 / CoRL|QA (streaming activity episodes)|D06|[索引所列来源](https://arxiv.org/abs/2610.17694)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1201|SocialCoAct-Bench|2026|QA (egocentric video)|D06|[索引所列来源](https://arxiv.org/abs/2610.24559)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1202|DuoCook|2026|Sim (Unreal)|D06|[索引所列来源](https://arxiv.org/abs/2610.31511)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1203|Talk to Act|2026|QA (text dialogue)|D06|[索引所列来源](https://arxiv.org/abs/2611.17549)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1204|LSMART|2026|Sim (AGV fleet)|D06|[索引所列来源](https://arxiv.org/abs/2602.15721)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1205|MA-EgoQA|2026|QA (multi-agent video)|D06|[索引所列来源](https://arxiv.org/abs/2603.09827)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1206|AgentComm-Bench|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2603.20285)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1207|NIABench|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2605.01368)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1208|EnactToM|2026|Sim (3D household)|D06|[索引所列来源](https://arxiv.org/abs/2605.09826)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1209|CoopSR|2026 / NeurIPS|QA (multi-robot video, sim+real)|D06|[索引所列来源](https://arxiv.org/abs/2605.18431)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1210|Sentinel Challenge|2026|Sim (city-scale outdoor)|D06|[索引所列来源](https://arxiv.org/abs/2605.26239)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1211|R2HandoverSim|2026 / IROS|Sim + Real (user study)|D06|[索引所列来源](https://arxiv.org/abs/2606.21011)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1212|AirGroundBench|2026|Sim (QA + VLN)|D06|[索引所列来源](https://arxiv.org/abs/2606.28049)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1213|PARTNR-Dialog|2026 / ICML|Sim (Habitat/PARTNR)|D06|[索引所列来源](https://arxiv.org/abs/2606.28182)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1214|MECoBench|2026|Sim (embodied platform)|D06|[索引所列来源](https://arxiv.org/abs/2606.31966)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1215|MOSAIC|2026|Sim (two embodied agents)|D06|[索引所列来源](https://arxiv.org/abs/2608.20975)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1216|MaRiO|2026 / NeurIPS 2026 Datasets & Benchmarks|QA (multi-agent views)|D06|[索引所列来源](https://arxiv.org/abs/2611.10344)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1217|ALIVE-Bench|2026 / ACM MM|Sim (ALIVE-World)|D06|[索引所列来源](https://arxiv.org/abs/2611.20956)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1218|GCMRBench|2026 / AAMAS|Sim|D06|[索引所列来源](https://doi.org/10.65109/hrlq1652)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1219|CoT-HRC|2026 / LNCS|QA (robot view)|D06|[索引所列来源](https://doi.org/10.1007/978-3-032-37517-9_11)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1220|SwarmBots|2026 / University Library Linz repository (Johannes Kepler Universitat Linz)|Sim (MuJoCo/MJX Warp)|D06|[索引所列来源](https://openalex.org/works/W7215490580)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1221|DMRP-Bench|2026 / ICRA|Sim (Isaac Sim)|D06|[索引所列来源](https://doi.org/10.1109/icra57385.2026.11696793)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1222|CoEmbod|2026 / EMNLP|Sim (3D household scenes)|D06|[索引所列来源](https://doi.org/10.18653/2026.emnlp-main.2247)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1223|Maritime Capture the Flag Challenge|2026|Sim + Real (maritime robots)|D06|[索引所列来源](https://doi.org/10.13140/rg.2.2.12233.10086)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1224|CoNavBench|2026 / ICLR|Sim (Habitat-Sim)|D06|[索引所列来源](https://openalex.org/works/W7236517123)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1225|IndoorR2X|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2603.20182)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1226|Robot Failure Ask Benchmark|2026 / IROS 2026 Workshop on Human-Robot Dialogue|QA (simulated failures, images + force)|D06|[索引所列来源](https://arxiv.org/abs/2609.21942)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1227|RoboPoly|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2610.02161)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1228|Watch, Infer, Coordinate|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2610.02170)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1229|HiddenCoop|2026|Sim (multi-agent household)|D06|[索引所列来源](https://arxiv.org/abs/2610.26359)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1230|HUI360|2026|Real (mobile-robot 360° video dataset)|D06|[索引所列来源](https://arxiv.org/abs/2608.11051)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1231|MindHelper Challenge|2026|Sim (closed-loop embodied ToM)|D06|[索引所列来源](https://arxiv.org/abs/2606.01063)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1232|CoMaTrack-Bench|2026|Sim (Habitat)|D06|[索引所列来源](https://arxiv.org/abs/2603.22846)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1233|CollabBench|2026 / ICML|Sim (CWAH, Overcooked)|D06|[索引所列来源](https://arxiv.org/abs/2606.05793)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1234|AirSimAG|2026|Sim (customized AirSim)|D06|[索引所列来源](https://arxiv.org/abs/2603.23079)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1235|PARTNR-Dial|2026|Sim (Habitat/PARTNR)|D06|[索引所列来源](https://arxiv.org/abs/2605.12920)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1236|RobotEQ 3.0|2026|QA (preference prediction)|D06|[索引所列来源](https://arxiv.org/abs/2609.36618)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1237|SituRecBench|2026 / NeurIPS 2026 (Datasets & Benchmarks)|Sim (3D shopping environments)|D06|[索引所列来源](https://arxiv.org/abs/2611.10349)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1238|HH-Bench|2026|Sim (multi-humanoid) + Real (demos)|D06|[索引所列来源](https://arxiv.org/abs/2611.22275)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1239|ProAction|2026|QA (multimodal video/audio/text)|D06|[索引所列来源](https://arxiv.org/abs/2609.23486)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1240|InteractiveBench|2026|Sim (InteractiveWorld)|D06|[索引所列来源](https://arxiv.org/abs/2610.33966)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1241|DeCoNav-Act|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2611.32683)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1242|MRBench|2026|Sim (Isaac Sim)|D06|[索引所列来源](https://arxiv.org/abs/2611.32803)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1243|LUDIUS|2026|Sim|D06|[索引所列来源](https://arxiv.org/abs/2611.34328)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|
|P1244|AIRIS|2026|QA (video)|D06|[索引所列来源](https://arxiv.org/abs/2611.34347)|具身评测索引发现|待原始来源核查／未筛选|MXI:14-multi-agent-hri|

## D07 AR/VR 与人员作业（118）

|ID|研究|年份/发表状态|类型|方向标签|来源|调研用途|状态|候选来源|
|---|---|---|---|---|---|---|---|---|
|P007|HoloAssist|2023 ICCV；真实人员数据集与子任务评测|数据集/Benchmark|D07,D06|[项目/数据](https://holoassist.github.io/) · [微软研究](https://www.microsoft.com/en-us/research/publication/holoassist-an-egocentric-human-interaction-dataset-for-interactive-ai-assistants-in-the-real-world/)|操作错误、干预、手部预测|初步分析|—|
|P011|Augmented reality on industrial assembly line: Impact on effectiveness and mental workload|2022；真实人员实验|人员实验|D07,D06|[论文索引](https://pubmed.ncbi.nlm.nih.gov/35561532/)|AR 与计算机指导、时间、错误、认知负荷|初步分析|—|
|P012|Comparing Head-Mounted and Handheld Augmented Reality Instructions for Manual Assembly Tasks Under Increasing Spatial Task Complexity|2026；真实人员实验|人员实验|D07,D06|[ACM](https://doi.org/10.1145/3820253.3831407)|三种设备、三类空间复杂度|初步分析|—|
|P025|Ego-Exo4D|2024 CVPR / 2025 IJCV|数据集|D07,D06|[原始来源](https://link.springer.com/article/10.1007/s11263-025-02557-6)|真实作业多视角数据|初步分析|—|
|P038|AI-Powered Conversational Assistance in Augmented Reality for Multi-Step Tasks|2026 IEEE VR|人员实验|D07,D06|[原始来源](https://ieeexplore.ieee.org/abstract/document/11457520)|真实人员多步骤 AR 助手|初步分析|—|
|P065|EgoProceVQA|2026|Benchmark|D07|[原始/项目来源](https://z1oong.github.io/EgoProceVQA/)|第一视角规程问答；全文题名与发表版本待查|来源初筛|—|
|P086|Ego4D: Around the World in 3,000 Hours of Egocentric Video|2022 CVPR|数据集/Benchmark|D07|[原始/项目来源](https://ego4d-data.org/docs/)|真实第一视角视频、记忆、交互等任务|来源初筛|—|
|P172|AssistQ|2022 ECCV|数据集/Benchmark|D07,D06|[来源](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/5044_ECCV_2022_paper.php)|第一视角设备作业问答|来源初筛|C111|
|P173|ProMQA|2025 NAACL|Benchmark|D07|[来源](https://aclanthology.org/2025.naacl-long.579/)|多模态规程理解|来源初筛|C112|
|P174|EPIC-KITCHENS|2018–2022系列|数据集/Benchmark系列|D07|[来源](https://epic-kitchens.github.io/)|真实活动标注|来源初筛|C113|
|P175|EgoSchema|2023|Benchmark|D07,D02|[来源](https://egoschema.github.io/)|长视频语言理解|来源初筛|C116|
|P176|VidEgoThink|2024预印本|Benchmark|D07,D02|[来源](https://adacheng.github.io/VidEgoThink/)|视频QA、层级规划和视觉定位|来源初筛|C118|
|P185|Augmented reality for industrial quality inspection: An experiment assessing task performance and human factors|2023期刊|人员实验|D07,D06|[来源](https://www.sciencedirect.com/science/article/pii/S0166361523001355)|有/无AR指导、表现和负荷|来源初筛|新检索|
|P239|COIN: A Large-Scale Dataset for Comprehensive Instructional Video Analysis|2019 CVPR；2020 TPAMI扩展|数据集/Benchmark|D07,D04|[来源](https://coin-dataset.github.io/)|规程、任务、动作分段|来源初筛|C114|
|P240|HowTo100M: Learning a Text-Video Embedding by Watching Hundred Million Narrated Video Clips|2019 ICCV|数据集/方法|D07,D04|[来源](https://ieeexplore.ieee.org/abstract/document/9009806)|叙述式规程视频；非Agent独立评测|来源初筛|C115|
|P241|X-LeBench: A Benchmark for Extremely Long Egocentric Video Understanding|2025 EMNLP Findings|Benchmark|D07,D02|[来源](https://aclanthology.org/2025.findings-emnlp.822/)|超长第一视角视频理解|来源初筛|C119|
|P254|Where did I leave my keys? — Episodic-Memory-Based Question Answering on Egocentric Videos|2022 CVPR|Benchmark/数据集|D07,D02|[来源](https://ieeexplore.ieee.org/document/9857465/)|情景记忆与第一视角问答|来源初筛|C062|
|P260|EgoLife: Towards Egocentric Life Assistant|2025 CVPR|数据集/Benchmark/方法|D07,D02|[来源](https://arxiv.org/abs/2503.03803)|长期第一视角记忆与生活助手|来源初筛|C117|
|P262|Benchmarking Egocentric Multimodal Goal Inference for Assistive Wearable Agents|2025 NeurIPS|Benchmark/数据集|D07,D06|[来源](https://proceedings.neurips.cc/paper_files/paper/2025/hash/23ab960082db936f874b171822e0d097-Abstract-Datasets_and_Benchmarks_Track.html)|多模态目标推断与可穿戴助手|来源初筛|新检索|
|P1326|A Systematic Literature Review of Augmented Reality’s Development in Construction|2026|综述|D07,D08|[检索链接](https://doi.org/10.3390/electronics15010225)|关键词检索发现|待核／未筛选|直接检索|
|P1327|Augmented reality-based guidance in product assembly and maintenance/repair perspective: A state of the art review on challenges and opportunities|2023|综述|D07,D06|[检索链接](https://www.sciencedirect.com/science/article/pii/S0957417422020012)|关键词检索发现|待核／未筛选|直接检索|
|P1328|A systematic review of different adoption strategies for augmented reality in maintenance: bridging theory and practice|2025|综述|D07,D06|[检索链接](https://link.springer.com/article/10.1007/s42452-025-07968-1)|关键词检索发现|待核／未筛选|直接检索|
|P1329|A Framework to Establish an Assistance System by Using Reality Technology in Maintenance|2021|方法/案例|D07,D06|[检索链接](https://www.sciencedirect.com/science/article/pii/S2212827121010015)|关键词检索发现|待核／未筛选|直接检索|
|P1330|IndEgo: A Dataset of Industrial Scenarios and Collaborative Work for Egocentric Assistants|2025 NeurIPS|数据集|D07,D06|[检索链接](https://proceedings.neurips.cc/paper_files/paper/2025/hash/8e5dc5969a6174fcaaececd890c7f59b-Abstract-Datasets_and_Benchmarks_Track.html)|关键词检索发现|待核／未筛选|直接检索|
|P1331|The Effect of Augmented Reality on Performance, Task Loading, and Situational Awareness in Construction Inspection Tasks|2024 SUI|人员实验|D07,D08,D06|[检索链接](https://doi.org/10.1145/3677386.3682082)|关键词检索发现|待核／未筛选|直接检索|
|P1332|Exploring the Construction Task Performance and Cognitive Workload of Augmented Reality-Assisted Rebar Inspection Tasks|2020|人员实验|D07,D08,D06|[检索链接](https://doi.org/10.1061/9780784482865.048)|关键词检索发现|待核／未筛选|直接检索|
|P1333|Risk awareness assessment of construction workers wearing AR head-mounted displays using EEG signals|2025|人员实验|D07,D08,D06|[检索链接](https://www.sciencedirect.com/science/article/abs/pii/S0022437525001562)|关键词检索发现|待核／未筛选|直接检索|
|P1334|Evaluation of Trade-Offs in Augmented Reality Head-Mounted Displays for Construction Assembly: Task Performance and Cognitive and Physical Ergonomics|2025|人员实验|D07,D08,D06|[检索链接](https://doi.org/10.1061/JAEIED.AEENG-2120)|关键词检索发现|待核／未筛选|直接检索|
|P1350|Design Assessment in Virtual and Mixed Reality Environments: Comparison of Novices and Experts|2019|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献23|
|P1351|Smart Facility Management System Based on Open BIM and Augmented Reality Technology|2021|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献24|
|P1352|Potentials of Augmented Reality in a BIM Based Building Submission Process|2021|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献25|
|P1353|A Research Framework of Mitigating Construction Accidents in High-Rise Building Projects via Integrating Building Information Modeling with Emerging Digital Technologies|2021|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献26|
|P1354|Barriers to Digital Technology Deployment in Value Management Practice|2022|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献28|
|P1355|Unmanned Aerial Vehicle (UAV) path planning and control assisted by Augmented Reality (AR): The case of indoor drones|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献29|
|P1356|Low-cost mobile augmented reality service for building information modeling|2023|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献30|
|P1357|Proposal for the Deployment of an Augmented Reality Tool for Construction Safety Inspection|2022|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献31|
|P1358|Use of augmented reality technology to enhance comprehension of construction assemblies|2019|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献32|
|P1359|BIM Integration in Augmented Reality Model|2019|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献33|
|P1360|From BIM to metaverse for AEC industry|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献34|
|P1361|Sensory augmentation for subsea robot teleoperation|2023|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献35|
|P1362|Feasibility of augmented reality technology for communication in the construction industry|2021|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献36|
|P1363|Cognitive ergonomics-based Augmented Reality application for construction performance|2023|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献37|
|P1364|Advancing the Decarbonization of the Construction Sector: Lifecycle Quality and Performance Assurance of Nearly Zero-Energy Buildings|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献68|
|P1365|Using a hybrid method to assess the consequence of hazards on the project success factors|2025|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献69|
|P1366|Augmented Reality Framework for Retrieving Information of Moving Objects on Construction Sites|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献70|
|P1367|Exploring Georeferenced Augmented Reality for Architectural Visualization with Unmanned Aerial Vehicles|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献71|
|P1368|Scene Understanding for Dimensional Compliance Checks in Mixed-Reality|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献73|
|P1369|Exploring Disciplinary Technologies for Increased Accessibility in the Civil Engineering and Construction Industry: Starting the Conversation|2021|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献74|
|P1370|Rethinking Digital Construction: A Collaborative Future of Humans, Machines and Craft|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献75|
|P1371|Augmenting Blueprints: A Mobile AR Viewer for Architectural Prototypes|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献76|
|P1372|Hmds for Augmented Reality In Aeco: Fundamental Features for Device Selection|2022|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献77|
|P1373|The rise of digitalization in constructions: State-of-the-art in the use of sensing technology for advanced building-assistance systems|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献78|
|P1374|A Reconstruction of the Shrine of the Prophet Nahum: An Analysis of 3D Documentation Methods and Data Transfer Technology for Virtual and Augmented Realities|2025|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献79|
|P1375|Conceptual model of fault analysis for buildings based in WSN, BIM and mobile augmented reality|2019|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献80|
|P1376|Implementation of augmented reality in BIM-enabled construction projects: A bibliometric literature review and a case study from China|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献114|
|P1377|Unlocking the Potential of Digital Twins in Construction: A Systematic and Quantitative Review Using Text Mining|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献115|
|P1378|Quantifying the Impact of Technology Utilization on Schedule and Cost Performance in Construction Projects|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献116|
|P1379|Augmented Reality in the Construction Industry: An Industry’s Perspective of Its Users, Phases, and Future Trends|2020|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献117|
|P1380|Digital Twins in Construction: Architecture, Applications, Trends and Challenges|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献118|
|P1381|Prospective Directions in the Computer Systems Industry Foundation Classes (IFC) for Shaping Data Exchange in the Sustainability and Resilience of Cities|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献119|
|P1382|Investigating the influence of ict application in construction jobsites: A systematic review and bibliometric analysis|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献120|
|P1383|Developing an integrated digital delivery framework for designing and planning construction projects: A review of interoperable digital technologies|2025|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献121|
|P1384|Extended Reality (XR) Training in the Construction Industry: A Content Review|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献122|
|P1385|Extended reality (XR)—A magic box of digitalization in driving sustainable development of the construction industry: A critical review|2024|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献123|
|P1386|Maturity Evaluation Methods for BIM-Based AR/VR in Construction Industry: A Literature Review|2023|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献124|
|P1387|Augmented reality in US Construction: Trends and future directions|2025|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献125|
|P1388|The Role of Augmented Reality (AR) in Enhancing Construction Site Visualization and Planning|2025|参考文献线索|D07,D08|[发现来源](https://www.mdpi.com/2079-9292/15/1/225)|参考索引发现|待核／未筛选|AR施工综述参考文献139|
|P1389|ProAssist|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1390|Ambient synthetic labels|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1391|EgoLongQA|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1392|Ego-CoMist|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1393|QICD|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1394|LiveCook|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1395|MMDuet2|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1396|ESTP-IT|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1397|Ego4D Narration Stream|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1398|GoalStep LiveChat|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1399|Proact-VL|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1400|Ego-EXTRA|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1401|WTaG|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1402|QEVD / FitCoach|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1403|Live-CC-5M|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1404|Live-WhisperX-526K|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1405|JoyAI-VL-Interaction|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1406|StreamingQA-120K|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1407|Streamo-Instruct-465K|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1408|Inf-Streams-Train|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1409|TimeChat-Online-139K|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1410|ROMA proactive|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1411|ThinkStream|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1412|ViSpeak-Instruct|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1413|SOVBench-T|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1414|RealTimeVideo-112K|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1415|SVBench|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1416|CogStream|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1417|EgoExoLearn|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1418|ENIGMA-360|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1419|HT-Step|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1420|HowToCaption|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1421|IMPACT|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1422|EgoPER|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1423|EPIC-Tent|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1424|IndustReal|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1425|EgoOops|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1426|Ego-MC-Bench|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1427|EgoServe|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1428|VIABench|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1429|OmniAssistBench|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1430|Omni-DuplexEval|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1431|HD-EPIC|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1432|InteractSpeech|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1433|Seamless Interaction|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1434|EgoCom|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1435|MMCSG|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1436|CrossTask|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1437|ViTT|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1438|GuideMe|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|
|P1439|Gander|待查|数据集/Benchmark线索|D07,D06|[发现来源](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|参考索引发现|待核／未筛选|Streaming Assistant Catalog|

## D08 建筑工程与 BIM（67）

|ID|研究|年份/发表状态|类型|方向标签|来源|调研用途|状态|候选来源|
|---|---|---|---|---|---|---|---|---|
|P008|IFC-Bench v2 / Agentic Search for BIM Information Extraction: Systematic Evaluation|2026 Automation in Construction；BIM QA|Benchmark|D08,D02|[论文 DOI](https://doi.org/10.1016/j.autcon.2026.107260) · [数据说明](https://huggingface.co/datasets/sylvainHellin/ifc-bench/blob/main/README.md)|属性、聚合、几何、缺失信息|初步分析|—|
|P009|BIM-Edit|2026 arXiv；IFC 编辑评测|Benchmark|D08,D05|[论文](https://arxiv.org/abs/2606.20146) · [任务数据](https://huggingface.co/datasets/BIM-Edit/BIM-Edit-Tasks)|增删改、几何/语义/拓扑|初步分析|—|
|P010|AEC-Bench|2026 arXiv；工程文档 Agent 评测|Benchmark|D08,D05|[论文](https://arxiv.org/abs/2603.29199) · [代码](https://github.com/nomic-ai/aec-bench) · [数据](https://huggingface.co/datasets/nomic-ai/aec-bench)|图纸、跨图纸、项目协调|初步分析|—|
|P024|BIM-ARDM|2022 Buildings|方法及人员实验|D08,D07,D06|[原始来源](https://doi.org/10.3390/buildings12020140)|真实建筑巡检人员实验|初步分析|—|
|P028|BIBIMBAP|2026 EC3 / 预印本|Benchmark|D08,D05|[原始来源](https://ec-3.org/publication/ec32026_271/)|IFC CRUD 编程评价|初步分析|—|
|P029|Production BIM Workflows Using Agentic Automation|2026 Buildings|Benchmark/方法|D08,D05|[原始来源](https://www.mdpi.com/2075-5309/16/21/4183)|生产 BIM 工作流|初步分析|—|
|P031|BIMgent / Generating Building Information Models via computer-use agents|2026 在线发表 / 2027 卷期；2025 workshop|方法/Benchmark|D08,D05|[期刊](https://doi.org/10.1016/j.autcon.2026.107302) · [代码](https://github.com/ZihanDDD/BIMgent)|平面图到 BIM GUI 建模|初步分析|—|
|P034|OBRNIT: Ontology for BIM-Based Robotic Navigation and Inspection Tasks|2024 Buildings|方法及实验|D08,D03|[原始来源](https://www.mdpi.com/2075-5309/14/8/2274)|BIM 导航与巡检本体|初步分析|—|
|P035|Mixed Reality Assembly Orchestration for cross-laminated timber construction driven by zero-shot vision and LLM-based reasoning|2026 Automation in Construction|方法及实验|D08,D07,D04|[原始来源](https://www.sciencedirect.com/science/article/pii/S0926580526003468)|BIM+视觉+LLM+MR+执行|初步分析|—|
|P036|Automating on-site object inspection with a quadruped robot and BIM|2025/2026 期刊条目（卷期待核实）|方法及实验|D08,D03|[原始来源](https://www.sciencedirect.com/science/article/pii/S0926580525006119)|现场自动巡检|初步分析|—|
|P037|MAESTRO: Fine-Tuned Multiagent Large Action Model-Based GenAI Assistant Integrating IoT Sensing, Smart Control, and Extended Reality for Human-Building Interaction|2026 ASCE|方法及实验|D08,D07,D05|[原始来源](https://doi.org/10.1061/JCCEE5.CPENG-7915)|XR 建筑交互 Agent|初步分析|—|
|P039|UndergrBench: Multimodal large language model benchmark for intelligent construction in underground engineering|2026 Automation in Construction|Benchmark|D08,D02|[原始来源](https://www.sciencedirect.com/science/article/pii/S0926580526002384)|地下工程 MLLM 能力评测|初步分析|—|
|P040|ConstrucSim: A Reproducible Platform for Dexterous Humanoid Robot Perception, Planning, and Contact in Construction|2026 ASCE|平台|D08,D01|[原始来源](https://doi.org/10.1061/9780784486979.005)|施工机器人感知、规划及接触|初步分析|—|
|P041|Enabling spatial intelligence in the AEC lifecycle: a framework and review of large language models|2026 Artificial Intelligence Review|综述|D08|[原始来源](https://doi.org/10.1007/s10462-026-11737-w)|AEC 空间智能综述|初步分析|—|
|P042|Vision-language model-based intelligent assistant for onsite construction safety inspection|2026 Automation in Construction（DOI 年 2025）|方法及实验|D08,D07|[原始来源](https://doi.org/10.1016/j.autcon.2025.106728)|现场安全巡检助手|初步分析|—|
|P043|SafeBuild-Bench: A Temporal-Robust Construction Safety Benchmark with Graph-Enhanced Data Mining|2026 KDD|Benchmark|D08,D02|[原始来源](https://doi.org/10.1145/3770855.3817581)|施工安全时序/站点泛化|初步分析|—|
|P044|AI Agent Framework Research for Dynamic BIM Query via Retrieval-Augmented Code Generation for IFC|2026 Buildings|方法及实验|D08,D05|[原始来源](https://www.mdpi.com/2075-5309/16/14/2786)|BIM 查询工具与纠错|初步分析|—|
|P051|Comprehensive benchmark of large language models for construction engineering and management (CemEval)|2026|Benchmark|D08|[原始/项目来源](https://www.sciencedirect.com/science/article/pii/S0926580526003420)|工程管理知识、规范和推理；非闭环作业|来源初筛|—|
|P098|Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework|2025/2026期刊；2024预印本|方法及实验|D08,D05|[来源](https://doi.org/10.1061/JCCEE5.CPENG-6386)|自然语言生成建筑模型、规则检查反馈|来源初筛|—|
|P099|Investigating the Use of ChatGPT for the Scheduling of Construction Projects|2023|方法及实验|D08,D04|[来源](https://www.mdpi.com/2075-5309/13/4/857)|工程任务分解、资源与进度计划|来源初筛|—|
|P101|A review of LLMs and their applications in the architecture, engineering and construction industry|2025|综述|D08|[来源](https://link.springer.com/article/10.1007/s10462-025-11241-7)|AEC领域任务与参考文献追踪|来源初筛|—|
|P102|Evaluating AI-Generated Durations in Construction Scheduling Using Language Models: Insights from Industry Survey on Adoption, Challenges, and Future Prospects|2026|人员调查|D08,D04|[来源](https://doi.org/10.1061/9780784486962.043)|施工计划工期评价、专业人员调查|来源初筛|—|
|P103|Artificial Intelligence in Construction Project Management: A Systematic Literature Review of Cost, Time, and Safety Management|2026|综述|D08|[来源](https://www.mdpi.com/2075-5309/16/5/1061)|成本、时间、安全相关任务发现|来源初筛|—|
|P177|A Metadata-Grounded LLM Framework for Conversational BIM Information Retrieval in Immersive VR Environments|2026 Buildings|方法及Benchmark|D08,D07|[来源](https://doi.org/10.3390/buildings16163168)|Unity/VR/BIM查询，公开元素ID真值与评测数据|来源初筛|新检索|
|P178|Qwen-BIM: developing large language model for BIM-based design with domain-specific benchmark and dataset|2026预印本|Benchmark/数据集|D08|[来源](https://arxiv.org/abs/2602.20812)|BIM设计能力评价及数据|来源初筛|新检索|
|P179|BIMCoder: A Comprehensive Large Language Model Fusion Framework for Natural Language-Based BIM Information Retrieval|2025 Applied Sciences|方法/数据|D08,D05|[来源](https://www.mdpi.com/2076-3417/15/14/7647)|自然语言与结构化BIM查询对|来源初筛|新检索|
|P180|Evaluating large language models (LLMs) for semantic interpretation of IFC-based BIM data|2026 Automation in Construction|方法及评价|D08|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580526001202)|IFC文本语义解析|来源初筛|新检索|
|P181|BuildingGPT: Query building semantic data using large language models and vector-graph retrieval-augmented generation|2025/2026期刊|方法及评价|D08|[来源](https://www.sciencedirect.com/science/article/pii/S0360132325013253)|建筑语义设备查询|来源初筛|新检索|
|P182|BuildingGPT2: Enhancing LLM-based building data query with chain-of-thought, retrieval-augmented generation, and fine-tuning|2025/2026期刊|方法及评价|D08|[来源](https://www.sciencedirect.com/science/article/pii/S0926580525007782)|Brick语义、RAG及微调；BuildingGPT衍生|来源初筛|新检索|
|P183|IFC-QA: A Benchmark for Evaluating LLM Reliability over Industrial Building Information Models|2026 AI4X|会议短文/Benchmark候选|D08|[来源](https://openreview.net/forum?id=H6vTDjJMZ9)|工业IFC可靠性；论文规模待查|来源初筛|新检索|
|P184|Enhancing usability and attention alignment in AR-based construction assistance through formative multimodal evaluation|2026期刊|人员实验|D08,D07|[来源](https://www.sciencedirect.com/science/article/pii/S0360835226006601)|施工AR指导、眼动与可用性|来源初筛|新检索|
|P186|BIM-based indoor path planning considering obstacles|2017 ISPRS Annals|方法及实验|D08,D03|[来源](https://isprs-annals.copernicus.org/articles/IV-2-W4/417/2017/)|IFC多楼层障碍路径|来源初筛|新检索|
|P187|Indoor navigation supported by the Industry Foundation Classes (IFC): A survey|2021期刊|综述|D08,D03|[来源](https://www.sciencedirect.com/science/article/pii/S0926580520310165)|IFC导航表示及路径算法|来源初筛|新检索|
|P188|Bridging BIM and Path-Finding Algorithms: A Systematic Review and Analysis of Escape Route Generation|2026 Sustainability|综述|D08,D03|[来源](https://www.mdpi.com/2071-1050/18/20/10490)|BIM疏散路径与数据质量|来源初筛|新检索|
|P189|Indoor navigation and information sharing for collaborative fire emergency response with BIM and multi-user networking|2023 Automation in Construction|方法及实验|D08,D03,D06|[来源](https://www.sciencedirect.com/science/article/pii/S0926580523000419)|定位、导航、多人员信息共享|来源初筛|新检索|
|P190|The IFC-based path planning for 3D indoor spaces|2012/2013期刊|方法及实验|D08,D03|[来源](https://www.sciencedirect.com/science/article/pii/S1474034612000948)|IFC三维路径|来源初筛|新检索|
|P192|SCAle-BEM: self- and cross-consistent agentic LLM/VLM framework for geometry identification and automated building energy modeling|2026期刊|方法/Benchmark|D08,D02|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0378778826013745)|视觉几何识别、约束审核与建模|来源初筛|新检索|
|P193|Large language model-based agent Schema and library for automated building energy analysis and modeling|2025 Automation in Construction|方法/框架|D08|[来源](https://www.sciencedirect.com/science/article/pii/S0926580525002845)|建筑能耗Agent接口与任务|来源初筛|新检索|
|P194|LLM-BEM-engineer: a large language model-based multi-agent AI engineer for automated building energy modeling and analysis|2026期刊|方法/Benchmark|D08|[来源](https://www.sciencedirect.com/science/article/pii/S1474034626009018)|建筑能耗验证数据|来源初筛|新检索|
|P195|Hilti x Trimble SLAM Challenge 2026|2026|挑战/数据集（非独立论文已核）|D08,D02,D03|[来源](https://huggingface.co/datasets/Hilti-Research/hilti-trimble-slam-challenge-2026)|施工现场多楼层定位与参考轨迹|来源初筛|新检索|
|P196|AssetOpsBench|年份待核对|项目/Benchmark|D08,D05|[来源](https://github.com/IBM/AssetOpsBench)|设备运维、工单、IoT和多Agent|来源初筛|新检索|
|P197|CladBench|2026|项目/Benchmark（出版状态待核）|D08|[来源](https://github.com/cladbrain/cladbench)|建成环境专业问答|来源初筛|新检索|
|P242|Dynamic prompt-based virtual assistant framework for BIM information search|2023 Automation in Construction|方法及实验|D08,D05|[来源](https://doi.org/10.1016/j.autcon.2023.105067)|BIM-GPT/BIMS-GPT自然语言查询；预印本2304.09333|来源初筛|C120|
|P243|Multi-agent large language model framework for code-compliant automated design of reinforced concrete structures|2025 Automation in Construction|方法及实验|D08,D05|[来源](https://www.sciencedirect.com/science/article/pii/S0926580525003711)|结构设计、多Agent及规范验证|来源初筛|C123|
|P244|EPlus-LLM: A large language model-based computing platform for automated building energy modeling|2024 Applied Energy|方法及实验|D08,D05|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0306261924008146)|自然语言建筑能耗建模|来源初筛|C124|
|P245|Automated detailing of exterior walls using NADIA: Natural-language-based architectural detailing through interaction with AI|2024|方法及实验|D08,D05|[来源](https://www.sciencedirect.com/science/article/abs/pii/S1474034624001800)|BIM外墙构造细化与自然语言交互|来源初筛|C125|
|P251|A GPT-Powered Assistant for Real-Time Interaction with Building Information Models|2024 Buildings|方法及实验|D08,D05|[来源](https://www.mdpi.com/2075-5309/14/8/2499)|实时BIM交互|来源初筛|新检索|
|P252|Verification-driven closed-loop multi-agent large language model framework for code-compliant structural design|2026预印本|方法及实验|D08,D05|[来源](https://arxiv.org/abs/2608.07978)|闭环结构设计与验证|来源初筛|新检索|
|P253|A Lightweight Multi-Agent Framework for Automated Concrete Barrier Design|2026预印本|方法及实验|D08,D05|[来源](https://arxiv.org/abs/2606.12040)|结构设计自动化与规范|来源初筛|新检索|
|P261|CEQuest: Benchmarking Large Language Models for Construction Estimation|2025预印本|Benchmark|D08|[来源](https://arxiv.org/abs/2508.16081)|施工图解读与工程估算|来源初筛|C122|
|P264|An agentic AI-enabled physics-informed machine learning framework for grid-interactive, decarbonized building operations|2026|方法/Benchmark|D08,D05|[论文](https://www.sciencedirect.com/science/article/pii/S2666792426000120)|建筑能耗多Agent、工具选择、参数和运行效率评价；仅摘要可见|来源初筛|新检索|
|P1310|Dataset and benchmark for as-built BIM reconstruction from real-world point cloud (BIMNet)|2025|Benchmark/数据集|D08,D02|[检索链接](https://doi.org/10.1016/j.autcon.2025.106096)|关键词检索发现|待核／未筛选|直接检索|
|P1311|From Measured Geometry to Editable BIM: A Representation-Centered Review of Existing-Building Scan-to-BIM Reconstruction|2026|综述|D08,D02|[检索链接](https://www.mdpi.com/2075-5309/16/20/4095)|关键词检索发现|待核／未筛选|直接检索|
|P1312|Indoor scan-to-BIM automation: From mobile perception to 3D building modelling|2026|综述|D08,D02|[检索链接](https://www.sciencedirect.com/science/article/pii/S092658052500771X)|关键词检索发现|待核／未筛选|直接检索|
|P1313|Indoor 3D point cloud reconstruction for scan-to-BIM automation|2026|综述/方法线索|D08,D02|[检索链接](https://www.sciencedirect.com/science/article/pii/S0926580526000944)|关键词检索发现|待核／未筛选|直接检索|
|P1314|Semantic annotation of 3D point clouds via label transfer from BIM models for AEC applications|2026|方法|D08,D02|[检索链接](https://www.sciencedirect.com/science/article/pii/S2590123026018293)|关键词检索发现|待核／未筛选|直接检索|
|P1315|Bridging the BIM-to-scan gap: Physically grounded virtual scanning and hierarchical unsupervised domain adaptation for point cloud semantic segmentation|2026|方法|D08,D02|[检索链接](https://www.sciencedirect.com/science/article/pii/S0926580526003997)|关键词检索发现|待核／未筛选|直接检索|
|P1316|OpenConstruction: A Systematic Synthesis of Open Visual Data Sets for Data-Centric Intelligence in Construction Monitoring|2026|综述/数据集索引|D08,D02|[检索链接](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7313)|关键词检索发现|待核／未筛选|直接检索|
|P1317|Are large pre-trained vision language models effective construction safety inspectors (ConstructionSite 10k)|2026|Benchmark/数据集|D08,D02|[检索链接](https://doi.org/10.1017/dce.2026.10044)|关键词检索发现|待核／未筛选|直接检索|
|P1318|Leveraging large language models for BIM-based automated compliance checking|2026|方法/实验|D08,D05|[检索链接](https://doi.org/10.1016/j.autcon.2025.106707)|关键词检索发现|待核／未筛选|直接检索|
|P1319|Automated Compliance Checking for BIM Models via a Large Language Model–Driven BIM-to-Text Paradigm|2026|方法/实验|D08,D05|[检索链接](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7613)|关键词检索发现|待核／未筛选|直接检索|
|P1320|Enabling large language models for automated compliance checking of BIM models in architectural engineering through semantic modelling and linking|2026|方法/实验|D08,D05|[检索链接](https://doi.org/10.1108/ECAM-09-2025-1438)|关键词检索发现|待核／未筛选|直接检索|
|P1321|Automating geometry-intensive compliance checking in BIM: Graph-based semantic reasoning framework|2026|Benchmark/方法|D08,D02,D05|[检索链接](https://www.sciencedirect.com/science/article/pii/S0926580526002797)|关键词检索发现|待核／未筛选|直接检索|
|P1322|BIM-AuditBench: A Granularity-Controlled Benchmark for Evaluating Large Language Models in BIM-based Code Compliance Checking|2026|预印本/Benchmark|D08,D05|[检索链接](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7656177)|关键词检索发现|待核／未筛选|直接检索|
|P1323|The Hilti SLAM Challenge Dataset|2022|数据集/Benchmark|D08,D03|[检索链接](https://ieeexplore.ieee.org/document/9797800/)|关键词检索发现|待核／未筛选|直接检索|
|P1324|Hilti SLAM Challenge 2023: Benchmarking Single + Multi-session SLAM across Sensor Constellations in Construction|2024|数据集/Benchmark|D08,D03|[检索链接](https://doi.org/10.1109/lra.2024.3421791)|关键词检索发现|待核／未筛选|直接检索|
|P1325|A large language model-based building operation and maintenance information query|2025|方法/实验|D08,D05|[检索链接](https://www.sciencedirect.com/science/article/pii/S0378778825002452)|关键词检索发现|待核／未筛选|直接检索|

## 版本关联及待核问题

- P008：IFC-Bench v1 [2025 原始研究](https://ec-3.org/publication/EC32025_265/) 与 [adaptive exploration 预印本](https://arxiv.org/abs/2605.01698) 为同系列版本，保留主编号；版本统计与答案修订见 LiteratureAnalysis.md。
- P066/P067 等衍生数据和框架版本不等同独立研究方向；准确版本关系以原文为准。LIBERO/Plus、RoboCasa/365、ALFRED/DialFRED 等分别标记扩展来源。
- 编号唯一性不等于 DOI 严格去重；后续须核对全部 DOI、arXiv 与正式版本，且不得以本索引宣称文献饱和。

- P258 AgentBench FC 为 P022 的函数调用扩展；P256 AI2-THOR 是独立环境，与 P061 ALFWorld 有环境依赖关系，不能因项目出版物页面相同而合并。

- P210 Q-Spatial Bench 的 Q-Spatial++ 是官方数据划分，不单列 P 编号；[数据集说明](https://huggingface.co/datasets/andrewliao11/Q-Spatial-Bench/blob/main/README.md)。
