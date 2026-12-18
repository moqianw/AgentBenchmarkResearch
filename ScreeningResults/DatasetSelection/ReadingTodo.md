# 建筑空间 Agent 数据集专项阅读筛选

日期：2026-12-18。目标由通用 Benchmark 任务/评价迁移转为数据集调研：调查哪些原始数据可以复用、哪些任务标注可以复用、哪些方法可以用于自建数据。此清单为本轮推荐阅读优先级，不是已完成全文及下载审计。

## 范围与标准

- 以[140条正文资格通过文献](../README.md)、[87条质量筛选](../QualityScreening/Included.md)、[30篇核心阅读](../ReadingSelection/ReadingTodo.md)、[建筑巡检97篇数据核查](../BuildingInspection/Datasets/README.md)为主，结合[1439条主索引](../../Literature/LiteratureIndex.md)的关键数据类题名补入基础数据论文，以及[187条建筑巡检专项索引](../../Literature/BuildingInspection.md)补入高相关数据资源。并非对1626条原始记录逐篇全文重筛。
- A类核心 27 篇：明确与真实建筑空间/空间采集、建筑或工业巡检、实地人机协同、导航轨迹、空间或BIM语义标注有直接数据关联。可以尚未公开或是邻近场景，但须标注限制。P1317 与 BI024 同一论文只计一次；BI033 原先为数据记录，本轮核实配套论文后计一次。
- B类按需 22 篇：原始数据的补充选型、生成环境/任务、采集方法、目录/综述及仍待核实资源，暂缓完整精读；其余论文不在本轮推荐阅读清单，不作永久排除。纯模型架构、性能指标、人员实验和泛工具调用论文暂不优先，除非后续确认独特可用数据。
- 恢复与本目标紧密相关但未入原核心30、甚至未入140资格队列的基础数据论文，例如 ScanNet、Matterport3D、HM3D、Hilti、BI033。老版本并不因年份自动排除；质量与开放性仍需独立复核。

## 第一批阅读顺序（12篇）

