# 建筑巡检数据集专项阅读筛选（2026-12-18）

研究目标：仅针对建筑巡检（施工安全、建筑质量缺陷、室内设施运维）数据集及其数据采集/构建方法，不再以广义Agent Benchmark为主筛选目标。优先考虑室内建筑、真实巡检、多模态、场景与BIM配准、缺陷及任务真值。

## 筛选范围与结果

- 主输入：[97篇建筑巡检质量初筛](../Included.md)、[原数据核查表](PaperDatasetAudit.md)、[去重数据集目录](DatasetCatalog.md)。参照[187条专项发现记录](../../../Literature/BuildingInspection.md)、[广义数据集筛选](../../DatasetSelection/ReadingTodo.md)补充直接相关论文。
- 不把实验使用的照片、视频、BIM、Mesh自动认定为公开数据集；资源入口不等于下载验证。对于无公开入口、有数据集存在证据的论文依然可阅读，标明限制。
- 以论文/研究而非数据集数量计数，ConstructionSite 10k的BI024和P1317合并；BI025只是复用，不计新数据集。
- 原97篇本轮全部按已有数据核查与题录用途分级（非全部重新全文阅读）。7篇扩展来自主库或原专项未纳入条目，其中2022年的SODA仅作为经典补充；不修改原年份、等级筛选或广义阅读清单。

|分类|原97篇|补充|合计|含义|
|---|---:|---:|---:|---|
|A 核心巡检数据集论文|11|1|12|直接建筑巡检数据或现场数据集已有证据|
|B 支撑数据论文|7|2|9|真实建筑环境、BIM/点云、合成数据；本身未必包含巡检任务|
|C 数据采集与构建方法|7|1|8|最相关的巡检案例；不计为已公开数据集|
|D 按需参考|9|3|12|重复使用、专项风险、数据目录、经典或邻近场景|
|当前暂缓|63|—|63|本阶段没有必要优先阅读，不等于无数据集|
|总计|97|7|104|选入41篇，原97中选34篇；补充7篇|

## 首批10篇：按项目需求排序

