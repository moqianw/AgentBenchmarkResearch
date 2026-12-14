# 按需选读（30篇）

2026-12-14。基于87条多标准质量通过记录及既有关键正文证据。阅读优先级不是论文质量排名或最终纳入判定。根据子任务与证据缺口阅读指定章节，不要求全部全文精读。

[CSV](SelectiveRead.csv) · [筛选规则](README.md)

## 通用任务规划与执行评价（5篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P016|[τ-bench](https://dblp.dagstuhl.de/rec/conf/iclr/YaoSRN25.html)|有状态工具奖励和多次运行一致性pass^k可迁移到BIM执行；仅提取重复试验、过程违规与最终状态定义，协作主体优先P017。|Fig.2、Reward、Pass^k（PDF第4页）；§5|
|P018|[ALFRED](https://ar5iv.labs.arxiv.org/html/1912.01734)|经典具身任务和目标条件成功率适合作为历史基线；P001/P002已覆盖通用框架，选择性读评价公式。|§5.1，Eq.6|
|P021|[OSWorld](https://arxiv.org/html/2404.07972v2)|基于实际软件产物的自动检查有助于BIM GUI操作评价；仅在设计数字工具执行轨道时读初态、评价脚本与不可行任务。|§2.2、§3.2–3.3，Tables 3–4|
|P114|[BEAR: Dissecting Embodied Abilities in Multimodal Language Models through Skill-level Evaluation and Diagnosis](https://arxiv.org/html/2510.08759v2)|技能级诊断及离线与物理执行分测可补充故障定位；在分解能力维度与错误归因时读。|§3、§4.1、§5、§6.3、Appendix E/G|
|P199|[Task Planning for Visual Room Rearrangement under Partial Observability (RoPOR)](https://proceedings.iclr.cc/paper_files/paper/2024/file/13b28ea4105bf409ab6b8ac8184af812-Paper-Conference.pdf)|遮挡与容器导致的部分可观测任务、搜索成本可用于场景变化和目标发现；按需读指标及理想模块假设。|§3.2–3.6、Table 1；PDF第8页截图|

## 空间理解、导航与重建环境（8篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P032|[Room-to-Room (R2R)](https://ar5iv.labs.arxiv.org/html/1711.07280)|经典VLN任务定义与成功/误差指标有历史价值；本项目优先CapNav和长程导航，按需读初态、目标与建筑隔离。|§4.4, Table 1；作者PDF第6页|
|P059|[ScanQA: 3D Question Answering for Spatial Scene Understanding](https://openaccess.thecvf.com/content/CVPR2022/papers/Azuma_ScanQA_3D_Question_Answering_for_Spatial_Scene_Understanding_CVPR_2022_paper.pdf#page=1)|点云问答和相关3D框联合标注贴近空间扫描输入；在设计点云/BIM感知子任务时读对象真值、框IoU和场景划分。|§3.3、§5.1–5.3、Tables 3–5；PDF第6页截图|
|P060|[GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation](https://arxiv.org/html/2404.06609v1)|连续多目标导航与记忆消融能补充跨任务效率；在设计长期建筑巡检路线时提取多种目标表达和记忆控制。|§7.1–7.4，Fig.4–6|
|P081|[REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments](https://openaccess.thecvf.com/content_CVPR_2020/papers/Qi_REVERIE_Remote_Embodied_Visual_Referring_Expression_in_Real_Indoor_Environments_CVPR_2020_paper.pdf#page=3)|将目标不可见时的导航与最终目标定位结合，适合构件巡检任务；读目标成功与路径加权指标。|§3.1–3.4，PDF第4页截图|
|P084|[Vision-and-Language Navigation in Continuous Environments (VLN-CE)](https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123730103.pdf)|连续动作空间相对离散节点的导航协议有助于XR或机器人实际接口；按需读动作、路径误差和仿真设置。|§5, Tables 2–3, PDF第10页截图|
|P146|[MMScan](https://arxiv.org/html/2406.09401v1)|场景区域、构件、关系层级及数据划分可借鉴到IFC语义和空间标注；读标注结构及QA/定位真值。|§4.1–4.2，Tables 3–4|
|P161|[Stay on the Path: Instruction Fidelity in Vision-and-Language Navigation](https://aclanthology.org/P19-1181.pdf)|参考路径覆盖与长度度量弥补SPL无法检查指定路线的不足；建筑作业还须增加有序检查点与禁行约束。|§3.2–3.3，Table 2、Eq.1–4（1866–1867页）|
|P255|[SD-VLM: Spatial Measuring and Understanding with Depth-Encoded Vision-Language Models (MSMU-Bench)](https://papers.neurips.cc/paper_files/paper/2025/file/30bc3a3a44c9d2e3f32e6dd1cd18f552-Paper-Conference.pdf)|RGB与RGB-D对照、空间数量测量与项目传感数据相关；提取误差分布和深度消融，不沿用宽松判分作为工程容差。|§4.3、§6.1–6.2、Appendix C；PDF第6页截图|

## BIM操作与工程真值（3篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P089|[Cost-effective and minimal-intervention BIM information retrieval via condensed multi-LLM agent code generation](https://www.sciencedirect.com/science/article/pii/S0926580525006259)|Revit代码生成错误和人工修订指标适合评价工具成本；如选Revit轨道，提取对照及语义正确性限制。|出版商原文对齐模块段、§4.1、§4.3.1及Table 4描述|
|P098|[Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386)|IFC生成和规范反馈可用于数字模型创建任务；优先在确定模型生成轨道后核正式版与独立任务计数。|§5, Tables 1–2|
|P1310|[Dataset and benchmark for as-built BIM reconstruction from real-world point cloud (BIMNet)](https://doi.org/10.1016/j.autcon.2025.106096)|点云到IFC真值、几何匹配和空间关系指标适合环境质量控制；是重建Benchmark而非Agent执行，作为SpatialMP4ToBIM输入质量参考。|已读取检索缓存的Automation in Construction 173 (2025) 106096正式PDF正文，§3、§5.1–5.2、Algorithm 2、Figs 11–12、Tables 4–5；项目https://thucbims.github.io/bimnet/，签名PDF截图链接过期|

## 人员协同、任务进度与主动辅助（12篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P025|[Ego-Exo4D](https://link.springer.com/article/10.1007/s11263-025-02557-6)|真实多视角技能与熟练度标注适合补充人员作业数据；按需读任务划分、正确动作和待改进动作标签。|§5 benchmark tasks；Tables 9、14；正文proficiency estimation|
|P063|[CaptainCook4D: A Dataset for Understanding Errors in Procedural Activities](https://arxiv.org/html/2312.14556v1)|错误提前检测与时间定位是实际作业辅助的关键补充；按需提取错误标签、提前预测和版本差异。|§4.1–4.3，Appendix F，Tables 3–4|
|P064|[Ego4D Goal-Step: Toward Hierarchical Understanding of Procedural Activities](https://proceedings.nips.cc/paper_files/paper/2023/file/7a65606fa1a6849450550325832036e5-Paper-Datasets_and_Benchmarks.pdf)|目标/步骤层级、流式评价和禁止未来帧有助于进度识别设计；只读数据字段及时间指标。|§4.1–4.2，Table 2，PDF第6–7页|
|P067|[EgoPlan-Bench2: A Benchmark for Multimodal Large Language Model Planning in Real-World Scenarios](https://link.springer.com/article/10.1007/s11263-026-02826-y)|以任务阶段和视频长度分测规划/进度推断，可补足离线人员状态理解；不以多选准确率当执行成功率。|§4.2, §5.3, Table 4|
|P071|[Assembly101: A Large-Scale Multi-View Video Dataset for Understanding Procedural Activities](https://arxiv.org/pdf/2203.14712)|多视角装配数据的分割、未来步骤与未见物体划分适用于工人操作记录；按需读采集和标注方法。|§5.1–5.2、Tables 5–7；PDF第6页截图|
|P170|[Watch-and-Help](https://3dvar.com/Puig2020Watch.pdf)|观察人类示范后进行协作并报告相对效率，适合目标推断与协作机制补充；优先P006/P100完整协议。|§5.1–6, Figs 5–8, PDF第7页截图|
|P171|[DialFRED](https://ieeexplore.ieee.org/document/9837390)|主动提问次数与有无对话对照，可迁移到人工干预成本；目标是询问策略，不重复精读ALFRED全部内容。|§V-A–C, Tables I–III, PDF第6页截图|
|P224|[Help, Anna!](https://aclanthology.org/D19-1063.pdf)|主动请求协助的策略对照和每任务请求数可量化自治/人工干预成本；模拟助手与真实人员须区分。|§6 Evaluation metrics、Table 3、Eq.13（691页）|
|P262|[Benchmarking Egocentric Multimodal Goal Inference for Assistive Wearable Agents](https://openreview.net/pdf/99d7c944a084f06872e2481bee27500b9e67db20.pdf#page=6)|可穿戴第一视角目标推断可补充主动辅助触发；核开放目标评分与人工一致性，不能把识别当干预成效。|§3.1–3.2、§4.1–4.3；正文可读，截图受验证页阻断|
|P747|[CHAIC](https://arxiv.org/pdf/2411.01796)|能力受限人类的运输协作与无助手效率对照可借鉴工人个体差异；仿真人物不是真实用户。|§3.3.2 (p6), Tables 4–5 (p19–20)|
|P750|[Habitat-MAS](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8ec46cecdae5407662899c5f6698cd8b-Abstract-Conference.html)|多Agent能力描述、共享信息及多层环境有补充价值；在确定多Agent而非单Agent辅助范围后读通信消融和成功率。|§4.4, Table 1 (p9), Appendix C.4|
|P1213|[PARTNR-Dialog](https://www.merl.com/publications/docs/TR2026-081.pdf#page=3)|PARTNR扩展通信与事件缓冲适合任务执行中计划更新；先读P006共同基础，按需读对话成本与重规划。|§4.1–4.7、Tables 1–5；PDF第6页截图|

## 现场作业、巡检与人员实验（2篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P093|[A multi-user multi-robot multi-goal multi-device human-robot interaction manipulation benchmark](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1528754/full)|多用户/多设备机器人交互真实人员实验可补足多人场景与NASA-TLX；注意新手混杂。|§4.3–4.5, Tables 3–4|
|P1317|[Are large pre-trained vision language models effective construction safety inspectors (ConstructionSite 10k)](https://doi.org/10.1017/dce.2026.10044)|施工危险识别、推理及元素定位可补充P043静态安全任务；注意逐层条件评价的分母，不等同自主巡检。|§5.1–5.2，Figure 8，Abstract|
