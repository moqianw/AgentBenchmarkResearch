# 第一轮文献调研：任务、环境、数据与评价

2026-12-10。范围：P001–P010，另补充 P011–P012 两项 AR 人员实验。编号见 LiteratureIndex.md。本轮以原始论文摘要、项目主页、数据说明及一项导航源码为证据，不等同于全文系统综述。下面的适用性是调研者分析，不是原论文结论。

## 横向比较
|ID|环境|输入及输出|任务与评价|建筑适用性|
|---|---|---|---|---|
|P001 EAI|VirtualHome、BEHAVIOR|符号状态/指令→目标、子目标、动作、状态转换|按决策模块与错误类型评估|解耦感知和规划|
|P002 EmbodiedBench|4 个仿真环境|多模态观测→高层或原子动作|1128 个任务、6 个能力子集|任务分层与模态消融|
|P003 OpenEQA|真实环境观测历史或主动探索|问题、视觉观测→自然语言答案|开放答案的 LLM 评价|离线空间视频与交互探索分别评价|
|P004 VSI-Bench|真实室内视频|视频、问题→答案|5000+ 问答、288 视频|空间尺度、距离与记忆|
|P005 Habitat|仿真导航|目标类别/图像、观测→动作轨迹|成功率、SPL|目标导航与实际路径效率|
|P006 PARTNR|室内协作仿真|指令、环境状态→多主体动作|空间、时序、异构能力约束|人员和 Agent 分工|
|P007 HoloAssist|真实头显操作|同步传感器与语音→错误/干预/动作预测|真实协作数据与子任务|观测、反馈和人员干预标注|
|P008 IFC-Bench|IFC 模型|模型及问题→答案|BIM QA|建筑语义、几何查询|
|P009 BIM-Edit|IFC 模型|初始模型及指令→修改模型|增删改、直接/空间/拓扑任务|数字建模结果评价|
|P010 AEC-Bench|工程文档|图纸及项目资料→工程任务结果|图纸、跨图纸、协调任务|工程任务真实性|
|P011 AR 工业装配|真实工业环境|AR/计算机指导→人员装配|时间、错误、认知负荷|人机实验方法（非 Agent Benchmark）|
|P012 AR 空间复杂度|真实人员装配实验|显示器/手持AR/头显AR→人员装配|不同空间难度、时间、错误、负荷|AR 对照与难度控制（非 Agent Benchmark）|

## 分项分析

