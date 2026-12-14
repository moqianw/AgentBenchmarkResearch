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

## 建筑、AR/VR、空间数据与其他关键词发现

直接检索、施工AR综述参考文献和流式助理数据集目录合计读取 131 条线索，新增 130 条，完全相同题名或已登记直接链接 1 条。来自综述/数据目录的记录保留发现页链接与参考文献编号，未冒充原始链接。数据集别名或独立版本可能有重合，尚未筛选。

|新增编号|题名|发现来源|
|---|---|---|
|P1310|Dataset and benchmark for as-built BIM reconstruction from real-world point cloud (BIMNet)|[直接检索](https://doi.org/10.1016/j.autcon.2025.106096)|
|P1311|From Measured Geometry to Editable BIM: A Representation-Centered Review of Existing-Building Scan-to-BIM Reconstruction|[直接检索](https://www.mdpi.com/2075-5309/16/20/4095)|
|P1312|Indoor scan-to-BIM automation: From mobile perception to 3D building modelling|[直接检索](https://www.sciencedirect.com/science/article/pii/S092658052500771X)|
|P1313|Indoor 3D point cloud reconstruction for scan-to-BIM automation|[直接检索](https://www.sciencedirect.com/science/article/pii/S0926580526000944)|
|P1314|Semantic annotation of 3D point clouds via label transfer from BIM models for AEC applications|[直接检索](https://www.sciencedirect.com/science/article/pii/S2590123026018293)|
|P1315|Bridging the BIM-to-scan gap: Physically grounded virtual scanning and hierarchical unsupervised domain adaptation for point cloud semantic segmentation|[直接检索](https://www.sciencedirect.com/science/article/pii/S0926580526003997)|
|P1316|OpenConstruction: A Systematic Synthesis of Open Visual Data Sets for Data-Centric Intelligence in Construction Monitoring|[直接检索](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7313)|
|P1317|Are large pre-trained vision language models effective construction safety inspectors (ConstructionSite 10k)|[直接检索](https://doi.org/10.1017/dce.2026.10044)|
|P1318|Leveraging large language models for BIM-based automated compliance checking|[直接检索](https://doi.org/10.1016/j.autcon.2025.106707)|
|P1319|Automated Compliance Checking for BIM Models via a Large Language Model–Driven BIM-to-Text Paradigm|[直接检索](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7613)|
|P1320|Enabling large language models for automated compliance checking of BIM models in architectural engineering through semantic modelling and linking|[直接检索](https://doi.org/10.1108/ECAM-09-2025-1438)|
|P1321|Automating geometry-intensive compliance checking in BIM: Graph-based semantic reasoning framework|[直接检索](https://www.sciencedirect.com/science/article/pii/S0926580526002797)|
|P1322|BIM-AuditBench: A Granularity-Controlled Benchmark for Evaluating Large Language Models in BIM-based Code Compliance Checking|[直接检索](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7656177)|
|P1323|The Hilti SLAM Challenge Dataset|[直接检索](https://ieeexplore.ieee.org/document/9797800/)|
|P1324|Hilti SLAM Challenge 2023: Benchmarking Single + Multi-session SLAM across Sensor Constellations in Construction|[直接检索](https://doi.org/10.1109/lra.2024.3421791)|
|P1325|A large language model-based building operation and maintenance information query|[直接检索](https://www.sciencedirect.com/science/article/pii/S0378778825002452)|
|P1326|A Systematic Literature Review of Augmented Reality’s Development in Construction|[直接检索](https://doi.org/10.3390/electronics15010225)|
|P1327|Augmented reality-based guidance in product assembly and maintenance/repair perspective: A state of the art review on challenges and opportunities|[直接检索](https://www.sciencedirect.com/science/article/pii/S0957417422020012)|
|P1328|A systematic review of different adoption strategies for augmented reality in maintenance: bridging theory and practice|[直接检索](https://link.springer.com/article/10.1007/s42452-025-07968-1)|
|P1329|A Framework to Establish an Assistance System by Using Reality Technology in Maintenance|[直接检索](https://www.sciencedirect.com/science/article/pii/S2212827121010015)|
|P1330|IndEgo: A Dataset of Industrial Scenarios and Collaborative Work for Egocentric Assistants|[直接检索](https://proceedings.neurips.cc/paper_files/paper/2025/hash/8e5dc5969a6174fcaaececd890c7f59b-Abstract-Datasets_and_Benchmarks_Track.html)|
|P1331|The Effect of Augmented Reality on Performance, Task Loading, and Situational Awareness in Construction Inspection Tasks|[直接检索](https://doi.org/10.1145/3677386.3682082)|
|P1332|Exploring the Construction Task Performance and Cognitive Workload of Augmented Reality-Assisted Rebar Inspection Tasks|[直接检索](https://doi.org/10.1061/9780784482865.048)|
|P1333|Risk awareness assessment of construction workers wearing AR head-mounted displays using EEG signals|[直接检索](https://www.sciencedirect.com/science/article/abs/pii/S0022437525001562)|
|P1334|Evaluation of Trade-Offs in Augmented Reality Head-Mounted Displays for Construction Assembly: Task Performance and Cognitive and Physical Ergonomics|[直接检索](https://doi.org/10.1061/JAEIED.AEENG-2120)|
|P1335|Intelligent Automation for Embodied Benchmark Construction: Pipelines, Embodiments, Simulators, and Trends|[直接检索](https://arxiv.org/abs/2606.12207)|
|P1336|Do World Models Make Better Robots? A Survey of Evaluation Benchmarks for Predictive Embodied Intelligence|[直接检索](https://arxiv.org/abs/2609.29669)|
|P1337|Spatial intelligence in vision-language models: a comprehensive survey|[直接检索](https://link.springer.com/article/10.1007/s10462-026-11671-x)|
|P1338|Video-MSR: Benchmarking Multi-hop Spatial Reasoning Capabilities of MLLMs|[直接检索](https://arxiv.org/abs/2601.09430)|
|P1339|OVO-S-Bench: A Hierarchical Benchmark for Streaming Spatial Intelligence in Multimodal LLMs|[直接检索](https://github.com/InternLM/OVO-S-Bench)|
|P1340|Embodied Arena: A Comprehensive, Unified, and Evolving Evaluation Platform for Embodied AI|[综述索引](https://arxiv.org/abs/2509.15273)|
|P1341|RoboVerse|[综述索引](https://arxiv.org/abs/2504.18904)|
|P1342|GRUtopia / InternUtopia|[综述索引](https://arxiv.org/abs/2407.10943)|
|P1343|MolmoSpaces|[综述索引](https://arxiv.org/abs/2602.11337)|
|P1344|ProcTHOR|[综述索引](https://arxiv.org/abs/2206.06994)|
|P1345|Ai2 VLA Evaluation Harness (vla-eval)|[综述索引](https://arxiv.org/abs/2603.13966)|
|P1346|IR-SIM|[综述索引](https://arxiv.org/abs/2606.08729)|
|P1347|Datasets, Benchmarks and Data Engines for VLA models|[综述索引](https://arxiv.org/abs/2604.23001)|
|P1348|When the World Is the Test Suite: Agentic Intelligence for the Physical World|[综述索引](https://arxiv.org/abs/2611.22291)|
|P1349|How Should World Models Be Evaluated for Embodied Decision-Making?|[综述索引](https://arxiv.org/abs/2606.15032)|
|P1350|Design Assessment in Virtual and Mixed Reality Environments: Comparison of Novices and Experts|[AR施工综述参考文献23](https://www.mdpi.com/2079-9292/15/1/225)|
|P1351|Smart Facility Management System Based on Open BIM and Augmented Reality Technology|[AR施工综述参考文献24](https://www.mdpi.com/2079-9292/15/1/225)|
|P1352|Potentials of Augmented Reality in a BIM Based Building Submission Process|[AR施工综述参考文献25](https://www.mdpi.com/2079-9292/15/1/225)|
|P1353|A Research Framework of Mitigating Construction Accidents in High-Rise Building Projects via Integrating Building Information Modeling with Emerging Digital Technologies|[AR施工综述参考文献26](https://www.mdpi.com/2079-9292/15/1/225)|
|P1354|Barriers to Digital Technology Deployment in Value Management Practice|[AR施工综述参考文献28](https://www.mdpi.com/2079-9292/15/1/225)|
|P1355|Unmanned Aerial Vehicle (UAV) path planning and control assisted by Augmented Reality (AR): The case of indoor drones|[AR施工综述参考文献29](https://www.mdpi.com/2079-9292/15/1/225)|
|P1356|Low-cost mobile augmented reality service for building information modeling|[AR施工综述参考文献30](https://www.mdpi.com/2079-9292/15/1/225)|
|P1357|Proposal for the Deployment of an Augmented Reality Tool for Construction Safety Inspection|[AR施工综述参考文献31](https://www.mdpi.com/2079-9292/15/1/225)|
|P1358|Use of augmented reality technology to enhance comprehension of construction assemblies|[AR施工综述参考文献32](https://www.mdpi.com/2079-9292/15/1/225)|
|P1359|BIM Integration in Augmented Reality Model|[AR施工综述参考文献33](https://www.mdpi.com/2079-9292/15/1/225)|
|P1360|From BIM to metaverse for AEC industry|[AR施工综述参考文献34](https://www.mdpi.com/2079-9292/15/1/225)|
|P1361|Sensory augmentation for subsea robot teleoperation|[AR施工综述参考文献35](https://www.mdpi.com/2079-9292/15/1/225)|
|P1362|Feasibility of augmented reality technology for communication in the construction industry|[AR施工综述参考文献36](https://www.mdpi.com/2079-9292/15/1/225)|
|P1363|Cognitive ergonomics-based Augmented Reality application for construction performance|[AR施工综述参考文献37](https://www.mdpi.com/2079-9292/15/1/225)|
|P1364|Advancing the Decarbonization of the Construction Sector: Lifecycle Quality and Performance Assurance of Nearly Zero-Energy Buildings|[AR施工综述参考文献68](https://www.mdpi.com/2079-9292/15/1/225)|
|P1365|Using a hybrid method to assess the consequence of hazards on the project success factors|[AR施工综述参考文献69](https://www.mdpi.com/2079-9292/15/1/225)|
|P1366|Augmented Reality Framework for Retrieving Information of Moving Objects on Construction Sites|[AR施工综述参考文献70](https://www.mdpi.com/2079-9292/15/1/225)|
|P1367|Exploring Georeferenced Augmented Reality for Architectural Visualization with Unmanned Aerial Vehicles|[AR施工综述参考文献71](https://www.mdpi.com/2079-9292/15/1/225)|
|P1368|Scene Understanding for Dimensional Compliance Checks in Mixed-Reality|[AR施工综述参考文献73](https://www.mdpi.com/2079-9292/15/1/225)|
|P1369|Exploring Disciplinary Technologies for Increased Accessibility in the Civil Engineering and Construction Industry: Starting the Conversation|[AR施工综述参考文献74](https://www.mdpi.com/2079-9292/15/1/225)|
|P1370|Rethinking Digital Construction: A Collaborative Future of Humans, Machines and Craft|[AR施工综述参考文献75](https://www.mdpi.com/2079-9292/15/1/225)|
|P1371|Augmenting Blueprints: A Mobile AR Viewer for Architectural Prototypes|[AR施工综述参考文献76](https://www.mdpi.com/2079-9292/15/1/225)|
|P1372|Hmds for Augmented Reality In Aeco: Fundamental Features for Device Selection|[AR施工综述参考文献77](https://www.mdpi.com/2079-9292/15/1/225)|
|P1373|The rise of digitalization in constructions: State-of-the-art in the use of sensing technology for advanced building-assistance systems|[AR施工综述参考文献78](https://www.mdpi.com/2079-9292/15/1/225)|
|P1374|A Reconstruction of the Shrine of the Prophet Nahum: An Analysis of 3D Documentation Methods and Data Transfer Technology for Virtual and Augmented Realities|[AR施工综述参考文献79](https://www.mdpi.com/2079-9292/15/1/225)|
|P1375|Conceptual model of fault analysis for buildings based in WSN, BIM and mobile augmented reality|[AR施工综述参考文献80](https://www.mdpi.com/2079-9292/15/1/225)|
|P1376|Implementation of augmented reality in BIM-enabled construction projects: A bibliometric literature review and a case study from China|[AR施工综述参考文献114](https://www.mdpi.com/2079-9292/15/1/225)|
|P1377|Unlocking the Potential of Digital Twins in Construction: A Systematic and Quantitative Review Using Text Mining|[AR施工综述参考文献115](https://www.mdpi.com/2079-9292/15/1/225)|
|P1378|Quantifying the Impact of Technology Utilization on Schedule and Cost Performance in Construction Projects|[AR施工综述参考文献116](https://www.mdpi.com/2079-9292/15/1/225)|
|P1379|Augmented Reality in the Construction Industry: An Industry’s Perspective of Its Users, Phases, and Future Trends|[AR施工综述参考文献117](https://www.mdpi.com/2079-9292/15/1/225)|
|P1380|Digital Twins in Construction: Architecture, Applications, Trends and Challenges|[AR施工综述参考文献118](https://www.mdpi.com/2079-9292/15/1/225)|
|P1381|Prospective Directions in the Computer Systems Industry Foundation Classes (IFC) for Shaping Data Exchange in the Sustainability and Resilience of Cities|[AR施工综述参考文献119](https://www.mdpi.com/2079-9292/15/1/225)|
|P1382|Investigating the influence of ict application in construction jobsites: A systematic review and bibliometric analysis|[AR施工综述参考文献120](https://www.mdpi.com/2079-9292/15/1/225)|
|P1383|Developing an integrated digital delivery framework for designing and planning construction projects: A review of interoperable digital technologies|[AR施工综述参考文献121](https://www.mdpi.com/2079-9292/15/1/225)|
|P1384|Extended Reality (XR) Training in the Construction Industry: A Content Review|[AR施工综述参考文献122](https://www.mdpi.com/2079-9292/15/1/225)|
|P1385|Extended reality (XR)—A magic box of digitalization in driving sustainable development of the construction industry: A critical review|[AR施工综述参考文献123](https://www.mdpi.com/2079-9292/15/1/225)|
|P1386|Maturity Evaluation Methods for BIM-Based AR/VR in Construction Industry: A Literature Review|[AR施工综述参考文献124](https://www.mdpi.com/2079-9292/15/1/225)|
|P1387|Augmented reality in US Construction: Trends and future directions|[AR施工综述参考文献125](https://www.mdpi.com/2079-9292/15/1/225)|
|P1388|The Role of Augmented Reality (AR) in Enhancing Construction Site Visualization and Planning|[AR施工综述参考文献139](https://www.mdpi.com/2079-9292/15/1/225)|
|P1389|ProAssist|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1390|Ambient synthetic labels|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1391|EgoLongQA|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1392|Ego-CoMist|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1393|QICD|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1394|LiveCook|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1395|MMDuet2|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1396|ESTP-IT|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1397|Ego4D Narration Stream|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1398|GoalStep LiveChat|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1399|Proact-VL|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1400|Ego-EXTRA|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1401|WTaG|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1402|QEVD / FitCoach|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1403|Live-CC-5M|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1404|Live-WhisperX-526K|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1405|JoyAI-VL-Interaction|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1406|StreamingQA-120K|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1407|Streamo-Instruct-465K|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1408|Inf-Streams-Train|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1409|TimeChat-Online-139K|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1410|ROMA proactive|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1411|ThinkStream|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1412|ViSpeak-Instruct|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1413|SOVBench-T|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1414|RealTimeVideo-112K|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1415|SVBench|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1416|CogStream|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1417|EgoExoLearn|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1418|ENIGMA-360|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1419|HT-Step|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1420|HowToCaption|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1421|IMPACT|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1422|EgoPER|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1423|EPIC-Tent|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1424|IndustReal|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1425|EgoOops|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1426|Ego-MC-Bench|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1427|EgoServe|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1428|VIABench|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1429|OmniAssistBench|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1430|Omni-DuplexEval|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1431|HD-EPIC|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1432|InteractSpeech|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1433|Seamless Interaction|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1434|EgoCom|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1435|MMCSG|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1436|CrossTask|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1437|ViTT|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1438|GuideMe|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|
|P1439|Gander|[Streaming Assistant Catalog](https://hellomuffin.github.io/streaming-assistant-datasets/catalog/)|

|既有编号|题名|发现来源|
|---|---|---|
|P1065|From Where Things Are to What They Are For: Benchmarking Spatial-Functional Intelligence in Multimodal LLMs (SFI-Bench)|直接检索|

检索关键词：construction building BIM benchmark dataset facility management intelligent agent augmented reality inspection worker human factors; BIM indoor navigation benchmark dataset scan to BIM semantic building indoor localization; augmented reality assembly maintenance task assistance user study mixed reality construction task guidance; egocentric procedural task assistance benchmark datasets proactive wearable assistant; construction site robotics benchmark data Hilti SLAM; LLM construction agent benchmark building operations HVAC facility management; BIM code compliance LLM benchmark; spatial intelligence benchmark survey; embodied AI benchmark construction pipeline。未穷尽综述全部参考文献和数据库命中结果。
