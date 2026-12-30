# 建筑巡检任务设计专项文献调研

更新日期：2026-12-30

## 1. 调研目标与筛选口径

研究对象：人员手持移动设备或佩戴 XR 设备获取建筑空间现场观测，结合 BIM 与多模态大模型/Agent，确定巡检目标、检查内容、执行计划、观测要求、任务完成条件和异常处理方式。

本专项聚焦**巡检任务本身**，不以单纯缺陷识别、通用导航或通用具身任务为主要筛选对象。

共整理11篇文献，分为巡检任务建模、巡检计划生成、巡检流程管理、巡检智能执行、真实维护任务数据五类。优先考虑2022年之后发表的Q1/Q2期刊文献。分区沿用[建筑巡检专项筛选口径及期刊证据](../README.md)中的JCR等级；FMUCD所在期刊在本次会话中仅核有SJR Q1，单列为数据资源候选，不计入原仓库JCR质量筛选统计。论文正式卷期与在线年份不一致时分别标注。本文件是专题阅读笔记，不替换原始文献库、质量判定及数据核查结果。

## 2. 文献总表

|序号|已有编号|论文|年份|期刊及等级|研究方向|公开资源/数据状态|当前参考价值|
|---|---|---|---|---|---|---|---|
|01|—|[Ontology-based representation of quality assurance and inspection planning in construction](https://doi.org/10.1016/j.autcon.2025.106268)|2025|Automation in Construction · Q1|巡检任务建模|[OCQA本体](https://w3id.org/ocqa)，实际工程案例数据不可公开|高|
|02|BI005|[Automated facility inspection using robotics and BIM: A knowledge-driven approach](https://doi.org/10.1016/j.aei.2022.101838)|2023（2022 DOI）|Advanced Engineering Informatics · Q1|巡检任务建模|[iSTA本体](https://github.com/civilServant-666/iSTA-model-for-robotic-enabled-facility-inspection)|高|
|03|P034|[Ontology for BIM-Based Robotic Navigation and Inspection Tasks](https://doi.org/10.3390/buildings14082274)|2024|Buildings · Q2|巡检任务建模|[OBRNIT本体](https://github.com/OBRNIT/OBRNIT)|高|
|04|BI038|[IFC framework for inspection and maintenance representation in facility management](https://doi.org/10.1016/j.autcon.2025.106157)|2025|Automation in Construction · Q1|巡检信息建模|生成IFC案例；独立数据下载入口待核|中|
|05|—|[Reducing construction quality costs through ontology-based inspection planning](https://doi.org/10.1016/j.aei.2025.103650)|2025|Advanced Engineering Informatics · Q1|巡检计划生成|数据按申请提供|中|
|06|—|[An ontology for building permit inspection planning](https://doi.org/10.1016/j.aei.2026.105468)|2026在线/2027卷期|Advanced Engineering Informatics · Q1|巡检计划生成|[OBPI本体](https://sebseis.github.io/OBPI/)；研究数据按申请提供|高|
|07|BI052|[Proposing a Quality Inspection Process Model Using Advanced Technologies for the Transition to Smart Building Construction](https://doi.org/10.3390/su15010815)|2023|Sustainability · Q2|巡检流程管理|瓷砖案例；独立数据入口待核|高|
|08|P036|[Automating on-site object inspection with a quadruped robot and BIM](https://doi.org/10.1016/j.autcon.2025.106571)|2025在线/2026卷期|Automation in Construction · Q1|智能执行与主动观测|仿真/真实机器人实验；独立巡检任务数据入口待核|中|
|09|BI026|[An integrated approach for automatic safety inspection in construction: Domain knowledge with multimodal large language model](https://doi.org/10.1016/j.aei.2025.103246)|2025|Advanced Engineering Informatics · Q1|巡检规则推理|真实施工现场数据；独立下载入口待核|中|
|10|BI001|[VS-BIM: A cognitive map-driven framework enhancing MLLM for automatic safety inspection in construction](https://doi.org/10.1016/j.aei.2025.103985)|2026|Advanced Engineering Informatics · Q1|空间巡检推理|CER-QA；独立下载及原始数据开放范围待核|高|
|11|—|[Comprehensive maintenance dataset of building facilities for planned preventive and unplanned maintenance in North American universities](https://doi.org/10.1016/j.dib.2024.110845)|2024|Data in Brief · SJR Q1（JCR资格待核）|真实维护工单数据|[FMUCD](https://data.mendeley.com/datasets/cb8d2nsjss/1)|中|

说明：“—”表示未在本次读取的建筑巡检预保留清单及关联P清单中匹配到编号，不断言其未收录于整个仓库；“待核”不代表不公开。参考价值是面向当前XR+BIM+Agent巡检任务设计阶段的主观排序。

## 3. 巡检任务建模

### 01 · OCQA

**研究目标：** 将施工质量巡检计划所需知识转化为形式化、可复用的知识模型。

**实际实现：** 使用OWL构建OCQA，复用既有建筑领域本体，表示检查活动、检查对象、检查属性、人员、设备和方法，并将检查活动关联施工过程。其核心结构区分要求值（AssignedCharacteristicValue）与实际值（ActualCharacteristicValue），可以通过规则或查询进行符合性判定。

**任务设计参考：**
- 巡检对象及其所属空间、系统；
- 检查项目、目标属性与规范要求；
- 所需人员、设备、方法及执行时间；
- 实测结果、判定依据和结果状态。

**数据与限制：** [OCQA及文档](https://w3id.org/ocqa)公开；[ConstructionBERT及其训练数据](https://huggingface.co/SebSeis/ConstructionBERT)与本体对齐有关，不是完整巡检任务数据集。论文声明实际工程案例数据无权分享。该研究主要提供知识表达基础，不是已经实现完整自动巡检Agent的系统。

### 02 · iSTA（BI005）

**研究目标：** 将BIM中的显式信息与设施管理经验结合，使机器人具备自主设施巡检所需知识。

**实际实现：** Integrated Scene-Task-Agent模型包含三个关联部分：
- Scene：建筑、空间、构件、系统及相关语义；
- Task：设施巡检任务（fmTask）、任务活动（fmActivity）及执行要求；
- Agent：执行者及其能力、模块和可执行活动。

任务层可以描述消防系统、照明系统等巡检类别，并将宏观任务分解为执行者选择、路径规划、目标定位和拍摄等活动。论文通过机器人设施巡检实验验证框架。

**任务设计参考：** 建立“巡检任务—目标构件—子活动—执行能力”的层次关系。其中现场执行者可由机器人改为XR设备使用者，但这是本项目的迁移设想，并非原论文实现。

**公开资源：** [iSTA模型仓库](https://github.com/civilServant-666/iSTA-model-for-robotic-enabled-facility-inspection)，提供本体图表示，不等于公开大规模任务实例集。

### 03 · OBRNIT（P034）

**研究目标：** 统一表达机器人、建筑、导航任务与巡检任务概念及关系。

**实际实现：** 使用Protégé开发本体，并通过Concordia University建筑内的天花板漏水巡检案例及专家调查验证。仓库版本含386个类、45种关系、52种属性和8个个体。

**任务设计参考：** 将BIM对象、巡检目标、导航及观测动作、执行者能力进行关联；区分到达目标与实际完成检查。

**公开资源：** [OBRNIT OWL本体](https://github.com/OBRNIT/OBRNIT/blob/main/OBRNIT.owl)。本体并非大规模任务轨迹或检查样本数据集。

### 04 · IFC inspection and maintenance（BI038）

**研究目标：** 使用IFC标准统一表达设施巡检、损伤与维护信息，使不同BIM软件之间可以交换这些数据。

**实际实现：** 基于IFC 4.3.2.0建立信息框架，关联检查、损伤报告、维护措施与成本，生成IFC案例并通过标准及语义验证。

**任务设计参考：** 将巡检目标、异常记录、证据、维护建议关联到BIM实体，利用统一身份标识追溯结果。该论文重点是信息表达和交换，而非自主生成巡检计划；独立案例文件的公开下载入口尚未核实。

## 4. 巡检计划生成

### 05 · 基于本体的质量成本与巡检计划

**研究目标：** 在施工质量与检查成本之间，为巡检计划提供决策依据。

**实际实现：** 扩展OCQA，利用BIM对象、历史质量数据与潜在不合格成本，通过SHACL规则分析可能缺陷及相应检查成本；采用地坪找平层不平整案例验证。

**任务设计参考：** 设计基于风险、资源需求、检查成本的巡检优先级，而非假定所有对象都必须采用完全相同的巡检策略。该论文并未发布完整的可直接执行任务Benchmark，数据按申请提供。

### 06 · OBPI

**研究目标：** 为建筑许可后的监管现场检查建立结构化计划知识，减少对人工隐性经验的依赖。

**实际实现：** 通过OWL复用和扩展许可、施工、巡检领域本体，并利用SHACL规则推理。包括检查申请、检查类型、检查人员职责、时间窗口、法规、建筑级计划与每日计划等内容。

**任务设计参考：** 任务时间约束、计划层次、执行者职责、规则条件以及检查记录的可追溯性。原研究主要面向许可监管巡检，不等于运维巡检。

**公开资源：** [OBPI文档与RDF](https://sebseis.github.io/OBPI/)；实际研究数据按申请提供。

## 5. 巡检流程管理

### 07 · BIM-based quality inspection process（BI052）

**研究目标：** 将传统纸质建筑施工质量检查转化为结合智能设备与BIM的数字化工作流。

**实际实现：** 开发Revit插件，包含检查表、质量数据、质量追踪、协作消息四个功能模块。根据施工类型创建检查清单，将图像/传感器数据关联BIM对象，再按照质量要求作出合格判断；不合格时定位返工区域并通知人员。实验案例使用瓷砖粘贴质量及热成像观测。

**任务设计参考：** 巡检清单创建、证据采集、构件关联、状态判定、进度记录、返工/复检闭环。独立案例数据公开入口尚未核实。

## 6. 巡检智能执行

### 08 · Quadruped robot and BIM（P036）

**研究目标：** 在现场布局变化、障碍物和BIM与实景不一致情况下完成BIM驱动的目标检查。

**实际实现：** 使用BIM初始化的3D LiDAR SLAM定位、实时三维地图、适应性导航、Next-Best-View观测规划与视觉语言模型分析，进行了仿真验证和真实Spot四足机器人实验。

**任务设计参考：** 为任务定义目标位置、可观测条件、补充观测动作、当前视角不足时的重规划机制。不应把到达某坐标直接视为完成检查。独立公开任务实例/轨迹入口待核。

### 09 · Domain knowledge with MLLM（BI026）

**研究目标：** 结合现场视觉信息与专业安全法规，在复杂施工安全场景中提供有依据的隐患判断。

**实际实现：** 微调多模态模型处理图文输入，构建领域知识库，并通过多步骤推理模块进行检查评估；以武汉地铁施工现场数据验证。

**任务设计参考：** 将检查项目与规范条款、所需观测证据及异常判定依据关联，并评估隐患识别正确性、任务相关性与推理忠实性。该论文并非主要研究多目标巡检路线或完整任务生成；独立数据发布入口待核。

### 10 · VS-BIM（BI001）

**研究目标：** 改善多模态大模型对建筑施工现场空间、时序及风险关系的理解。

**实际实现：** 结合360°现场视频与BIM先验实施三维重建，使用SAM2/CLIP等模型注入语义特征，构建可查询的三维语义认知地图，为MLLM推理提供空间信息。

提出CER-QA，通过场景配置识别、空间推理、时空推理和风险评估四类问题测试方法性能。

**任务设计参考：** 将巡检任务扩展到空间关系、跨视角/时序证据和风险推理。CER-QA最适合借鉴巡检推理问题设计，但不可将其直接等同于具有多目标任务计划、过程状态和完成条件的巡检执行Benchmark，也不能据论文推定视频、BIM、Mesh或完整标注均公开。

## 7. 真实巡检相关任务数据

### 11 · FMUCD

**研究目标：** 统一组织异构建筑设施历史维护工单，为设施管理研究提供真实数据。

**数据内容：** 收集美国、加拿大12所高校2002—2021年的计划性预防维护及非计划性维护记录。按建筑、系统、子系统、构件、工单、人工、费用、天气等九类属性组组织。

**公开数据：** [Mendeley Data](https://data.mendeley.com/datasets/cb8d2nsjss/1)。

**任务设计参考：** 真实设施类别、业务分类、维护任务来源及工单组织方式。它是维护工单数据集，不是包含完整巡检过程、观测轨迹、逐项判定条件和目标集合的Benchmark。SJR分区证据不自动满足本仓库JCR筛选口径。

## 8. 优先阅读清单

- [ ] 02 · iSTA — 宏观任务及子活动分解、场景和执行者关联。
- [ ] 01 · OCQA — 原子检查项、检查属性、要求值、实际值和判定规则。
- [ ] 03 · OBRNIT — 目标构件、观测行为及执行能力。
- [ ] 07 · BIM-based quality inspection process — 巡检流程、进度、反馈和复检。
- [ ] 10 · VS-BIM — 建筑空间及安全风险推理测试任务。
- [ ] 06 · OBPI — 计划层次、资源与时间约束。
- [ ] 04 · IFC framework — 巡检记录与IFC实体关联。
- [ ] 08 · Quadruped robot and BIM — 遮挡、补充观测及动态重规划。
- [ ] 09 · Domain knowledge with MLLM — 巡检规则推理。
- [ ] 05 · Cost-based inspection planning — 检查优先级及成本。
- [ ] 11 · FMUCD — 真实维护工单和业务分类。

## 9. 对后续Benchmark任务设计的初步启示

以下为从上述研究推导出的本项目设计方向，而非任何单篇论文的现成数据格式：

|维度|建议内容|重点参考|
|---|---|---|
|任务输入|自然语言要求、BIM/IFC、现场观测、巡检规则|iSTA、OCQA、VS-BIM|
|巡检目标|目标构件身份、类型、系统、位置、目标集合|iSTA、OBRNIT|
|任务分解|巡检任务→目标对象→检查项目→必要观测/操作|iSTA、OCQA|
|任务约束|人员能力、可达性、可见性、顺序依赖、规范及时间|OBRNIT、OBPI|
|判定条件|要求值、实际值、证据、合格/不合格/证据不足|OCQA、Quality Inspection Process Model|
|任务反馈|进度、异常记录、补充观测、待复检、结束状态|Quality Inspection Process Model、P036|
|数据及评价|目标/检查项覆盖、判定正确性、约束满足、过程证据|VS-BIM、OCQA、iSTA|

当前11篇文献分别提供巡检知识、本体、流程或推理/执行方法。不能据此认定存在公开的、同时包含BIM、第一视角观测、完整巡检目标集合、检查计划、过程反馈和完成条件的任务数据集。后续应重点核验公开资源实际文件与标注结构，并从规范、真实记录和专家任务设计补充完整实例。