### P001 — Embodied Agent Interface
[NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b631da756d1573c24c9ba9c702fde5a9-Abstract-Datasets_and_Benchmarks_Track.html)；[官方文档](https://embodied-agent-eval.readthedocs.io/en/latest/overview.html)；[代码](https://github.com/embodied-agent-interface/embodied-agent-interface)。
研究目标是诊断 LLM 的具身决策能力；区分目标解释、子目标分解、动作序列与状态转换建模，并覆盖状态目标与时间扩展目标。评估分别识别幻觉、可供性和规划错误。可借鉴：建筑任务用状态谓词、动作前置/后置条件表示，先使用真值状态测规划，再使用感知输出测端到端能力。尚待核查数据 schema、具体评分函数及各基线实验。

### P002 — EmbodiedBench
[ICML 2025](https://proceedings.mlr.press/v267/yang25f.html)；[README](https://github.com/EmbodiedBench/EmbodiedBench)。
四个环境分别对应 EB-ALFRED、EB-Habitat、EB-Navigation、EB-Manipulation；任务横跨语义目标到导航与操作原子动作。可借鉴：同一套任务库按能力和动作粒度分层，比较语言/视觉输入的贡献。不能把仿真机械臂操作成绩直接当作真实建筑工人作业能力。待核查环境动作枚举及 evaluator。

### P003 — OpenEQA
[官方主页：Abstract / Dataset Statistics / Automated Evaluation Workflow](https://open-eqa.github.io/)。
180 多个真实环境提供 1600 多个人工生成问题，分为历史观测问答与主动探索问答，两种设置存在共享问题。开放词汇回答采用模型评分，并以人工判断检查评分可靠性。可借鉴：同一问题可测试固定 SpatialMP4 视频与主动补充观测的效果，但后者需真实反馈或可响应动作的仿真环境。尺寸与坐标等工程结果应优先用数值规则，不直接套用语义模型评分。

### P004 — VSI-Bench
[CVPR 2025 论文记录](https://ieeexplore.ieee.org/abstract/document/11094671)；[项目](https://vision-x-nyu.github.io/thinking-in-space.github.io/)。
将真实室内视频转化为空间问答，规模超过 5000 问答，来自 288 段视频。其测试包含空间与时序推理；适合建立建筑物体尺度、位置、相对方向及出现顺序问题。建议使用独立测量真值与无视觉基线，防止仅靠类别尺寸先验取得高分。具体指标和标注过程仍待全文检查。

### P005 — Habitat Navigation Challenge
[挑战仓库](https://github.com/facebookresearch/habitat-challenge)；[评价协议](https://eval.ai/web/challenges/challenge-page/1615/evaluation)；[实际源码 nav.py](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py)。
ObjectNav、ImageNav 根据目标完成导航。源码级核查：Success.update_metric 同时判断 STOP 与目标距离阈值；SPL.reset_metric 保存初始目标距离及位置；SPL.update_metric 累计相邻位置欧氏距离，再按成功状态乘以最短距离与 max(实际距离, 最短距离) 的比值。Collisions 类读取仿真碰撞标志计数。详见 Implementation/Habitat-SPL.md。此处核查的是 main 分支通用导航实现，不能据此推定所有挑战版本的目标区域和阈值一致。

### P006 — PARTNR
[官方项目](https://aihabitat.org/partnr/)；[论文](https://arxiv.org/abs/2411.00081)，ICLR 2025（预印本 2024）。
100000 个自然语言任务覆盖 60 户室内场景、5819 个物体；LLM 生成任务并通过仿真反馈降低错误。任务包含无约束、空间约束、时序约束及主体能力不对称。平台支持真人作为协作者参与仿真实验，区别于真实工地作业。可借鉴：根据权限和物理能力规定谁能执行子任务；任务完成不依赖唯一路径；记录协调、进度跟踪与错误恢复。待核查具体评价谓词、真人样本数量和实验协议。

### P007 — HoloAssist
[官方项目](https://holoassist.github.io/)；[ICCV 2023](https://www.microsoft.com/en-us/research/publication/holoassist-an-egocentric-human-interaction-dataset-for-interactive-ai-assistants-in-the-real-world/)。
操作人员戴混合现实头显，指导者看第一视角视频并口头指导。169 小时、350 组指导者–操作者组合。提供 RGB、深度、手部/头部姿态、眼动、IMU、语音相关标注、相机标定与数据划分。任务包括错误检测、干预类型预测和手部动作预测。这里是真实人–人协作采集，不是已验证的自主 AI 指导系统。对建筑研究可参考时间同步、动作起止、指导/干预及错误标注；不要将语音流、手部跟踪等假设为 SpatialMP4 已具有的可靠接口。

### P008 — IFC-Bench V2
[期刊](https://www.sciencedirect.com/science/article/pii/S0926580526005017)；[数据](https://huggingface.co/datasets/sylvainHellin/ifc-bench)；[变更记录](https://huggingface.co/datasets/sylvainHellin/ifc-bench/blob/main/docs/CHANGELOG.md)。
论文/初始版本报告 1027 QA、37 模型。2026-12-09 的 v2.0.4 说明将当前统计更正为 1026 QA、50 IFC 文件（不等于所有模型都有问答）；历史评估冻结划分包含 514 个测试问题；删除一项跨划分重复题并多次修正答案，部分修订涉及测试集。因此必须固定数据版本、哈希与划分，不能直接混合不同版本的成绩。可借鉴：BIM 属性与几何查询、独立答案审核、数据版本控制。未核实全部 CSV 字段与评价器。

### P009 — BIM-Edit
[预印本](https://arxiv.org/abs/2606.20146)；[数据卡 Composition/Fields](https://huggingface.co/datasets/BIM-Edit/BIM-Edit-Tasks)。
324 个自然语言 IFC 编辑任务；create/update/delete 各 108，direct/spatial/topological 各 108，真实/人工场景各 162。每个任务关联初始 IFC、参考 IFC 和编辑指令；涉及墙、板、空间、门、窗和柱。数据卡报告 88 个不同初始模型及 98 个不同参考模型。可借鉴：基于构件几何、语义及拓扑检查模型修改；评估新增/删除/修改及无关元素是否被误改。这里的构件类别不包括配电箱任务，需自行扩展，而不是宣称现有数据已覆盖。完整 evaluator、容差和任务生成方式待核查。

### P010 — AEC-Bench
[预印本](https://arxiv.org/abs/2603.29199)；[官方数据](https://huggingface.co/datasets/nomic-ai/aec-bench)。
196 个真实工程文档任务实例，覆盖图纸、平面图、明细、规范、报审资料等。重点是数字化工程工作而非现场物理操作。可借鉴真实工作指令、多文档证据组织、工程任务结果检查。执行预算、基线与自动评价细节待全文核查。

### P011 — Augmented reality on industrial assembly line: Impact on effectiveness and mental workload
[PubMed](https://pubmed.ncbi.nlm.nih.gov/35561532/)；2022。
在真实工业装配环境比较 AR 指令和计算机指令；通过完成时间、错误数及眼动、NASA-TLX、双任务范式研究效果和负荷。可借鉴真实人员对照、客观与主观负荷并行测量。不是 Agent Benchmark；样本量、统计模型和实验结果待正文核查。

### P012 — Comparing Head-Mounted and Handheld Augmented Reality Instructions for Manual Assembly Tasks Under Increasing Spatial Task Complexity
[ACM 2026](https://doi.org/10.1145/3820253.3831407)。
18 人探索性被试内研究，比较显示器、手持 AR、头显 AR 三种指导方式，设置三个空间任务复杂度；记录时间、装配错误及改编 RTLX 负荷。研究使用未验证的改编负荷量表，不能不加说明地等同于标准 NASA-TLX。可借鉴：被试内控制个体差异、难度分层，后续需检查任务顺序平衡及统计方法。

## 当前结论及证据边界
1. 空间问答、规划诊断、导航、协作和 BIM 数字操作已有分别对应的评测。
2. 已核查的研究不能直接证明不存在融合真实建筑观测、人员协作和 BIM 写入的端到端评测；须开展针对性检索。
3. SpatialMP4ToBIM 的 RGB、Depth、Pose 与目标 BIM 可作为候选输入/输出，实际可用性和精度尚需测定；参考 BIM 要独立校验。
4. 区分离线感知、在线导航指导、数字工具自主操作以及真实物理执行，不把人的行走或测量归为 Agent 自主物理执行。
5. 暂不制定最终任务类别、误差阈值或单一综合分数。先建立证据矩阵，并补充建筑现场巡检、跨楼层路线、人机实验统计、权限和安全约束。
