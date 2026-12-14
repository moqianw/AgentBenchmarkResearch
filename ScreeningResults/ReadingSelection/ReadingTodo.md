# 核心30篇论文阅读待办

按推荐阅读顺序排列；前12篇沿用已确定顺序，后18篇按空间导航、人机协同、BIM工程执行的知识依赖排列。完成一篇后将 `[ ]` 改为 `[x]`。此清单初始均未勾选，不代表用户此前未读过这些论文。

完成标准：记录研究问题、任务输入/输出与完成条件、环境与数据集、评价指标及公式、实验/基线、可迁移内容与限制；核对原始版本与证据位置。详见 [必读文献依据](MustRead.md)。

## 第一阶段：基础框架与直接相关研究（1–12）

- [ ] 01 · P001 · [Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making](https://arxiv.org/html/2410.07166v3) — Agent能力划分、四模块接口及错误分类
- [ ] 02 · P002 · [EmbodiedBench](https://arxiv.org/html/2502.09560v2) — 任务定义、执行接口、成功与部分完成评价
- [ ] 03 · P006 · [PARTNR](https://arxiv.org/pdf/2411.00081) — 协作任务谓词、依赖及约束
- [ ] 04 · P013 · [CapNav](https://makeabilitylab.cs.washington.edu/media/publications/Su_CapnavBenchmarkingVisionLanguageModelsOnCapabilityConditionedIndoorNavigation_CVPR2026.pdf) — 能力约束导航、可行性及失败解释
- [ ] 05 · P036 · [Automating on-site object inspection with a quadruped robot and BIM](https://www.sciencedirect.com/science/article/pii/S0926580525006119) — 真实建筑巡检与数字孪生对照
- [ ] 06 · P038 · [AI-Powered Conversational Assistance in Augmented Reality for Multi-Step Tasks](https://ieeexplore.ieee.org/abstract/document/11457520) — AR对话辅助、人员效率及认知负荷
- [ ] 07 · P053 · [Multi-agent framework for schema-guided reasoning and tool-augmented interaction with IFC models](https://www.sciencedirect.com/science/article/pii/S0926580526001299) — IFC查询、修改及独立真值
- [ ] 08 · P100 · [Habitat 3.0: A Co-Habitat for Humans, Avatars, and Robots](https://proceedings.iclr.cc/paper_files/paper/2024/file/430894999584d0bd358611e2ecf00b15-Paper-Conference.pdf) — 真实参与者协作对照及效率
- [ ] 09 · P177 · [A Metadata-Grounded LLM Framework for Conversational BIM Information Retrieval in Immersive VR Environments](https://www.mdpi.com/2075-5309/16/16/3168) — VR与BIM元素ID对齐、查询评测
- [ ] 10 · P1330 · [IndEgo: A Dataset of Industrial Scenarios and Collaborative Work for Egocentric Assistants](https://arxiv.org/html/2511.19684v1) — 工业协作数据、操作错误及标注
- [ ] 11 · P008 · [IFC-Bench v2 / Agentic Search for BIM Information Extraction: Systematic Evaluation](https://www.sciencedirect.com/science/article/pii/S0926580526005017) — IFC检索基准、静态/动态探索
- [ ] 12 · P070 · [Long-Horizon Planning for Multi-Agent Robots in Partially Observable Environments (MAP-THOR)](https://arxiv.org/html/2407.10031v1) — 多主体长程规划、分工及纠错

## 第二阶段：空间理解与建筑导航（13–20）

- [ ] 13 · P003 · [OpenEQA](https://openaccess.thecvf.com/content/CVPR2024/papers/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.pdf#page=5) — 主动探索与历史观测问答对照
- [ ] 14 · P004 · [VSI-Bench / Thinking in Space](https://arxiv.org/pdf/2412.14171) — 视频空间推理、数值误差与QA
- [ ] 15 · P056 · [Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams (UCS-Bench)](https://arxiv.org/html/2606.15200v1) — 连续第一视角空间记忆、时间戳证据
- [ ] 16 · P190 · [The IFC-based path planning for 3D indoor spaces](https://www.sciencedirect.com/science/article/abs/pii/S1474034612000948) — IFC网格、通行约束、多楼层确定性基线
- [ ] 17 · P034 · [OBRNIT: Ontology for BIM-Based Robotic Navigation and Inspection Tasks](https://www.mdpi.com/2075-5309/14/8/2274) — 现场障碍变化及巡检重规划
- [ ] 18 · P189 · [Indoor navigation and information sharing for collaborative fire emergency response with BIM and multi-user networking](https://www.sciencedirect.com/science/article/pii/S0926580523000419) — 建筑定位、多用户导航与信息共享
- [ ] 19 · P217 · [LHPR-VLN](https://arxiv.org/pdf/2412.09082) — 长程导航、有序子任务与成功评价
- [ ] 20 · P1022 · [Habitat-GS](https://arxiv.org/pdf/2604.12626) — Mesh/3DGS仿真环境及导航评价

## 第三阶段：人机协同与现场实验（21–27）

- [ ] 21 · P019 · [TEACh](https://doi.org/10.1609/AAAI.V36I2.20097) — 对话协作与目标状态评价
- [ ] 22 · P017 · [τ²-bench](https://proceedings.mlr.press/v306/barres26a.html) — 角色工具权限、共享状态与奖励
- [ ] 23 · P108 · [DialNav: Multi-turn Dialog Navigation with a Remote Guide](https://arxiv.org/html/2509.12894v1) — 多轮对话路线指导与导航成本
- [ ] 24 · P007 · [HoloAssist](https://arxiv.org/pdf/2309.17024) — 真人作业视频、错误检测与干预标签
- [ ] 25 · P024 · [BIM-ARDM](https://www.mdpi.com/2075-5309/12/2/140) — 建筑构件AR巡检与纸图对照
- [ ] 26 · P185 · [Augmented reality for industrial quality inspection: An experiment assessing task performance and human factors](https://doi.org/10.1016/j.compind.2023.103985) — 人员作业效率、准确性与认知负荷
- [ ] 27 · P043 · [SafeBuild-Bench: A Temporal-Robust Construction Safety Benchmark with Graph-Enhanced Data Mining](https://kdd2026.kdd.org/papers/) — 施工危险识别、描述评价及时间分层

## 第四阶段：BIM任务执行与工程评价（28–30）

- [ ] 28 · P029 · [Production BIM Workflows Using Agentic Automation](https://www.mdpi.com/2075-5309/16/21/4183) — 生产BIM工作流、多轨任务及统一工具接口
- [ ] 29 · P031 · [BIMgent / Generating Building Information Models via computer-use agents](https://www.sciencedirect.com/science/article/pii/S0926580526005431) — BIM GUI操作、模型产物检查与版本差异
- [ ] 30 · P1321 · [Automating geometry-intensive compliance checking in BIM: Graph-based semantic reasoning framework](https://www.sciencedirect.com/science/article/pii/S0926580526002797) — BIM几何推理、规范检查与专家真值
