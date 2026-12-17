# 建筑巡检科研阅读待办

只列核心文献；第一批用于定义巡检任务、环境、Agent接口、数据和评价，不代表固定数量或完整证据核验。阅读时记录输入、动作/工具、输出、成功条件、真值、实验设计、数据许可及未覆盖问题。

## 第一批（18）

- [ ] BI018 · [Construction inspection & monitoring with quadruped robots in future human-robot teaming: A preliminary study](https://doi.org/10.1016/j.jobe.2022.105814) — 任务/协同；从真实巡检人员工作过程提取任务、责任、顺序及机器人辅助流程；优先提取BPMN与专家验证
- [ ] BI005 · [Automated facility inspection using robotics and BIM: A knowledge-driven approach](https://doi.org/10.1016/j.aei.2022.101838) — 任务/规划；iSTA场景任务智能体本体可用于定义任务条件、对象及执行能力；优先提取知识结构
- [ ] P034 · [OBRNIT: Ontology for BIM-Based Robotic Navigation and Inspection Tasks](https://www.mdpi.com/2075-5309/14/8/2274) — 任务/导航；OBRNIT直接描述建筑、机器人、导航及检查任务概念，适合任务与环境表示
- [ ] BI052 · [Proposing a Quality Inspection Process Model Using Advanced Technologies for the Transition to Smart Building Construction](https://www.mdpi.com/2071-1050/15/1/815) — 任务/流程；质量检查过程和BIM API建模；关注检查项、规则、流程及完成条件，注意瓷砖案例范围
- [ ] BI017 · [Natural language-extracted and BIM-referenced knowledge base for construction quality inspection via augmented reality](https://www.sciencedirect.com/science/article/pii/S0926580525005400) — 任务/规则/协同；把自然语言规范关联BIM并通过AR查询，适合构建检查项与现场指导知识
- [ ] P036 · [Automating on-site object inspection with a quadruped robot and BIM](https://www.sciencedirect.com/science/article/pii/S0926580525006119) — 规划/执行；BIM驱动的自适应机器人对象巡检；重点分析视点选择、任务执行与检查结果
- [ ] BI006 · [Automated reality capture for indoor inspection using BIM and a multi-sensor quadruped robot](https://doi.org/10.1016/j.autcon.2024.105930) — 环境/导航/执行；真实建筑四足机器人BIM地图、定位与多维巡检，可借鉴环境与真实实验设置
- [ ] BI007 · [Semantic navigation for automated robotic inspection and indoor environment quality monitoring](https://doi.org/10.1016/j.autcon.2024.105949) — 空间/导航；语义地图、目标位置推断和语义A*对应空间理解和导航评价
- [ ] BI046 · [Improved coverage path planning for indoor robots based on BIM and robotic configurations](https://doi.org/10.1016/j.autcon.2023.105160) — 导航/评价；覆盖路径规划与机器人配置约束可转化为巡检覆盖和路线效率基线
- [ ] BI001 · [VS-BIM: A cognitive map-driven framework enhancing MLLM for automatic safety inspection in construction](https://doi.org/10.1016/j.aei.2025.103985) — 空间/数据/评价；全景视频与BIM构建语义认知图，CER-QA用于空间和风险推理评测；不视为完整交互Agent
- [ ] BI024 · [Are large pre-trained vision language models effective construction safety inspectors](https://www.cambridge.org/core/journals/data-centric-engineering/article/are-large-pretrained-vision-language-models-effective-construction-safety-inspectors/4F9F8B39B34FD6F2B201C9947CDF42E8) — 数据/评价；施工安全VLM多任务评测，可借鉴任务划分、视觉定位和模型基线
- [ ] P043 · [SafeBuild-Bench: A Temporal-Robust Construction Safety Benchmark with Graph-Enhanced Data Mining](https://doi.org/10.1145/3770855.3817581) — 数据/评价；施工安全多模态Benchmark，关注跨站点与时序划分、评估协议；正式会议轨道仍待核
- [ ] P042 · [Vision-language model-based intelligent assistant for onsite construction safety inspection](https://doi.org/10.1016/j.autcon.2025.106728) — 空间/协同/评价；几何规则结合LLM解释及交互反馈，适合风险判断、现场辅助与用户评估
- [ ] BI109 · [Enhancing building fire safety inspections with cognitive ergonomics-driven augmented reality: Impact of interaction modes](https://doi.org/10.1016/j.autcon.2024.105939) — 协同/评价；建筑消防巡检AR交互对照与认知负荷，适合人员实验设计
- [ ] BI110 · [Design and Evaluation of a Mixed Reality System for Facility Inspection and Maintenance](https://doi.org/10.3390/buildings16020425) — 协同/任务；真实设施MR检查维护工作流及用户反馈，适合人机协同任务定义
- [ ] BI016 · [Building defect inspection and data management using computer vision, augmented reality, and BIM technology](https://doi.org/10.1016/j.autcon.2024.105318) — 空间/执行/记录；视频缺陷定位与BIM构件关联，适合场景证据和巡检记录绑定
- [ ] BI038 · [IFC framework for inspection and maintenance representation in facility management](https://www.sciencedirect.com/science/article/pii/S0926580525001979) — 任务/记录；IFC巡检维护记录表达，适合结果字段、状态和证据结构
- [ ] P1316 · [OpenConstruction: A Systematic Synthesis of Open Visual Data Sets for Data-Centric Intelligence in Construction Monitoring](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7313) — 数据/综述；施工监测数据集系统目录，直接支持数据选型与模态/标注核查；不是单独Agent基准

## 后续核心

- [ ] BI013 · [Semantic enrichment of BIM with IndoorGML for quadruped robot navigation and automated 3D scanning](https://www.sciencedirect.com/science/article/pii/S0926580524003418) — 环境/导航；BIM与IndoorGML语义拓扑及自动扫描，可用于导航图、可达性及动作接口
- [ ] BI012 · [BIM-based scan planning for scanning with a quadruped walking robot](https://www.sciencedirect.com/science/article/pii/S0926580523001711) — 导航/规划；扫描视点选择及遮挡约束可设计目标观察任务和覆盖指标
- [ ] BI044 · [A UAV-based explore-then-exploit system for autonomous indoor facility inspection and scene reconstruction](https://www.sciencedirect.com/science/article/abs/pii/S0926580523000134) — 规划/执行；未知环境探索后执行检查任务，适合主动探索、路线与观察策略
- [ ] BI090 · [Actively-exploring thermography-enabled autonomous robotic system for detecting and registering HVAC thermal leaks](https://doi.org/10.1016/j.autcon.2023.104901) — 空间/执行；主动热巡检及空间异常记录，适合设计观察、定位与结果验证
- [ ] BI093 · [Digital twin-based synchronous 4D BIM-driven UAS mission planning using the combined graph approach](https://doi.org/10.1016/j.aei.2026.104814) — 规划/动态环境；动态4D BIM与区域优先级支持多目标、时变巡检计划
- [ ] BI089 · [Mobile robot inspection of building plenum spaces via vision-based multi-sensor fault detection](https://doi.org/10.1016/j.autcon.2026.106889) — 任务/执行；吊顶内设备故障任务和多传感器受限观察可用于设计真实巡检条件
- [ ] BI026 · [An integrated approach for automatic safety inspection in construction: Domain knowledge with multimodal large language model](https://doi.org/10.1016/j.aei.2025.103246) — 规则/推理；领域知识支持多模态安全判断，适合设计证据与规则合规评价
- [ ] BI025 · [Tandem CCV-VLM: Visual construction safety inspection based on Collaborative Cross-Verification VLM](https://www.sciencedirect.com/science/article/pii/S1474034626005331) — 空间/推理；描述、违规判断、目标定位与交叉验证可用于多阶段输出与错误诊断
- [ ] BI029 · [Exploring a Multimodal Conversational Agent for Construction Site Safety: A Low-Code Approach to Hazard Detection and Compliance Assessment](https://doi.org/10.3390/buildings15183352) — 协同/执行；对话式施工安全助手与真值，适合询问、复核与输出结构评价
- [ ] BI028 · [AutoRepo: A general framework for multimodal LLM-based automated construction reporting](https://doi.org/10.1016/j.eswa.2024.124601) — 执行/报告；从现场采集到自动生成报告，适合定义任务交付结果及报告评价
- [ ] BI062 · [Tailored vision-language framework for automated hazard identification and report generation in construction sites](https://doi.org/10.1016/j.aei.2025.103478) — 数据/报告；现场风险图像与报告生成，可作为安全检查结果标注和基线参考
- [ ] BI064 · [Construction Safety Hazard Identification and Corrective Action Generation Based on a Fine-Tuned Vision–Language Model](https://www.mdpi.com/2075-5309/16/22/4498) — 执行/报告；风险识别与纠正措施生成，适合检查后决策与建议评价，不等同实际维修
- [ ] BI169 · [Human trust effect in remote human–robot collaboration construction task for different level of automation](https://www.sciencedirect.com/science/article/abs/pii/S1474034625005403) — 协同/评价；不同自动化程度下远程协作与信任，适合人机责任划分和实验对照
- [ ] BI118 · [Remote reality capture for construction progress monitoring using Multi-Agent Robotic system for Inspection On-site (MARIO)](https://www.sciencedirect.com/science/article/pii/S0924271626005010) — 协同/执行；多机器人远程现场采集工作流，适合任务分配和远程监督；协同评估细节待核
- [ ] BI082 · [Comprehensive construction site-level dimensional quality inspection of concrete structures: A Scan-vs-BIM framework](https://doi.org/10.1016/j.measurement.2026.122132) — 任务/评价；场地级尺寸质量检查区域与合格条件，可用于量化检查任务真值
- [ ] BI148 · [A BIM-enabled digital twin framework for real-time indoor environment monitoring and visualization by integrating autonomous robotics, LiDAR-based 3D mobile mapping, IoT sensing, and indoor positioning technologies](https://www.sciencedirect.com/science/article/pii/S2352710224004698) — 环境/执行；室内环境监测机器人与BIM数字孪生连接，可用于观察、测量和记录闭环