- [ ] BI001 · [VS-BIM / CER-QA](https://doi.org/10.1016/j.aei.2025.103985) — 最贴近视频+BIM的空间安全推理；不能据此断言发布完整Mesh/视频/IFC
- [ ] BI033 · [Labelled Indoor Point Cloud Dataset for BIM Related Applications](https://www.mdpi.com/2306-5729/8/6/101) — 直接获得建筑构件与实际扫描对应关系；研究设计/实测差异
- [ ] P1310 · [BIMNet](https://doi.org/10.1016/j.autcon.2025.106096) — Scan-to-BIM参考真值、几何与拓扑；文件入口待核
- [ ] BI069 · [ConSLAM: Construction Data Set for SLAM](https://doi.org/10.1061/JCCEE5.CPENG-5212) — 借鉴实际建筑空间采集、位姿与轨迹真值；未确认配套BIM
- [ ] BI030 · [Rohbau3D](https://doi.org/10.1038/s41597-025-05827-7) — 真实建筑施工场地几何；非连续视频
- [ ] P026 · [ScanNet](https://www.scan-net.org/ScanNet/) — 与SpatialMP4的数据结构直接对应；未确认建筑BIM或巡检任务
- [ ] P451 · [Habitat-Matterport 3D Dataset (HM3D)](https://arxiv.org/abs/2109.08238) — 用于建交互式室内导航环境，不等于原始巡检视频或IFC；HM3D-Sem语义版另核
- [ ] P1330 · [IndEgo](https://arxiv.org/html/2511.19684v1) — 真实工业操作与错误、协作进度、辅助任务的数据采集
- [ ] P007 · [HoloAssist](https://arxiv.org/pdf/2309.17024) — 作业动作、错误、人工纠正和主动干预标签
- [ ] BI177 · [InspecSafe-V1](https://www.nature.com/articles/s41597-026-07796-x) — 多传感器巡检采集、异常标注与多模态推理；非建筑BIM专属
- [ ] P043 · [SafeBuild-Bench](https://doi.org/10.1145/3770855.3817581) — 可借鉴图像筛选、专家标注、安全任务和时间划分；并非轨迹数据
- [ ] P1317 / BI024 · [ConstructionSite 10k](https://doi.org/10.1017/dce.2026.10044) — 可直接参考危险/违规对象、问题与空间定位标注；P与BI重复只计一篇

## A类：核心阅读（27篇）

### 一、真实三维建筑环境与空间采集（8篇）

|编号|论文/项目|数据及资源入口|选择理由|证据状态|
|---|---|---|---|---|
|BI033|[Labelled Indoor Point Cloud Dataset for BIM Related Applications](https://www.mdpi.com/2306-5729/8/6/101)|实测室内语义点云、as-built BIM；4个房间含实验室/车间；[数据](https://zenodo.org/records/7948116)|直接获得建筑构件与实际扫描对应关系；研究设计/实测差异|本次论文及数据入口复核|
|P1310|[BIMNet](https://doi.org/10.1016/j.autcon.2025.106096)|真实点云、IFC表示的BIM数据|Scan-to-BIM参考真值、几何与拓扑；文件入口待核|本次出版社摘要复核|
|BI069|[ConSLAM: Construction Data Set for SLAM](https://doi.org/10.1061/JCCEE5.CPENG-5212)|五段时空同步的图像、LiDAR、惯性数据，参考扫描与真值轨迹；[数据](https://github.com/mac137/ConSLAM)|借鉴实际建筑空间采集、位姿与轨迹真值；未确认配套BIM|本次机构库摘要复核|
|BI030|[Rohbau3D](https://doi.org/10.1038/s41597-025-05827-7)|14处施工环境、504次扫描；点云、RGB、强度、法线及全景渲染；[项目](https://github.com/RauchLukas/rohbau3d)|真实建筑施工场地几何；非连续视频|本次原始论文复核|
|P026|[ScanNet](https://www.scan-net.org/ScanNet/)|RGB-D序列、位姿、Mesh、实例级语义标注；数据需按协议申请|与SpatialMP4的数据结构直接对应；未确认建筑BIM或巡检任务|本次官方项目复核|
|P027|[Matterport3D](https://3dvision.princeton.edu/projects/2017/Matterport3D/)|90个建筑尺度场景，RGB-D全景、Mesh、相机位姿及语义；数据需协议申请|建筑尺度虚拟导航场景和语义地图|本次官方项目复核|
|P451|[Habitat-Matterport 3D Dataset (HM3D)](https://arxiv.org/abs/2109.08238)|1000个真实建筑尺度三维扫描、Mesh和纹理；[数据](https://aihabitat.org/datasets/hm3d/)（学术非商业协议）|用于建交互式室内导航环境，不等于原始巡检视频或IFC；HM3D-Sem语义版另核|本次官方项目复核|
|P1324|[Hilti SLAM Challenge 2023](https://doi.org/10.1109/lra.2024.3421791)|多个施工场地、手持/机器人多会话SLAM采集与真值；[数据](https://hilti-challenge.com/dataset-2023)|参考跨楼层、重复采集、轨迹对齐与测量质量|本次官方数据复核|

### 二、建筑巡检与现场标注（5篇）

|编号|论文/项目|数据及资源入口|选择理由|证据状态|
|---|---|---|---|---|
|BI001|[VS-BIM / CER-QA](https://doi.org/10.1016/j.aei.2025.103985)|论文使用360°视频、BIM与3D语义认知图；CER-QA问答，具体发布文件尚待核|最贴近视频+BIM的空间安全推理；不能据此断言发布完整Mesh/视频/IFC|本次出版社摘要复核|
|BI177|[InspecSafe-V1](https://www.nature.com/articles/s41597-026-07796-x)|真实工业机器人巡检数据、图像、红外视频、深度/雷达点云、环境传感器及安全等级；[项目](https://github.com/liuzy0708/InspecSafe)|多传感器巡检采集、异常标注与多模态推理；非建筑BIM专属|本次原始论文复核|
|P043|[SafeBuild-Bench](https://doi.org/10.1145/3770855.3817581)|3314个施工现场图像任务，危险识别及描述；[数据](https://huggingface.co/datasets/peter23333/SafeBuild-Bench)|可借鉴图像筛选、专家标注、安全任务和时间划分；并非轨迹数据|本次官方数据卡复核|
|P1317 / BI024|[ConstructionSite 10k](https://doi.org/10.1017/dce.2026.10044)|施工图像、图文描述、VQA、目标框和违规定位；[数据](https://huggingface.co/datasets/LouisChen15/ConstructionSite)|可直接参考危险/违规对象、问题与空间定位标注；P与BI重复只计一篇|沿用建筑巡检数据集核查|
|BI032|[Site-Inst](https://www.sciencedirect.com/science/article/pii/S0926580526004000)|施工场景点云，永久与临时构件实例标注|构件实例及场景变化标注；下载入口待核|沿用建筑巡检数据集核查|

### 三、人员作业视频与人机协作数据（5篇）

|编号|论文/项目|数据及资源入口|选择理由|证据状态|
|---|---|---|---|---|
|P1330|[IndEgo](https://arxiv.org/html/2511.19684v1)|工业装配、巡检、维修等第一/第三视角视频；同步眼动、语音、手姿态、运动及半稠密点云；[项目](https://indego-dataset.github.io/)|真实工业操作与错误、协作进度、辅助任务的数据采集|本次官方项目复核|
|P007|[HoloAssist](https://arxiv.org/pdf/2309.17024)|MR头显同步多模态流、人员现场操作和远程指导对话；[项目](https://holoassist.github.io/)|作业动作、错误、人工纠正和主动干预标签|本次官方项目复核|
|P025|[Ego-Exo4D](https://link.springer.com/article/10.1007/s11263-025-02557-6)|实际活动的第一/第三视角多视点观测|多视角数据同步和作业状态标注|沿用主库资格证据；本次未重读全文|
|P063|[CaptainCook4D](https://arxiv.org/html/2312.14556v1)|规程活动视频、正常执行与错误标注（烹饪场景）|可借鉴漏步、错序等错误类型及时间定位，不直接用作施工数据|沿用主库资格证据；本次未重读全文|
|P064|[Ego4D Goal-Step](https://github.com/facebookresearch/ego4d-goalstep)|第一视角规程活动，目标—步骤—子步骤分层标注|可借鉴工人任务分解、时间段与进度标注|沿用主库资格证据；本次未重读全文|

### 四、导航指令、轨迹和人机对话（4篇）

|编号|论文/项目|数据及资源入口|选择理由|证据状态|
|---|---|---|---|---|
|P032|[Room-to-Room (R2R)](https://ar5iv.labs.arxiv.org/html/1711.07280)|室内路径与自然语言路线指令|路线数据结构、导航起终点与指令采集|沿用主库资格证据|
|P085|[Room-Across-Room (RxR)](https://aclanthology.org/2020.emnlp-main.356/)|多语言路线指令与时空对齐|参考语言和观测/轨迹的对齐标注|沿用主库资格证据|
|P217|[LHPR-VLN](https://arxiv.org/pdf/2412.09082)|长程路线、按顺序组织的子任务|参考多巡检点、多工序路线的构建|沿用主库关键正文证据|
|P108|[DialNav](https://arxiv.org/html/2509.12894v1)|多轮远程指导导航任务及对话|参考工人与Agent协同导航的询问/回答/路线记录|沿用主库关键正文证据|

### 五、空间理解与BIM语义标注（5篇）

|编号|论文/项目|数据及资源入口|选择理由|证据状态|
|---|---|---|---|---|
|P003|[OpenEQA](https://openaccess.thecvf.com/content/CVPR2024/papers/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.pdf)|空间问答、历史观测与主动探索任务|参考环境问答、物体属性与空间关系真值构建|沿用主库关键正文证据|
|P004|[VSI-Bench](https://arxiv.org/pdf/2412.14171)|空间视频问答，距离/方向/布局等空间推理标签|头显空间视频标注与几何测量问答；工程容差需独立规定|沿用主库关键正文证据|
|P146|[MMScan](https://arxiv.org/html/2406.09401v1)|三维场景的多层级视觉语言标注|参考从三维对象、关系与区域到描述/问答的标注|沿用主库资格证据|
|P056|[UCS-Bench](https://arxiv.org/html/2606.15200v1)|第一视角视频流空间记忆与时间戳证据问答|参考时序空间状态与可追溯的视频证据|沿用主库关键正文证据|
|P008|[IFC-Bench v2](https://doi.org/10.1016/j.autcon.2026.107260)|IFC模型信息查询任务与答案；[已有数据说明](https://huggingface.co/datasets/sylvainHellin/ifc-bench/blob/main/README.md)（需核具体版本对应）|参考建筑构件GUID、属性、几何信息及BIM查询真值|沿用主库关键正文证据|

## B类：按需阅读与补核（22篇）

|编号|论文/资源|补充用途及限制|
|---|---|---|
|P1316|[OpenConstruction](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7313)|数据集综述与目录，先用来补查可访问资源；不计独立原始数据集|
|P1022|[Habitat-GS](https://arxiv.org/pdf/2604.12626)|Mesh/3DGS交互环境与仿真观测生成；不是已经确认的建筑巡检原始数据集|
|P1344|[ProcTHOR](https://arxiv.org/abs/2206.06994)|可程序化生成大量虚拟建筑环境|
|BI070|[SPC](https://www.mdpi.com/2306-5729/11/1/16)|BIM合成点云与构件语义，按申请访问|
|BI151|[MEP-SEG](https://www.sciencedirect.com/science/article/pii/S2590123026014143)|BIM生成RGB和像素标签，室内机电施工|
|BI130|[SIP](https://doi.org/10.1061/JCCEE5.CPENG-7954)|真实施工语义点云|
|BI129|[Nothing Stands Still](https://doi.org/10.1016/j.isprsjprs.2025.01.010)|多时相建筑点云、配准真值|
|BI031|[HOUSED](https://www.nature.com/articles/s41597-026-09049-3)|住宅缺陷图像；侧重静态观察|
|BI016|[Building defect inspection and data management using computer vision, augmented reality, and BIM technology](https://doi.org/10.1016/j.autcon.2024.105318)|视频-缺陷三维定位-BIM关联流程，数据发布待核|
|BI006|[Automated reality capture for indoor inspection using BIM and a multi-sensor quadruped robot](https://doi.org/10.1016/j.autcon.2024.105930)|BIM地图及机器人的真实数据采集，数据发布待核|
|P036|[Automating on-site object inspection with a quadruped robot and BIM](https://www.sciencedirect.com/science/article/pii/S0926580525006119)|真实巡检与数字孪生对照，案例采集；数据发布待核|
|BI128|[ICON-pose](https://www.emerald.com/aisbe/article/1/1/1/1395781/ICON-pose-an-egocentric-worker-action-recognition)|第一视角工人动作姿态数据集线索；原始来源、版本与开放性待核|
|P006|[PARTNR](https://arxiv.org/pdf/2411.00081)|自动生成协作任务和状态谓词，可作任务标注工具参考|
|P019|[TEACh](https://doi.org/10.1609/AAAI.V36I2.20097)|对话与模拟任务数据，可作人机协作任务参考|
|P013|[CapNav](https://makeabilitylab.cs.washington.edu/media/publications/Su_CapnavBenchmarkingVisionLanguageModelsOnCapabilityConditionedIndoorNavigation_CVPR2026.pdf)|导航能力约束和不可达路径标签|
|P059|[ScanQA](https://openaccess.thecvf.com/content/CVPR2022/papers/Azuma_ScanQA_3D_Question_Answering_for_Spatial_Scene_Understanding_CVPR_2022_paper.pdf)|RGB-D扫描环境中的三维问答补充|
|P078|[ScanRefer](https://daveredrum.github.io/ScanRefer/davezchen_eccv2020_scanrefer.pdf)|语言指称与三维目标关联|
|P071|[Assembly101](https://assembly-101.github.io/)|多视角装配过程视频与动作标注|
|P086|[Ego4D](https://ego4d-data.org/docs/)|通用第一视角原始视频资源|
|P263|[NavRAG](https://aclanthology.org/2025.findings-acl.442/)|导航需求指令自动生成，可借鉴生成与验证流程|
|P183|[IFC-QA](https://openreview.net/forum?id=H6vTDjJMZ9)|工业BIM问答任务数据候选；正式资源入口与版本待核|
|P009|[BIM-Edit](https://arxiv.org/abs/2606.20146)|IFC编辑任务数据候选；[任务数据](https://huggingface.co/datasets/BIM-Edit/BIM-Edit-Tasks)，原始模型及版本待核|

## 阅读时只提取数据集相关信息

1. 场景与来源：真实/合成，建筑用途、施工/运维阶段、采集设备、参与者。
2. 数据模态及文件：RGB/RGB-D/全景/视频、Mesh、点云、3DGS、IFC/BIM、位姿/轨迹、音频、文本；区分论文使用与实际发布。
3. 配准：是否是同一场景，坐标系、尺度、位姿、时间戳、BIM GUID、对齐与校准方法。
4. 标注：对象/构件/缺陷、导航路线、任务步骤、错误、对话/干预、目标状态；标注来源及质量控制。
5. 数据规模及划分：场景/建筑/人员/视频/任务数量分别记录；按建筑/人员或时段划分，防止泄漏。
6. 可用性：论文、数据链接、许可、下载方式、是否完整以及适用于本项目的边界。
7. 数据构建流程：采集、重建、自动/人工标注、质量复核；最后判断直接复用、用于生成任务，还是仅借鉴采集和标注方法。

## 当前关键判断

在已核资源中：ScanNet 确认提供同序列 RGB-D、位姿和 Mesh；BI033/BIMNet 可参考真实点云和BIM对应；ConSLAM 提供施工现场同步观测和真值；VS-BIM 的论文使用360°视频与BIM，但CER-QA数据包是否公开完整 Mesh+巡检视频+BIM 待查。本轮未找到已证实同时可下载、同场景配准且包含上述三种数据的完整资源，不构成对全部领域的不存在证明。

后续优先打开各数据主页、Data Availability、补充材料和数据结构文档，实际下载小样本验证。现有目录与筛选结果保持不变，未把论文实验输入视为已发布数据集，也未将未核文章判定为无数据集。
