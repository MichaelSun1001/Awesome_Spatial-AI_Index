# Awesome Spatial AI Index

[中文](README.md) · **English** · [Maintenance](MAINTENANCE.md)

![See. Understand. Act. — A spatial intelligence resource atlas](assets/spatial-ai-banner.svg)

**From perceiving the world to understanding space and acting in it.**

A curated index of collections for spatial intelligence, embodied AI and autonomous driving. Discover paper lists, open-source projects, datasets and learning resources, organized by research area.

<a id="navigation"></a>

**Explore the index**

[SLAM](#slam) · [Perception](#perception) · [Reconstruction](#reconstruction) · [Embodied AI](#embodied-ai) · [Foundation Model](#foundation-model)<br>
[Autonomous Vehicle](#autonomous-vehicle) · [World Model](#world-model) · [arXiv](#arxiv) · [Paper](#paper) · [Calibration](#calibration) · [More resources](#miscellaneous)

<details>
<summary><strong>Full directory & reading guide</strong></summary>

- [SLAM](#slam)
- [Perception](#perception)
  - [Autonomous Vehicle](#autonomous-vehicle)
- [Reconstruction](#reconstruction)
- [Embodied AI](#embodied-ai)
- [Foundation Model](#foundation-model)
  - [World Model](#world-model)
- [arXiv](#arxiv)
- [Paper](#paper)
- [Calibration](#calibration)
- [Miscellaneous](#miscellaneous)

**How to use this index**

- **Pick a topic, then explore its collections.** Most entries are resource indexes; a few individual projects and reference websites are also included.
- **Expand older resources for more coverage.** Repositories without a push in over six months are collapsed within their categories. Update frequency is not a measure of quality.
- **Treat activity as a snapshot.** Repository activity was checked on **2026-10-04**, with groups based on GitHub `pushed_at`. This is not a live activity feed or a quality ranking.
- **Search by name or keyword.** Use your browser's find feature; expand the relevant sections first when searching older resources.

</details>

<a id="slam"></a>

## 01 · SLAM

> **Localization & mapping**
>
> Visual, LiDAR and inertial odometry, place recognition, map representations and multi-robot systems.

<code>VO&nbsp;/&nbsp;VIO</code> · <code>LiDAR&nbsp;SLAM</code> · <code>Place&nbsp;Recognition</code> · <code>Semantic&nbsp;Maps</code>

- **[awesome-visual-localization](https://github.com/siyandong/awesome-visual-localization)**

  Visual localization research and resources. It covers image retrieval, camera pose regression, feature matching and scene coordinate regression, alongside indoor and outdoor benchmarks. Use it to compare approaches to camera localization in known scenes.

- **[Awesome-Learning-based-VO-VIO](https://github.com/KwanWaiPang/Awesome-Learning-based-VO-VIO)**

  Papers on learning-based visual and visual-inertial odometry. Methods are grouped into visual, visual-inertial, inertial and LiDAR odometry, with links to semantic and NeRF SLAM. The organization helps connect sensor configurations with learning-based motion estimation methods.

- **[awesome-LiDAR-Visual-SLAM](https://github.com/sjtuyinjie/awesome-LiDAR-Visual-SLAM)**

  Resources on SLAM using LiDAR and visual sensor fusion. Papers are organized by year to trace the development of LiDAR–camera fusion for localization. It is useful for assembling a reading list around multi-sensor SLAM.

- **[awesome-wheel-slam](https://github.com/sjtuyinjie/awesome-wheel-slam)**

  Resources on SLAM for wheeled robots. The list emphasizes projects for localization and mapping on wheeled platforms. It is a practical starting point for finding mobile-robot implementations to compare with visual and LiDAR approaches.

- **[awesome-FMCW-LiDAR](https://github.com/DoongLi/awesome-FMCW-LiDAR)**

  FMCW LiDAR papers and resources. Beyond odometry, registration and detection papers, it includes datasets, simulators, devices and parameter-setting resources. The collection connects sensor characteristics with perception algorithms and applications.

- **[awesome-Collaborative-SLAM](https://github.com/Epsilon8854/awesome-Collaborative-SLAM)**

  Collaborative SLAM research resources. Methods are grouped into centralized, decentralized and distributed SLAM, with datasets and related modules. This makes the list useful for comparing multi-robot architectures and information-sharing designs.

- **[awesome-and-novel-works-in-slam](https://github.com/runjtu/awesome-and-novel-works-in-slam)**

  SLAM research covering semantics, 3DGS, BEV, navigation and large models. Topics span semantics, 3DGS/NeRF, cooperative driving and large models, with research-group and journal references. It is useful for exploring connections between SLAM and adjacent fields.

- **[Awesome-LiDAR-Mapping](https://github.com/hwan0806/Awesome-LiDAR-Mapping)**

  Papers and code on LiDAR odometry, SLAM, dynamic object removal and map merging. Sections distinguish LiDAR-only, LiDAR-inertial, multi-LiDAR and learning-based mapping, alongside dynamic-object removal and map merging. Use it to find papers and code for different stages of a mapping pipeline.

- **[Awesome_Dynamic_SLAM](https://github.com/zhuhu00/Awesome_Dynamic_SLAM)**

  Dynamic and long-term SLAM research using vision, LiDAR and sensor fusion. Coverage includes dynamic-object detection and tracking, 4D mapping, lifelong localization and benchmarks. It supports research on handling changing environments and moving objects in SLAM.

- **[Awesome-Diffusion-based-SLAM](https://github.com/KwanWaiPang/Awesome-Diffusion-based-SLAM)**

  Papers on diffusion-based SLAM. Work is grouped around matching, depth estimation and pose estimation. The structure helps identify where diffusion models enter SLAM systems and build a focused reading sequence.

- **[Awesome-Transformer-based-SLAM](https://github.com/KwanWaiPang/Awesome-Transformer-based-SLAM)**

  Papers on Transformer-based SLAM. Alongside full SLAM systems, it separates pose tracking, optical flow, view matching and mapping. The list traces Transformer applications from visual front ends to map representations.

- **[Awesome-Legged-Robot-Localization-and-Mapping](https://github.com/KwanWaiPang/Awesome-Legged-Robot-Localization-and-Mapping)**

  Papers on localization and mapping for legged robots. The paper list focuses on state estimation and mapping for legged platforms, with links to related topics. It supports reading general SLAM methods in the context of legged-robot sensing requirements.

- **[All-3R-SLAM-in-this-Repo](https://github.com/3D-Vision-World/All-3R-SLAM-in-this-Repo)**

  Papers on 3D geometry foundation models and their applications. The index connects 3D geometry foundation models with SLAM, calibration, loop closure and downstream tasks. It helps trace how these models are being integrated into localization and mapping pipelines.

- **[awesome-lidar](https://github.com/szenergy/awesome-lidar)**

  LiDAR devices, datasets, point-cloud algorithms, frameworks and simulation resources. Coverage extends from manufacturers and datasets to libraries, frameworks and simulators, including calibration, detection, segmentation and SLAM. It supports both hardware research and software selection during project preparation.

- **[Visual-Localization-with-Spatial-Prior](https://github.com/tudelft-iv/Visual-Localization-with-Spatial-Prior)**

  Research code for cross-view visual localization using spatial priors. The repository provides cross-view localization code and information about models and the CVACT and Oxford RobotCar datasets. It is an entry point for examining spatial priors and reproducing the experimental workflow.

- **[awesome-remote-sensing-change-detection](https://github.com/wenhwu/awesome-remote-sensing-change-detection)**

  Remote-sensing change detection datasets, tools, methods, surveys and competitions. It distinguishes optical, multimodal and SAR datasets and collects traditional methods, deep-learning approaches, reviews and competitions. The index supports dataset discovery, method research and evaluation planning for change detection.

- **[Awesome-Scene-Change-Detection](https://github.com/DoongLi/Awesome-Scene-Change-Detection)**

  Scene change detection papers, videos and code. Papers are linked with videos, code and project pages so readers can move from method descriptions to experimental material. It supports research on detecting scene differences across observations.

- **[awesome-3D-scene-graphs](https://github.com/dennisrotondi/awesome-3D-scene-graphs)**

  Resources on 3D scene graph generation and related research. Sections cover scene understanding, graph generation and mapping, navigation, planning and datasets, with a companion literature browser. It connects 3D scene-graph representations with robotic tasks.

- **[Awesome-Scene-Graph-Generation](https://github.com/ChocoWu/Awesome-Scene-Graph-Generation)**

  Papers on scene graph generation and applications. The scope extends to object-centric, 3D and dynamic scene representations, language grounding and datasets. It offers both representation-focused and application-focused routes through scene-graph research.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[Awesome-Visual-Inertial-Odometry](https://github.com/sjtuyinjie/Awesome-Visual-Inertial-Odometry)**

  Visual-inertial odometry research resources. The collection focuses on joint motion estimation with cameras and IMUs. It provides a focused reading entry point for comparing visual-inertial systems with vision-only odometry.

- **[awesome_gaussian_slam](https://github.com/leihanchen/awesome_gaussian_slam)**

  Papers on implicit representations, NeRF and 3DGS for SLAM and mapping. The index brings together NeRF, Gaussian Splatting, optimization, SLAM and navigation work. It supports comparisons between neural implicit and Gaussian representations for robotic mapping.

- **[awesome-lidar-place-recognition](https://github.com/hogyun2/awesome-lidar-place-recognition)**

  LiDAR place recognition methods, datasets and algorithms. Methods, datasets and related algorithms are organized separately, helping connect papers with experimental settings. The list is relevant to LiDAR loop closure and place retrieval across observations.

- **[Awesome-Semantic-Object-SLAM](https://github.com/Leekh951/Awesome-Semantic-Object-SLAM)**

  Papers and code on object-oriented semantic SLAM, representation, association and scene matching. The papers address object representations, data association and semantic scene matching with monocular, RGB-D and LiDAR input. The list connects object-level information with localization and mapping.

- **[awesome-multi-robot-system](https://github.com/Grandzxw/awesome-multi-robot-system)**

  Projects and papers on multi-robot SLAM, place recognition and navigation with large models. It connects multi-robot datasets, visual and LiDAR SLAM, distributed optimization, place recognition and LLM navigation. Use it when extending single-robot systems toward cooperative localization and navigation.

- **[awesome_NeRF_SLAM](https://github.com/KwanWaiPang/awesome_NeRF_SLAM)**

  A survey index of NeRF SLAM papers. The material examines NeRF in camera tracking and dense mapping. It helps compare using SLAM poses to train radiance fields with jointly estimating poses inside neural maps.

- **[Awesome-3DGS-SLAM](https://github.com/KwanWaiPang/Awesome-3DGS-SLAM)**

  Papers on 3D Gaussian Splatting SLAM. Research is separated by image, LiDAR and event-camera input. This organization supports comparisons of Gaussian mapping and localization under different sensing configurations.

- **[Awesome-Event-based-Contrast-Maximization](https://github.com/KwanWaiPang/Awesome-Event-based-Contrast-Maximization)**

  Papers on contrast maximization for event-based vision. Paper tables record publication years, venues, repository links and brief notes. They provide a route into motion-estimation work built around event alignment and contrast maximization.

- **[EventCameraGroupsCN](https://github.com/LarryDong/EventCameraGroupsCN)**

  An index of event-camera research teams in China. Entries are organized around research groups and individual researchers in China. They offer starting points for finding event-vision publications, laboratory work and related academic activity.

- **[LiDAR-camera-calibration-summary](https://github.com/haoxinnihao/LiDAR-camera-calibration-summary)**

  LiDAR-camera calibration algorithms and public datasets. Calibration algorithms and public validation datasets are collected in separate sections. The structure helps connect method research with experimental resources for multi-sensor extrinsic calibration.

- **[Livox-related-SLAM-application](https://github.com/Shidabot/Livox-related-SLAM-application)**

  Build and usage resources for Livox-related SLAM projects. It provides dependency, build and execution notes for projects such as LiLi-OM, LIO-SAM and FAST-LIO, with single- and multi-LiDAR examples. It is useful when adapting existing SLAM software to Livox sensors.

- **[Awesome-LiDAR-MOS](https://github.com/neng-wang/Awesome-LiDAR-MOS)**

  Research on moving object segmentation in LiDAR point clouds. The repository includes benchmarks, datasets, leaderboards and papers organized by year. It helps connect moving-object segmentation research with evaluation resources for dynamic mapping.

- **[Awesome-Automotive-Radar-SLAM](https://github.com/fengzeAltos/Awesome-Automotive-Radar-SLAM)**

  Papers on automotive radar SLAM and odometry. Sections distinguish radar-only, radar-inertial and other sensor-fusion systems, with radar-tensor and survey resources. Use it to compare localization approaches across representations and sensor configurations.

- **[Awesome-Event-based-SLAM](https://github.com/KwanWaiPang/Awesome-Event-based-SLAM)**

  Papers on event-camera SLAM. Beyond pose estimation, it includes depth, feature detection and tracking, NeRF/3DGS and benchmarking datasets. It provides a structured entry point into event-camera localization and mapping.

- **[Awesome-LiDAR-Camera-Calibration](https://github.com/Deephome/Awesome-LiDAR-Camera-Calibration)**

  LiDAR-camera calibration papers, toolboxes and notes. Methods are split into target-based and targetless approaches, with motion-based, scene-based and deep-learning subdivisions. The taxonomy helps identify approaches that fit available equipment and capture conditions.

- **[awesome-slam-datasets](https://github.com/youngguncho/awesome-slam-datasets)**

  An index of SLAM datasets. The index includes dataset categories, sensor information and evaluation resources. It is useful when matching SLAM experiments to suitable sensing setups and scene coverage.

- **[Awesome-SLAM](https://github.com/SilenceOverflow/Awesome-SLAM)**

  SLAM resources. Frameworks and projects are grouped by areas such as visual and visual-inertial SLAM, with monocular, stereo and RGB-D subdivisions. The organization helps locate implementations for a particular sensor setup.

- **[Awesome-Semantic-SLAM](https://github.com/GuoYongyu/Awesome-Semantic-SLAM)**

  Semantic SLAM papers, code, projects and blogs. Papers, code, projects and blog posts are gathered into one topic index. It provides a bridge between research and implementation for readers interested in semantic information within SLAM.

- **[awesome-semantic-maps](https://github.com/sonia-raychaudhuri/awesome-semantic-maps)**

  Semantic mapping research resources. Semantic-mapping literature is organized by year, making it possible to trace the evolution of map representations. It complements geometry-focused mapping resources with a semantic perspective.

- **[Awesome-Algorithms-Against-Degeneracy](https://github.com/thisparticle/Awesome-Algorithms-Against-Degeneracy)**

  Algorithm resources for handling degeneracy. Coverage includes degeneracy detection and mitigation, robust SLAM, point cloud registration and datasets. It supports research into poorly constrained observations and possible algorithmic remedies.

- **[awesome-point-cloud-registration](https://github.com/XuyangBai/awesome-point-cloud-registration)**

  Point-cloud registration research. The taxonomy runs from coarse to fine registration and includes keypoints, descriptors, outlier rejection, traditional methods and learned approaches. It helps identify candidate algorithms for each stage of registration.

- **[awesome-Visual-Place-Recognition](https://github.com/gmberton/awesome-Visual-Place-Recognition)**

  Visual place recognition papers. Surveys, research papers and talks provide a reading path through visual place recognition. The collection is useful for studying the links between image retrieval, loop closure and recognizing environments.

- **[Awesome-camera-relocalization-in-prior-map](https://github.com/Master-cai/Awesome-camera-relocalization-in-prior-map)**

  Research on camera relocalization using prior maps. Methods are organized by prior-map type, including image databases and point clouds, with retrieval, feature matching and pose-regression subdivisions. Use it to find relocalization approaches for an existing map representation.

- **[map-in-mono-reloc](https://github.com/jinyummiao/map-in-mono-reloc)**

  Papers on visual relocalization algorithms. Methods are organized around geo-tagged image maps and visual landmark maps, linking place recognition, relative pose estimation and local feature matching. The map-centered view supports comparisons of monocular relocalization approaches.

- **[awesome-homography-estimation-and-image-alignment](https://github.com/DoongLi/awesome-homography-estimation-and-image-alignment)**

  Resources on homography estimation, image alignment and applications. Papers are organized by year and linked with surveys and applications. The collection provides references for geometric and learned approaches to image registration and view alignment.

- **[awesome-point-cloud-place-recognition](https://github.com/kxhit/awesome-point-cloud-place-recognition)**

  Papers on point-cloud place recognition and SLAM loop closure. The year-by-year paper list connects point-cloud place recognition with SLAM loop closure. It helps trace 3D retrieval methods and compare them with image-based place recognition.

- **[PCR](https://github.com/yxzhang15/PCR)**

  A taxonomy and paper collection of deep-learning point-cloud registration methods. Pairwise and multi-scan registration are treated separately, with subdivisions for supervision, correspondences and optimization. The taxonomy supports comparisons across learning paradigms and registration pipelines.

- **[awesome-point-cloud-processing](https://github.com/mmolero/awesome-point-cloud-processing)**

  Point-cloud processing resources, libraries and software. Beyond papers, it collects tutorials, libraries, desktop software, servers and browser-based viewers. It is useful for assembling a point-cloud processing and visualization toolchain.

- **[3D-PointCloud](https://github.com/zhulf0804/3D-PointCloud)**

  Point-cloud papers and datasets. Papers are grouped by year and supplemented with surveys, datasets, tools and software. The list offers a broad overview before moving into task-specific point-cloud resources.


</details>

[↑ Back to navigation](#navigation)

<a id="perception"></a>

## 02 · Perception

> **Vision & sensor perception**
>
> Depth estimation, 3D detection, semantic segmentation and object pose across images, point clouds and radar.

<code>Depth</code> · <code>Detection</code> · <code>Segmentation</code> · <code>6D&nbsp;Pose</code>

<sub>In this category: <a href="#autonomous-vehicle">Autonomous Vehicle</a></sub>

- **[Awesome-3D-Detection-with-4D-Radar](https://github.com/liuzengyun/Awesome-3D-Detection-with-4D-Radar)**

  Research on 3D object detection with 4D millimeter-wave radar. The list separates radar-only, radar–LiDAR and radar–camera methods and includes datasets and background material. It is useful for studying 3D detection from radar point clouds and tensors.

- **[Awesome-Deep-Stereo-Matching](https://github.com/fabiotosi92/Awesome-Deep-Stereo-Matching)**

  Deep-learning stereo matching resources. Datasets and code accompany stereo architectures, confidence estimation, applications and discussions of practical challenges. The collection links model design with evaluation for stereo depth estimation.

- **[Awesome6DPoseEstimation](https://github.com/Jianqiuer/Awesome6DPoseEstimation)**

  Research resources on 6-DoF pose estimation. The scope extends from object pose estimation to point-cloud registration, segmentation and zero-shot work. It helps connect pose-estimation problems with supporting 3D geometry methods.

- **[Video-Depth-Estimation-Rankings-and-Stereo-Video-Conversion-Rankings](https://github.com/AIVFI/Video-Depth-Estimation-Rankings-and-Stereo-Video-Conversion-Rankings)**

  Model rankings for video depth estimation and stereo video conversion. Separate comparisons cover video depth, single-image depth and stereo-video conversion, alongside synthetic RGB-D data resources. Rankings should be read together with their datasets, metrics and test settings.

- **[awesome-segment-anything](https://github.com/Hedlen/awesome-segment-anything)**

  Segment Anything papers, projects and resources. Coverage extends from the base model to medical and biological imaging, matting, robotics and other derivative applications. It helps explore how SAM is adapted to different visual tasks.

- **[liliu-avril/Awesome-Segment-Anything](https://github.com/liliu-avril/Awesome-Segment-Anything)**

  A survey and resource index of Segment Anything Model. The SAM survey connects foundational papers, follow-up studies and open-source projects. It offers a broad research outline before readers move into individual contributions.

- **[Awesome-Open-Vocabulary-Semantic-Segmentation](https://github.com/Qinying-Liu/Awesome-Open-Vocabulary-Semantic-Segmentation)**

  Papers on open-vocabulary and zero-shot semantic segmentation. Work is grouped by fully supervised, weakly supervised, training-free and zero-shot settings, with links to referring segmentation and detection. The taxonomy supports comparisons of language-grounded pixel prediction.

- **[Awesome-Open-Vocabulary-Detection-and-Segmentation](https://github.com/seanzhuh/Awesome-Open-Vocabulary-Detection-and-Segmentation)**

  Survey resources on open-vocabulary detection and segmentation. The taxonomy starts with zero-shot detection and segmentation and distinguishes approaches such as region-aware training, pseudo-labeling and distillation. It supports comparisons of training settings across open-vocabulary tasks.

- **[3D-Occupancy-Perception](https://github.com/HuaiyuanXu/3D-Occupancy-Perception)**

  A survey index of 3D occupancy perception and information fusion for autonomous driving. The survey distinguishes LiDAR-centric, vision-centric, radar-centric and multimodal occupancy perception, with datasets and applications. It connects sensing configurations with downstream uses of occupancy representations.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[awesome-yolo-object-detection](https://github.com/coderonion/awesome-yolo-object-detection)**

  Open-source YOLO projects and object detection datasets. The collection includes model variants, lightweight and deployment frameworks, applications and detection datasets. It helps connect YOLO implementation choices with deployment and data requirements.

- **[awesome-yolo](https://github.com/srebroa/awesome-yolo)**

  YOLO algorithm resources. Model references are accompanied by performance metrics, benchmarks and small-model comparisons. The material helps readers interpret speed and accuracy comparisons across detectors.

- **[awesome-radar-perception](https://github.com/ZHOUYI1023/awesome-radar-perception)**

  Radar datasets, detection, tracking and fusion resources. Coverage includes conventional and 4D radar datasets, task-specific data, simulation and signal-processing tools. It connects detection, tracking and fusion methods with experimental resources.

- **[Awesome-Radar-Perception](https://github.com/Radar-Camera-Fusion/Awesome-Radar-Perception)**

  Radar perception research for autonomous driving. Perception tasks are organized around representations such as ADC signals and radar tensors, alongside surveys and datasets. This supports comparisons across detection, segmentation, tracking and multi-task learning.

- **[360_Survey](https://github.com/vlislab22/360_Survey)**

  A survey resource index of panoramic vision. The survey resources connect panoramic capture, projections and datasets with representation learning, optimization and downstream tasks. They provide context for studying omnidirectional vision alongside conventional perspective imagery.

- **[Deep-Learning-for-Event-based-Vision](https://github.com/vlislab22/Deep-Learning-for-Event-based-Vision)**

  Surveys and benchmarks on deep learning for event-based vision. The material starts with representations such as event streams, voxel grids and time surfaces, then connects them with reconstruction and other tasks. It supports comparisons of event encodings and related learning methods.

- **[awesome-360-depth-estimation](https://github.com/bikhanal/awesome-360-depth-estimation)**

  Papers on depth estimation from panoramic images. The paper list separates single-image and multi-image panoramic depth estimation and traces different stages of development. It focuses reading on depth recovery under omnidirectional imaging.

- **[Awesome-BEV-Perception-Multi-Cameras](https://github.com/chaytonmin/Awesome-BEV-Perception-Multi-Cameras)**

  Papers on multi-camera BEV 3D detection and segmentation. The list focuses on multi-camera 3D detection and segmentation, with temporal BEV, distillation, acceleration and mapping topics. It supports comparisons of camera-feature projection and fusion in bird's-eye view.

- **[Awesome-Monocular-Depth](https://github.com/choyingw/Awesome-Monocular-Depth)**

  Monocular depth estimation papers. The paper list focuses on estimating depth from a single image. It is useful for assembling a monocular-depth reading list and comparing the topic with stereo or panoramic depth estimation.

- **[Video-Frame-Interpolation-Rankings-and-Video-Deblurring-Rankings](https://github.com/AIVFI/Video-Frame-Interpolation-Rankings-and-Video-Deblurring-Rankings)**

  Model rankings for video frame interpolation and deblurring. Results are separated into interpolation, deblurring and joint tasks, with metrics for individual datasets. The tables provide comparison entry points that should be checked against experimental conditions and application needs.

- **[Awesome-Monocular-Depth-Estimation](https://github.com/77malong/Awesome-Monocular-Depth-Estimation)**

  Monocular depth estimation papers. Papers are organized by year and span metric depth, diffusion-based methods and visual foundation models. The list helps trace changes in model design and locate implementation references through individual papers.

- **[awesome-object-detection-datasets](https://github.com/coderonion/awesome-object-detection-datasets)**

  Public object detection and recognition datasets. Datasets are grouped by settings such as driving, low light, infrared, remote sensing and 3D detection. The organization supports data selection by imaging conditions and target categories.

- **[Vision-Intelligence-and-Robots-Group/Awesome-Segment-Anything](https://github.com/Vision-Intelligence-and-Robots-Group/Awesome-Segment-Anything)**

  Segment Anything projects, papers and source code. Toolboxes and lecture notes accompany papers on segmentation, detection and tracking. The collection connects learning about SAM with exploring existing implementations.

- **[Awesome-Anything](https://github.com/VainF/Awesome-Anything)**

  General-purpose Anything AI methods and research resources. Resources are grouped around objects, generation, 3D, models and tasks. The broad organization supports exploration of general-purpose visual and generative methods across task boundaries.

- **[Awesome-Object-Pose-Estimation](https://github.com/CNJianLiu/Awesome-Object-Pose-Estimation)**

  A survey resource index of deep-learning object pose estimation. Papers and datasets are organized into instance-level, category-level and unseen-object pose estimation, with applications. The taxonomy helps match methods to assumptions about the target object.

- **[awesome-6d-object](https://github.com/ZhongqunZHANG/awesome-6d-object)**

  Research on 6-DoF object pose estimation. Papers are organized by preprints, journals and conferences, supporting searches by venue and year. The collection provides reading material on estimating object rotation and translation.

- **[awesome-6D-pose-estimation](https://github.com/Hardy-Uint/awesome-6D-pose-estimation)**

  Algorithms for 6-DoF pose estimation. Methods are grouped by model-based, keypoint and dense-correspondence strategies and by RGB, RGB-D or point-cloud input. Annotation tools and code references support implementation-oriented exploration.

- **[ObjectPoseEstimationSummary](https://github.com/YoungXIAO13/ObjectPoseEstimationSummary)**

  Object pose estimation papers, datasets and rendering methods. It connects object datasets from real and controlled environments with 3D models and rendering methods. The resources support planning pose-estimation experiments that use captured or synthetic data.

- **[OCRM_survey](https://github.com/RayYoh/OCRM_survey)**

  A survey index of object-centric embodied learning for robotic manipulation. The survey connects perception and policy learning through image, 3D and tactile representations, object pose and affordances. It follows the path from understanding objects to acting on them.

- **[Awesome-Monocular-3D-Detection](https://github.com/BigTeacher-777/Awesome-Monocular-3D-Detection)**

  Monocular 3D detection research. Papers are grouped by year and accompanied by KITTI result references. The list links image-based 3D object detection research with a common evaluation setting.

- **[awesome-traversability-analysis](https://github.com/Ikhyeon-Cho/awesome-traversability-analysis)**

  Research, tools and libraries for navigation traversability analysis and terrain classification. Methods are divided into geometric, appearance-based, proprioceptive and hybrid approaches, with terrain-aware navigation and datasets. The taxonomy supports traversability research in urban and off-road settings.

- **[BEV-Perception](https://github.com/vasgaowei/BEV-Perception)**

  A BEV perception research index. Papers are grouped by detection, segmentation and sensor combinations, including LiDAR, radar, monocular and multi-camera input. It supports comparisons across tasks and fusion strategies within BEV perception.


</details>

<a id="autonomous-vehicle"></a>

### 02.1 · Autonomous Vehicle

> **Autonomous driving**
>
> BEV perception, 3D occupancy prediction, road and lane detection.

<code>BEV</code> · <code>Occupancy</code> · <code>Lane&nbsp;Detection</code>

<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[Awesome-Multi-Camera-3D-Occupancy-Prediction](https://github.com/lvchuandong/Awesome-Multi-Camera-3D-Occupancy-Prediction)**

  Papers and code on multi-camera 3D occupancy prediction. Papers and code are organized by conference and year. The index helps locate implementations and comparison targets for constructing 3D occupancy representations from multiple camera views.

- **[awesome-autonomous-vehicle](https://github.com/DeepTecher/awesome-autonomous-vehicle)**

  A Chinese-language autonomous driving resource list. Chinese-language resources cover foundations, courses, research groups, datasets and publication venues. The list provides broad orientation before exploring individual autonomous-driving components.

- **[awesome-autonomous-vehicles](https://github.com/manfreddiaz/awesome-autonomous-vehicles)**

  Autonomous driving and self-driving vehicle resources. Courses and papers connect localization, mapping, perception, planning, control and simulation. The collection supports both a broad view of autonomous driving and more focused study of individual components.

- **[Birds-eye-view-Perception](https://github.com/OpenDriveLab/Birds-eye-view-Perception)**

  BEV perception research and learning resources. The repository combines a literature survey, BEV toolbox and knowledge-distillation resources. It provides both background and practical entry points for studying bird's-eye-view representations.

- **[Awesome-3D-Occupancy-Prediction](https://github.com/zya3d/Awesome-3D-Occupancy-Prediction)**

  A survey and research index of visual 3D occupancy prediction for autonomous driving. It collects papers, surveys, datasets and challenge resources for vision-based 3D occupancy prediction. The list connects scene-representation methods with autonomous-driving evaluation resources.

- **[awesome_line_detection](https://github.com/qxiaofan/awesome_line_detection)**

  Line detection research resources. It introduces line-detection methods such as Hough, LSD, FLD and EDline, with implementation references. The focus is geometric line-feature extraction rather than only road-lane detection.

- **[Awesome-Lane-Detection](https://github.com/Core9724/Awesome-Lane-Detection)**

  A survey index of deep-learning monocular lane detection. Methods are organized into 2D and 3D lane detection, with extensions to video, multi-task perception, HD maps and lane topology. It supports comparisons of segmentation, detection and BEV-based approaches.


</details>

[↑ Back to navigation](#navigation)

<a id="reconstruction"></a>

## 03 · Reconstruction

> **3D reconstruction & scene representations**
>
> NeRF, 3D Gaussian Splatting, dynamic scenes and surface reconstruction.

<code>NeRF</code> · <code>3DGS</code> · <code>Dynamic&nbsp;Scenes</code> · <code>Surface&nbsp;Reconstruction</code>

- **[awesome-NeRF-and-3DGS-SLAM](https://github.com/3D-Vision-World/awesome-NeRF-and-3DGS-SLAM)**

  Papers, code and videos on implicit representations, NeRF and 3DGS for SLAM and robotics. Coverage includes visual, LiDAR and multimodal NeRF/3DGS SLAM, with benchmarks, tools, tutorials and workshops. The collection supports side-by-side exploration of these scene representations in robotics.

- **[awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)**

  Automated tracking of 3D Gaussian Splatting research on arXiv. Papers are categorized by topics such as acceleration, dynamic scenes, geometry, large scenes, compression and relighting. The topic structure supports focused discovery; update availability depends on the upstream repository.

- **[awesome-nerf-editing](https://github.com/EricLee0224/awesome-nerf-editing)**

  Papers on radiance-field-based 3D editing. Foundational papers, surveys and follow-up work focus on editing radiance-field representations. The list provides a reading path from NeRF reconstruction toward editable 3D scenes.

- **[3D-Gaussian-Splatting-Papers](https://github.com/Awesome3DGS/3D-Gaussian-Splatting-Papers)**

  A 3D Gaussian Splatting paper index. Individual paper entries and venue references provide routes into 3DGS research. The collection is useful for building a reading list and following links to original work.

- **[awesome-3D-gaussian-splatting](https://github.com/MrNeRF/awesome-3D-gaussian-splatting)**

  3D Gaussian Splatting papers and research resources. Beyond papers and courses, it includes reference implementations, frameworks, viewers, engine support and data-processing tools. It connects research reading with training, visualization and integration workflows.

- **[GausSR](https://github.com/qwerwsc1/GausSR)**

  A reading list on surface reconstruction. The reading list separates broader exploration from intensive study. It is useful for planning a focused reading sequence on scene geometry and surface recovery.

- **[awesome-dynamic-NeRF](https://github.com/pdaicode/awesome-dynamic-NeRF)**

  Neural Radiance Fields papers for dynamic scenes. Datasets and synthetic or real-data preparation resources accompany papers organized by year. It supports experimental planning and reading on scenes that change over time.

- **[Awesome-3DGS-Applications](https://github.com/heshuting555/Awesome-3DGS-Applications)**

  A survey index of 3DGS applications in segmentation, editing and generation. Datasets and methods are organized separately for segmentation, editing and generation, with further applications such as avatars and SLAM. The structure supports task-driven searches for research and data.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[Awesome-3D-Gaussian-Splatting-in-Robotics](https://github.com/zstsandy/Awesome-3D-Gaussian-Splatting-in-Robotics)**

  Research on 3D Gaussian Splatting in robotics. Topics extend from static and dynamic reconstruction to semantic SLAM, fusion, manipulation, localization and planning. The collection frames 3DGS around robotic tasks as well as rendering.

- **[Awesome-Implicit-NeRF-Robotics](https://github.com/zubair-irshad/Awesome-Implicit-NeRF-Robotics)**

  Papers and code on implicit representations and NeRF for robotics and reinforcement learning. The taxonomy covers object pose, SLAM, manipulation and reinforcement learning, reconstruction, physics and navigation. It helps identify concrete uses of implicit representations in robotic systems.

- **[Awesome-SLAM-and-3D-Reconstruction](https://github.com/ZYCheng1002/Awesome-SLAM-and-3D-Reconstruction)**

  Resources on SLAM, localization and 3D reconstruction. Localization, SLAM and 3D reconstruction resources are gathered in one index. It supports readers whose work spans camera-motion estimation and recovery of scene geometry.

- **[Awesome-DynRF](https://github.com/MiliLab/Awesome-DynRF)**

  A survey index of dynamic-scene radiance fields, covering neural and Gaussian fields. The survey taxonomy covers motion types, motion representations and scene representations, with benchmarks and paper lists. It supports comparisons of neural and Gaussian fields in rigid and articulated dynamic scenes.

- **[AwesomeGaussian](https://github.com/PAU1G3ORGE/AwesomeGaussian)**

  Gaussian Splatting research resources. The material includes surface reconstruction, inverse rendering and relightable representations built on Gaussian Splatting. It connects Gaussian scene models with geometry, materials and illumination.

- **[Awesome-Nerf-and-3DGS-in-complex-environment](https://github.com/lzk5264/Awesome-Nerf-and-3DGS-in-complex-environment)**

  Research on NeRF and 3DGS in complex environments. The collection emphasizes illumination changes, imaging interference and underwater conditions. It focuses attention on how difficult capture environments affect radiance-field and Gaussian reconstruction.

- **[awesome-NeRF](https://github.com/awesome-NeRF/awesome-NeRF)**

  Neural Radiance Fields papers. Surveys, papers and talks are accompanied by implementation references for TensorFlow, PyTorch, JAX and related libraries. The collection bridges conceptual study and code exploration.

- **[awesome-3dgs](https://github.com/pdaicode/awesome-3dgs)**

  A literature index of 3D Gaussian representations. Sections cover reconstruction, dynamic Gaussians, generation and avatars, alongside training and viewing tools. The taxonomy offers a broad view of Gaussian representations across 3D tasks.

- **[awesome-gaussian-splatting](https://github.com/tomiwaAdey/awesome-gaussian-splatting)**

  Gaussian Splatting papers, implementations and community resources. The collection connects foundational papers with dynamic and 4D representations, generation methods and implementations. It offers a path from basic concepts to individual applications or practical code.

- **[awesome-representation-for-robotics](https://github.com/dtc111111/awesome-representation-for-robotics)**

  Research on 3D representations for robotics, including NeRF and 3DGS. It compares point clouds, voxels, SDFs, meshes, scene graphs and neural fields in relation to robotic perception and tasks. The resources support representation choices that account for downstream requirements.

- **[awesome-3d-reconstruction-papers](https://github.com/bluestyle97/awesome-3d-reconstruction-papers)**

  Papers on 3D reconstruction in the deep-learning era. The taxonomy separates object-level, scene-level and neural-surface reconstruction, then distinguishes viewing setups and input types. It helps organize methods by reconstruction target and available data.

- **[Awesome-3D-Reconstruction-and-Generation](https://github.com/PolySummit/Awesome-3D-Reconstruction-and-Generation)**

  Papers, datasets and projects on 3D reconstruction and generation. Topics include feed-forward and few-shot generative reconstruction, SLAM/SfM, physical and articulated objects, and human motion. The collection supports exploration at the intersection of reconstruction and generation.

- **[awesome-3d-human-reconstruction](https://github.com/rlczddl/awesome-3d-human-reconstruction)**

  Research resources on 3D human reconstruction. Research is organized around full bodies, faces, heads, hands, clothing, hair and other detailed targets. It helps locate material for a particular body region or representation.

- **[FastGS](https://github.com/fastgs/FastGS)**

  Official FastGS research code for fast 3D Gaussian Splatting training. The code and training instructions link to extensions for dynamic scenes, sparse views and surface reconstruction. It provides an implementation-focused entry point into faster Gaussian Splatting training.


</details>

[↑ Back to navigation](#navigation)

<a id="embodied-ai"></a>

## 04 · Embodied AI

> **Embodied intelligence & robot learning**
>
> VLA, grasping and manipulation, legged locomotion, vision-language navigation, simulation and robot memory.

<code>VLA</code> · <code>Manipulation</code> · <code>Locomotion</code> · <code>Navigation</code> · <code>Simulation</code>

- **[Awesome-Embodied-Robotics-and-Agent](https://github.com/zchoi/Awesome-Embodied-Robotics-and-Agent)**

  Research on large language models, embodied robotics and agents. The collection organizes research on large models in robotics and embodied agents, with development context and benchmarks. It is useful for exploring connections between language understanding, decision-making and physical interaction.

- **[awesome-isaac-gym](https://github.com/robotlearning123/awesome-isaac-gym)**

  Isaac Gym frameworks, papers, software and simulation resources. Official documentation and tutorials are linked with locomotion and manipulation papers and community software. It supports exploration of simulation-learning examples and training frameworks around Isaac Gym.

- **[awesome-isaac-sim](https://github.com/sjtuyinjie/awesome-isaac-sim)**

  Resources for NVIDIA Isaac Sim simulation. Research and resources span Isaac Sim, Isaac Lab and Omniverse Isaac, including official material and community extensions. The collection offers references for simulation workflows and existing robotics projects.

- **[awesome-humanoid-robot-learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning)**

  A humanoid robot learning paper index. Papers are grouped by whole-body control, manipulation, teleoperation, locomotion, navigation, state estimation and sim-to-real transfer. The structure supports reading around individual humanoid capabilities.

- **[Awesome_Manipulation](https://github.com/curieuxjy/Awesome_Manipulation)**

  Robotic manipulation research resources. Books, tutorials and surveys sit alongside real-task benchmarks, hardware, papers and code. The repository connects background study with experimental platforms and implementations for manipulation.

- **[Awesome-Grasp-List](https://github.com/sjtuyinjie/Awesome-Grasp-List)**

  Open-source robotic grasping libraries and research resources. Dexterous-hand and gripper grasping are treated separately, with paper and open-source references. This helps readers locate grasping resources for a particular end-effector type.

- **[awesome-robot-social-navigation](https://github.com/Shuijing725/awesome-robot-social-navigation)**

  Robot social navigation research resources. Real and simulated datasets accompany model-based and learned navigation methods. The collection supports research on planning and interaction when robots move through human environments.

- **[Awesome_Quadrupedal_Robots](https://github.com/curieuxjy/Awesome_Quadrupedal_Robots)**

  Quadrupedal robot research and project resources. Introductory material and robot platforms are connected with papers, code, demonstrations and laboratory resources. The index combines research orientation with engineering references for quadrupeds.

- **[Hybrid Robotics · Publications](https://hybrid-robotics.berkeley.edu/publications/)**

  A publication index from the Hybrid Robotics laboratory. Work can be browsed by year, publication type and research category, including control theory, learning and control, legged robots and aerial robots. It provides routes to original papers and citation information.

- **[Legged-Robots](https://github.com/singhaman1750/Legged-Robots)**

  A legged robotics paper index. Mechanical design, actuators, control and co-design are linked with hands-on and hardware resources. It supports studying legged-robot mechanics and control together.

- **[bipedal-robot-learning-collection](https://github.com/zita-ch/bipedal-robot-learning-collection)**

  Papers on learning for bipedal robots. Papers are organized around balance, adaptation, advanced skills and transfer from human motion to humanoids. The collection supports capability-focused exploration of bipedal robot learning.

- **[awesome-embodied-vla-va-vln](https://github.com/jonyzhang2023/awesome-embodied-vla-va-vln)**

  Research on VLA, VLN and multimodal learning for embodied AI. Separate sections cover VLA, vision-action, vision-language navigation and world action models. The organization helps compare how vision, language and action are combined across embodied tasks.

- **[Awesome-Embodied-AI-Robot](https://github.com/GlimmerLab/Awesome-Embodied-AI-Robot)**

  Embodied AI and robot learning papers, code and tools. The repository acts as a broad entry point connecting embodied AI and robot learning with papers, code and tools. It supports initial topic exploration before moving into individual resources.

- **[wadeKeith/Awesome-Embodied-AI](https://github.com/wadeKeith/Awesome-Embodied-AI)**

  Embodied AI surveys, VLA, datasets, simulation and robot learning resources. Surveys and starting points connect perception, VLA, reinforcement learning, humanoid interaction, safety, simulation and datasets. It offers broad orientation before deeper study of a particular area.

- **[Awesome-Touch](https://github.com/linchangyi1/Awesome-Touch)**

  Resources on tactile sensing, data collection, manipulation and robot learning. Sensor categories include vision-based, visual-tactile and non-visual designs, with applications in data collection, dexterity, representation learning and localization. The list connects tactile hardware with sensing and control methods.

- **[VLN-Survey-with-Foundation-Models](https://github.com/zhangyuejoslin/VLN-Survey-with-Foundation-Models)**

  A survey index of foundation models for vision-language navigation. The survey connects world models, human communication and navigation agents, distinguishing zero-shot and fine-tuned approaches. It organizes foundation-model research around reasoning, planning and navigation behavior.

- **[Awesome-LLM-Robotics](https://github.com/GT-RIPL/Awesome-LLM-Robotics)**

  Papers and code on language and multimodal models for robotics and reinforcement learning. Papers are grouped by reasoning, planning, manipulation, instruction-based navigation and simulation, with tools and safety research. The collection follows large models into robot decision-making and interaction workflows.

- **[Awesome-VLA-Post-Training](https://github.com/AoqunJin/Awesome-VLA-Post-Training)**

  VLA model post-training methods. Post-training methods are grouped around environmental perception, embodiment and task comprehension, alongside benchmarks such as LIBERO and CALVIN. It helps identify targeted improvements to existing VLA models.

- **[awesome-bfm-papers](https://github.com/friedrichyuan/awesome-bfm-papers)**

  Behavioral foundation model papers, tutorials, slides and projects. Pretraining and adaptation sections cover forward-backward representations, goal-conditioned learning and hierarchical control. The collection connects general behavioral representations with adaptation to specific control tasks.

- **[Awesome-Robotics-Manipulation](https://github.com/BaiShuanghao/Awesome-Robotics-Manipulation)**

  Robotic manipulation papers, code and research resources. Method papers are supplemented with grasping data, single-arm and bimanual tasks, long-horizon tasks and simulated or real-world benchmarks. The collection links manipulation research with experimental platforms.

- **[Awesome-Training-Ecosystem-for-E2E-AD](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD)**

  Papers on training methods and ecosystems for end-to-end autonomous driving. The taxonomy addresses data and training strategies, including imitation learning, reinforcement learning, diffusion policies and world models. It supports a training-centered view of end-to-end driving systems.

- **[Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide)**

  Embodied AI technical guides and learning resources. Learning routes, terminology and hands-on manipulation workflows are linked with community projects. The guide supports a progression from concepts toward embodied-AI experiments.

- **[awesome-artificial-intelligence](https://github.com/owainlewis/awesome-artificial-intelligence)**

  AI courses, books, video lectures and papers. The collection extends from AI foundations to application development, agent frameworks, retrieval, evaluation and deployment. It provides broader background and engineering references alongside robotics-focused study.

- **[Awesome-LLM-3D](https://github.com/ActiveVisionLab/Awesome-LLM-3D)**

  Research resources on multimodal large language models in 3D environments. Research is grouped into 3D understanding, reasoning, generation, embodied agents and benchmarks. It connects multimodal models with 3D information and task-oriented applications.

- **[Embodied-AI-Paper-TopConf](https://github.com/Songwxuan/Embodied-AI-Paper-TopConf)**

  Embodied AI papers from major machine learning, vision and robotics conferences. Conference collections are further grouped into VLA, navigation, world models, planning, humanoids and dexterous manipulation. This supports venue-based discovery across several embodied-AI topics.

- **[Awesome-Affordance-Learning](https://github.com/hq-King/Awesome-Affordance-Learning)**

  Affordance learning research resources. The taxonomy distinguishes affordance perception, reasoning, action guidance and benchmarks. It connects understanding possible object interactions with manipulation goals and action selection.

- **[Awesome-RL-VLA](https://github.com/Denghaoyuan123/Awesome-RL-VLA)**

  A survey index of reinforcement learning for VLA in robotic manipulation. Papers are grouped into offline, online, combined and test-time reinforcement learning, with action-optimization resources. The taxonomy supports comparisons of RL training paradigms for manipulation-focused VLA policies.

- **[awesome-loco-manipulation](https://github.com/aCodeDog/awesome-loco-manipulation)**

  Research on coordinated robot locomotion and manipulation. The focus is the combination of locomotion and manipulation. It complements standalone locomotion and arm-manipulation lists when studying robots that must coordinate movement with object interaction.

- **[yueen-ma/Awesome-VLA](https://github.com/yueen-ma/Awesome-VLA)**

  Vision-language-action model research. Definitions, taxonomies, timelines, model components and development platforms provide several routes through the material. It offers a survey-oriented view of VLA development and architectural choices.

- **[Embodied_AI_Paper_List](https://github.com/HCPLab-SYSU/Embodied_AI_Paper_List)**

  Papers and resources accompanying an embodied AI survey. Books, surveys and simulators connect with embodied perception, interaction, navigation and tactile sensing. Readers can follow the survey structure to related papers and resources.

- **[RayYoh/Awesome-Robot-Learning](https://github.com/RayYoh/Awesome-Robot-Learning)**

  Robot learning resources, primarily for manipulation. Papers are supplemented with tactile resources, research groups, benchmarks across simulators and datasets. The repository supports assembling a broad research collection around robotic manipulation.

- **[Awesome-Memory-for-Robotics](https://github.com/Everloom-129/Awesome-Memory-for-Robotics)**

  A reading list on memory mechanisms for robotics. Memory types include contextual, episodic, semantic and long-term memory, linked with manipulation, navigation, locomotion and spatial memory. It supports task-specific exploration of robotic memory mechanisms.

- **[Evo-SOTA.io](https://github.com/MINT-SJTU/Evo-SOTA.io)**

  An index of VLA benchmark results and performance comparisons. The site presents benchmark results for VLA and dexterous manipulation, with instructions for running the website. Results serve as comparison leads that should be checked against original evaluation protocols.

- **[Awesome-AI-Memory](https://github.com/IAAR-Shanghai/Awesome-AI-Memory)**

  A knowledge base of LLM and agent memory research, frameworks, evaluation and applications. Concepts, papers, benchmarks, open systems and applications cover long-term memory, retrieval and system design. The collection connects memory research with engineering approaches.

- **[Awesome-Multimodal-Memory](https://github.com/patrick-tssn/Awesome-Multimodal-Memory)**

  A reading list on multimodal context, robot memory and external knowledge augmentation. Research is organized around audio and video context modeling, visual and robotic memory, and external knowledge augmentation. The taxonomy supports comparisons of how different modalities retain and use past information.

- **[Awesome-Memory-for-Agents](https://github.com/TsinghuaC3I/Awesome-Memory-for-Agents)**

  Papers on memory mechanisms for language agents. Applications include personalization, learning from experience and long-horizon tasks, with surveys, benchmarks and projects. The list focuses on how agents accumulate and reuse information across tasks.

- **[awesome-physical-ai](https://github.com/keon/awesome-physical-ai)**

  Physical AI papers and resources covering VLA, world models and robotics foundation models. The taxonomy connects vision-language foundations, VLA architectures, action representations and world models. It offers a view of Physical AI from perception representations through action generation.

- **[mpc-reinforcement-learning](https://github.com/FilippoAiraldi/mpc-reinforcement-learning)**

  The mpcrl library combining model predictive control and reinforcement learning. Installation instructions and examples show how to configure controllers, environments and learnable parameters. The library targets implementations that combine structured MPC control with reinforcement learning.

- **[Awesome-Quadruped-with-Manipulator](https://github.com/KolaKivy/Awesome-Quadruped-with-Manipulator)**

  Papers and open-source projects on quadrupedal robots equipped with manipulators. Papers are divided by whether they use whole-body control, with platform references and demonstrations. The collection focuses on coordination between quadrupedal locomotion and arm manipulation.

- **[AwesomeWorldModels](https://github.com/Li-Zn-H/AwesomeWorldModels)**

  A survey and resource index of world models for embodied AI. The taxonomy organizes papers by decision coupling and latent representation, including vectors, token sequences and spatial grids. It supports comparisons of environment representations used for action-oriented world models.

- **[Efficient-VLAs-Survey](https://github.com/YuZhaoshu/Efficient-VLAs-Survey)**

  A survey and paper index of efficient vision-language-action models. Sections distinguish efficient architectures, compression, pretraining, post-training and data collection. The survey supports exploration of efficiency improvements across both model design and training.

- **[VLA-Survey-Anatomy](https://github.com/SuyuZ1/VLA-Survey-Anatomy)**

  VLA model surveys and research resources. The survey addresses multimodal alignment, physical modeling, instruction following, real-time execution, generalization and benchmarks. It organizes VLA research around components and open challenges.

- **[Awesome-VLM-based-VLA-for-Robotic-Manipulation](https://github.com/iLearn-Lab/Awesome-VLM-based-VLA-for-Robotic-Manipulation)**

  VLA methods based on large vision-language models for robotic manipulation. Models are classified as monolithic or hierarchical, with single-system, dual-system and planner/policy variants. Additional sections connect reinforcement learning, human video and world-model approaches with manipulation architectures.

- **[awesome-efficient-vla](https://github.com/guanweifan/awesome-efficient-vla)**

  Research roadmaps and papers on efficient VLA models. The roadmap groups efficiency questions by architecture, perception features, action generation, training and inference. It supports targeted searches based on where a VLA system spends computation.

- **[Awesome-Embodied-Agents](https://github.com/NIneeeeeem/Awesome-Embodied-Agents)**

  Embodied agent research resources. Simulators, benchmarks, models and agent implementations are organized separately. The collection supports assembling the platforms and methods needed for embodied-agent experiments.

- **[Awesome-Astra-Embodied-AI](https://github.com/zjwzcx/Awesome-Astra-Embodied-AI)**

  Astra workflows, examples and demonstrations for embodied AI and robotics. The repository presents demonstrations involving simulated manipulation, humanoid control, navigation trajectories and dexterous hands. It is a source of author-documented workflows whose experimental conditions should be read with each example.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[haoranD/Awesome-Embodied-AI](https://github.com/haoranD/Awesome-Embodied-AI)**

  Embodied AI papers and research and industry resources. Surveys, navigation, robotics and LLM-driven research are collected alongside workshops and learning material. The repository offers both research and industry-oriented entry points into embodied AI.

- **[awesome-legged-locomotion-learning](https://github.com/gaiyi7788/awesome-legged-locomotion-learning)**

  Resources on learning locomotion for legged robots. Robot models, code, surveys and technical blogs cover bipedal, humanoid and quadrupedal platforms. The collection connects learned locomotion research with platform and implementation resources.

- **[awesome-wheeled-legged](https://github.com/XinLang2019/awesome-wheeled-legged)**

  Open-source code, literature and product resources for wheeled-legged robots. Open-source projects, research papers, overview material and hardware information are collected together. The list supports comparisons of wheeled-legged designs and searches for reference platforms.

- **[awesome-rl-for-legged-locomotion](https://github.com/apexrl/awesome-rl-for-legged-locomotion)**

  Resources on reinforcement learning and sim-to-real transfer for legged robots. Topics include quadrupedal locomotion and whole-body control as well as humanoid movement and manipulation. Surveys and representative research connect learning in simulation with robotic control.

- **[Reinforcement-Learning-in-Robotics](https://github.com/Skylark0924/Reinforcement-Learning-in-Robotics)**

  Robotics reinforcement learning algorithms, tutorials and study notes. The learning-oriented structure covers RL foundations, model-based methods, imitation, meta-learning and multi-agent approaches. Simulators and tools provide links from study notes to practical exploration.

- **[LukeLIN-web/Awesome-VLA](https://github.com/LukeLIN-web/Awesome-VLA)**

  VLA models, benchmarks, datasets and reproduction resources for robotic manipulation. Model references are supplemented with reproduction observations, evaluation environments and datasets, including tested and planned benchmarks. The repository is useful when moving from VLA reading into experiments.

- **[Awesome-Embodied-AI-Job](https://github.com/StarCycle/Awesome-Embodied-AI-Job)**

  Embodied AI and robotics opportunities, including PhD, research assistant and internship positions. Listings are organized into long-term and rolling recruitment opportunities. Eligibility and current availability should be checked against the original employer or research-group posting.

- **[Awesome-VLA-Robotics](https://github.com/Jiaaqiliu/Awesome-VLA-Robotics)**

  Robotics VLA papers, models, datasets and related resources. Application areas include manipulation, navigation, interaction, planning and humanoids, with architectural and action-representation taxonomies. The list supports both task-driven and method-driven searches for VLA research.

- **[Awesome-VLA-RL](https://github.com/OpenHelix-Team/Awesome-VLA-RL)**

  A taxonomy and paper collection of VLA with reinforcement learning. Papers are grouped into offline, online, world-model-based, test-time and alignment approaches. The taxonomy supports comparisons of data, interaction and optimization requirements in VLA reinforcement learning.

- **[Awesome-Robotics-Foundation-Models](https://github.com/robotics-survey/Awesome-Robotics-Foundation-Models)**

  Robotics foundation model research resources. Topics connect language-conditioned imitation and reinforcement learning with planning, code generation and open-vocabulary perception. The list maps foundation-model applications across robot policies, planning and sensing.

- **[awesome-generalist-agents](https://github.com/cheryyunl/awesome-generalist-agents)**

  Papers on generalist agents. The scope spans physical robots and virtual environments such as the web, with datasets and benchmarks. It supports comparisons of general-purpose policies, multimodal world models and agent research across settings.

- **[RoboScholar](https://github.com/TianxingChen/RoboScholar)**

  A comprehensive paper index of embodied AI and robotics research. The broad paper index connects diffusion policies, planning, reinforcement learning, generative models and pose tracking. It supports wider reading and discovery across embodied-AI topics.

- **[Awesome-Occupancy-Networks](https://github.com/zhangzhang2024/Awesome-Occupancy-Networks)**

  Research on occupancy networks for embodied AI. Papers and benchmark references focus on occupancy networks for embodied scene understanding. The list provides entry points into model choices and experimental settings for spatial occupancy representations.

- **[Awesome-VLA-Learning-Guide](https://github.com/Jiaaqiliu/Awesome-VLA-Learning-Guide)**

  A beginner's VLA learning guide and resource index. The guide starts with concepts and mathematical and programming prerequisites before introducing models, tutorials and code examples. It provides a learning sequence for readers new to VLA models.

- **[Awesome-VLA-Papers](https://github.com/Psi-Robot/Awesome-VLA-Papers)**

  A VLA survey paper index organized around action tokenization. Papers are organized around action representations such as language, code, affordances and trajectories. This gives a focused way to compare how different VLA architectures express actions.

- **[Awesome-Robotics-3D](https://github.com/zubair-irshad/Awesome-Robotics-3D)**

  Papers and code on 3D vision for robotics in the era of large models. Sections connect policy learning, pretraining, multimodal models and 3D representations with simulation, datasets and benchmarks. The list focuses on how 3D perception can support robot learning.

- **[awesome-scene-understanding](https://github.com/bertjiazheng/awesome-scene-understanding)**

  Scene understanding research papers. Topics include real and synthetic datasets, holistic scene understanding, room layouts and floorplans. It provides background for studying spatial structure and comparing later scene-representation work. **Archived**

- **[embodied-ai-start](https://github.com/jiangranlv/embodied-ai-start)**

  An introductory guide to embodied AI. The guide starts with concepts and prerequisites before introducing vision, reinforcement learning, simulators and robot platforms. It provides an entry route for readers without a robotics background.

- **[Awesome-Video-Robotic-Papers](https://github.com/H-Freax/Awesome-Video-Robotic-Papers)**

  Papers on video technology applications in robotics. Sections connect video-related robotics work with robot arms, mobile platforms and datasets. It supports research into using video information for robotic learning and task execution.

- **[Awesome-VLA-UAVs](https://github.com/TheBrainLab/Awesome-VLA-UAVs)**

  VLA and VLN papers, models and datasets for UAVs. The collection focuses on VLA and VLN for UAVs, with papers arranged by year and a section on dual-system approaches. It supports comparisons between ground-robot methods and aerial-platform tasks.

- **[KwanWaiPang/Awesome-VLA](https://github.com/KwanWaiPang/Awesome-VLA)**

  A survey index of vision-language-action model papers. The paper survey includes additional sections on efficient VLA, surveys and related resources. It provides a starting list before deeper reading on efficiency or specific action tasks.

- **[awesome-embodied-vision](https://github.com/ChanganVR/awesome-embodied-vision)**

  Embodied vision research topics and reading lists. Topics include point-goal, audio-visual, object-goal, image-goal and language navigation, alongside active tracking and exploration. The task-oriented structure supports comparisons of sensing and action requirements.

- **[awesome-dual-system-vla](https://github.com/OpenHelix-robot/awesome-dual-system-vla)**

  Dual-system VLA papers, code and related resources. The list distinguishes dual-system models from other architectures across manipulation and humanoid tasks, with CALVIN and LIBERO results. It supports comparisons of system organization and task performance.

- **[Orlando-CS/Awesome-VLA](https://github.com/Orlando-CS/Awesome-VLA)**

  An index of advances in vision-language-action models. Models and papers are connected with datasets covering scene generation, perception, language interaction and end-to-end decisions. The collection links model exploration with experimental environments.

- **[awesome-embodied-ai](https://github.com/lyuai/awesome-embodied-ai)**

  Embodied AI resources. Resources are grouped around scene understanding, data collection and action output, including point clouds, multimodal grounding and generative imitation. The structure provides a pipeline-oriented view of embodied AI.

- **[awesome-robot-learning-envs](https://github.com/jonzamora/awesome-robot-learning-envs)**

  An index of robot learning environments and simulation platforms. The environment index links to robot-learning platforms and their task and usage documentation. It supports initial simulator selection before checking capabilities in each original project.

- **[JadeCong/Awesome-Robot-Learning](https://github.com/JadeCong/Awesome-Robot-Learning)**

  Awesome lists and resources on robot learning. Sections separate physics engines, robot simulators, learning frameworks and evaluation environments. The organization helps distinguish simulation infrastructure from training and benchmarking components.

- **[awesome-embodied-ai-ros](https://github.com/ros-wg-embodied-ai/awesome-embodied-ai-ros)**

  Embodied AI repositories and papers in the ROS ecosystem. Repositories are organized into frameworks, tools, model integrations, training/inference and projects, with VLA and world-model references. The list focuses on connecting embodied models with ROS-based systems.

- **[Awesome-Human-Data-For-Manipulation](https://github.com/priest-yang/Awesome-Human-Data-For-Manipulation)**

  Research resources on human data for robotic manipulation. Papers and datasets are organized around retargeting, direct learning from human embodiment, data editing and world models. It supports research on turning human videos or motion records into manipulation-learning signals.

- **[awesome-representation-for-robotics](https://github.com/dtc111111/awesome-representation-for-robotics)**

  Research on 3D representations for robotics, including NeRF and 3DGS. It compares point clouds, voxels, SDFs, meshes, scene graphs and neural fields in relation to robotic perception and tasks. The resources support representation choices that account for downstream requirements.

- **[awesome-humanoid-learning](https://github.com/jonyzhang2023/awesome-humanoid-learning)**

  Humanoid robotics research and learning resources. Bipedal and humanoid platforms are linked with papers organized by year. The collection supports platform-oriented exploration alongside more narrowly focused task reading lists.

- **[Locomotion-Paper-List](https://github.com/wjl2244/Locomotion-Paper-List)**

  Papers and code on robot locomotion and whole-body control. Resources are grouped into bipedal, quadrupedal and open-source motion-generation work, with code references. The list supports comparisons of locomotion and whole-body control across robot morphologies.


</details>

[↑ Back to navigation](#navigation)

<a id="foundation-model"></a>

## 05 · Foundation Model

> **Foundation models & multimodal learning**
>
> Vision-language and diffusion models, LLMs, inference optimization and agent research.

<code>LLM&nbsp;/&nbsp;VLM</code> · <code>Diffusion</code> · <code>Agents</code> · <code>Inference</code>

<sub>In this category: <a href="#world-model">World Model</a></sub>

- **[Awesome-Healthcare-Foundation-Models](https://github.com/Jianing-Qiu/Awesome-Healthcare-Foundation-Models)**

  Research resources on foundation models for healthcare. Resources are divided into language, vision, audio and multimodal models, distinguishing healthcare-specific and general-domain work. The list offers a research overview across modalities in healthcare.

- **[Awesome-Video-Diffusion-Models](https://github.com/ChenHsing/Awesome-Video-Diffusion-Models)**

  Surveys and research on video diffusion models. Video generation is organized by text, pose, motion, sound and other conditions, alongside datasets, metrics and toolboxes. The collection supports condition-specific exploration of video diffusion methods.

- **[Awesome-Foundation-Models](https://github.com/uncbiag/Awesome-Foundation-Models)**

  Foundation model resources for vision and language. Papers can be explored chronologically or by topic, including vision-language pretraining, multimodal models, attention and benchmarks. The two views support both focused reading and historical overview.

- **[awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources)**

  Resources on LLMs, multimodal generation, agents, training and inference. Resources are organized around data, fine-tuning, agentic RL, inference, evaluation and RAG. The structure supports searches driven by a current learning or development task.

- **[awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)**

  Projects for AI agents, Agent Skills, RAG and LLM applications. Examples are grouped into starter agents, multi-agent teams, voice, browser tools, memory and RAG applications. They offer implementation references for exploring application structure and prototyping ideas.

- **[Awesome-LLM-Inference](https://github.com/xlite-dev/Awesome-LLM-Inference)**

  Papers and code on LLM and VLM inference optimization. Topics include parallelism, prefill/decode separation, quantization, attention optimization and KV caches. The taxonomy supports searches around memory use, throughput and latency in inference systems.

- **[Awesome-Multimodal-Large-Language-Models](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models)**

  An index of advances in multimodal large language models. Papers are grouped by instruction tuning, hallucination, in-context learning, reasoning, evaluation and alignment, with related datasets. The collection connects training methods with multimodal capability assessment.

- **[VLM_survey](https://github.com/jingyi0000/VLM_survey)**

  Research on vision-language models for visual tasks. The survey links pretraining, transfer, synthetic data and distillation with classification, retrieval, detection and segmentation. It focuses on applying vision-language representations to visual tasks.

- **[Awesome-Latent-Space](https://github.com/xlyu0106/Awesome-Latent-Space)**

  A latent space research paper index. Methods are grouped by language, vision-language and vision-language-action models. The collection supports cross-model exploration of latent representations and their connections to reasoning or action.

- **[Awesome-AgenticLLM-RL-Papers](https://github.com/HHHHHejia/Awesome-AgenticLLM-RL-Papers)**

  Papers on reinforcement learning for LLM agents. Tasks include search, coding, mathematics, interfaces, vision, embodiment and multi-agent systems, with environments and frameworks. The taxonomy links agentic RL methods with experimental support.

- **[Awesome-LVLM-Hallucination](https://github.com/NishilBalar/Awesome-LVLM-Hallucination)**

  Research and resources on hallucinations in large vision-language models. Resources are organized into evaluation benchmarks, detection, mitigation and surveys. The structure separates measuring hallucinations from identifying and reducing them.

- **[ros2_unbag](https://github.com/ika-rwth-aachen/ros2_unbag)**

  A ROS 2 bag export tool with extensible message-type export support. GUI and command-line workflows are supported, with pluggable export routines for message types. The tool connects recorded ROS 2 data with offline analysis and processing workflows.

- **[Awesome-LLM-Ensemble](https://github.com/junchenzhi/Awesome-LLM-Ensemble)**

  Surveys and papers on large language model ensembles. The taxonomy separates ensembling before, during and after inference, including token-, span- and process-level combinations and cascades. It supports comparisons of where and how multiple models are combined.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[CVinW_Readings](https://github.com/Computer-Vision-in-the-Wild/CVinW_Readings)**

  A reading list on computer vision in open, real-world environments. The reading list focuses on task transfer with pretrained models across classification, detection, segmentation and 3D tasks. It provides context for studying visual generalization beyond controlled datasets.

- **[awesome-large-multimodal-agents](https://github.com/jun0wanan/awesome-large-multimodal-agents)**

  Research resources on large multimodal agents. Agents are grouped by type and application, including visual reasoning, audio editing, robotics, interfaces and driving. The organization supports comparisons across multimodal agent settings.

- **[Awesome-CV-Foundational-Models](https://github.com/awaisrauf/Awesome-CV-Foundational-Models)**

  Computer vision foundation model research resources. Surveys and papers organized by year provide an entry point into visual foundation models. The collection supports background reading on pretraining and general-purpose visual representations.

- **[Awesome-Diffusion-Model-Based-Image-Editing-Methods](https://github.com/SiatMMLab/Awesome-Diffusion-Model-Based-Image-Editing-Methods)**

  A survey and method index of diffusion-based image editing. The taxonomy separates training-based and test-time adaptation settings, including instruction-, reference- and attribute-guided editing. It supports comparisons of conditioning and adaptation requirements.

- **[Awesome-Diffusion-Models](https://github.com/diff-usion/Awesome-Diffusion-Models)**

  Diffusion model papers and related resources. Introductory articles, lectures and notebooks lead into generation, segmentation, image translation and inverse problems. The repository links diffusion-model foundations with applied visual research.

- **[PatrickHua/Awesome-World-Models](https://github.com/PatrickHua/Awesome-World-Models)**

  World model research papers. Separate lists cover world models, video models and action models. The structure supports reading across environment prediction, visual generation and action modeling.

- **[Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM)**

  Large language model research and resources. Coverage spans landmark papers, open models, data, evaluation, training frameworks, inference, applications and courses. It connects conceptual study with model exploration and implementation resources.

- **[Awesome-LLM-Survey](https://github.com/AiHubCN/Awesome-LLM-Survey)**

  Large language model survey papers. Surveys are grouped by training, instruction tuning, alignment, prompting, retrieval augmentation and model challenges. The collection helps locate broad introductions before diving into individual papers.

- **[llm-course](https://github.com/mlabonne/llm-course)**

  LLM courses, learning roadmaps and Colab practice notebooks. Foundations in mathematics, Python, neural networks and NLP lead into pretraining, fine-tuning, quantization and alignment. Roadmaps and notebooks support a progression from theory to practice.

- **[awesome-VLLMs](https://github.com/JackYFL/awesome-VLLMs)**

  Papers on vision large language model applications. Applications are organized around image/video-to-text and vision-to-action settings. The structure supports exploration by output type and task context.

- **[awesome-vision-language-pretraining](https://github.com/fawazsammani/awesome-vision-language-pretraining)**

  Vision-language pretraining papers. The list connects CLIP-related work, image captioning, segmentation and large-scale datasets with libraries and evaluation resources. It provides routes from pretraining research to downstream applications.


</details>

<a id="world-model"></a>

### 05.1 · World Model

> **World modeling**
>
> From video generation to embodied interaction, autonomous driving and 3D/4D world representations.

<code>Video&nbsp;Generation</code> · <code>Embodied&nbsp;Worlds</code> · <code>3D&nbsp;/&nbsp;4D</code>

- **[knightnemo/Awesome-World-Models](https://github.com/knightnemo/Awesome-World-Models)**

  World modeling research and resources. Definitions, tutorials and surveys lead into applications such as game simulation, autonomous driving and embodied AI. The collection provides conceptual orientation and task-specific research entry points.

- **[leofan90/Awesome-World-Models](https://github.com/leofan90/Awesome-World-Models)**

  Papers and code on world models for video generation, embodied AI and autonomous driving. Foundational papers are accompanied by reports, datasets, evaluation resources and world models for VLA and visual understanding. It supports comparisons of their roles in generation, perception and action.

- **[Awesome-From-Video-Generation-to-World-Model](https://github.com/ziqihuangg/Awesome-From-Video-Generation-to-World-Model)**

  Research on the transition from video generation to world models. The taxonomy follows the progression from video generation toward world simulation, including different generative architectures and conditioned models. It connects generated video with research on interactive environments.

- **[awesome-3d-4d-world-models](https://github.com/worldbench/awesome-3d-4d-world-models)**

  Resources accompanying a survey of 3D and 4D world modeling. Starting from native 3D representations, the survey connects video and occupancy generation with neural simulation, reconstruction, datasets and benchmarks. It focuses on joint modeling of spatial structure and temporal change.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[awesome-world-model-evolution](https://github.com/OpenRaiser/awesome-world-model-evolution)**

  Surveys and research on the evolution from specialized models to unified world models. The collection follows modality, spatial and temporal consistency as organizing themes. It offers a consistency-centered view of the transition from specialized models toward unified world modeling.


</details>

[↑ Back to navigation](#navigation)

<a id="arxiv"></a>

## 06 · arXiv

> **Daily papers & research feeds**
>
> Find topic-specific paper feeds for ongoing discovery and reading.

<code>Paper&nbsp;Feeds</code> · <code>Topic&nbsp;Tracking</code> · <code>Research&nbsp;Discovery</code>

- **[yyyanbj/arxiv-daily](https://github.com/yyyanbj/arxiv-daily)**

  An index that uses GitHub Actions to track arXiv papers in selected research areas. Topic and keyword configuration drives paper tracking, with access to historical records. The repository supports focused paper discovery and provides a reference for automated collection workflows.

- **[paper-daily](https://github.com/Lionelsy/paper-daily)**

  A daily paper and reading index. The daily-paper format provides a consolidated entry point for routine literature browsing. It supports discovering titles to assess further in the original papers.

- **[cv-arxiv-daily](https://github.com/Vincentqyw/cv-arxiv-daily)**

  An automatically updated daily index of computer vision papers on arXiv. Topics include SLAM, SfM, visual localization, keypoints, image matching and NeRF. The organization supports ongoing discovery around 3D vision and localization research.

- **[weiningwei/arxiv-daily](https://github.com/weiningwei/arxiv-daily)**

  A daily arXiv paper tracking index. Automatically collected papers are organized through topic configuration, with historical records available. The setup supports separating keyword-driven discovery from later in-depth reading.

- **[Embodied-AI-Daily](https://github.com/luohongk/Embodied-AI-Daily)**

  Automated tracking of arXiv papers on VLN, VLA, world models, SLAM, 3DGS and related topics. Additional topics include continual learning, feed-forward reconstruction, 3D foundation models and visual-inertial SLAM. The feed supports discovery at the intersection of embodied AI and spatial perception.

- **[awesome-daily-AI-arxiv](https://github.com/Tavish9/awesome-daily-AI-arxiv)**

  Daily papers and navigation for AI, NLP, computer vision and robotics. Archives are grouped into AI, language, vision, machine learning, multi-agent systems and robotics, with highlighted entries. The structure supports broad browsing before topic-specific reading.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[EmbodiedAI-Robotics-arXiv-Daily-Reporter](https://github.com/KJaebye/EmbodiedAI-Robotics-arXiv-Daily-Reporter)**

  A daily arXiv paper index for embodied AI and robotics. Entries are grouped into vision, embodied AI, language models, multimodal research and robotics. The repository offers cross-topic paper discovery, with actual update availability reflected in its own records.

- **[arrive-daily](https://github.com/min-zou/arrive-daily)**

  A daily arXiv paper tracking index. The repository provides an additional source of arXiv paper leads. It can complement topic surveys and method-specific reading lists when discovering original work.


</details>

[↑ Back to navigation](#navigation)

<a id="paper"></a>

## 07 · Paper

> **Reading lists, conferences & journals**
>
> Topic reading lists, robotics publication resources and conference paper collections.

<code>Reading&nbsp;Lists</code> · <code>Conferences</code> · <code>Journals</code>

- **[Active-SLAM-Paper-List](https://github.com/DoongLi/Active-SLAM-Paper-List)**

  Papers, code and research resources on active SLAM and robot exploration. The taxonomy covers coverage planning, object navigation and autonomous mapping, including single-robot, multi-robot and learned exploration. It focuses on actively choosing observations and motion for mapping and localization.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[awesome-robotics-conference](https://github.com/sjtuyinjie/awesome-robotics-conference)**

  An index of robotics conferences and journals. Conferences, journals and Chinese-language venues are organized with the maintainer's categorization. The index helps identify robotics publication venues, while submission details belong to each venue's own site.

- **[Awesome-Robotics-Academic-List](https://github.com/teddyluo/Awesome-Robotics-Academic-List)**

  Major robotics journals, conferences and rating references. Conference and journal lists use tiers assembled by the maintainer. They provide orientation to publication venues, with the tiering treated as the curator's assessment.

- **[CVPR-2025-Papers](https://github.com/52CV/CVPR-2025-Papers)**

  CVPR 2025 papers and related resources. Papers are grouped by topic, with award-paper references and links to other yearly collections. It supports topic-focused review of CVPR 2025 and further reading of individual work.


</details>

[↑ Back to navigation](#navigation)

<a id="calibration"></a>

## 08 · Calibration

> **Sensor calibration**
>
> LiDAR–IMU calibration methods. Camera–LiDAR calibration resources also appear in [SLAM](#slam).

<code>LiDAR</code> · <code>IMU</code> · <code>Extrinsic&nbsp;Calibration</code>

<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[Awesome-LiDAR-IMU-calibration](https://github.com/Taeyoung96/Awesome-LiDAR-IMU-calibration)**

  An index of LiDAR-IMU calibration methods. Papers and calibration toolboxes are collected together, connecting method reading with practical tools. The index is relevant when preparing calibration for LiDAR-inertial systems.


</details>

[↑ Back to navigation](#navigation)

<a id="miscellaneous"></a>

## 09 · Miscellaneous

> **Tools & cross-domain resources**
>
> Robotics libraries, 3D generation, UAVs, remote sensing and related spatial intelligence topics.

<code>Developer&nbsp;Tools</code> · <code>3D&nbsp;Generation</code> · <code>UAV</code> · <code>Remote&nbsp;Sensing</code>

- **[awesome-weakly-supervised-object-localization](https://github.com/gyguo/awesome-weakly-supervised-object-localization)**

  Papers and performance comparisons on weakly supervised object localization. Papers are organized by year, with results on datasets such as CUB-200-2011. The collection supports method comparison alongside checks of evaluation settings.

- **[Awesome-Text-to-3D](https://github.com/yyeboah/Awesome-Text-to-3D)**

  Research on text-to-3D and diffusion-based 3D generation. Papers, datasets, frameworks and video tutorials cover text- and diffusion-driven 3D generation. The repository connects method research with existing implementation resources.

- **[awesome-robotics-libraries](https://github.com/jslee02/awesome-robotics-libraries)**

  Robotics libraries, software and development resources. Libraries are grouped by dynamics, inverse kinematics, planning and control, optimization, modeling, SLAM and vision. The taxonomy supports finding reusable components for robotics software.

- **[Awesome-4D-Spatial-Intelligence](https://github.com/yukangcao/Awesome-4D-Spatial-Intelligence)**

  Papers and resources on reconstructing 4D spatial intelligence from video. The structure progresses from depth, camera pose and 3D tracking to scene components and 4D dynamic modeling. It provides a layered reading path from geometric cues to dynamic spatial understanding.


<details>
<summary><strong>Not updated in over six months</strong></summary>

- **[awesome-taichi](https://github.com/taichi-dev/awesome-taichi)**

  Taichi applications, courses, demonstrations and feature resources. Applications span image processing, mathematics, machine learning, optics, rendering, robotics and simulation, with courses. The list provides examples and learning resources for computation-heavy tasks.

- **[LiDAR-UAV-Autonomy](https://github.com/hku-mars/LiDAR-UAV-Autonomy)**

  Perception, control and open-source projects for LiDAR-based autonomous UAVs. Resources are grouped into perception, planning, control, hardware and autopilots. The collection connects LiDAR sensing with the platform and control components of autonomous UAV systems.

- **[Awesome_Think_With_Images](https://github.com/zhaochen0110/Awesome_Think_With_Images)**

  A survey index of image-based reasoning, planning and generation with large vision-language models. Papers are organized around tool-driven visual exploration, programmatic image manipulation and intrinsic visual imagination. The taxonomy studies images as part of reasoning rather than only as input.

- **[awesome-ros-mobile-robot](https://github.com/shannon112/awesome-ros-mobile-robot)**

  ROS-based mobile robot learning resources for SLAM, navigation and manipulation. ROS, platforms and sensors lead into calibration, odometry, SLAM, localization, mapping, navigation and manipulation. The structure supports module-by-module study of mobile-robot systems.

- **[ESAM](https://github.com/xuxw98/ESAM)**

  Official EmbodiedSAM research code for online, real-time 3D segmentation. Method descriptions, setup instructions, results and real-world or indoor demonstrations accompany the code. It provides an implementation-oriented entry point into online 3D segmentation.

- **[awesome-satellite-imagery-datasets](https://github.com/chrieke/awesome-satellite-imagery-datasets)**

  An index of annotated satellite imagery training datasets. Datasets are organized into instance segmentation, detection, semantic segmentation, scene classification and multi-task settings. The index supports task-based selection before checking each dataset's conditions. **Archived**


</details>

[↑ Back to navigation](#navigation)

## Contributing

Suggestions, description corrections and broken-link reports are welcome. Open an [issue](https://github.com/MichaelSun1001/Awesome_Spatial-AI_Index/issues) or contribute a [pull request](https://github.com/MichaelSun1001/Awesome_Spatial-AI_Index/pulls).

Please include the **repository URL, category and a one-sentence description**. Collections with a clear focus on papers, projects, datasets or tools are preferred. See the [maintenance guidelines](MAINTENANCE.md) for inclusion and update rules.

<sub>Collection snapshot: 237 distinct resources across 9 top-level categories. Activity checked: 2026-10-04 · [Status data](data/repository-status.json). Cross-category entries are retained, so the entry count can exceed the number of distinct resources.</sub>

[↑ Back to navigation](#navigation)