优先围绕室内建筑、采集数据、真实BIM/视频对齐，以及巡检真值展开；包括数据论文和方法论文，二者不混计。
- [ ] BI001（A）[VS-BIM: A cognitive map-driven framework enhancing MLLM for automatic safety inspection in construction](https://doi.org/10.1016/j.aei.2025.103985) — 最接近同场景视频+BIM巡检语义数据；重点确认是否含3D资产和配准
- [ ] BI089（A）[Mobile robot inspection of building plenum spaces via vision-based multi-sensor fault detection](https://doi.org/10.1016/j.autcon.2026.106889) — 最贴近室内机电设施故障巡检；非已确认开放资源
- [ ] BI031（A）[Housing-Dimensional Visual Inspection Image Dataset towards Aging Residential Buildings in Chinese Urban Physical Examinations](https://doi.org/10.1038/s41597-026-09049-3) — 真实建筑运维/体检缺陷体系与专家审核
- [ ] BI016（C）[Building defect inspection and data management using computer vision, augmented reality, and BIM technology](https://doi.org/10.1016/j.autcon.2024.105318) — 重点参考头显采集和缺陷到BIM构件的对应
- [ ] BI006（C）[Automated reality capture for indoor inspection using BIM and a multi-sensor quadruped robot](https://doi.org/10.1016/j.autcon.2024.105930) — 真实空间、多传感器和BIM关联的采集方案
- [ ] P036（C）[Automating on-site object inspection with a quadruped robot and BIM](https://doi.org/10.1016/j.autcon.2025.106571) — 定义实际巡检路线、目标对象与BIM对照
- [ ] BI069（B）[ConSLAM: Construction Data Set for SLAM](https://www.repository.cam.ac.uk/items/693c260b-e145-4f01-ad88-d2031e4c0590) — 现场移动采集、轨迹和多模态同步；BIM未确认
- [ ] BI033（B）[Labelled Indoor Point Cloud Dataset for BIM Related Applications](https://www.mdpi.com/2306-5729/8/6/101) — 现场扫描与BIM对照；原BI033为数据记录，本轮关联正式论文
- [ ] BI024（A）[Are large pre-trained vision language models effective construction safety inspectors](https://www.cambridge.org/core/journals/data-centric-engineering/article/are-large-pretrained-vision-language-models-effective-construction-safety-inspectors/4F9F8B39B34FD6F2B201C9947CDF42E8) — 完整图像-问题-违规-目标标注；与P1317去重
- [ ] P043（A）[SafeBuild-Bench: A Temporal-Robust Construction Safety Benchmark with Graph-Enhanced Data Mining](https://doi.org/10.1145/3770855.3817581) — 专家审核、风险类别、时序划分和数据挖掘

## A · 核心巡检数据集（12篇）

|编号|论文|年份/来源|数据集或数据|模态/已知规模|公开状态/入口|筛选理由|来源范围|
|---|---|---|---|---|---|---|---|
|BI001|[VS-BIM: A cognitive map-driven framework enhancing MLLM for automatic safety inspection in construction](https://doi.org/10.1016/j.aei.2025.103985)|2026 · Advanced Engineering Informatics|CER-QA|研究用360°视频、BIM、3D认知图；构建空间、时序、风险问答|原始模态发布范围和独立下载未核；[原文](https://www.sciencedirect.com/science/article/pii/S147403462500878X)|最接近同场景视频+BIM巡检语义数据；重点确认是否含3D资产和配准|97篇内|
|BI024（P1317）|[Are large pre-trained vision language models effective construction safety inspectors](https://www.cambridge.org/core/journals/data-centric-engineering/article/are-large-pretrained-vision-language-models-effective-construction-safety-inspectors/4F9F8B39B34FD6F2B201C9947CDF42E8)|2026 · Data-Centric Engineering|ConstructionSite 10k|10,013现场图像；描述、违规VQA、对象框与定位|[公开数据卡](https://huggingface.co/datasets/LouisChen15/ConstructionSite)|完整图像-问题-违规-目标标注；与P1317去重|97篇内|
|P043|[SafeBuild-Bench: A Temporal-Robust Construction Safety Benchmark with Graph-Enhanced Data Mining](https://doi.org/10.1145/3770855.3817581)|2026 · KDD|SafeBuild-Bench|3,314独立图像任务：危险识别、风险描述；时间信息|[公开数据卡](https://huggingface.co/datasets/peter23333/SafeBuild-Bench)|专家审核、风险类别、时序划分和数据挖掘|专项补充|
|BI062|[Tailored vision-language framework for automated hazard identification and report generation in construction sites](https://doi.org/10.1016/j.aei.2025.103478)|2025 · Advanced Engineering Informatics|CHD|1,308真实施工图像、32类风险及报告相关文本|独立下载未核；[原文](https://www.sciencedirect.com/science/article/pii/S1474034625003714)|风险分类和自然语言巡检报告|97篇内|
|BI063|[Vision-grounded safety hazard identification and caption generation for equipment installation construction](https://www.sciencedirect.com/science/article/pii/S1474034626007007)|2026 · Advanced Engineering Informatics（刊期待核）|EICSITD|37,520设备安装施工图文对，自动分级标注、规范关联与定位|独立下载未核；[原文](https://www.sciencedirect.com/science/article/pii/S1474034626007007)|设备安装巡检、安全语义和自动标注|97篇内|
|BI066|[Visual Question Answering-based Referring Expression Segmentation for construction safety analysis](https://doi.org/10.1016/j.autcon.2025.106127)|2025 · Automation in Construction|scenario-questions（VQA-RESCon）|论文报告20万图像、16个问题；精确分割标注来源另核|独立下载及具体版本未核；[原文](https://www.sciencedirect.com/science/article/pii/S0926580525001670)|从风险判断到图像目标区域定位|97篇内|
|BI031|[Housing-Dimensional Visual Inspection Image Dataset towards Aging Residential Buildings in Chinese Urban Physical Examinations](https://doi.org/10.1038/s41597-026-09049-3)|2026 · Scientific Data|HOUSED|老旧住宅实地检查：26,984检测图像、89,221框、19类；80,717分类裁剪样本|[Science Data Bank](https://doi.org/10.57760/sciencedb.28941)；[论文数据可用性](https://www.nature.com/articles/s41597-026-09049-3_reference.pdf)|真实建筑运维/体检缺陷体系与专家审核|97篇内|
|BI132|[A dataset of building surface defects collected by UAVs for machine learning-based detection](https://doi.org/10.1038/s41597-025-06318-5)|2025 · Scientific Data|MBDD2025|无人机表面缺陷RGB、目标框；14,471图像|[Zenodo](https://zenodo.org/records/15622584)|外表面缺陷类型、图像采集与检测标签|97篇内|
|BI133|[From instance segmentation to physical quantification: High-resolution UAV-based dataset for façade defect assessment](https://www.sciencedirect.com/science/article/pii/S0926580526002219)|2026 · Automation in Construction|CUBIT-InSeg|6,996高分辨率UAV图像、62,187裂缝/剥落实例；论文另演示孪生配准与物理量测|[官方项目](https://github.com/BenyunZhao/CUBIT-InSeg)，配套完整BIM未核|从缺陷像素掩码到实际位置与尺度|97篇内|
|BI134|[Deployment-oriented benchmark for automated UAV-based facade defect detection](https://www.sciencedirect.com/science/article/pii/S0926580526005212)|2026 · Automation in Construction|BFD-UAV2K|42座建筑的2,000张全幅图像；三类缺陷|[项目](https://github.com/Real-world-UAV-Structural-Defects/BFD-UAV2K)|按建筑而非图像划分，避免同建筑泄漏|97篇内|
|BI137|[Unified framework for cross-modal alignment and thermal analysis of UAV-acquired RGB–thermal imagery for building inspection](https://www.sciencedirect.com/science/article/pii/S0926580526004097)|2026 · Automation in Construction|DBSD|可见光/热红外图像及语义分割；PST900、FMB为通用对照|独立下载、规模待核；[原文](https://www.sciencedirect.com/science/article/pii/S0926580526004097)|热异常、跨模态图像对齐与外立面检查|97篇内|
|BI089|[Mobile robot inspection of building plenum spaces via vision-based multi-sensor fault detection](https://doi.org/10.1016/j.autcon.2026.106889)|2026 · Automation in Construction|现场吊顶夹层数据集（名称待核）|真实吊顶内设备故障；视觉、点云距离及热对比；出版社明确存在现场采集数据|[原文](https://www.sciencedirect.com/science/article/pii/S0926580526001305)；下载、确切字段和规模待核|最贴近室内机电设施故障巡检；非已确认开放资源|97篇内|

## B · 场景/BIM支撑数据（9篇）

|编号|论文|年份/来源|数据集或数据|模态/已知规模|公开状态/入口|筛选理由|来源范围|
|---|---|---|---|---|---|---|---|
|BI030|[Rohbau3D: A Shell Construction Site 3D Point Cloud Dataset](https://doi.org/10.1038/s41597-025-05827-7)|2025 · Scientific Data|Rohbau3D|14个施工环境、504次TLS扫描、RGB/强度/法线/全景渲染；单次扫描未统一为同一建筑坐标|[项目](https://github.com/RauchLukas/rohbau3d)|环境几何，不把静态全景渲染称为巡检视频|97篇内|
|BI069|[ConSLAM: Construction Data Set for SLAM](https://www.repository.cam.ac.uk/items/693c260b-e145-4f01-ad88-d2031e4c0590)|2023/2024（卷期待核） · Cambridge repository（论文）|ConSLAM|5段施工现场时空同步图像、LiDAR、IMU、参考扫描及轨迹真值|[项目](https://github.com/mac137/ConSLAM)|现场移动采集、轨迹和多模态同步；BIM未确认|97篇内|
|BI033|[Labelled Indoor Point Cloud Dataset for BIM Related Applications](https://www.mdpi.com/2306-5729/8/6/101)|2023 · Data|Labelled Indoor Point Cloud Dataset for BIM Related Applications|标注室内点云、as-built BIM|[Zenodo](https://zenodo.org/records/7948116)|现场扫描与BIM对照；原BI033为数据记录，本轮关联正式论文|专项补充|
|P1310|[Dataset and benchmark for as-built BIM reconstruction from real-world point cloud (BIMNet)](https://doi.org/10.1016/j.autcon.2025.106096)|2025 · Automation in Construction|BIMNet|真实建筑点云与IFC表示的BIM|数据入口/许可待核|参考构件几何与拓扑真值；原任务是Scan-to-BIM而非巡检|专项补充|
|BI032|[Deep learning framework for point cloud instance segmentation in construction sites](https://www.sciencedirect.com/science/article/pii/S0926580526004000)|2026（在线） · Automation in Construction|Site-Inst|施工场景点云、永久/临时构件实例标签|数据下载待核|巡检对象和构件实例建模|97篇内|
|BI130|[SIP: A Construction-Phase 3D LiDAR Data Set Capturing Real-World Sensing Constraints](https://doi.org/10.1061/JCCEE5.CPENG-7954)|2026 · Journal of Computing in Civil Engineering|SIP|真实施工内外三维LiDAR点云、语义分割|[项目](https://github.com/syoi92/SIP_dataset)|实际遮挡与构件语义|97篇内|
|BI129|[Nothing Stands Still: A spatiotemporal benchmark on 3D point cloud registration under large geometric and temporal change](https://doi.org/10.1016/j.isprsjprs.2025.01.010)|2025 · ISPRS Journal of Photogrammetry and Remote Sensing|Nothing Stands Still (NSS)|多时相真实建筑点云及配准真值|[下载](https://www.nothing-stands-still.com/download)|巡检前后变化及跨时相对齐|97篇内|
|BI070|[A BIM-Derived Synthetic Point Cloud (SPC) Dataset for Construction Scene Component Segmentation](https://www.mdpi.com/2306-5729/11/1/16)|2026 · Data|SPC|BIM合成激光点云及构件语义|按论文申请；非真实视频|合成巡检环境、自动标注|97篇内|
|BI151|[AR-based MEP progress monitoring using BIM and synthetic data](https://www.sciencedirect.com/science/article/pii/S2590123026014143)|2026 · Results in Engineering（刊名待核）|MEP-SEG|BIM与Isaac Sim生成RGB及像素标签，另使用真实图像适应|按论文申请|机电施工进度监测，合成数据生成|97篇内|

## C · 数据采集与构建方法（8篇）

|编号|论文|年份/来源|数据集或数据|模态/已知规模|公开状态/入口|筛选理由|来源范围|
|---|---|---|---|---|---|---|---|
|BI006|[Automated reality capture for indoor inspection using BIM and a multi-sensor quadruped robot](https://doi.org/10.1016/j.autcon.2024.105930)|2025 · Automation in Construction|室内真实采集案例（非已确认公开集）|4D BIM地图、RGB-D、IMU、2D LiDAR与现场重建/检查|数据包是否发布待核|真实空间、多传感器和BIM关联的采集方案|97篇内|
|BI016|[Building defect inspection and data management using computer vision, augmented reality, and BIM technology](https://doi.org/10.1016/j.autcon.2024.105318)|2024 · Automation in Construction|AR现场缺陷检查案例（数据集待核）|现场视频、缺陷空间位置和尺寸、BIM记录关联|数据包/训练集具体名称待核|重点参考头显采集和缺陷到BIM构件的对应|97篇内|
|P036|[Automating on-site object inspection with a quadruped robot and BIM](https://doi.org/10.1016/j.autcon.2025.106571)|2026 · Automation in Construction|真实及仿真巡检实验|BIM、机器人3D LiDAR定位、现场偏差及自适应视点|数据包是否发布待核|定义实际巡检路线、目标对象与BIM对照|专项补充|
|BI044|[A UAV-based explore-then-exploit system for autonomous indoor facility inspection and scene reconstruction](https://www.sciencedirect.com/science/article/abs/pii/S0926580523000134)|2023 · Automation in Construction|室内设施UAV采集案例|探索、覆盖采集、三维重建、轨迹|数据包是否发布待核|获取完整巡检覆盖和现场三维数据|97篇内|
|BI028|[AutoRepo: A general framework for multimodal LLM-based automated construction reporting](https://doi.org/10.1016/j.eswa.2024.124601)|2024（在线） · Expert Systems with Applications|AutoRepo现场数据与报告案例|无人平台现场图像、标准报告和专家核验|具体数据集/开放状态待核|从巡视证据到报告的记录结构|97篇内|
|BI118|[Remote reality capture for construction progress monitoring using Multi-Agent Robotic system for Inspection On-site (MARIO)](https://www.sciencedirect.com/science/article/pii/S0924271626005010)|2026 · ISPRS Journal of Photogrammetry and Remote Sensing|MARIO现场采集案例（用途线索）|多机器人全景及直播、远程现场检查|原始文件及公开性尚待核|覆盖多个巡检位置与多视点记录|97篇内|
|BI082|[Comprehensive construction site-level dimensional quality inspection of concrete structures: A Scan-vs-BIM framework](https://doi.org/10.1016/j.measurement.2026.122132)|2026 · Measurement|Scan-vs-BIM工程质量案例（用途线索）|建筑尺寸检查、区域、合格条件|原始数据、标注与公开性尚待核|构造几何偏差与规范容差真值|97篇内|
|BI090|[Actively-exploring thermography-enabled autonomous robotic system for detecting and registering HVAC thermal leaks](https://doi.org/10.1016/j.autcon.2023.104901)|2023 · Automation in Construction|热巡检实验（用途线索）|HVAC热泄漏定位与点云记录|原始文件及公开性尚待核|补充机电热异常的定位标签|97篇内|

## D · 按需参考（12篇）

|编号|论文|年份/来源|数据集或数据|模态/已知规模|公开状态/入口|筛选理由|来源范围|
|---|---|---|---|---|---|---|---|
|BI025|[Tandem CCV-VLM: Visual construction safety inspection based on Collaborative Cross-Verification VLM](https://www.sciencedirect.com/science/article/pii/S1474034626005331)|2026 · Advanced Engineering Informatics|ConstructionSite 10k复用|同BI024已有图像标注|不新增独立数据|研究标注复用及交叉验证|97篇内|
|BI026|[An integrated approach for automatic safety inspection in construction: Domain knowledge with multimodal large language model](https://doi.org/10.1016/j.aei.2025.103246)|2025 · Advanced Engineering Informatics|施工安全指令微调数据|现场视觉与安全文本|版本及开放性待核|领域规则、训练数据|97篇内|
|BI064|[Construction Safety Hazard Identification and Corrective Action Generation Based on a Fine-Tuned Vision–Language Model](https://www.mdpi.com/2075-5309/16/22/4498)|2026 · Buildings|施工危险及行动文本|现场危险图文训练集|向作者申请；具体版本待核|缺陷/风险纠正措施|97篇内|
|BI065|[Construction site fall hazard identification and automated captioning using adapted vision-language models](https://doi.org/10.1016/j.autcon.2026.106790)|2026 · Automation in Construction|坠落风险图文数据|现场高处作业风险与文本|规模/下载待核|单一风险细分类型|97篇内|
|BI067|[Optimizing large vision-language models for context-aware construction safety assessment](https://doi.org/10.1016/j.autcon.2025.106510)|2025/2026（卷期待核） · Automation in Construction|上下文安全数据|视觉安全微调与评测|来源和规模待核|上下文安全推理补充|97篇内|
|BI123|[Real-Time Detection of Unsafe Worker Behaviors via Adaptive Vision Transformers in Construction Sites](https://doi.org/10.3390/buildings15224205)|2025 · Buildings|Construction Action Recognition、Construction Site Safety|已有短视频/动作标签与静态目标标注|[视频项目](https://github.com/S1mpleyang/ConstructionActionRecognition)；版本/许可待核|工人不安全行为识别；原文为复用|97篇内|
|BI027|[Safety compliance checking of construction behaviors using visual question answering](https://www.sciencedirect.com/science/article/pii/S0926580522004502)|2023（卷期待核） · Automation in Construction|安全规则-VQA|施工图像-规则-问答|开放性待核|2022年在线发表，原97篇年份口径有冲突，保留为经典补充|97篇内|
|BI131|[SODA: A large-scale open site object detection dataset for deep learning in construction](https://doi.org/10.1016/j.autcon.2022.104499)|2022 · Automation in Construction|SODA|施工现场角色/材料/机器/布局目标分类；论文报告最终19,846图像|论文报告公开，现用下载链接待核|2022年经典数据论文，列为扩展，不改变此前时间门槛|专项补充|
|BI135|[BD3: Building Defects Detection Dataset for Benchmarking Computer Vision Techniques for Automated Defect Identification](https://doi.org/10.1145/3671127.3698789)|2024 · ACM BuildSys|BD3|建筑缺陷分类图像|[作者项目下载链接问题](https://github.com/Praveenkottari/BD3-Dataset/issues/2)，未确认恢复|2024会议论文，未纳入原97；可借鉴缺陷分类，暂不依赖下载|专项补充|
|BI177|[Multimodal Benchmark for Safety Assessment in Industrial Inspection Scenarios](https://doi.org/10.1038/s41597-026-07796-x)|2026 · Scientific Data|InspecSafe-V1|工业机器人多模态真实巡检，5013实例/2239点|[项目](https://github.com/liuzy0708/InspecSafe)|工业邻近场景；不等同建筑室内BIM巡检数据|97篇内|
|BI167|[Automated wall-climbing robot for concrete construction inspection](https://doi.org/10.1002/rob.22119)|2023 · Journal of Field Robotics|混凝土裂纹/剥落图像集|820标注图像、超过1万现场图像；原文桥梁实验|[原文数据声明](https://onlinelibrary.wiley.com/doi/pdf/10.1002/rob.22119)称按请求提供；正文又称公开发布，需核具体版本|邻近基础设施，不视作建筑专属数据|97篇内|
|P1316|[OpenConstruction: A Systematic Synthesis of Open Visual Data Sets for Data-Centric Intelligence in Construction Monitoring](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7313)|2026 · Journal of Computing in Civil Engineering|OpenConstruction数据集索引|施工监测公开视觉数据资源目录|数据集综述，不是原始数据|用于扩充原始数据论文目录|专项补充|

## 原97篇暂缓（63篇）

BI005、BI007、BI011、BI012、BI013、BI014、BI046、BI048、BI049、BI051、BI091、BI092、BI093、BI094、BI095、BI096、BI104、BI105、BI106、BI107、BI159、BI165、BI166、BI017、BI018、BI019、BI020、BI023、BI052、BI109、BI110、BI119、BI120、BI122、BI169、BI029、BI125、BI126、BI038、BI039、BI040、BI041、BI042、BI043、BI072、BI073、BI075、BI078、BI079、BI080、BI081、BI085、BI088、BI141、BI142、BI143、BI146、BI148、BI150、BI152、BI153、BI154、BI184。依据已有题录及数据核查证据，本轮不优先阅读；对于尚未找到数据证据的论文，后续可复核Data Availability、正文、补充材料再调整，不作永久排除。

## 数据集核查重点

1. 建筑类型、巡检场景、人员或机器人、真实/合成；
2. RGB/RGB-D、连续巡检视频、点云、Mesh/3DGS、BIM/IFC、位姿、传感器数据；
3. 同场景配准、时间同步、坐标系/尺度、IFC GUID、缺陷与构件关联；
4. 巡检目标、缺陷类别、风险等级、规范、测量值、证据图像、检查结果、路线与任务序列；
5. 采集、生成、标注、专家复核与规模（分别按建筑/序列/图像/标签计）、跨建筑划分；
6. 文件实际发布与许可：具体下载入口、格式、样本可读性、是否允许研究使用。

目前重点资源中，VS-BIM 论文使用360°视频与BIM，但未核实CER-QA完整数据包是否同时发布视频、Mesh和IFC；ConSLAM有同步观测与轨迹，BI033与BIMNet提供点云+BIM关联，Rohbau3D为静态扫描及渲染。不能把不同来源的独立数据当成同场景配准的完整资源。后续应实际下载样本验证。

新增核查发现：BI089的出版社摘要明确有现场吊顶数据集；HOUSED的论文数据可用性给出Science Data Bank链接；BI167的正文与数据可用性声明有差异，故降为邻近候选；BD3作者的官方项目有下载失效记录。上述数据存在与开放状态仍按原始来源和实际下载分开记录。本清单未批量下载数据，未重新核查所有期刊等级或完成逐篇全文评审。
