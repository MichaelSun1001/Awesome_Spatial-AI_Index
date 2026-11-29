# Awesome Spatial AI Index

**中文** · [English](README_EN.md) · [维护规则](MAINTENANCE.md)

![See. Understand. Act. — 空间智能资源地图](assets/spatial-ai-banner.svg)

**从感知世界，到理解空间，再到智能行动。**

一份面向空间智能、具身智能与自动驾驶的「合集的合集」：按研究方向整理论文清单、开源工程、数据集与学习资源，帮助你找到值得深入阅读的入口。

<a id="navigation"></a>

**快速导航**

[定位建图](#slam) · [视觉感知](#perception) · [三维重建](#reconstruction) · [具身智能](#embodied-ai) · [基础模型](#foundation-model)<br>
[自动驾驶](#autonomous-vehicle) · [世界模型](#world-model) · [论文日报](#arxiv) · [论文与会议](#paper) · [传感器标定](#calibration) · [更多资源](#miscellaneous)

<details>
<summary><strong>展开完整目录与阅读指南</strong></summary>

- [SLAM · 定位与建图](#slam)
- [Perception · 视觉与多传感器感知](#perception)
  - [Autonomous Vehicle · 自动驾驶](#autonomous-vehicle)
- [Reconstruction · 三维重建](#reconstruction)
- [Embodied AI · 具身智能](#embodied-ai)
- [Foundation Model · 基础模型](#foundation-model)
  - [World Model · 世界模型](#world-model)
- [arXiv · 论文日报](#arxiv)
- [Paper · 论文与学术入口](#paper)
- [Calibration · 传感器标定](#calibration)
- [Miscellaneous · 更多资源](#miscellaneous)

**如何使用**

- **先选方向，再进入合集。** 本项目以资源索引为主，同时保留少量单项工程与参考网站。
- **需要更多资料时，展开旧资源。** 超过半年未更新的仓库收在各分类的折叠区，更新频率不代表内容质量。
- **状态以核查记录为准。** 仓库活动状态核查于 **2026-10-04**，根据 GitHub `pushed_at` 判断更新分组；这里不提供实时活跃度或质量排名。
- **查找具体名称或关键词。** 可使用浏览器页内搜索；搜索旧资源前先展开对应折叠区。

</details>

<a id="slam"></a>

## 01 · SLAM

> **定位与建图**
>
> 从视觉、激光与惯性里程计，到地点识别、地图表示和多机器人协同。

<code>VO&nbsp;/&nbsp;VIO</code> · <code>LiDAR&nbsp;SLAM</code> · <code>Place&nbsp;Recognition</code> · <code>Semantic&nbsp;Maps</code>

- **[awesome-visual-localization](https://github.com/siyandong/awesome-visual-localization)**

  视觉定位研究资料。覆盖图像检索、相机位姿回归、特征匹配与场景坐标回归，并整理室内外数据集和评测入口。适合从整体上比较已知场景中的相机定位路线。

- **[Awesome-Learning-based-VO-VIO](https://github.com/KwanWaiPang/Awesome-Learning-based-VO-VIO)**

  基于学习的视觉与视觉惯性里程计论文清单。按视觉、视觉惯性、纯惯性和激光里程计整理学习方法，并关联语义与 NeRF SLAM。可以沿传感器配置查找论文，梳理学习模块在运动估计中的作用。

- **[awesome-LiDAR-Visual-SLAM](https://github.com/sjtuyinjie/awesome-LiDAR-Visual-SLAM)**

  激光雷达与视觉融合 SLAM 资源。论文按年份组织，便于追踪激光雷达与相机融合定位的技术演进。适合为多传感器 SLAM 选题建立阅读清单，并查找相关方法的研究入口。

- **[awesome-wheel-slam](https://github.com/sjtuyinjie/awesome-wheel-slam)**

  轮式机器人 SLAM 资源。以轮式机器人相关项目为主，集中展示轮式平台上的定位与建图方案。适合搭建移动机器人系统前查找工程参考，并与视觉、激光方案对照阅读。

- **[awesome-FMCW-LiDAR](https://github.com/DoongLi/awesome-FMCW-LiDAR)**

  FMCW 激光雷达论文与资源。除里程计、配准和检测论文外，还整理数据集、仿真器、设备与参数配置资料。可以从传感器特性一路查到感知算法和应用实现。

- **[awesome-Collaborative-SLAM](https://github.com/Epsilon8854/awesome-Collaborative-SLAM)**

  协同 SLAM 研究资料。按集中式、去中心化和分布式 SLAM 整理方法，同时提供数据集与相关模块入口。适合比较多机器人协作中的系统架构与信息共享方式。

- **[awesome-and-novel-works-in-slam](https://github.com/runjtu/awesome-and-novel-works-in-slam)**

  语义、3DGS、BEV、导航和大模型相关 SLAM 工作合集。内容横跨语义、3DGS/NeRF、车路协同和大模型等方向，并补充研究团队与期刊入口。适合寻找 SLAM 与其他领域结合的选题线索。

- **[Awesome-LiDAR-Mapping](https://github.com/hwan0806/Awesome-LiDAR-Mapping)**

  激光里程计、SLAM、动态物体移除与地图合并论文及代码索引。细分纯激光、激光惯性、多激光与学习式建图，并覆盖动态物体移除和多地图合并。适合为完整激光建图流程寻找各环节的论文与代码。

- **[Awesome_Dynamic_SLAM](https://github.com/zhuhu00/Awesome_Dynamic_SLAM)**

  动态与长期 SLAM 研究，覆盖视觉、激光与传感器融合。覆盖动态目标检测与跟踪、四维建图、长期定位及相关评测资源。适合研究环境变化和运动物体对 SLAM 的影响，并比较相应处理方法。

- **[Awesome-Diffusion-based-SLAM](https://github.com/KwanWaiPang/Awesome-Diffusion-based-SLAM)**

  基于扩散模型的 SLAM 论文清单。将相关工作按匹配、深度估计和位姿估计等问题分类。适合定位扩散模型在 SLAM 不同模块中的用途，并建立针对性的论文阅读顺序。

- **[Awesome-Transformer-based-SLAM](https://github.com/KwanWaiPang/Awesome-Transformer-based-SLAM)**

  基于 Transformer 的 SLAM 论文清单。除完整 SLAM 系统外，还分别整理位姿跟踪、光流、视图匹配与建图方向。适合追踪 Transformer 从视觉前端到地图表示的应用。

- **[Awesome-Legged-Robot-Localization-and-Mapping](https://github.com/KwanWaiPang/Awesome-Legged-Robot-Localization-and-Mapping)**

  足式机器人定位与建图论文清单。围绕足式平台上的状态估计与地图构建汇集论文，并提供相关专题资源入口。适合将通用 SLAM 方法与足式机器人的感知需求对照阅读。

- **[All-3R-SLAM-in-this-Repo](https://github.com/3D-Vision-World/All-3R-SLAM-in-this-Repo)**

  三维几何基础模型及其应用论文。将三维几何基础模型与 SLAM、标定、回环检测和下游任务关联起来。适合梳理几何基础模型如何进入传统定位与建图流程。

- **[awesome-lidar](https://github.com/szenergy/awesome-lidar)**

  激光雷达设备、数据集、点云算法、框架与仿真资源。从硬件厂商和数据集延伸到算法库、开发框架与仿真器，覆盖标定、检测、分割和 SLAM。适合在项目准备阶段同时查找设备资料与软件工具。

- **[Visual-Localization-with-Spatial-Prior](https://github.com/tudelft-iv/Visual-Localization-with-Spatial-Prior)**

  利用空间先验进行跨视角视觉定位的论文代码。提供跨视角定位研究的实验代码，以及 CVACT、Oxford RobotCar 数据与模型相关说明。适合进一步了解空间先验的使用方式并复现实验流程。

- **[awesome-remote-sensing-change-detection](https://github.com/wenhwu/awesome-remote-sensing-change-detection)**

  遥感变化检测数据集、工具、方法、综述与竞赛资源。区分光学、多模态与 SAR 数据，并汇总传统方法、深度学习方法、综述和竞赛。适合为变化检测任务同时准备数据、方法调研与评测参考。

- **[Awesome-Scene-Change-Detection](https://github.com/DoongLi/Awesome-Scene-Change-Detection)**

  场景变化检测论文、视频与代码合集。将场景变化检测论文与视频、代码和项目页面关联，便于从方法介绍继续查看实验材料。适合比较多次观测之间的场景差异检测思路。

- **[awesome-3D-scene-graphs](https://github.com/dennisrotondi/awesome-3D-scene-graphs)**

  三维场景图生成及相关研究资料。按场景理解、图生成与建图、导航、规划和数据集组织内容，并提供配套文献浏览网站。适合研究三维场景图如何连接感知表示与机器人任务。

- **[Awesome-Scene-Graph-Generation](https://github.com/ChocoWu/Awesome-Scene-Graph-Generation)**

  场景图生成与应用论文清单。除场景图生成外，还涉及对象中心表示、三维与动态场景表示、语言关联和相关数据集。适合从表示方式及下游应用两个角度理解场景图研究。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[Awesome-Visual-Inertial-Odometry](https://github.com/sjtuyinjie/Awesome-Visual-Inertial-Odometry)**

  视觉惯性里程计研究资料合集。围绕相机与 IMU 联合运动估计整理相关工作，可作为视觉惯性系统的专题阅读入口。适合与纯视觉里程计资料对照，了解引入惯性测量后的研究问题。

- **[awesome_gaussian_slam](https://github.com/leihanchen/awesome_gaussian_slam)**

  隐式表示、NeRF 和 3DGS 在 SLAM 建图中的论文清单。将 NeRF、Gaussian Splatting、优化、SLAM 与导航相关工作放在同一索引中。适合比较神经隐式表示和高斯表示在机器人地图构建中的应用。

- **[awesome-lidar-place-recognition](https://github.com/hogyun2/awesome-lidar-place-recognition)**

  激光雷达地点识别方法、数据集与算法合集。分别整理地点识别方法、数据集及相关算法，便于从论文延伸到实验设置。适合研究激光回环检测，以及跨时间、跨位置的场景检索问题。

- **[Awesome-Semantic-Object-SLAM](https://github.com/Leekh951/Awesome-Semantic-Object-SLAM)**

  面向对象的语义 SLAM：表示、关联与场景匹配论文及代码索引。围绕对象表示、数据关联和语义场景匹配组织论文，涉及单目、RGB-D 与激光输入。适合研究如何把对象级信息融入定位、地图构建与场景对应。

- **[awesome-multi-robot-system](https://github.com/Grandzxw/awesome-multi-robot-system)**

  多机器人 SLAM、地点识别和大模型导航项目与论文。将多机器人数据集、视觉与激光 SLAM、分布式优化、地点识别和大模型导航串联起来。适合从单机系统扩展到协同定位与协作导航时查阅。

- **[awesome_NeRF_SLAM](https://github.com/KwanWaiPang/awesome_NeRF_SLAM)**

  NeRF SLAM 论文综述。围绕 NeRF 与相机跟踪、稠密建图的结合整理文献与方法说明。适合比较利用 SLAM 位姿训练辐射场，以及在神经地图中联合估计位姿的研究路线。

- **[Awesome-3DGS-SLAM](https://github.com/KwanWaiPang/Awesome-3DGS-SLAM)**

  3D Gaussian Splatting SLAM 论文清单。按图像、激光雷达和事件相机等输入类型划分相关研究。适合比较不同传感器条件下的高斯地图构建与定位方案。

- **[Awesome-Event-based-Contrast-Maximization](https://github.com/KwanWaiPang/Awesome-Event-based-Contrast-Maximization)**

  事件视觉对比度最大化方法论文清单。以论文表格记录年份、发表渠道、代码入口与简要备注。适合围绕事件对齐这一核心思路追踪运动估计方法，并找到可进一步阅读或复现的工作。

- **[EventCameraGroupsCN](https://github.com/LarryDong/EventCameraGroupsCN)**

  国内事件相机研究团队索引。按研究团队和研究者组织信息，提供了解国内事件视觉研究方向的入口。适合从团队线索继续查找论文、实验室成果与相关学术活动。

- **[LiDAR-camera-calibration-summary](https://github.com/haoxinnihao/LiDAR-camera-calibration-summary)**

  雷达与相机标定算法、公开数据集汇总。将标定算法与可用于验证的公开数据集分别汇总，方便把方法调研与实验资源对应起来。适合多传感器系统外参标定前的资料准备。

- **[Livox-related-SLAM-application](https://github.com/Shidabot/Livox-related-SLAM-application)**

  Livox 相关 SLAM 工程的编译与运行资料汇总。按 LiLi-OM、LIO-SAM、FAST-LIO 等工程给出依赖、编译和运行说明，并配有单雷达与多雷达示例。适合使用 Livox 设备时查找已有 SLAM 工程的适配经验。

- **[Awesome-LiDAR-MOS](https://github.com/neng-wang/Awesome-LiDAR-MOS)**

  激光点云运动物体分割研究。同时整理基准、数据集、排行榜与按年份编排的论文。适合研究点云中运动物体的识别，并为动态环境建图选择评测资源。

- **[Awesome-Automotive-Radar-SLAM](https://github.com/fengzeAltos/Awesome-Automotive-Radar-SLAM)**

  车载雷达 SLAM 与里程计论文。区分纯雷达、雷达惯性融合、雷达与其他传感器融合，并补充雷达张量和综述资料。适合比较不同雷达输入表示及融合配置下的定位方案。

- **[Awesome-Event-based-SLAM](https://github.com/KwanWaiPang/Awesome-Event-based-SLAM)**

  基于事件相机的 SLAM 论文清单。除位姿估计外，还包含深度、特征检测与跟踪、NeRF/3DGS 及评测数据集。适合建立事件相机定位建图的专题知识框架。

- **[Awesome-LiDAR-Camera-Calibration](https://github.com/Deephome/Awesome-LiDAR-Camera-Calibration)**

  激光雷达与相机标定论文、工具箱和笔记合集。按有标定靶和无标定靶方法分类，进一步区分基于运动、场景及深度学习的路线。适合根据可用设备与采集条件选择标定方法的阅读入口。

- **[awesome-slam-datasets](https://github.com/youngguncho/awesome-slam-datasets)**

  SLAM 数据集索引。提供数据集分类、传感器信息和评测相关入口，方便寻找匹配实验需求的数据。适合设计 SLAM 对比实验时检查传感器配置和场景覆盖。

- **[Awesome-SLAM](https://github.com/SilenceOverflow/Awesome-SLAM)**

  SLAM 资源。按照视觉、视觉惯性等方向汇集框架与工程，并进一步区分单目、双目和 RGB-D 系统。适合从具体传感器组合出发寻找开源实现。

- **[Awesome-Semantic-SLAM](https://github.com/GuoYongyu/Awesome-Semantic-SLAM)**

  语义 SLAM 论文、代码、工程和博客合集。把论文、代码、工程和博客放在同一专题入口中，便于同时查阅理论与实现资料。适合关注语义信息如何参与 SLAM 表示和推理的读者。

- **[awesome-semantic-maps](https://github.com/sonia-raychaudhuri/awesome-semantic-maps)**

  语义地图研究资料。以年份组织语义地图相关文献，便于回顾地图表示随时间的演进。适合围绕环境语义组织专题阅读，并与几何建图资料搭配使用。

- **[Awesome-Algorithms-Against-Degeneracy](https://github.com/thisparticle/Awesome-Algorithms-Against-Degeneracy)**

  应对退化问题的算法资源。内容覆盖退化检测与缓解、鲁棒 SLAM、点云配准以及相关数据集。适合针对观测约束不足的场景，查找问题分析与算法改进思路。

- **[awesome-point-cloud-registration](https://github.com/XuyangBai/awesome-point-cloud-registration)**

  点云配准研究。从粗配准到精配准分类，涵盖关键点、特征描述、异常匹配剔除以及传统和学习式方法。适合按配准流程逐步查找候选算法。

- **[awesome-Visual-Place-Recognition](https://github.com/gmberton/awesome-Visual-Place-Recognition)**

  视觉地点识别论文。汇集视觉地点识别的综述、研究论文和报告资料，便于建立该方向的阅读脉络。适合研究图像检索、回环检测与环境识别之间的联系。

- **[Awesome-camera-relocalization-in-prior-map](https://github.com/Master-cai/Awesome-camera-relocalization-in-prior-map)**

  基于先验地图的相机重定位研究。按图像数据库地图、点云地图等先验形式组织方法，并细分检索、特征匹配和位姿回归。适合根据已有地图类型寻找相机重定位方案。

- **[map-in-mono-reloc](https://github.com/jinyummiao/map-in-mono-reloc)**

  视觉重定位算法论文清单。围绕带地理标签的图像地图和视觉路标地图梳理方法，连接地点识别、相对位姿估计与局部特征匹配。适合从地图表示的角度比较单目重定位路线。

- **[awesome-homography-estimation-and-image-alignment](https://github.com/DoongLi/awesome-homography-estimation-and-image-alignment)**

  单应性估计、图像对齐及相关应用资料合集。以年份整理单应性估计及图像对齐工作，并关联综述与应用资料。适合为图像配准、视图对齐等任务寻找几何方法和学习方法的参考。

- **[awesome-point-cloud-place-recognition](https://github.com/kxhit/awesome-point-cloud-place-recognition)**

  点云地点识别与 SLAM 回环检测论文清单。按年份汇集基于点云的地点识别文献，明确连接 SLAM 中的回环检测问题。适合追踪三维场景检索方法的演进，并与图像地点识别进行对照。

- **[PCR](https://github.com/yxzhang15/PCR)**

  基于深度学习的点云配准方法分类与论文。对成对配准和多帧配准分别分类，进一步区分监督方式、对应关系与优化策略。适合从学习范式和系统流程两个角度梳理点云配准方法。

- **[awesome-point-cloud-processing](https://github.com/mmolero/awesome-point-cloud-processing)**

  点云处理资源、库与软件合集。除论文外，还整理教程、开源库、桌面软件、服务器和网页点云查看器。适合在算法调研之外，为点云处理与可视化搭建工具链。

- **[3D-PointCloud](https://github.com/zhulf0804/3D-PointCloud)**

  点云相关论文与数据集合集。按年份汇集三维点云论文，并补充综述、数据集、工具和软件入口。适合快速浏览点云研究主题，再跳转到具体任务的资料。


</details>

[↑ 返回导航](#navigation)

<a id="perception"></a>

## 02 · Perception

> **视觉与多传感器感知**
>
> 覆盖深度估计、三维检测、语义分割与物体位姿，连接图像、点云和雷达。

<code>Depth</code> · <code>Detection</code> · <code>Segmentation</code> · <code>6D&nbsp;Pose</code>

<sub>本类子目录：<a href="#autonomous-vehicle">Autonomous Vehicle</a></sub>

- **[Awesome-3D-Detection-with-4D-Radar](https://github.com/liuzengyun/Awesome-3D-Detection-with-4D-Radar)**

  4D 毫米波雷达三维目标检测研究。区分纯 4D 雷达、雷达与激光融合、雷达与相机融合，并补充数据集和基础知识。适合了解雷达点云与张量表示下的三维检测方法。

- **[Awesome-Deep-Stereo-Matching](https://github.com/fabiotosi92/Awesome-Deep-Stereo-Matching)**

  深度学习立体匹配资源。汇集数据集、代码、立体匹配框架、置信度估计和应用资料，并讨论不同架构与挑战。适合围绕双目深度估计建立从模型到评测的阅读路线。

- **[Awesome6DPoseEstimation](https://github.com/Jianqiuer/Awesome6DPoseEstimation)**

  六自由度位姿估计研究资料。除物体六自由度位姿外，也整理点云配准、点云分割和零样本相关工作。适合了解位姿估计与三维几何处理模块之间的联系。

- **[Video-Depth-Estimation-Rankings-and-Stereo-Video-Conversion-Rankings](https://github.com/AIVFI/Video-Depth-Estimation-Rankings-and-Stereo-Video-Conversion-Rankings)**

  视频深度估计与立体视频转换模型排行榜。分别汇总视频深度、单图深度和立体视频转换结果，并整理合成 RGB-D 数据资源。适合查看模型对比；阅读排名时需同时核对数据集、指标和测试设置。

- **[awesome-segment-anything](https://github.com/Hedlen/awesome-segment-anything)**

  Segment Anything 相关论文、工程与资源。从基础模型延伸到医学、生物图像、抠图、机器人等衍生应用，并关联论文和工程。适合观察 SAM 的适配方式，以及它在不同视觉任务中的使用。

- **[liliu-avril/Awesome-Segment-Anything](https://github.com/liliu-avril/Awesome-Segment-Anything)**

  Segment Anything Model 综述与资料索引。以 SAM 综述为入口，连接代表性论文、后续研究和开源项目。适合先建立整体脉络，再按具体研究工作深入阅读。

- **[Awesome-Open-Vocabulary-Semantic-Segmentation](https://github.com/Qinying-Liu/Awesome-Open-Vocabulary-Semantic-Segmentation)**

  开放词汇与零样本语义分割论文。按全监督、弱监督、免训练和零样本等设置组织工作，并关联指代表达分割与检测。适合比较模型如何将语言概念映射到像素级语义。

- **[Awesome-Open-Vocabulary-Detection-and-Segmentation](https://github.com/seanzhuh/Awesome-Open-Vocabulary-Detection-and-Segmentation)**

  开放词汇检测与分割综述资源。从零样本检测与分割讲起，细分区域训练、伪标签和知识蒸馏等方法。适合对照阅读开放词汇任务的训练设置与方法分类。

- **[3D-Occupancy-Perception](https://github.com/HuaiyuanXu/3D-Occupancy-Perception)**

  自动驾驶三维占据感知与信息融合综述。从信息融合角度区分激光、视觉、雷达和多模态占据感知，并整理数据集与应用。适合了解占据表示如何在不同传感器条件下支撑下游任务。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[awesome-yolo-object-detection](https://github.com/coderonion/awesome-yolo-object-detection)**

  YOLO 系列开源工程与目标检测数据集合集。同时整理模型版本、轻量化与部署框架、应用案例和检测数据集。适合在选择 YOLO 实现时，把算法、部署环境和数据准备一起考虑。

- **[awesome-yolo](https://github.com/srebroa/awesome-yolo)**

  YOLO 算法资源。将 YOLO 及相关检测模型与性能指标、模型对比和小模型比较资料放在一起。适合先理解评价口径，再阅读不同检测器的速度与精度比较。

- **[awesome-radar-perception](https://github.com/ZHOUYI1023/awesome-radar-perception)**

  雷达数据集、检测、跟踪与融合资源。覆盖常规雷达、4D 雷达与特定任务数据集，并整理仿真、信号处理和感知工具。适合同时查找雷达检测、跟踪、融合所需的方法与实验资源。

- **[Awesome-Radar-Perception](https://github.com/Radar-Camera-Fusion/Awesome-Radar-Perception)**

  自动驾驶雷达感知研究。按 ADC 信号、雷达张量等数据表示组织感知任务，并提供综述和数据集入口。适合比较不同雷达表示在检测、分割、跟踪与多任务学习中的使用方式。

- **[360_Survey](https://github.com/vlislab22/360_Survey)**

  全景视觉综述资源索引。从全景图像采集、投影和数据集出发，延伸到表示学习、优化与下游任务。适合建立全景视觉研究框架，理解其与常规透视图像处理的区别。

- **[Deep-Learning-for-Event-based-Vision](https://github.com/vlislab22/Deep-Learning-for-Event-based-Vision)**

  事件视觉深度学习综述与基准索引。先梳理事件流、体素网格、时间表面等表示，再整理重建和其他事件视觉任务。适合比较输入编码方式，并查找对应的深度学习方法与开源项目。

- **[awesome-360-depth-estimation](https://github.com/bikhanal/awesome-360-depth-estimation)**

  全景图像深度估计论文。区分单张全景图像与多张全景图像输入，并按阶段梳理方法演进。适合研究球面或全景成像条件下的深度恢复问题。

- **[Awesome-BEV-Perception-Multi-Cameras](https://github.com/chaytonmin/Awesome-BEV-Perception-Multi-Cameras)**

  多相机 BEV 三维检测与分割论文。聚焦多相机条件下的三维检测和分割，并延伸到时序 BEV、蒸馏、加速及地图构建。适合比较不同相机特征向鸟瞰空间转换和融合的方案。

- **[Awesome-Monocular-Depth](https://github.com/choyingw/Awesome-Monocular-Depth)**

  单目深度估计论文。以论文清单集中呈现从单张图像估计深度的研究工作。适合建立单目深度专题阅读列表，并与双目或全景深度资料对照。

- **[Video-Frame-Interpolation-Rankings-and-Video-Deblurring-Rankings](https://github.com/AIVFI/Video-Frame-Interpolation-Rankings-and-Video-Deblurring-Rankings)**

  视频插帧与视频去模糊模型排行榜。按插帧、去模糊和联合任务区分结果，并列出不同数据集下的评价指标。适合查找视频恢复模型的对比入口，进一步核对实验条件与应用需求。

- **[Awesome-Monocular-Depth-Estimation](https://github.com/77malong/Awesome-Monocular-Depth-Estimation)**

  单目深度估计论文。按年份整理单目深度方法，涵盖度量深度、扩散模型和视觉基础模型等路线。适合追踪模型设计变化，并从论文入口继续查找对应实现。

- **[awesome-object-detection-datasets](https://github.com/coderonion/awesome-object-detection-datasets)**

  目标检测与识别公开数据集合集。按自动驾驶、低照度、红外、遥感、三维检测等场景划分数据集。适合在确定研究任务后，根据成像条件与目标类型筛选训练或评测数据。

- **[Vision-Intelligence-and-Robots-Group/Awesome-Segment-Anything](https://github.com/Vision-Intelligence-and-Robots-Group/Awesome-Segment-Anything)**

  Segment Anything 相关工程、论文与源码合集。同时提供工具箱、课程笔记以及分割、检测和跟踪方向的论文。适合把 SAM 的概念学习与现有项目实践连接起来。

- **[Awesome-Anything](https://github.com/VainF/Awesome-Anything)**

  通用 Anything AI 方法与研究资料。围绕对象、生成、三维、模型和任务等维度整理“Anything”相关方法。适合跨任务浏览通用视觉与生成模型的研究思路。

- **[Awesome-Object-Pose-Estimation](https://github.com/CNJianLiu/Awesome-Object-Pose-Estimation)**

  深度学习物体位姿估计综述资源索引。按实例级、类别级和未见物体位姿估计划分文献与数据集，并补充应用资料。适合根据目标物体是否已知来定位相关方法和评测设置。

- **[awesome-6d-object](https://github.com/ZhongqunZHANG/awesome-6d-object)**

  物体六自由度位姿估计研究。按预印本、期刊和会议组织论文，便于沿发表渠道和年份追踪研究。适合收集物体旋转与平移估计的文献，再深入具体方法。

- **[awesome-6D-pose-estimation](https://github.com/Hardy-Uint/awesome-6D-pose-estimation)**

  六自由度位姿估计算法合集。按模型、关键点、稠密对应等实现思路分类，同时区分 RGB、RGB-D 和点云输入。还整理标注工具与代码，适合根据数据条件查找候选方案。

- **[ObjectPoseEstimationSummary](https://github.com/YoungXIAO13/ObjectPoseEstimationSummary)**

  物体位姿估计论文、数据集与渲染方法汇总。同时关注真实场景与受控环境中的物体数据，并整理三维模型和渲染方法。适合准备位姿估计实验时，把训练数据、合成数据与方法调研结合起来。

- **[OCRM_survey](https://github.com/RayYoh/OCRM_survey)**

  面向物体的机器人操作具身学习综述。围绕对象中心操作连接感知学习与策略学习，涉及图像、三维、触觉表示、位姿与可供性。适合研究机器人如何从理解物体过渡到执行操作。

- **[Awesome-Monocular-3D-Detection](https://github.com/BigTeacher-777/Awesome-Monocular-3D-Detection)**

  单目三维检测研究。按年份整理单目三维检测论文，并提供 KITTI 结果入口。适合从图像输入的三维目标理解出发，查找方法与基准对比。

- **[awesome-traversability-analysis](https://github.com/Ikhyeon-Cho/awesome-traversability-analysis)**

  机器人导航可通行性分析与地形分类研究、工具和库合集。区分几何、外观、本体感知和混合方法，并覆盖地形感知导航与公开数据集。适合为城市或越野场景查找机器人可通行性评估方案。

- **[BEV-Perception](https://github.com/vasgaowei/BEV-Perception)**

  BEV 感知研究资源索引。按检测、分割及传感器组合组织文献，涉及激光、雷达、单目和多相机输入。适合比较 BEV 表示下不同感知任务与融合策略。


</details>

<a id="autonomous-vehicle"></a>

### 02.1 · Autonomous Vehicle

> **自动驾驶**
>
> 聚焦 BEV 感知、三维占据预测、道路与车道线检测。

<code>BEV</code> · <code>Occupancy</code> · <code>Lane&nbsp;Detection</code>

<details>
<summary><strong>超过半年未更新</strong></summary>

- **[Awesome-Multi-Camera-3D-Occupancy-Prediction](https://github.com/lvchuandong/Awesome-Multi-Camera-3D-Occupancy-Prediction)**

  多相机三维占据预测论文与代码合集。按会议与年份整理多相机占据预测方法，并关联论文和代码。适合查找从多视角图像构建三维占据表示的实现与对比对象。

- **[awesome-autonomous-vehicle](https://github.com/DeepTecher/awesome-autonomous-vehicle)**

  自动驾驶中文资源列表。中文资料覆盖基础知识、课程、研究机构、数据集与学术出版入口。适合建立自动驾驶的整体知识框架，再深入感知、定位与规划等具体方向。

- **[awesome-autonomous-vehicles](https://github.com/manfreddiaz/awesome-autonomous-vehicles)**

  自动驾驶与无人驾驶汽车资源。将课程、论文与定位建图、感知、规划、控制和仿真等方向串联起来。适合系统了解自动驾驶技术栈，或为某个模块查找进一步阅读材料。

- **[Birds-eye-view-Perception](https://github.com/OpenDriveLab/Birds-eye-view-Perception)**

  BEV 感知研究与学习资料。结合文献综述、BEV 工具箱与知识蒸馏相关算法，兼顾理论背景和实践入口。适合从图像空间向鸟瞰空间表示过渡时建立阅读路线。

- **[Awesome-3D-Occupancy-Prediction](https://github.com/zya3d/Awesome-3D-Occupancy-Prediction)**

  自动驾驶视觉三维占据预测综述与研究索引。围绕视觉三维占据预测收集论文、综述、数据集和挑战赛资料。适合把场景占据表示的方法调研与自动驾驶评测资源结合起来。

- **[awesome_line_detection](https://github.com/qxiaofan/awesome_line_detection)**

  线检测研究资料。介绍 Hough、LSD、FLD、EDline 等线段检测方法，并整理相关实现资料。适合查找几何视觉中的线特征提取方法，而不局限于车道线检测。

- **[Awesome-Lane-Detection](https://github.com/Core9724/Awesome-Lane-Detection)**

  基于深度学习的单目车道线检测综述。按二维和三维车道线检测组织方法，并扩展到视频、多任务感知、高精地图与车道拓扑。适合比较基于分割、目标检测及 BEV 表示的技术路线。


</details>

[↑ 返回导航](#navigation)

<a id="reconstruction"></a>

## 03 · Reconstruction

> **三维重建与场景表示**
>
> 围绕 NeRF、3D Gaussian Splatting、动态场景与表面重建展开。

<code>NeRF</code> · <code>3DGS</code> · <code>Dynamic&nbsp;Scenes</code> · <code>Surface&nbsp;Reconstruction</code>

- **[awesome-NeRF-and-3DGS-SLAM](https://github.com/3D-Vision-World/awesome-NeRF-and-3DGS-SLAM)**

  隐式表示、NeRF 与 3DGS 在 SLAM 和机器人中的论文、代码及视频合集。覆盖视觉、激光和多模态 NeRF/3DGS SLAM，并补充基准、工具、教程与研讨会资料。适合同时比较两类场景表示在机器人建图中的应用。

- **[awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)**

  自动追踪 arXiv 中的 3D Gaussian Splatting 研究。按加速、动态场景、几何重建、大场景、压缩和重光照等主题分类论文。适合持续发现某个 3DGS 子方向的研究线索，更新状态以原仓库为准。

- **[awesome-nerf-editing](https://github.com/EricLee0224/awesome-nerf-editing)**

  基于辐射场的三维编辑论文。将代表性论文、相关综述和后续研究串联，聚焦辐射场表示上的三维编辑。适合从 NeRF 重建进一步了解可编辑场景的研究路线。

- **[3D-Gaussian-Splatting-Papers](https://github.com/Awesome3DGS/3D-Gaussian-Splatting-Papers)**

  3D Gaussian Splatting 论文清单。按论文条目和会议期刊入口汇集 3DGS 研究，便于从单篇工作继续追踪原文。适合搭建高斯表示方向的论文阅读清单。

- **[awesome-3D-gaussian-splatting](https://github.com/MrNeRF/awesome-3D-gaussian-splatting)**

  3D Gaussian Splatting 论文与研究资料。除论文与课程外，还整理参考实现、框架、查看器、游戏引擎支持和数据处理工具。适合从研究阅读进一步走向 3DGS 的训练、查看与集成。

- **[GausSR](https://github.com/qwerwsc1/GausSR)**

  表面重建论文阅读清单。以泛读和精读清单组织表面重建文献，提供不同阅读深度的入口。适合围绕场景几何与表面恢复安排专题阅读。

- **[awesome-dynamic-NeRF](https://github.com/pdaicode/awesome-dynamic-NeRF)**

  动态场景 Neural Radiance Fields 论文。整理动态场景数据集、合成与真实数据准备资料，并按年份汇集论文。适合围绕随时间变化的场景建立实验与阅读计划。

- **[Awesome-3DGS-Applications](https://github.com/heshuting555/Awesome-3DGS-Applications)**

  3DGS 应用综述，覆盖分割、编辑与生成。分别整理分割、编辑和生成的数据集与方法，并补充数字人、SLAM 等应用。适合按目标任务定位 3DGS 研究和对应的数据资源。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[Awesome-3D-Gaussian-Splatting-in-Robotics](https://github.com/zstsandy/Awesome-3D-Gaussian-Splatting-in-Robotics)**

  3D Gaussian Splatting 在机器人中的研究。从静态与动态重建扩展到语义 SLAM、传感器融合、操作、定位与路径规划。适合围绕机器人任务理解 3DGS 的应用，而不只关注渲染质量。

- **[Awesome-Implicit-NeRF-Robotics](https://github.com/zubair-irshad/Awesome-Implicit-NeRF-Robotics)**

  机器人与强化学习中的隐式表示、NeRF 论文和代码合集。按物体位姿、SLAM、操作与强化学习、物体重建、物理及导航等任务组织内容。适合寻找隐式表示在机器人系统中承担的具体角色。

- **[Awesome-SLAM-and-3D-Reconstruction](https://github.com/ZYCheng1002/Awesome-SLAM-and-3D-Reconstruction)**

  SLAM、定位与三维重建资源。把定位、SLAM 和三维重建放在同一入口中，方便跨专题查找资源。适合同时关注相机运动估计与场景几何恢复的读者。

- **[Awesome-DynRF](https://github.com/MiliLab/Awesome-DynRF)**

  动态场景辐射场综述，覆盖神经场与高斯场。按照运动类型、运动表示和场景表示建立分类，并提供基准与论文清单。适合比较刚体、关节式等动态场景中神经场与高斯场的重建方法。

- **[AwesomeGaussian](https://github.com/PAU1G3ORGE/AwesomeGaussian)**

  Gaussian Splatting 研究资料。围绕 Gaussian Splatting 的表面重建、逆渲染和可重光照表示等工作整理资料。适合关注高斯表示与几何表面、材质和光照建模之间的联系。

- **[Awesome-Nerf-and-3DGS-in-complex-environment](https://github.com/lzk5264/Awesome-Nerf-and-3DGS-in-complex-environment)**

  复杂环境下的 NeRF 与 3DGS 研究。重点整理光照变化、成像干扰和水下等复杂条件下的研究。适合关注真实采集环境如何影响辐射场或高斯场重建的读者。

- **[awesome-NeRF](https://github.com/awesome-NeRF/awesome-NeRF)**

  Neural Radiance Fields 论文。除综述、论文和报告外，也提供 TensorFlow、PyTorch、JAX 等实现入口。适合将 NeRF 的原理阅读与代码实践衔接起来。

- **[awesome-3dgs](https://github.com/pdaicode/awesome-3dgs)**

  三维高斯表示相关文献索引。按三维重建、动态高斯、生成、数字人等方向组织内容，并补充训练与查看工具。适合快速浏览高斯表示在不同三维任务中的应用分支。

- **[awesome-gaussian-splatting](https://github.com/tomiwaAdey/awesome-gaussian-splatting)**

  Gaussian Splatting 论文、实现与社区资源。将奠基论文、动态与四维表示、生成方法和实际实现放在同一阅读入口。适合从基本概念出发，再深入某个应用方向或工程实现。

- **[awesome-representation-for-robotics](https://github.com/dtc111111/awesome-representation-for-robotics)**

  机器人中的三维表示研究，覆盖 NeRF、3DGS 等方向。比较点云、体素、SDF、网格、场景图及神经场等表示，并联系机器人感知与任务需求。适合在选择场景表示时，把几何表达与下游用途一起考虑。

- **[awesome-3d-reconstruction-papers](https://github.com/bluestyle97/awesome-3d-reconstruction-papers)**

  深度学习时代的三维重建论文。按物体级、场景级和神经表面重建分类，再区分单视图、多视图及不同输入形式。适合从重建对象和数据条件出发梳理深度学习方法。

- **[Awesome-3D-Reconstruction-and-Generation](https://github.com/PolySummit/Awesome-3D-Reconstruction-and-Generation)**

  三维重建与生成的论文、数据集和工程合集。涵盖前馈重建、少样本生成式重建、SLAM/SfM，以及物理物体、关节物体和人体运动。适合探索三维重建与生成模型之间的交叉方向。

- **[awesome-3d-human-reconstruction](https://github.com/rlczddl/awesome-3d-human-reconstruction)**

  三维人体重建研究资料。按全身、脸部、头部、手部以及服装、头发等细粒度对象整理研究。适合根据具体人体部位或表示方式，查找三维人体建模资料。

- **[FastGS](https://github.com/fastgs/FastGS)**

  FastGS 论文官方代码：快速训练 3D Gaussian Splatting。提供方法实现与训练相关说明，并关联动态场景、稀疏视图和表面重建等扩展。适合直接阅读加速训练的工程实现，再结合论文分析其设计。


</details>

[↑ 返回导航](#navigation)

<a id="embodied-ai"></a>

## 04 · Embodied AI

> **具身智能与机器人学习**
>
> 覆盖 VLA、抓取操作、足式运动、视觉语言导航、仿真和机器人记忆。

<code>VLA</code> · <code>Manipulation</code> · <code>Locomotion</code> · <code>Navigation</code> · <code>Simulation</code>

- **[Awesome-Embodied-Robotics-and-Agent](https://github.com/zchoi/Awesome-Embodied-Robotics-and-Agent)**

  大语言模型与具身机器人、智能体研究。围绕大模型参与机器人与具身智能体的方法整理研究，并关联发展脉络和基准。适合查找语言理解、决策与实体交互结合的工作。

- **[awesome-isaac-gym](https://github.com/robotlearning123/awesome-isaac-gym)**

  Isaac Gym 框架、论文、软件和仿真资源。连接官方文档、入门教程、运动控制与操作相关论文，以及社区软件资源。适合围绕 Isaac Gym 查找仿真学习案例和已有训练框架。

- **[awesome-isaac-sim](https://github.com/sjtuyinjie/awesome-isaac-sim)**

  NVIDIA Isaac Sim 仿真相关资料。整理 Isaac Sim、Isaac Lab 和 Omniverse Isaac 相关研究、官方资源与社区扩展。适合查找机器人仿真场景、工具接入及已有项目参考。

- **[awesome-humanoid-robot-learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning)**

  人形机器人学习论文清单。按全身控制、操作、遥操作、运动、导航、状态估计和仿真迁移等任务分类。适合从人形机器人的某项能力出发建立专题阅读清单。

- **[Awesome_Manipulation](https://github.com/curieuxjy/Awesome_Manipulation)**

  机器人操作研究资料。兼顾书籍教程、综述、真实任务基准、硬件平台、论文与代码。适合从操作学习的背景知识一路查到实验平台和具体实现。

- **[Awesome-Grasp-List](https://github.com/sjtuyinjie/Awesome-Grasp-List)**

  开源机器人抓取库与研究资料。区分灵巧手抓取和夹爪抓取，集中提供相关论文与开源资源入口。适合根据末端执行器类型查找抓取感知、策略与实现资料。

- **[awesome-robot-social-navigation](https://github.com/Shuijing725/awesome-robot-social-navigation)**

  机器人社会导航研究资料。整理真实与仿真数据集，并区分基于模型和学习的导航方法。适合研究机器人在人群环境中的运动规划、交互与社会行为约束。

- **[Awesome_Quadrupedal_Robots](https://github.com/curieuxjy/Awesome_Quadrupedal_Robots)**

  四足机器人研究与工程资源。从入门材料和机器人平台延伸到论文、代码、演示视频与实验室信息。适合同时了解四足机器人的研究问题和可参考的工程实现。

- **[Hybrid Robotics · Publications](https://hybrid-robotics.berkeley.edu/publications/)**

  Hybrid Robotics 实验室的论文与成果目录。按年份、发表类型和研究类别组织，涉及控制理论、学习与控制结合、足式及空中机器人等方向。适合沿团队的研究脉络查找论文和引用信息。

- **[Legged-Robots](https://github.com/singhaman1750/Legged-Robots)**

  足式机器人研究论文清单。同时覆盖机械结构、执行器、控制与软硬件协同设计，并提供动手实践和硬件入口。适合把足式机器人的结构设计与控制研究结合起来理解。

- **[bipedal-robot-learning-collection](https://github.com/zita-ch/bipedal-robot-learning-collection)**

  双足机器人学习论文。围绕平衡、适应、复杂技能及人类动作到人形机器人的迁移组织文献。适合从具体运动能力出发，查找双足机器人学习方法。

- **[awesome-embodied-vla-va-vln](https://github.com/jonyzhang2023/awesome-embodied-vla-va-vln)**

  具身智能中的 VLA、VLN 与多模态学习研究。分别整理 VLA、视觉动作、视觉语言导航与世界动作模型，便于跨方向对照。适合梳理视觉、语言和动作在不同具身任务中的组合方式。

- **[Awesome-Embodied-AI-Robot](https://github.com/GlimmerLab/Awesome-Embodied-AI-Robot)**

  具身智能与机器人学习论文、代码和工具合集。作为具身智能与机器人学习的综合资源入口，连接相关领域和论文、代码、工具。适合先浏览主题关系，再沿具体资源深入。

- **[wadeKeith/Awesome-Embodied-AI](https://github.com/wadeKeith/Awesome-Embodied-AI)**

  具身智能综述、VLA、数据集、仿真和机器人学习资源。以综述和入门入口连接感知、VLA、强化学习、人形交互、安全及仿真数据资源。适合快速浏览具身智能的研究版图，再确定深入方向。

- **[Awesome-Touch](https://github.com/linchangyi1/Awesome-Touch)**

  触觉感知、数据采集、操作与机器人学习资源。区分视觉式、视触觉和非视觉式传感器，并覆盖数据采集、灵巧操作、表示学习与定位等应用。适合从触觉硬件一路查到感知和控制方法。

- **[VLN-Survey-with-Foundation-Models](https://github.com/zhangyuejoslin/VLN-Survey-with-Foundation-Models)**

  基础模型在视觉语言导航中的应用综述。从世界模型、人类交流理解和导航智能体等角度组织研究，并区分零样本与微调方法。适合梳理基础模型在语言导航中的推理、规划与行为分析作用。

- **[Awesome-LLM-Robotics](https://github.com/GT-RIPL/Awesome-LLM-Robotics)**

  大语言模型、多模态模型在机器人与强化学习中的论文及代码合集。按推理、规划、操作、指令导航和仿真框架等主题组织文献，并补充工具与安全研究。适合查找大模型如何参与机器人的决策与交互流程。

- **[Awesome-VLA-Post-Training](https://github.com/AoqunJin/Awesome-VLA-Post-Training)**

  VLA 模型后训练方法合集。从环境感知、具身能力和任务理解等角度分类后训练方法，并整理 LIBERO、CALVIN 等基准。适合在已有 VLA 模型基础上查找针对性的能力改进路线。

- **[awesome-bfm-papers](https://github.com/friedrichyuan/awesome-bfm-papers)**

  行为基础模型论文、教程、幻灯片与工程合集。按预训练与适应阶段整理行为基础模型研究，涉及前向后向表示、目标条件学习和分层控制。适合了解通用行为表示如何学习并迁移到具体控制任务。

- **[Awesome-Robotics-Manipulation](https://github.com/BaiShuanghao/Awesome-Robotics-Manipulation)**

  机器人操作论文、代码与研究资料。除了方法论文，还整理抓取数据、单臂与双臂任务、长时任务以及仿真和真实场景基准。适合把机器人操作研究与可用实验平台对应起来。

- **[Awesome-Training-Ecosystem-for-E2E-AD](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD)**

  端到端自动驾驶训练方法与训练生态论文。按数据与训练策略等层面梳理端到端自动驾驶，涉及模仿学习、强化学习、扩散策略和世界模型。适合从训练流程的角度理解系统设计与数据需求。

- **[Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide)**

  具身智能技术指南与学习资料。提供按背景选择的学习路线、术语说明和动手操作流程，并连接社区开源项目。适合希望从概念学习逐步进入具身智能实验的读者。

- **[awesome-artificial-intelligence](https://github.com/owainlewis/awesome-artificial-intelligence)**

  人工智能课程、书籍、视频讲座与论文。从人工智能基础学习扩展到应用构建、智能体框架、检索、评测和部署资料。适合补充机器人与空间智能研究所需的通用 AI 背景和工程知识。

- **[Awesome-LLM-3D](https://github.com/ActiveVisionLab/Awesome-LLM-3D)**

  三维世界中的多模态大语言模型研究资料。按三维理解、推理、生成、具身智能体和基准组织研究。适合了解多模态大模型如何处理三维信息，以及这类表示如何参与任务执行。

- **[Embodied-AI-Paper-TopConf](https://github.com/Songwxuan/Embodied-AI-Paper-TopConf)**

  主流机器学习、视觉与机器人会议的具身智能论文。以会议为入口，再按 VLA、导航、世界模型、规划、人形与灵巧操作等主题分类。适合跟随某届会议集中浏览相关论文，而不是按单一方法搜索。

- **[Awesome-Affordance-Learning](https://github.com/hq-King/Awesome-Affordance-Learning)**

  可供性学习研究资料。区分可供性感知、推理、动作引导和数据集基准，突出“能对物体做什么”这一问题。适合连接物体理解、操作目标与机器人动作选择。

- **[Awesome-RL-VLA](https://github.com/Denghaoyuan123/Awesome-RL-VLA)**

  机器人操作中 VLA 强化学习方法综述。按离线、在线、离线在线结合以及测试时强化学习分类，并补充动作优化等资源。适合围绕操作任务比较 VLA 策略的强化学习训练范式。

- **[awesome-loco-manipulation](https://github.com/aCodeDog/awesome-loco-manipulation)**

  机器人运动与操作协同研究。聚焦移动能力与操作能力的结合，可与单独的运动控制或机械臂操作清单对照阅读。适合查找机器人需要边移动边完成操作时的研究线索。

- **[yueen-ma/Awesome-VLA](https://github.com/yueen-ma/Awesome-VLA)**

  视觉语言动作模型研究。提供概念定义、方法分类、时间线、模型组件和开发平台等阅读入口。适合从综述视角梳理 VLA 模型的发展脉络与结构设计。

- **[Embodied_AI_Paper_List](https://github.com/HCPLab-SYSU/Embodied_AI_Paper_List)**

  具身智能综述配套论文与资源。从书籍综述和仿真器延伸到具身感知、交互、导航和触觉等主题。适合沿综述的章节结构查找配套论文及资源。

- **[RayYoh/Awesome-Robot-Learning](https://github.com/RayYoh/Awesome-Robot-Learning)**

  以机器人操作为主的机器人学习资源。除论文外，还整理触觉资料、实验室、研究者、不同仿真平台基准和数据集。适合围绕机器人操作搭建较完整的研究资源清单。

- **[Awesome-Memory-for-Robotics](https://github.com/Everloom-129/Awesome-Memory-for-Robotics)**

  机器人记忆机制研究阅读清单。区分上下文、情景、语义与长期记忆，并连接操作、导航、运动及空间场景记忆。适合按机器人任务追踪不同记忆机制的用途。

- **[Evo-SOTA.io](https://github.com/MINT-SJTU/Evo-SOTA.io)**

  VLA 模型基准结果与性能对比索引。提供 VLA 与灵巧操作相关基准的结果浏览入口，仓库也包含网站运行说明。适合发现模型对比线索，再到原论文核对评测协议和实验条件。

- **[Awesome-AI-Memory](https://github.com/IAAR-Shanghai/Awesome-AI-Memory)**

  大模型与智能体记忆研究、框架、评测和应用知识库。从核心概念延伸到论文、基准、开源系统和应用实践，关注长期记忆、检索与系统设计。适合同时了解记忆机制的研究问题和工程实现方式。

- **[Awesome-Multimodal-Memory](https://github.com/patrick-tssn/Awesome-Multimodal-Memory)**

  多模态上下文、机器人记忆与外部知识增强研究清单。按音频、视频等上下文建模及视觉、机器人记忆组织研究，并关联外部知识增强。适合比较不同模态中历史信息的保存、检索与使用方式。

- **[Awesome-Memory-for-Agents](https://github.com/TsinghuaC3I/Awesome-Memory-for-Agents)**

  语言智能体记忆机制研究论文。按个性化、经验学习和长时任务等应用组织论文，并提供综述、基准和项目入口。适合研究智能体如何积累历史经验并在后续任务中调用。

- **[awesome-physical-ai](https://github.com/keon/awesome-physical-ai)**

  Physical AI 论文与资源，覆盖 VLA、世界模型与机器人基础模型。围绕视觉语言基础、VLA 架构、动作表示与世界模型建立分类。适合从感知表征到动作生成的整体链路理解 Physical AI 研究。

- **[mpc-reinforcement-learning](https://github.com/FilippoAiraldi/mpc-reinforcement-learning)**

  mpcrl 库：结合模型预测控制与强化学习。提供安装与示例流程，展示如何设置控制器、环境和可学习参数。适合希望把 MPC 的结构化控制设计与强化学习优化结合起来的开发者。

- **[Awesome-Quadruped-with-Manipulator](https://github.com/KolaKivy/Awesome-Quadruped-with-Manipulator)**

  带机械臂的四足机器人论文与开源工程合集。区分采用全身控制与其他控制方式的研究，并整理机器人形态和演示视频。适合研究四足移动底盘与机械臂之间的协同控制。

- **[AwesomeWorldModels](https://github.com/Li-Zn-H/AwesomeWorldModels)**

  面向具身智能的世界模型综述与资源索引。从决策关联方式和潜在表示等维度组织论文，涉及向量、词元序列与空间网格。适合比较面向行动任务的世界模型如何表示和预测环境。

- **[Efficient-VLAs-Survey](https://github.com/YuZhaoshu/Efficient-VLAs-Survey)**

  高效视觉语言动作模型综述与论文清单。区分高效架构、模型压缩、预训练、后训练和数据采集等环节。适合从模型设计与训练流程两方面寻找 VLA 效率改进思路。

- **[VLA-Survey-Anatomy](https://github.com/SuyuZ1/VLA-Survey-Anatomy)**

  VLA 模型综述与研究资料索引。围绕多模态对齐、物理建模、指令跟随、实时执行、泛化与数据基准等问题展开。适合以模型组件和关键挑战为主线理解 VLA 研究。

- **[Awesome-VLM-based-VLA-for-Robotic-Manipulation](https://github.com/iLearn-Lab/Awesome-VLM-based-VLA-for-Robotic-Manipulation)**

  基于大型视觉语言模型的机器人操作 VLA 方法合集。按单体与分层模型分类，进一步区分单系统、双系统、规划器与策略组合。还整理强化学习、人类视频和世界模型路线，适合比较操作 VLA 的架构选择。

- **[awesome-efficient-vla](https://github.com/guanweifan/awesome-efficient-vla)**

  高效 VLA 模型研究路线与论文。从架构、感知特征、动作生成及训练推理等环节梳理效率瓶颈。适合根据系统中实际的计算开销，寻找对应的 VLA 优化研究。

- **[Awesome-Embodied-Agents](https://github.com/NIneeeeeem/Awesome-Embodied-Agents)**

  具身智能体研究资料。将仿真器、基准、模型与智能体实现分开组织，便于识别不同类型的资源。适合建立具身智能体实验所需的平台和方法清单。

- **[Awesome-Astra-Embodied-AI](https://github.com/zjwzcx/Awesome-Astra-Embodied-AI)**

  Astra 在具身智能与机器人中的工作流、案例与演示合集。仓库展示仿真中的操作、人形控制、导航轨迹和灵巧手等案例。适合查看作者记录的工作流与演示，再依据各案例说明理解实验条件。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[haoranD/Awesome-Embodied-AI](https://github.com/haoranD/Awesome-Embodied-AI)**

  具身智能论文及研究、产业资源。将综述、导航、机器人、大模型驱动方法与课程报告等资料汇集起来。适合从研究和产业两个视角建立具身智能的初步认识。

- **[awesome-legged-locomotion-learning](https://github.com/gaiyi7788/awesome-legged-locomotion-learning)**

  足式机器人运动学习资源。汇集双足、人形和四足机器人模型、代码、综述与技术博客。适合围绕学习式运动控制查找平台资源，并对照相关研究论文。

- **[awesome-wheeled-legged](https://github.com/XinLang2019/awesome-wheeled-legged)**

  轮足机器人开源代码、文献与产品资料合集。将轮足平台的开源工程、研究论文、概览材料和硬件信息集中整理。适合比较轮式移动与足式运动结合的设计，并寻找可参考的平台。

- **[awesome-rl-for-legged-locomotion](https://github.com/apexrl/awesome-rl-for-legged-locomotion)**

  足式机器人强化学习与仿真到现实迁移资料合集。涵盖四足运动、四足全身控制及人形运动与操作，并关联综述和研究团队的代表工作。适合梳理强化学习策略如何从仿真过渡到机器人控制。

- **[Reinforcement-Learning-in-Robotics](https://github.com/Skylark0924/Reinforcement-Learning-in-Robotics)**

  机器人强化学习算法、教程与学习笔记合集。以学习专栏形式串联强化学习基础、模型式方法、模仿学习、元学习和多智能体方法。还补充仿真器与工具，适合按主题循序阅读和实践。

- **[LukeLIN-web/Awesome-VLA](https://github.com/LukeLIN-web/Awesome-VLA)**

  机器人操作 VLA 模型、基准、数据集与复现资源。除模型介绍外，还整理复现观察、评测环境和数据集，并区分已测试与待尝试的基准。适合需要从 VLA 论文进入实验实践的读者。

- **[Awesome-Embodied-AI-Job](https://github.com/StarCycle/Awesome-Embodied-AI-Job)**

  具身智能与机器人岗位信息合集，包含博士、助研与实习。按长期招聘与滚动招聘整理机会，便于集中查看具身智能社区发布的信息。申请条件和是否仍开放，应以招聘方原始信息为准。

- **[Awesome-VLA-Robotics](https://github.com/Jiaaqiliu/Awesome-VLA-Robotics)**

  机器人 VLA 论文、模型、数据集与相关资料。按操作、导航、人机交互、规划和人形等应用划分，再补充模型架构与动作表示路线。适合同时从任务需求和技术方案两条线索查找 VLA 研究。

- **[Awesome-VLA-RL](https://github.com/OpenHelix-Team/Awesome-VLA-RL)**

  VLA 与强化学习结合的研究分类及论文。按离线、在线、世界模型、测试时学习和对齐等范式组织论文。适合比较 VLA 强化学习对数据、交互环境和优化阶段的不同要求。

- **[Awesome-Robotics-Foundation-Models](https://github.com/robotics-survey/Awesome-Robotics-Foundation-Models)**

  机器人基础模型研究资料。连接语言条件模仿学习、强化学习、任务规划、代码生成与开放词汇感知。适合了解基础模型在机器人策略、规划和感知模块中的不同用途。

- **[awesome-generalist-agents](https://github.com/cheryyunl/awesome-generalist-agents)**

  通用智能体研究论文。同时覆盖实体机器人和网页等虚拟环境中的通用智能体，并整理数据集与基准。适合比较跨任务策略、多模态世界模型与通用智能体的研究目标。

- **[RoboScholar](https://github.com/TianxingChen/RoboScholar)**

  具身智能与机器人研究论文总索引。以较广的论文索引连接扩散策略、规划、强化学习、生成模型和位姿跟踪等方向。适合扩展具身智能的阅读范围，并发现跨专题的研究线索。

- **[Awesome-Occupancy-Networks](https://github.com/zhangzhang2024/Awesome-Occupancy-Networks)**

  具身智能中的占据网络研究。结合论文与基准入口，集中整理用于具身场景理解的占据网络工作。适合从空间占据表示出发，继续查找相关模型与实验设置。

- **[Awesome-VLA-Learning-Guide](https://github.com/Jiaaqiliu/Awesome-VLA-Learning-Guide)**

  面向初学者的 VLA 模型学习指南与资料索引。从模型概念、数学与编程前置知识讲起，再引导读者寻找模型、教程和代码示例。适合刚接触视觉语言动作模型时安排学习顺序。

- **[Awesome-VLA-Papers](https://github.com/Psi-Robot/Awesome-VLA-Papers)**

  从动作词元化视角整理的 VLA 模型综述论文清单。按语言、代码、可供性和轨迹等动作表达方式组织论文。适合以“模型如何表示动作”为主线，比较不同 VLA 架构的设计选择。

- **[Awesome-Robotics-3D](https://github.com/zubair-irshad/Awesome-Robotics-3D)**

  大模型时代机器人三维视觉论文与代码合集。按策略学习、预训练、多模态大模型和三维表示组织内容，并整理仿真、数据集与基准。适合研究三维感知表示如何服务机器人学习。

- **[awesome-scene-understanding](https://github.com/bertjiazheng/awesome-scene-understanding)**

  场景理解研究论文。覆盖真实与合成数据集、整体场景理解、房间布局和建筑平面图等主题。适合查找空间结构理解的基础文献，并与后续三维场景表示研究对照。 **已归档**

- **[embodied-ai-start](https://github.com/jiangranlv/embodied-ai-start)**

  面向初学者的具身智能入门指南。从基础概念和前置技能讲起，再介绍视觉、强化学习、仿真环境和机器人平台。适合缺少机器人背景的读者逐步进入具身智能研究。

- **[Awesome-Video-Robotic-Papers](https://github.com/H-Freax/Awesome-Video-Robotic-Papers)**

  视频技术在机器人领域中的应用论文。以机械臂、移动平台和数据集等入口整理视频在机器人中的应用研究。适合关注机器人如何利用视频信息学习或完成任务的读者。

- **[Awesome-VLA-UAVs](https://github.com/TheBrainLab/Awesome-VLA-UAVs)**

  无人机 VLA、VLN 论文、模型与数据集合集。聚焦无人机中的视觉语言动作与导航模型，按年份汇集论文并关注双系统思路。适合将地面机器人相关方法与空中平台任务对照阅读。

- **[KwanWaiPang/Awesome-VLA](https://github.com/KwanWaiPang/Awesome-VLA)**

  视觉语言动作模型论文综述。以论文调研为主，补充高效 VLA、综述与相关资源入口。适合先收集代表工作，再沿模型效率或具体动作任务深入。

- **[awesome-embodied-vision](https://github.com/ChanganVR/awesome-embodied-vision)**

  具身视觉研究主题与论文阅读清单。按目标点、声音、物体、图像和语言导航等任务组织论文，还涉及主动跟踪与探索。适合从任务定义出发比较具身视觉中的不同感知和行动要求。

- **[awesome-dual-system-vla](https://github.com/OpenHelix-robot/awesome-dual-system-vla)**

  双系统 VLA 模型论文、代码与相关资料。区分双系统与其他 VLA 架构，覆盖操作和人形任务，并整理 CALVIN、LIBERO 等结果。适合围绕系统分工与任务表现比较不同设计。

- **[Orlando-CS/Awesome-VLA](https://github.com/Orlando-CS/Awesome-VLA)**

  视觉语言动作模型研究进展索引。把 VLA 模型、论文和数据基准放在一起，覆盖场景生成、多模态感知、语言交互与端到端决策。适合同时查找模型路线和相应实验环境。

- **[awesome-embodied-ai](https://github.com/lyuai/awesome-embodied-ai)**

  具身智能相关资料。按场景理解、数据采集和动作输出等环节组织材料，涉及点云、多模态关联和生成式模仿学习。适合从系统流程理解具身智能各模块之间的关系。

- **[awesome-robot-learning-envs](https://github.com/jonzamora/awesome-robot-learning-envs)**

  机器人学习环境与仿真平台索引。以环境索引为入口汇集机器人学习相关平台，便于继续查看各自的任务与使用说明。适合开始实验前筛选仿真环境，再到原项目核对具体支持范围。

- **[JadeCong/Awesome-Robot-Learning](https://github.com/JadeCong/Awesome-Robot-Learning)**

  机器人学习相关 Awesome 列表与资源。按物理引擎、机器人仿真平台、学习算法框架和测试基准分类。适合在搭建实验环境时，区分底层仿真、训练框架与评测任务。

- **[awesome-embodied-ai-ros](https://github.com/ros-wg-embodied-ai/awesome-embodied-ai-ros)**

  ROS 生态中的具身智能仓库与论文。按框架、工具、模型集成、训练推理和项目划分仓库，并关联 VLA 与世界模型资料。适合关注具身模型如何接入 ROS 工程与机器人系统的读者。

- **[Awesome-Human-Data-For-Manipulation](https://github.com/priest-yang/Awesome-Human-Data-For-Manipulation)**

  用于机器人操作的人类数据研究资料。按动作重定向、直接利用人类数据、数据编辑和世界模型等路线整理论文与数据集。适合研究如何把人类视频或动作记录转化为机器人操作学习信号。

- **[awesome-representation-for-robotics](https://github.com/dtc111111/awesome-representation-for-robotics)**

  机器人中的三维表示研究，覆盖 NeRF、3DGS 等方向。比较点云、体素、SDF、网格、场景图及神经场等表示，并联系机器人感知与任务需求。适合在选择场景表示时，把几何表达与下游用途一起考虑。

- **[awesome-humanoid-learning](https://github.com/jonyzhang2023/awesome-humanoid-learning)**

  人形机器人研究与学习资源。将双足与人形机器人平台和按年份整理的论文连接起来。适合从硬件对象出发追踪人形机器人学习研究，并与单项任务清单搭配使用。

- **[Locomotion-Paper-List](https://github.com/wjl2244/Locomotion-Paper-List)**

  机器人运动与全身控制论文及代码索引。按双足、四足和开源运动生成工作整理资料，并提供论文对应的代码线索。适合比较不同机器人形态上的运动学习与全身控制方法。


</details>

[↑ 返回导航](#navigation)

<a id="foundation-model"></a>

## 05 · Foundation Model

> **基础模型与多模态学习**
>
> 汇集视觉语言模型、扩散模型、大语言模型、推理优化与智能体研究。

<code>LLM&nbsp;/&nbsp;VLM</code> · <code>Diffusion</code> · <code>Agents</code> · <code>Inference</code>

<sub>本类子目录：<a href="#world-model">World Model</a></sub>

- **[Awesome-Healthcare-Foundation-Models](https://github.com/Jianing-Qiu/Awesome-Healthcare-Foundation-Models)**

  医疗健康领域基础模型研究资料。按语言、视觉、音频和多模态模型分类，并区分医疗专用与通用模型资料。适合了解基础模型在医疗领域的研究分布与模态差异。

- **[Awesome-Video-Diffusion-Models](https://github.com/ChenHsing/Awesome-Video-Diffusion-Models)**

  视频扩散模型综述与研究索引。覆盖文本、姿态、运动、声音等条件视频生成，并整理数据、指标、工具箱与基础模型。适合按生成条件查找视频扩散方法及评测入口。

- **[Awesome-Foundation-Models](https://github.com/uncbiag/Awesome-Foundation-Models)**

  视觉与语言基础模型资源。同时提供按时间和按主题的论文入口，涉及视觉语言预训练、多模态模型、注意力与基准。适合按研究线索浏览，也可沿时间回顾模型演进。

- **[awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources)**

  大语言模型、多模态生成、智能体、训练与推理资料合集。围绕数据、微调、智能体强化学习、推理、评测和 RAG 等环节整理资料。适合根据当前学习或开发任务，查找大模型相关的工具与阅读入口。

- **[awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)**

  AI 智能体、Agent Skills、RAG 与大语言模型应用工程合集。按入门智能体、多智能体协作、语音、浏览器工具、记忆与 RAG 等应用分类示例。适合从可运行项目理解应用组织方式，并据此构思自己的实验。

- **[Awesome-LLM-Inference](https://github.com/xlite-dev/Awesome-LLM-Inference)**

  LLM、VLM 推理优化论文及代码合集。覆盖并行计算、预填充与解码拆分、量化、注意力优化和 KV Cache 等主题。适合根据推理系统的显存、吞吐或延迟问题查找相关论文与代码。

- **[Awesome-Multimodal-Large-Language-Models](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models)**

  多模态大语言模型研究进展索引。按指令微调、幻觉、上下文学习、思维链、评测和对齐等主题分类，并汇集配套数据集。适合比较多模态模型的训练方法与能力评估。

- **[VLM_survey](https://github.com/jingyi0000/VLM_survey)**

  视觉任务中的视觉语言模型研究。围绕预训练、迁移、合成数据和知识蒸馏整理工作，连接分类、检索、检测与分割任务。适合研究视觉语言表征如何迁移到具体视觉问题。

- **[Awesome-Latent-Space](https://github.com/xlyu0106/Awesome-Latent-Space)**

  潜在空间研究论文清单。按大语言、视觉语言和视觉语言动作模型整理潜在空间相关方法。适合跨模型类型研究内部表征，并寻找与推理或动作建模相关的阅读线索。

- **[Awesome-AgenticLLM-RL-Papers](https://github.com/HHHHHejia/Awesome-AgenticLLM-RL-Papers)**

  大语言模型智能体强化学习论文。区分搜索研究、代码、数学、界面、视觉、具身及多智能体等任务，并提供环境与框架入口。适合根据智能体任务查找强化学习方法和实验支持。

- **[Awesome-LVLM-Hallucination](https://github.com/NishilBalar/Awesome-LVLM-Hallucination)**

  大型视觉语言模型幻觉问题研究与资源。按评测基准、检测、缓解与综述四类组织资源。适合分别查找如何识别视觉语言模型的幻觉，以及如何评价和减少这类错误。

- **[ros2_unbag](https://github.com/ika-rwth-aachen/ros2_unbag)**

  ROS 2 数据包导出工具，支持可扩展的消息类型导出。支持图形界面与命令行导出，并通过可插拔例程处理不同消息类型。适合把 ROS 2 录制数据转成便于离线分析和后续处理的文件。

- **[Awesome-LLM-Ensemble](https://github.com/junchenzhi/Awesome-LLM-Ensemble)**

  大语言模型集成方法综述与论文。按推理前、推理中和推理后的集成方式分类，涉及词元、片段、过程级组合与级联方法。适合比较多个大模型如何协作，以及组合发生在哪个阶段。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[CVinW_Readings](https://github.com/Computer-Vision-in-the-Wild/CVinW_Readings)**

  真实开放环境计算机视觉论文阅读清单。关注预训练模型在真实开放环境中的任务迁移，涵盖分类、检测、分割和三维任务。适合研究从受控数据集走向实际场景时的视觉泛化问题。

- **[awesome-large-multimodal-agents](https://github.com/jun0wanan/awesome-large-multimodal-agents)**

  大型多模态智能体研究资料。将多模态智能体按类型和应用组织，涉及视觉推理、音频编辑、机器人、界面助手与自动驾驶。适合跨应用比较模型感知、工具使用与任务执行的组合。

- **[Awesome-CV-Foundational-Models](https://github.com/awaisrauf/Awesome-CV-Foundational-Models)**

  计算机视觉基础模型研究资料。以综述与按年份整理的论文构成计算机视觉基础模型阅读入口。适合回顾视觉预训练与通用表征研究，再延伸到具体视觉任务。

- **[Awesome-Diffusion-Model-Based-Image-Editing-Methods](https://github.com/SiatMMLab/Awesome-Diffusion-Model-Based-Image-Editing-Methods)**

  基于扩散模型的图像编辑综述与方法索引。按需要训练、测试时微调等设置分类，进一步区分指令、参考和属性引导的编辑方式。适合比较不同图像编辑方法的条件输入与模型适配需求。

- **[Awesome-Diffusion-Models](https://github.com/diff-usion/Awesome-Diffusion-Models)**

  扩散模型论文与相关资料。从入门文章、讲座和 Notebook 出发，延伸到生成、分割、图像转换与逆问题等应用。适合把扩散模型基础学习与具体视觉研究连接起来。

- **[PatrickHua/Awesome-World-Models](https://github.com/PatrickHua/Awesome-World-Models)**

  世界模型研究论文。将世界模型、视频模型和动作模型分为独立阅读入口。适合并列查看环境预测、视觉生成与行动建模之间的研究联系。

- **[Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM)**

  大语言模型研究与资源。覆盖代表论文、开放模型、数据、评测、训练框架、推理、应用与课程。适合把大语言模型的概念学习、模型选择和工程实践串联起来。

- **[Awesome-LLM-Survey](https://github.com/AiHubCN/Awesome-LLM-Survey)**

  大语言模型综述论文。按训练、指令微调、对齐、提示、检索增强及模型挑战等主题整理综述。适合在进入具体论文前，先寻找能概括某个方向的系统性材料。

- **[llm-course](https://github.com/mlabonne/llm-course)**

  大语言模型课程、学习路线与 Colab 实践笔记合集。把数学、Python、神经网络与 NLP 基础连接到预训练、微调、量化和偏好对齐。适合沿学习路线安排理论阅读与 Notebook 实践。

- **[awesome-VLLMs](https://github.com/JackYFL/awesome-VLLMs)**

  视觉大语言模型应用论文。从图像与视频到文本、再到视觉驱动行动等应用组织论文。适合按输出形式和任务场景，浏览视觉大语言模型的落地方向。

- **[awesome-vision-language-pretraining](https://github.com/fawazsammani/awesome-vision-language-pretraining)**

  视觉语言预训练论文。连接 CLIP 相关研究、图像描述、分割及大规模数据集，并补充库、评测和项目。适合从视觉语言预训练基础出发追踪下游应用。


</details>

<a id="world-model"></a>

### 05.1 · World Model

> **世界模型**
>
> 从视频生成延伸到具身交互、自动驾驶及三维、四维世界建模。

<code>Video&nbsp;Generation</code> · <code>Embodied&nbsp;Worlds</code> · <code>3D&nbsp;/&nbsp;4D</code>

- **[knightnemo/Awesome-World-Models](https://github.com/knightnemo/Awesome-World-Models)**

  世界建模研究工作与资源。从定义、入门教程与综述切入，再按游戏仿真、自动驾驶和具身智能等应用展开。适合初步建立世界模型的概念框架，并寻找任务相关工作。

- **[leofan90/Awesome-World-Models](https://github.com/leofan90/Awesome-World-Models)**

  世界模型在视频生成、具身智能与自动驾驶中的论文及代码合集。除基础论文外，还整理技术报告、数据集、评测，以及面向 VLA 和视觉理解的世界模型。适合比较世界模型在生成、感知和行动中的不同角色。

- **[Awesome-From-Video-Generation-to-World-Model](https://github.com/ziqihuangg/Awesome-From-Video-Generation-to-World-Model)**

  从视频生成走向世界模型的研究工作索引。以视频生成到世界模拟的演进为主线，覆盖不同生成架构和条件世界模型。适合研究生成视频与建模可交互环境之间的关联。

- **[awesome-3d-4d-world-models](https://github.com/worldbench/awesome-3d-4d-world-models)**

  三维与四维世界建模综述配套资源。从原生三维表示出发，连接视频生成、占据生成、神经仿真与场景重建，并整理数据和基准。适合关注空间结构与时间变化如何共同进入世界模型。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[awesome-world-model-evolution](https://github.com/OpenRaiser/awesome-world-model-evolution)**

  从专用模型到统一世界模型的演进综述与研究。以模态、空间和时间一致性为线索，梳理专用模型走向统一建模的研究。适合从一致性约束的角度阅读多模态世界模型，而非只按应用分类。


</details>

[↑ 返回导航](#navigation)

<a id="arxiv"></a>

## 06 · arXiv

> **论文日报与研究追踪**
>
> 按方向发现新论文，建立持续阅读与跟踪的入口。

<code>Paper&nbsp;Feeds</code> · <code>Topic&nbsp;Tracking</code> · <code>Research&nbsp;Discovery</code>

- **[yyyanbj/arxiv-daily](https://github.com/yyyanbj/arxiv-daily)**

  使用 GitHub Actions 自动追踪指定方向 arXiv 论文的索引。通过主题与关键词配置组织论文追踪，并提供历史记录入口。适合按个人研究方向订阅式浏览论文，或参考其自动整理流程。

- **[paper-daily](https://github.com/Lionelsy/paper-daily)**

  论文日报与阅读索引。以日报形式集中提供论文阅读入口，便于纳入日常文献浏览流程。适合先发现感兴趣的题目，再到原论文判断内容与相关性。

- **[cv-arxiv-daily](https://github.com/Vincentqyw/cv-arxiv-daily)**

  自动更新的计算机视觉 arXiv 论文日报。以 SLAM、SfM、视觉定位、关键点、图像匹配和 NeRF 等专题组织条目。适合持续浏览与三维视觉和定位建图相关的论文线索。

- **[weiningwei/arxiv-daily](https://github.com/weiningwei/arxiv-daily)**

  arXiv 论文每日追踪索引。使用主题配置组织自动汇集的论文，并提供历史记录入口。适合将固定关键词下的论文发现与后续精读流程分开管理。

- **[Embodied-AI-Daily](https://github.com/luohongk/Embodied-AI-Daily)**

  自动追踪 VLN、VLA、世界模型、SLAM 与 3DGS 等方向的 arXiv 论文。进一步区分持续学习、前馈重建、三维基础模型和视觉惯性 SLAM 等专题。适合在具身智能与空间感知的交叉方向上建立日常论文阅读入口。

- **[awesome-daily-AI-arxiv](https://github.com/Tavish9/awesome-daily-AI-arxiv)**

  AI、NLP、视觉与机器人论文日报及导航索引。按人工智能、语言、视觉、机器学习、多智能体和机器人归档，并提供重点条目入口。适合先浏览跨学科研究，再进入对应方向的完整记录。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[EmbodiedAI-Robotics-arXiv-Daily-Reporter](https://github.com/KJaebye/EmbodiedAI-Robotics-arXiv-Daily-Reporter)**

  具身智能与机器人 arXiv 论文日报索引。按视觉、具身智能、语言模型、多模态和机器人等方向汇集 arXiv 条目。适合集中浏览跨方向论文线索；实际更新情况以原仓库记录为准。

- **[arrive-daily](https://github.com/min-zou/arrive-daily)**

  arXiv 论文每日追踪索引。集中汇集 arXiv 论文线索，可作为研究资料的补充发现入口。适合与专题综述或方法清单搭配使用，按需要进一步追踪原文。


</details>

[↑ 返回导航](#navigation)

<a id="paper"></a>

## 07 · Paper

> **专题论文、会议与期刊**
>
> 连接专题阅读清单、机器人学术资源和会议论文合集。

<code>Reading&nbsp;Lists</code> · <code>Conferences</code> · <code>Journals</code>

- **[Active-SLAM-Paper-List](https://github.com/DoongLi/Active-SLAM-Paper-List)**

  主动 SLAM 与机器人探索论文、代码和研究资料合集。按覆盖规划、目标导航和自主建图等任务分类，涉及单机器人、多机器人和学习式探索。适合研究机器人如何主动选择观测与运动来改善地图和定位。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[awesome-robotics-conference](https://github.com/sjtuyinjie/awesome-robotics-conference)**

  机器人领域会议与期刊索引。分别整理综合与细分领域会议、期刊以及中文期刊，并给出作者的分类参考。适合了解机器人研究常见发表渠道，具体征稿安排需查看会议或期刊主页。

- **[Awesome-Robotics-Academic-List](https://github.com/teddyluo/Awesome-Robotics-Academic-List)**

  机器人领域主要期刊、会议与评级资料汇总。按会议、期刊和中文期刊汇总，并使用作者整理的梯队分类。适合初步认识学术发表渠道；其中评级应作为整理者的参考意见阅读。

- **[CVPR-2025-Papers](https://github.com/52CV/CVPR-2025-Papers)**

  CVPR 2025 论文与相关资源汇总。按主题汇集会议论文，并提供获奖论文和其他年份资料的入口。适合围绕 CVPR 2025 回顾某个视觉方向的工作，再继续追踪具体论文。


</details>

[↑ 返回导航](#navigation)

<a id="calibration"></a>

## 08 · Calibration

> **传感器标定**
>
> 查找激光雷达与 IMU 标定方法；相机与激光雷达联合标定资料也收录于 [SLAM](#slam)。

<code>LiDAR</code> · <code>IMU</code> · <code>Extrinsic&nbsp;Calibration</code>

<details>
<summary><strong>超过半年未更新</strong></summary>

- **[Awesome-LiDAR-IMU-calibration](https://github.com/Taeyoung96/Awesome-LiDAR-IMU-calibration)**

  激光雷达与 IMU 标定方法索引。将相关论文与标定工具箱放在同一入口，方便从方法阅读转向实际使用。适合搭建激光惯性系统时查找传感器间标定资料。


</details>

[↑ 返回导航](#navigation)

<a id="miscellaneous"></a>

## 09 · Miscellaneous

> **工具与跨领域资源**
>
> 补充机器人开发库、三维生成、无人机、遥感与空间智能相关主题。

<code>Developer&nbsp;Tools</code> · <code>3D&nbsp;Generation</code> · <code>UAV</code> · <code>Remote&nbsp;Sensing</code>

- **[awesome-weakly-supervised-object-localization](https://github.com/gyguo/awesome-weakly-supervised-object-localization)**

  弱监督物体定位论文与性能对比索引。按年份整理论文，并汇总 CUB-200-2011 等数据集上的结果。适合比较弱监督条件下的定位方法，同时核对不同实验的评测设置。

- **[Awesome-Text-to-3D](https://github.com/yyeboah/Awesome-Text-to-3D)**

  文本到三维生成与扩散模型三维生成研究。同时整理论文、数据集、框架项目和视频教程，围绕文本或扩散模型驱动的三维生成展开。适合将生成方法的原理阅读与已有工程实践连接起来。

- **[awesome-robotics-libraries](https://github.com/jslee02/awesome-robotics-libraries)**

  机器人库、软件与开发资源。按动力学仿真、逆运动学、规划控制、优化、建模、SLAM 和视觉等功能分类。适合在搭建机器人软件系统时寻找可复用组件。

- **[Awesome-4D-Spatial-Intelligence](https://github.com/yukangcao/Awesome-4D-Spatial-Intelligence)**

  从视频重建四维空间智能的论文与资源。从深度、位姿和三维跟踪等基础线索，逐步扩展到场景组件与四维动态建模。适合沿由低层几何到动态空间理解的层级建立阅读路线。


<details>
<summary><strong>超过半年未更新</strong></summary>

- **[awesome-taichi](https://github.com/taichi-dev/awesome-taichi)**

  Taichi 应用、课程、演示与功能资源。应用覆盖图像处理、数值计算、机器学习、光学、渲染、机器人和仿真，并补充课程。适合查找 Taichi 在计算密集任务中的示例与学习材料。

- **[LiDAR-UAV-Autonomy](https://github.com/hku-mars/LiDAR-UAV-Autonomy)**

  激光雷达自主无人机的感知、控制与开源工程合集。按感知、规划、控制、硬件和飞控组织资源，形成较完整的无人机自主系统入口。适合把激光感知方法与飞行平台及控制链路一起查阅。

- **[Awesome_Think_With_Images](https://github.com/zhaochen0110/Awesome_Think_With_Images)**

  大型视觉语言模型利用图像进行推理、规划与生成的综述。按工具驱动视觉探索、程序化图像操作和内在视觉想象等阶段组织论文。适合研究模型如何把图像作为推理过程的一部分，而不只作为输入。

- **[awesome-ros-mobile-robot](https://github.com/shannon112/awesome-ros-mobile-robot)**

  基于 ROS 的移动机器人 SLAM、导航与操作学习资源。从 ROS、平台和传感器出发，覆盖标定、里程计、SLAM、定位、建图、导航和操作。适合按移动机器人系统的模块结构逐项补齐学习资料。

- **[ESAM](https://github.com/xuxw98/ESAM)**

  EmbodiedSAM 论文官方代码：在线实时三维分割。提供方法说明、运行入口、实验结果以及真实场景和室内场景演示。适合直接查看在线三维分割的实现，并结合论文理解其处理流程。

- **[awesome-satellite-imagery-datasets](https://github.com/chrieke/awesome-satellite-imagery-datasets)**

  带标注的卫星图像训练数据集索引。按实例分割、目标检测、语义分割、场景分类和多任务整理数据集。适合根据遥感视觉任务筛选带标注数据，再核对各数据源的具体条件。 **已归档**


</details>

[↑ 返回导航](#navigation)

## 参与完善

欢迎补充有价值的资源合集、修正介绍或反馈失效链接。可以通过 [Issue](https://github.com/MichaelSun1001/Awesome_Spatial-AI_Index/issues) 提交线索，或通过 [Pull Request](https://github.com/MichaelSun1001/Awesome_Spatial-AI_Index/pulls) 参与维护。

提交时请附上 **仓库链接、所属分类和一句话介绍**；优先收录有清晰主题的论文、工程、数据集与工具合集。具体收录与更新方式见 [维护规则](MAINTENANCE.md)。

<sub>收录快照：237 个独立资源，覆盖 9 个一级分类。状态核查：2026-10-04 · [查看核查记录](data/repository-status.json)。跨分类入口保留，因此条目总数可能大于独立资源数。</sub>

[↑ 返回导航](#navigation)
