# Agent Benchmark 文献总索引

更新：2026-12-10。主索引 264 条（P001–P264），包含论文、挑战、数据集、项目与综述；不是 264 个独立 Benchmark。P 编号永久稳定。每条只在其主方向出现一次，次方向以标签表示。P001–P044 有初步分析；P005 含部分源码核查；P045–P264 仅来源初筛，未逐项全文精读；未确认的年份、出版状态、版本关系仍需核对。完整检索记录见 [Search/KeywordSearch.md](Search/KeywordSearch.md)、[Search/SourceScreening.md](Search/SourceScreening.md)，未核候选见 [Search/CandidateQueue.md](Search/CandidateQueue.md)。

## D01 综合具身智能（17）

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

## D02 空间理解与空间数据（54）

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

## D03 空间导航与环境（31）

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

## D04 任务规划（26）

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

## D05 任务执行、工具与安全（44）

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

## D06 人机协同（22）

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

## D07 AR/VR 与人员作业（19）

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

## D08 建筑工程与 BIM（51）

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

## 版本关联及待核问题

- P008：IFC-Bench v1 [2025 原始研究](https://ec-3.org/publication/EC32025_265/) 与 [adaptive exploration 预印本](https://arxiv.org/abs/2605.01698) 为同系列版本，保留主编号；版本统计与答案修订见 LiteratureAnalysis.md。
- P066/P067 等衍生数据和框架版本不等同独立研究方向；准确版本关系以原文为准。LIBERO/Plus、RoboCasa/365、ALFRED/DialFRED 等分别标记扩展来源。
- 编号唯一性不等于 DOI 严格去重；后续须核对全部 DOI、arXiv 与正式版本，且不得以本索引宣称文献饱和。

- P258 AgentBench FC 为 P022 的函数调用扩展；P256 AI2-THOR 是独立环境，与 P061 ALFWorld 有环境依赖关系，不能因项目出版物页面相同而合并。

- P210 Q-Spatial Bench 的 Q-Spatial++ 是官方数据划分，不单列 P 编号；[数据集说明](https://huggingface.co/datasets/andrewliao11/Q-Spatial-Bench/blob/main/README.md)。
