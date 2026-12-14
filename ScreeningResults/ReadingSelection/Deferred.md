# 暂缓阅读（27篇）

2026-12-14。基于87条多标准质量通过记录及既有关键正文证据。阅读优先级不是论文质量排名或最终纳入判定。本阶段先不安排精读，保留追溯，研究范围变化后可恢复。

[CSV](Deferred.csv) · [筛选规则](README.md)

## 通用任务规划与执行评价（6篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P022|[AgentBench](https://ar5iv.labs.arxiv.org/html/2308.03688)|多环境通用评测与调度架构较宽泛；本阶段已有P001/P002更贴近空间任务，系统编排时再查。|§3–4、Appendix A.2|
|P061|[ALFWorld: Aligning Text and Embodied Environments for Interactive Learning](https://openreview.net/references/pdf?id=G23_TnrVBI)|文本与具身环境对齐、Oracle消融有参考性，但当前不计划优先建设纯文本家庭任务；已有P002/P018可起步。|§2, §4.1–4.3, Tables 1–3，PDF第6页截图|
|P069|[LoTa-Bench: Benchmarking Language-oriented Task Planners for Embodied Agents](https://arxiv.org/html/2402.08178v1)|语言任务规划与状态成功率适合做模型基线，但通用评价已由P001/P002覆盖；实施规划器比较时再查。|§5.1，§6|
|P074|[MuEP: A Multimodal Benchmark for Embodied Planning with Foundation Models](https://ijcai.org/proceedings/2024/0015.pdf)|视觉/文字/PDDL对齐与有效动作指标与P001/P002的任务评价重叠；需比较基础模型规划能力时再查。|§3.1–3.2，PDF第3页截图|
|P113|[ActPlan-1K](https://aclanthology.org/2024.emnlp-main.833.pdf)|人工合理性和反事实计划数据提供离线评价参考，但计划无法直接执行；优先P006/P070的状态与约束验证。|§3.4、Table 2、§4（14957页）；§5.3–5.4|
|P132|[VisualAgentBench](https://arxiv.org/html/2408.06327v1)|综合视觉Agent跨多个环境，覆盖广但对建筑任务和真值不够集中；需要统一GUI/具身框架时回查。|§3–4, Appendix D.3–D.4, Table 7|

## 空间理解、导航与重建环境（14篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P058|[SQA3D: Situated Question Answering in 3D Scenes](https://openreview.net/forum?id=IDJx97BC38)|观察者视点问答有用，但主要为静态闭集答案分类；P003/P004/P056已覆盖主动探索与视频空间推理，暂缓。|正文实验设置，706候选答案段落|
|P073|[Multi3DRefer: Grounding Text Description to Multiple 3D Objects](https://openaccess.thecvf.com/content/ICCV2023/papers/Zhang_Multi3DRefer_Grounding_Text_Description_to_Multiple_3D_Objects_ICCV_2023_paper.pdf#page=7)|多目标指代定位指标可用但当前优先完整空间任务和场景层级标注P146；设计零/多构件定位任务时再查。|Evaluation metrics；Tables 9–12（正文已读，截图接口失败）|
|P077|[SOON: Scenario Oriented Object Navigation With Graph-Based Exploration](https://ar5iv.labs.arxiv.org/html/2103.17138)|导航加定位联合分数有价值，但REVERIE和CapNav可先覆盖目标定位与可行性；相关公式尚需核实现。|§5.2，Eq.10，Tables 2–3|
|P078|[ScanRefer: 3D Object Localization in RGB-D Scans Using Natural Language](https://daveredrum.github.io/ScanRefer/davezchen_eccv2020_scanrefer.pdf)|单目标3D框指代是底层定位基线，较完整建筑作业范围窄；需要训练定位模型时回查。|§6, Table 4, PDF第10页截图|
|P082|[MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence](https://arxiv.org/html/2505.23764v1)|多图空间选择题主要检验离线理解，已有P004/P056等更贴近连续视频；多图独立轨道确定后再读。|§4.1–4.3、Appendix D|
|P085|[Room-Across-Room (RxR): Multilingual Vision-and-Language Navigation with Dense Spatiotemporal Grounding](https://aclanthology.org/2020.emnlp-main.356/)|多语言路径与密集对齐是路径指令研究扩展，当前不以多语言为核心；路线一致性先读P161/P217。|正文实验与指标段|
|P104|[EmbSpatial-Bench: Benchmarking Spatial Understanding for Embodied Tasks with Large Vision-Language Models](https://arxiv.org/html/2406.05756v1)|静态空间关系问答可作为单项感知题库，当前已有更贴近视频和主动观测的核心空间基准。|§2.1, §4.1–4.3, Table 2|
|P105|[OmniSpatial: Towards Comprehensive Spatial Reasoning Benchmark for Vision Language Models](https://arxiv.org/html/2506.03135v1)|多选题抽取协议有价值但不提供交互执行机制；需要扩展静态QA评分时回查。|§3.2, §4.2, Appendix A|
|P143|[STI-Bench: Are MLLMs Ready for Precise Spatial-Temporal World Understanding?](https://arxiv.org/html/2503.23765v1)|精确尺寸和位移题可补充空间测量，但P004/P255更直接覆盖视频/深度输入；不能当工程测量标准。|§3.2, §4.2–4.3|
|P145|[SpatialVLM](https://arxiv.org/html/2401.12168v1)|主要为空间VLM方法与宽松数值评价；当前目标是Benchmark而不是训练空间模型，P255更接近深度输入。|§4.1–4.4，Tables 1–5|
|P148|[ReferIt3D](https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123460409.pdf)|ScanNet实例指代为底层空间定位数据，较多目标/主动定位研究任务窄；训练基线时再查。|§5, Tables 2–3, PDF第11页截图|
|P154|[OST-Bench](https://arxiv.org/html/2507.07984v1)|在线观测时间推理可用但与P056时间戳、记忆退化设计有较大重叠；需要计数/时间定位专项再查。|§4.1–4.3, Tables 2–3|
|P210|[Q-Spatial Bench](https://arxiv.org/html/2409.09788v1)|静态数值比率阈值与工程公差不同，已由P004/P255覆盖数量估计；测量任务定标时作对照。|§3.2–3.3、Tables 2–3、Appendix B|
|P561|[EQA (Embodied Question Answering)](https://ar5iv.labs.arxiv.org/html/1711.11543)|早期具身问答基准有历史价值；OpenEQA更新且区分主动/被动观测，当前无需重复全文精读。|正文Table 1及其后评价定义|

## BIM操作与工程真值（3篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P044|[AI Agent Framework Research for Dynamic BIM Query via Retrieval-Augmented Code Generation for IFC](https://www.mdpi.com/2075-5309/16/14/2786)|24个IFC查询的分层和代码评价可用，但与P008/P053重叠，先不重复精读；需要检索自调试消融时再查。|§5.2–5.3 / Tables 4,7 / Appendix A|
|P242|[Dynamic prompt-based virtual assistant framework for BIM information search](https://www.sciencedirect.com/science/article/pii/S0926580523003278)|BIM查询意图和字段识别有历史价值，但完整端到端框架定量不足；P008/P053/P177为优先对标。|同作者BIM-GPT早期预印本正文§4.2–4.3、§5.1–5.3、Tables 5–6；截图核对p28；正式论文DOI 10.1016/j.autcon.2023.105067未获全文|
|P251|[A GPT-Powered Assistant for Real-Time Interaction with Building Information Models](https://www.mdpi.com/2075-5309/14/8/2499)|函数参数与延迟评价可参考，但与IFC/BIM查询方法重叠且函数正确不等于实际结果正确；如实现Revit工具调用再查。|§5.1–5.2|

## 人员协同、任务进度与主动辅助（3篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P066|[EgoPlan-Bench: Benchmarking Multimodal Large Language Models for Human-Level Planning](https://link.springer.com/article/10.1007/s11263-025-02676-0)|离线目标动作多选预测与真实规划执行有差距；若采用第一视角步骤预测，先看扩展P067再回溯。|§3.3–3.5|
|P172|[AssistQ](https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136960478.pdf)|离线视频步骤检索指标较窄，不直接检验协作效果；P007/P1330优先覆盖作业进度及错误。|§6.1–6.2，Table 2，PDF第10页截图|
|P649|[Alexa Arena](https://proceedings.nips.cc/paper_files/paper/2023/hash/3d0758f0b95e19abc68c1c8070d36510-Abstract-Datasets_and_Benchmarks.html)|语音控制虚拟机器人与真人满意度有一定借鉴，但P019/P100/P108提供更直接协作与导航设计，按需回查。|§6.1–6.2，Appendix A.2|

## 现场作业、巡检与人员实验（1篇）

|编号|文献|阅读理由与重点|已有证据位置|
|---|---|---|---|
|P030|[How Human–Robot Interaction Can Influence Task Performance and Perceived Cognitive Load at Different Support Conditions](https://www.mdpi.com/2078-2489/16/5/374)|提供NASA-TLX和时间错误实验，但非建筑任务且固定基线先执行；P038/P185已提供更贴近或更平衡的对照方案。|§2.4–2.5, §3|
