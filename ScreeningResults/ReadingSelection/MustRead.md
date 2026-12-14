# 核心必读（30篇）

2026-12-14。基于87条多标准质量通过记录及既有关键正文证据。阅读优先级不是论文质量排名或最终纳入判定。完整精读目标为任务定义、数据、环境、评价、实验与限制；须核原始版本及数据/代码。

[CSV](MustRead.csv) · [筛选规则](README.md)

## 通用任务规划与执行评价（3篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P001|[Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making](https://arxiv.org/html/2410.07166v3)|目标、规划、动作与状态转换分模块评价，适合确定本项目任务接口及诊断维度；优先提取四个模块的输入输出和错误分类。|§2、Fig.3，附录错误分类|
|P002|[EmbodiedBench](https://arxiv.org/html/2502.09560v2)|交互式具身评测提供完整目标和部分完成判定，适合定义任务成功及动作预算；提取任务结构、评价器和基线条件。|§4–5, Appendix E.1–E.2, Table 6|
|P070|[Long-Horizon Planning for Multi-Agent Robots in Partially Observable Environments (MAP-THOR)](https://arxiv.org/html/2407.10031v1)|部分可观测多主体长程规划将子任务、交互覆盖、协作负载及失败模块结合；可迁移到任务规划与分工评价。|Metrics、Tables 3–5|

## 空间理解、导航与重建环境（9篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P003|[OpenEQA](https://openaccess.thecvf.com/content/CVPR2024/papers/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.pdf#page=5)|同一空间问答框架区分历史观测和主动探索，是空间感知到行动的重要对照；核答案裁判和探索成本定义。|§2.4–2.5、§3，Eq.1–2；PDF第5页截图|
|P004|[VSI-Bench / Thinking in Space](https://arxiv.org/pdf/2412.14171)|第一视角视频的空间问答、相对误差阈值及质量控制直接适用于空间视频输入；工程测量需另设绝对容差。|§3 quality review, §4.1, Eq.1 (p4)|
|P013|[CapNav](https://makeabilitylab.cs.washington.edu/media/publications/Su_CapnavBenchmarkingVisionLanguageModelsOnCapabilityConditionedIndoorNavigation_CVPR2026.pdf)|以通行能力条件定义路径可行性和失败解释，直接对应工人、装备、权限差异；不能将图路径成绩等同实体导航。|§3.1–3.4、§4.1；PDF第6页截图|
|P034|[OBRNIT: Ontology for BIM-Based Robotic Navigation and Inspection Tasks](https://www.mdpi.com/2075-5309/14/8/2274)|BIM与真实障碍不一致时的巡检重规划直接支撑动态现场任务设计；提取本体及现场验证，不称独立基准。|Case study / expert survey|
|P056|[Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams (UCS-Bench)](https://arxiv.org/html/2606.15200v1)|时间戳问答、历史证据及重复查询可评价头显视频中的持续空间记忆；核证据时间窗口和泄漏控制。|§3.1–3.2、§5.1–5.4、Appendix F.6|
|P189|[Indoor navigation and information sharing for collaborative fire emergency response with BIM and multi-user networking](https://www.sciencedirect.com/science/article/pii/S0926580523000419)|BIM多楼层导航、定位和多用户信息共享直接对应建筑路线与协同；核正式版及定位误差，不宣称已验证完整救援。|作者公开预印本§3–5，Table 1–3，Fig.13–14；正式版DOI 10.1016/j.autcon.2023.104781|
|P190|[The IFC-based path planning for 3D indoor spaces](https://www.sciencedirect.com/science/article/abs/pii/S1474034612000948)|IFC几何与语义网格、主体尺寸及多楼层案例可作为建筑导航确定性基线；提取输入、可通行规则和计算成本。|§3、§4.1–4.6，Fig.14–17，PDF第13页截图|
|P217|[LHPR-VLN](https://arxiv.org/pdf/2412.09082)|长程路线子任务的顺序依赖和分层成功评价可直接用于多工位作业路线；核指标公式与边界再实现。|v3 §3.3（PDF第4–5页）；Eq.2–4；§5 Metrics|
|P1022|[Habitat-GS](https://arxiv.org/pdf/2604.12626)|Mesh/3DGS混合场景及导航评价贴近空间视频重建后的环境；读仿真表示、真实视频验证边界和碰撞指标。|§4.1–4.4（PDF第10–14页），Tables 3–5|

## BIM操作与工程真值（6篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P008|[IFC-Bench v2 / Agentic Search for BIM Information Extraction: Systematic Evaluation](https://www.sciencedirect.com/science/article/pii/S0926580526005017)|面向IFC信息检索的任务与多维评价是直接竞争/参照对象；核静态和Agentic检索条件及正式版差异。|§4.1, §4.3.1–4.3.3, Tables 3–4|
|P029|[Production BIM Workflows Using Agentic Automation](https://www.mdpi.com/2075-5309/16/21/4183)|生产BIM工作流的多轨任务和共同Revit工具契约是直接对标；单次试验和轨道覆盖差异是需要改进的设计问题。|§3 Method, §3.1–3.2|
|P031|[BIMgent / Generating Building Information Models via computer-use agents](https://www.sciencedirect.com/science/article/pii/S0926580526005431)|BIM computer-use任务、建筑师评价和产物检查直接对应数字执行轨道；先获取并核对期刊最终版，勿混合早期25任务与后续版本。|§4.2, §5.1, Appendix C|
|P053|[Multi-agent framework for schema-guided reasoning and tool-augmented interaction with IFC models](https://www.sciencedirect.com/science/article/pii/S0926580526001299)|IFC查询、修改、真值与schema验证兼具；优先抽取任务字段、25步预算、结果与结构正确性判定。|§4.2–4.3.1, Table 3, Appendix A；PDF页11–12截图|
|P177|[A Metadata-Grounded LLM Framework for Conversational BIM Information Retrieval in Immersive VR Environments](https://www.mdpi.com/2075-5309/16/16/3168)|VR场景与稳定BIM元素ID绑定，查询集合和端到端失败指标直接对应头显交互；读空间/语义对齐及评价脚本。|Evaluation / §5 / Data Availability|
|P1321|[Automating geometry-intensive compliance checking in BIM: Graph-based semantic reasoning framework](https://www.sciencedirect.com/science/article/pii/S0926580526002797)|多IFC模型、专家核验及几何规范检查直接支持BIM规则任务与真值；应核评分及重复试验限制，避免将模型评分作为合规保证。|§3.1、§4.1–4.2、Table 1、§4.4；PDF第24、26页截图；正式DOI 10.1016/j.autcon.2026.107038|

## 人员协同、任务进度与主动辅助（7篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P006|[PARTNR](https://arxiv.org/pdf/2411.00081)|以状态谓词、顺序和约束定义协作任务，最接近本项目拟构建的多步协作评价器；重点读取任务生成和验证实现。|§3.2 (p6), Appendix A.5/A.6|
|P007|[HoloAssist](https://arxiv.org/pdf/2309.17024)|真实人员第一视角、错误与干预标签，为作业进度和辅助时机提供数据设计依据；离线识别与实际辅助效果必须分开。|§4.2, §5 (PDF第7页)|
|P017|[τ²-bench](https://proceedings.mlr.press/v306/barres26a.html)|双主体工具权限、共享状态、历史和奖励可用于定义人/Agent职责及事件同步；用户模拟器不是真人证据。|§3.1 (p4)|
|P019|[TEACh](https://doi.org/10.1609/AAAI.V36I2.20097)|语言交互与双主体任务执行将对话、进度和目标条件绑定；提取对话记录、交互协议和未见场景划分。|§4.1–4.3，Table 4|
|P100|[Habitat 3.0: A Co-Habitat for Humans, Avatars, and Robots](https://proceedings.iclr.cc/paper_files/paper/2024/file/430894999584d0bd358611e2ecf00b15-Paper-Conference.pdf)|虚拟化身真人与机器人共同活动，并对独立、协作模式做真实参与者对照；是协作公平性及效率实验的重要来源。|§4.2–4.3，Table 1，PDF第8–9页截图|
|P108|[DialNav: Multi-turn Dialog Navigation with a Remote Guide](https://arxiv.org/html/2509.12894v1)|远程指导者的多轮对话、导航效果及指导定位误差可直接用于Agent给工人路线指导；提取无对话与有对话对照。|§5.1–5.2, Tables 3–4|
|P1330|[IndEgo: A Dataset of Industrial Scenarios and Collaborative Work for Egocentric Assistants](https://arxiv.org/html/2511.19684v1)|真实工业多人协作第一视角数据与自然/预设错误，直接对应工人作业状态和错误检测；提取采集、标注、时序和模态消融。|§4.1–4.3，Tables 5–6，Appendix I、K|

## 现场作业、巡检与人员实验（5篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P024|[BIM-ARDM](https://www.mdpi.com/2075-5309/12/2/140)|直接建筑构件AR巡检，被试内对照、缺陷真值和错误指标可用于本项目人员实验；不是自主Agent基准。|§5.1 User Study|
|P036|[Automating on-site object inspection with a quadruped robot and BIM](https://www.sciencedirect.com/science/article/pii/S0926580525006119)|数字孪生与真实巡检、动态障碍及BIM偏差的实验条件直接关系仿真到实地迁移；提取分层指标和试验重复设计。|§3.7, §4, Table 1 (PDF页14–17，含封面)|
|P038|[AI-Powered Conversational Assistance in Augmented Reality for Multi-Step Tasks](https://ieeexplore.ieee.org/abstract/document/11457520)|AR对话辅助真实人员的任务难度、对照及认知负荷直接支持辅助模式评价；特别核总耗时与模型等待时间。|§3.5, §4.1–4.4, §6 (PDF页4–8)|
|P043|[SafeBuild-Bench: A Temporal-Robust Construction Safety Benchmark with Graph-Enhanced Data Mining](https://kdd2026.kdd.org/papers/)|施工安全视觉任务、时间分层及危险描述评价是现场感知轨道的直接参照；必须另设闭环执行、安全约束和场地隔离。|KDD 2026公开论文正文，§3.3、§4.1–4.4、Tables 1/4、Appendix A|
|P185|[Augmented reality for industrial quality inspection: An experiment assessing task performance and human factors](https://doi.org/10.1016/j.compind.2023.103985)|无辅助、屏幕、AR三条件与任务难度被试内对照提供可复用人员实验设计；区分固定AR提示与Agent自主指导。|§4.2–4.4、§5.1–5.2，PDF第7页截图|
