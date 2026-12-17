# 已识别具名数据集（按数据资源去重）

仅统计已从公开来源确认由论文构建或使用的具名数据集；不把仅在相关工作出现的数据集计作实际使用。公开入口不等于已实际下载、校验或许可全部适用。CER-QA和HOUSED等的独立资源地址仍待核；ConstructionSite 10k由两篇共用。

|编号|数据集|论文|关系|任务|模态/标注|规模|开放状态|来源及下载|
|---|---|---|---|---|---|---|---|---|
|DS001|CER-QA|BI001|作者构建|建筑施工空间推理|问答；研究方法输入为360°视频、BIM及三维认知图，不能推定全套输入随数据发布|规模待核|未定位独立下载|[论文证据](https://www.sciencedirect.com/science/article/pii/S147403462500878X)|
|DS002|ConstructionSite 10k|BI024,BI025|BI024构建；BI025复用|施工安全视觉语言评测|RGB图像、描述、违规VQA、边界框、视觉定位|10013图像；7009训练/3004测试|公开数据入口|[论文证据](https://www.cambridge.org/core/journals/data-centric-engineering/article/are-large-pretrained-vision-language-models-effective-construction-safety-inspectors/4F9F8B39B34FD6F2B201C9947CDF42E8) · [数据入口](https://huggingface.co/datasets/LouisChen15/ConstructionSite)|
|DS003|CHD（Construction Hazard Dataset）|BI062|作者构建|施工危险识别与报告|真实现场图像及危险类别/图文配对|1308图像，32类|未定位独立下载|[论文证据](https://scholars.cityu.edu.hk/en/publications/tailored-vision-language-framework-for-automated-hazard-identific/)|
|DS004|EICSITD|BI063|作者构建|设备安装施工安全|图文对、危险识别与视觉定位相关标注|37520图文对|未定位独立下载|[论文证据](https://www.sciencedirect.com/science/article/pii/S1474034626007007)|
|DS005|Rohbau3D|BI030|作者构建|真实毛坯/施工室内三维环境|TLS点云XYZ、RGB、强度、法线、全景渲染图；非连续巡检视频|14工地，504次扫描|公开数据入口|[论文证据](https://www.nature.com/articles/s41597-025-05827-7) · [数据入口](https://github.com/RauchLukas/rohbau3d)|
|DS006|HOUSED（含HOUSED-Det等子集）|BI031|作者构建|老旧住宅现场缺陷检查|实地照片、检测/分类标注|HOUSED-Det公开发布部分26984图像；其他子集规模待核|论文报告公开发布；独立地址待核|[论文证据](https://www.nature.com/articles/s41597-026-09049-3)|
|DS007|Site-Inst|BI032|作者构建|施工构件实例分割|点云、永久/临时构件实例标注|4500万标注点，13类|未定位独立下载|[论文证据](https://www.sciencedirect.com/science/article/pii/S0926580526004000)|
|DS008|ConSLAM|BI069|作者构建|施工现场SLAM|同步图像、LiDAR、IMU、TLS真值扫描；BIM和连续视频文件未核|5段采集序列|公开数据入口|[论文证据](https://www.repository.cam.ac.uk/items/693c260b-e145-4f01-ad88-d2031e4c0590) · [数据入口](https://github.com/mac137/ConSLAM)|
|DS009|SPC（Synthetic Point Cloud）|BI070|作者构建|BIM构件语义分割|由公开BIM虚拟激光扫描生成点云及构件语义；真实视频无证据|132虚拟扫描场景，约87.5亿点|向作者申请|[论文证据](https://www.mdpi.com/2306-5729/11/1/16)|
|DS010|Nothing Stands Still（NSS）|BI129|作者构建|时空点云配准|多时相建筑室内点云、配准位姿图；非里程计轨迹|规模待核|公开数据入口|[论文证据](https://doi.org/10.1016/j.isprsjprs.2025.01.010) · [数据入口](https://www.nothing-stands-still.com/download)|
|DS011|SIP（Sites in Pieces）|BI130|作者构建|施工阶段点云语义分割|单站LiDAR扫描、构件语义标签、真实遮挡|规模待核|公开数据入口|[论文证据](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7954) · [数据入口](https://github.com/syoi92/SIP_dataset)|
|DS012|MBDD2025|BI132|作者构建|建筑外表面缺陷|无人机RGB图像、边界框、Pascal VOC/YOLO标签|14471高分辨率图像，6种结构、5类缺陷|公开数据入口|[论文证据](https://www.nature.com/articles/s41597-025-06318-5) · [数据入口](https://zenodo.org/records/15622584)|
|DS013|CUBIT-InSeg|BI133|作者构建|外立面缺陷分割与量化|高分辨率无人机图像、裂缝/剥落实例掩码；应用流程含孪生配准，不能推定配套BIM公开|6996图像，62187实例|公开数据入口（项目标注CC BY 4.0）|[论文证据](https://www.sciencedirect.com/science/article/pii/S0926580526002219) · [数据入口](https://github.com/BenyunZhao/CUBIT-InSeg)|
|DS014|BFD-UAV2K|BI134|作者构建|外立面缺陷检测与跨建筑评测|无人机全幅图像、3类缺陷标签、建筑互斥划分|2000图像，42座建筑|公开数据入口（非商业科研教育）|[论文证据](https://www.sciencedirect.com/science/article/pii/S0926580526005212) · [数据入口](https://huggingface.co/datasets/RealUAV-SD/UAV2K)|
|DS015|DBSD（Drone-based building segmentation dataset）|BI137|作者构建|建筑外立面RGB-热像分割|无人机可见光/热像、语义分割；跨模态偏移|规模待核|未定位独立下载|[论文证据](https://www.sciencedirect.com/science/article/pii/S0926580526004097)|
|DS016|PST900|BI137|复用|RGB-热像分割（通用对照）|可见光、热红外、分割标注；非建筑巡检专用|规模待核|独立入口待核|[论文证据](https://www.sciencedirect.com/science/article/pii/S0926580526004097)|
|DS017|FMB|BI137|复用|RGB-热像分割（通用对照）|可见光、热红外、分割标注；非建筑巡检专用|规模待核|独立入口待核|[论文证据](https://www.sciencedirect.com/science/article/pii/S0926580526004097)|
|DS018|InspecSafe-V1|BI177|作者构建|工业机器人安全巡检（邻近领域）|可见光分割、场景描述、安全等级；红外视频、音频、深度/雷达点云、气体、温湿度同步数据|5013实例，2239巡检点，41机器人|公开项目入口|[论文证据](https://www.nature.com/articles/s41597-026-07796-x) · [数据入口](https://github.com/liuzy0708/InspecSafe)|
|DS019|MEP-SEG|BI151|作者构建|室内机电施工进度|BIM经Isaac Sim生成RGB图像与像素标注；另用真实图像进行域适应|8751合成图像|向作者申请|[论文证据](https://www.sciencedirect.com/science/article/pii/S2590123026014143)|
|DS020|Construction Action Recognition|BI123|复用|施工人员动作识别|短视频、动作标签|原文规模待进一步核查|公开数据入口|[论文证据](https://www.mdpi.com/2075-5309/15/22/4205) · [数据入口](https://github.com/S1mpleyang/ConstructionActionRecognition)|
|DS021|Construction Site Safety（Roboflow）|BI123|复用|施工安全目标识别|静态RGB、目标标注|具体版本30；规模待核|公开数据入口；许可待核|[论文证据](https://www.mdpi.com/2075-5309/15/22/4205) · [数据入口](https://universe.roboflow.com/roboflow-universe-projects/construction-site-safety/dataset/30)|

## 已确认存在数据但名称/版本未核

|论文|数据描述|模态|规模及限制|原文|
|---|---|---|---|---|
|BI026|施工安全指令微调数据（名称待核）|现场视觉信息与安全文本标注|规模及开放状态待核|[来源](https://www.sciencedirect.com/science/article/pii/S1474034625001399)|
|BI027|施工安全规则-VQA数据|规则、施工图像及问答|2386图像、16规则、38176标注样本；开放状态待核；原文为2022-12，年份筛选存在误纳，保留在本97条快照中并标记复核|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580522004502)|
|BI064|施工危险图文训练集|施工图像与危险文本；纠正措施知识资源另核|规模待核；原始数据向作者申请|[来源](https://www.mdpi.com/2075-5309/16/22/4498)|
|BI065|坠落危险图文数据|现场高处作业图像与标准化文本|规模及下载待核|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526000312)|
|BI066|scenario-questions 数据|施工场景图像及问题；指代表达分割数据另核|200000图像、16个问题；开放状态待核|[来源](https://www.sciencedirect.com/science/article/pii/S0926580525001670)|
|BI067|上下文安全评估数据（具体名称待核）|领域安全图文微调与评价数据线索|具体数据来源和规模待核|[来源](https://www.sciencedirect.com/science/article/pii/S0926580525005503)|
