---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-07T10:50:41Z
window_end_utc: 2026-12-08T12:40:43Z
generated_at_utc: 2026-12-08T12:40:43Z
item_count: 72
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-08

**统计窗口：** 2026-12-07T10:50:41Z — 2026-12-08T12:40:43Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **72** 项去重后的有效线索：真正新增论文 **8** 项、实质论文修订 **2** 项、代码/版本/项目更新 **62** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy](https://arxiv.org/abs/2612.11546v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting](https://arxiv.org/abs/2612.10824v1) | 真正新增 | arXiv | R1/E0 | P0 |

## 分类详述

### [VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T12:26:16Z
- **更新判定：** 真正新增
- **核心内容：** Feed-forward Gaussian Splatting has significantly enhanced reconstruction efficiency by predicting Gaussian primitives in a single pass.However, deploying these models in unbounded, urban-scale environments exposes a critical depth-resolution dilemma: uniform spatial voxelization either causes severe sampling aliasing in distant views or incurs prohibitive memory overhead and rendering bottlenecks due to an overwhelming number of redundant primitives. To break this bottleneck, we present VoLoDSplat, the first voxel-based feed-forward framework that natively generates a hierarchical Level-of-Detail (LoD) representation without per-scene optimization. Our core insight is an information-theoretic densification strategy: rather than indiscriminately processing the entire volume, the network dynamically gates spatial densification by evaluating localized feature variance, allocating computational resources strictly to regions with intricate geometric structures. Coupled with a localized cr…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.10951v1

### [Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy](https://arxiv.org/abs/2612.11546v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T17:33:26Z
- **更新判定：** 真正新增
- **核心内容：** Dynamic three-dimensional (3D) reconstruction from colonoscopy video can support mucosal coverage assessment, retrospective review, and navigation. This is difficult because the wall deforms and folds within a narrow lumen. Existing dynamic 3D Gaussian Splatting methods predict deformation per Gaussian and regularize it over Euclidean neighborhoods, which is costly and couples opposite walls. We present ColonGraph, a dynamic Gaussian Splatting method that shares tissue motion along the colon surface through a sparse deformation graph. It links Gaussians by surface orientation and shared node support and lifts these links to a geodesic control-node graph. A shared network predicts motion at these nodes, message passing coordinates them, and learned blending transfers it to the Gaussians. Adaptive local nodes and bounded residuals recover fine deformation, and a time-conditioned appearance branch absorbs moving-light color changes. On DynamicColon, C3VDv2, and EndoMapper, ColonGraph ach…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.11546v1

### [RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T15:07:05Z
- **更新判定：** 真正新增
- **核心内容：** RGB SLAM aims to jointly estimate scene geometry and camera poses from an RGB image sequence. The problem becomes even more challenging with a growing demand for novel view synthesis in VR and AR. Recent methods map scenes and estimate camera poses with 3D Gaussian functions by minimizing rendering errors through 3D Gaussian Splatting (3DGS). However, the performance in image rendering and camera pose estimation is still limited due to issues including the lack of depth information, inadequate Gaussians under limited memory, and poor robustness in indoor or outdoor environments. To resolve these issues, we propose an RGB SLAM method. Our key idea is to employ a pretrained flow prior to estimate depth maps and camera poses during tracking, and learn per-pixel planar Gaussian functions for high-fidelity rendering in mapping. We leverage depth maps estimated with the flow prior to bridge tracking and mapping, which are highly parallelized for better efficiency. We report numerical and vi…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.11255v1

### [GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T13:47:51Z
- **更新判定：** 真正新增
- **核心内容：** Accurate and efficient video representations with fine-grained details and high perceptual quality is essential for recent emerging video applications, such as large foundation model-based video understanding and generation. However, conventional video coding techniques rely on carefully designed handcrafted descriptors, while implicit neural representations for videos suffer from blurring, artifacts, slow rendering, and prohibitive training costs. To address these issues, we propose the XYT 3D Gaussian video field (GVF), a pioneering paradigm of generic video representation using continuous XYT 3D Gaussian fields. We formulate not only a temporally sliced rasterization process with improved tile-based intersection algorithm, but also a slab-based rasterization process in a fully 3D intersection and rendering manner for video synthesis with XYT 3D Gaussians. The forward propagation and backward gradients of both rasterization processes are analytically derived and efficiently implemen…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.11094v1

### [PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting](https://arxiv.org/abs/2612.10824v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T10:53:18Z
- **更新判定：** 真正新增
- **核心内容：** Generalizable 3D Gaussian splatting (3DGS) methods have demonstrated remarkable performance in novel view synthesis, achieving fast rendering speed and high image quality without requiring per-scene optimization. However, their performance degrades significantly when applied to scenes containing large textureless regions, due to ambiguities arising from similar color distributions. To address this limitation, we propose PMVSplat, a pyramidal multi-view stereo (MVS)-based generalizable 3D Gaussian splatting framework that synthesizes novel views in a coarse-to-fine manner. Specifically, multi-scale cost volumes are constructed to formulate multi-resolution 3DGS representations, which are used to render novel views at different scales. To effectively transfer prior knowledge from coarse to fine scales, an online knowledge distillation strategy is introduced to constrain the feature distribution at finer scales to be consistent with that at coarser scales. Furthermore, to enable scale-in…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.10824v1

### [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T17:05:02Z
- **更新判定：** 真正新增
- **核心内容：** Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation. To address these challenges, we propose Humanoid World, a comprehensive sim-to-real benchmark for whole-body loco-manipulation and dexterous manipulation. Specifically, we reconstruct 50 scenes from real-world homes, hotels, restaurants, and offices with LiDAR and 3D Gaussian Splatting, and a coding agent builds 1K physically validated assets spanning rigid, articulated, deformable, granular, and liquid interactions. A coding agent also generates demonstrations in these scenes, physically verifying each stage a…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.11498v1

### [OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T12:22:43Z
- **更新判定：** 真正新增
- **核心内容：** Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning. This paper proposes OneExo, a real-to-sim-to-real framework that enables scalable humanoid whole-body trajectory synthesis and body-anchored exocentric representation learning through a shared digital twin, using only a single real-world manipulation-only demonstration per task. By integrating 3D Gaussian Splatting with physics simulation, OneExo allows Coarse-Fine Loco-Manipulation Synthesis to efficiently generate global locomotion trajectories while densely augmenting object-centric interactions, with closed-loop whole-body tracking and visual constraints preserving execution fidelity and task observabili…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.10940v1

### [DMVA-GS: Depth-guided Generalizable 3D Gaussian Splatting with Multi-scale Voxel Attention Fusion](https://arxiv.org/abs/2612.10864v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T11:26:21Z
- **更新判定：** 真正新增
- **核心内容：** Existing generalizable 3D Gaussian Splatting (3DGS) methods still face several critical challenges: 1) Inaccurate depth estimation often leads to geometric reconstruction errors. 2) The lack of explicit cross-view consistency introduces ambiguities during feature aggregation. 3) The number of Gaussians increases with the number of input views, resulting in overfitting and further limiting generalization performance. To address these limitations, we propose DMVA-GS, a novel multi-scale 3DGS feed-forward inference network. We first enhance the model's robustness in depth prediction by introducing external supervision and by designing a coarse-to-fine prediction network and an improved cost volume. Then, we incorporate geometric consistency constraints via reprojection to strengthen the geometric awareness of our network. In addition, we propose a voxelized representation and a novel voxel attention mechanism that aggregates Gaussians within each voxel, enabling strong control over Gauss…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.10864v1

### [Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians](https://arxiv.org/abs/2611.38675v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T13:26:34Z
- **更新判定：** 实质修订
- **核心内容：** The ability to realistically simulate pedestrians in diverse driving scenarios is key to evaluating the reliability of autonomous driving systems at scale. While recent advances in 3D Gaussian Splatting (3DGS) have enabled high-fidelity reconstruction of driving scenes, accurately representing pedestrians remains challenging. Existing annotation-free reconstruction methods lack explicit, posable pedestrian representations, and methods that do model pedestrians using parametric bodies rely on precise annotated 3D trajectories. Building on IDSplat, we present IDSplat2, a zero-shot 3DGS framework for reconstructing instance-decomposed dynamic driving scenes with temporally consistent, posable pedestrian representations. For each detected pedestrian, we leverage SAM-3D-Body to extract per-frame initial body poses and initialize its Gaussians in the body model frame, ensuring they move naturally with body articulation. Through scene optimization, our framework jointly refines pedestrian bo…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2611.38675v2

### [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v4)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-07T18:33:31Z
- **更新判定：** 实质修订
- **核心内容：** Language-guided mobile navigation benefits from world models that forecast future egocentric views before acting. However, mode collapse and weak cross-domain generalization persist in navigation video world models built on pixel or latent representations. Rethinking world modeling from the perspective of robot simulation, we introduce Navigation Code World Model (NavCWM). Just as simulation separates programmatic scene modeling from sensor rendering, this training-free architecture decouples semantic path planning from visual rendering via executable 3D code. From partial egocentric observations, our agent harness synthesizes scene code with separate visual and collision layers. Closed-loop verification iteratively refines this code against visual, geometric, semantic, and reachability constraints before path planning. The verified program drives two rendering back ends: proxy-conditioned video generation and 3D Gaussian Splatting (3DGS). On Target-Bench, NavCWM raises a frozen video…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2611.41729v4

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T12:32:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Train, inspect, edit, automate, and export 3D Gaussian Splatting scenes from a single native application.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MrNeRF/LichtFeld-Studio

### [harry7557558/spirula-studio](https://github.com/harry7557558/spirula-studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:36:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Cross-vendor 3D Gaussian Splatting trainer - video to splat to mesh, Vulkan or CUDA.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/harry7557558/spirula-studio

### [DDRP674/Sparse_3dgs](https://github.com/DDRP674/Sparse_3dgs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:04:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** From Camera Initialization to Generative Refinement for Unposed Sparse-View Gaussian Reconstruction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/DDRP674/Sparse_3dgs

### [Niloux/GeosunSplat](https://github.com/Niloux/GeosunSplat)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T12:09:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Native C++23/CUDA 3D Gaussian Splatting trainer and Win32/D3D11 viewer (derived from LichtFeld Studio)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Niloux/GeosunSplat

### [chen-wu-129/TGD-3DGS](https://github.com/chen-wu-129/TGD-3DGS)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:04:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official PyTorch/gsplat code for Target-Guided Densification (TGD): recovering small targets in large-scale 3D Gaussian Splatting under a fixed 3.0M-primitive export budget.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/chen-wu-129/TGD-3DGS

### [CarlottaSeal/neural-rendering-cuda](https://github.com/CarlottaSeal/neural-rendering-cuda)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T01:59:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Neural rendering GPU kernels: optimized 3DGS rasterizer (sm_120), Instant-NGP and differentiable rasterization from scratch
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/CarlottaSeal/neural-rendering-cuda

### [CMLab-Korea/Awesome-Efficient-GS](https://github.com/CMLab-Korea/Awesome-Efficient-GS)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:15:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 🏆 SUCCESS-GS: Survey of Compactness and Compression for Efficient Static and Dynamic Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/CMLab-Korea/Awesome-Efficient-GS

### [aigc3d/PointSplatV2](https://github.com/aigc3d/PointSplatV2)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:36:45Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [arXiv 2026] PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/aigc3d/PointSplatV2

### [imgengineer/splatax](https://github.com/imgengineer/splatax)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:45:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance JAX, Flax NNX, Pallas Mosaic GPU, and CuTe DSL library for differentiable Gaussian Splatting with a gsplat-compatible API (3DGS, 2DGS, 3DGUT, LiDAR, 4DGS)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/imgengineer/splatax

### [StefanMSchulz/Inter-Trajectory_webpage](https://github.com/StefanMSchulz/Inter-Trajectory_webpage)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:06:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Accompanying webpage to our paper "Exploiting Inter-Trajectory Redundancy for Compressing 4D Gaussian Splatting" (VISAPP 2027)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/StefanMSchulz/Inter-Trajectory_webpage

### [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:54:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance 3D Gaussian Splatting (3DGS) renderer for Three.js with WebGPU and WebGL2 support. Loads PLY and SPZ files and supports LOD streaming for SOG, RAD, and LCC2 scenes. Includes a Node.js cli tool that converts PLY or SPZ files into streamable RAD or SOG scenes with multiple lods.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite

### [nerficg-project/efficient-gaussian-appearance](https://github.com/nerficg-project/efficient-gaussian-appearance)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T10:54:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Faster-GS with JIT-compiled view-dependent appearance models and a WebGL viewer, described in the 3DV'27 paper "Compact Neural Appearance Models for Efficient Gaussian Splatting"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nerficg-project/efficient-gaussian-appearance

### [jo-chemla/3dtiled-to-3dtiles](https://github.com/jo-chemla/3dtiled-to-3dtiles)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T04:29:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Utilities to convert HLOD tiled 3D formats (like ptc COPC, 3dgs RAD etc) to OGC-3D-tiles by reusing underlying hierarchy for faster reprocessing - purely translation of hierarchy metadata and underlying geometry)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jo-chemla/3dtiled-to-3dtiles

### [Xget7/splatkit-ios](https://github.com/Xget7/splatkit-ios)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T01:03:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Native Metal Gaussian splatting SDK for iOS: Swift view, GPU visibility/radix, experimental LOD and hybrid tiles. MIT source and reproducible XCFramework.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Xget7/splatkit-ios

### [YTfromXXX/meshMeta](https://github.com/YTfromXXX/meshMeta)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-07T22:49:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Merkle-backed .meshmeta provenance & verification engine recording observation perspectives—from lightweight LEGO simulations to 3DGS (.ply) hair & spatial assets with genesis co-creator logs and receipt-style proof trails.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/YTfromXXX/meshMeta

### [fenghuayumo/photara-studio](https://github.com/fenghuayumo/photara-studio)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T03:26:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** a powerful and efficient 3d spatial capture tool , video/image to splat to mesh ,cross-vendor, Vulkan or CUDA
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/fenghuayumo/photara-studio

### [janghunn/pavesplat](https://github.com/janghunn/pavesplat)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:59:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** PaveSplat: Resolution-Robust Feed-Forward Gaussian Splatting with Residually Corrected Surface-Aligned Covariances (ACCV 2026)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/janghunn/pavesplat

### [Azure-d-source/EmbodiedSplat](https://github.com/Azure-d-source/EmbodiedSplat)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:41:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** EmbodiedSplat (行视棱境): Active Embodied Spatial Vision & Edge-Aware 3DGS Studio with Real & Simulated STM32 Rover and Simulated 6-DoF Eye-in-Hand Arm — Embodied-NBV, DA3 Geometry Purification & Web SOG Viewer.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Azure-d-source/EmbodiedSplat

### [ykykykk/jstp-3dgs](https://github.com/ykykykk/jstp-3dgs)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T11:46:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** JSTP-native zero-COLMAP, zero-3D-GT 2DGS/3DGS + Isaac Sim PhysX/LiDAR USD Mesh & Multi-Scale ArUco Metric Calibration Pipeline
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ykykykk/jstp-3dgs

### [sakorman/3dgs-mesh-compare](https://github.com/sakorman/3dgs-mesh-compare)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T00:08:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 同一组真实照片，对比 3DGS 与传统 Stereo + Poisson Mesh 的重建效果、浏览器性能和资源成本。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sakorman/3dgs-mesh-compare

### [d1vid-jpg/figurine-reconstruction](https://github.com/d1vid-jpg/figurine-reconstruction)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:47:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Phone-photo figurine reconstruction with SfM, dense point clouds, Poisson meshing, and 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/d1vid-jpg/figurine-reconstruction

### [rvp-group/tgam-gs](https://github.com/rvp-group/tgam-gs)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T07:07:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code for "Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rvp-group/tgam-gs

### [Sixion/3DGS-Mesh-Video-Three.js-Cesium](https://github.com/Sixion/3DGS-Mesh-Video-Three.js-Cesium)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T02:29:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Sixion/3DGS-Mesh-Video-Three.js-Cesium

### [3D-Vision-World/awesome-NeRF-and-3DGS-SLAM](https://github.com/3D-Vision-World/awesome-NeRF-and-3DGS-SLAM)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T12:01:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A comprehensive list of Implicit Representations, NeRF and 3D Gaussian Splatting papers relating to SLAM/Robotics domain, including papers, videos, codes, and related websites
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/3D-Vision-World/awesome-NeRF-and-3DGS-SLAM

### [runjtu/awesome-and-novel-works-in-slam](https://github.com/runjtu/awesome-and-novel-works-in-slam)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:22:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** collecting some new ideas for slam (Semantic, 3DGS, BEV, Nav, LLM, Multi-session) and will update this repo weekly, for both engineering and academic usings.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/runjtu/awesome-and-novel-works-in-slam

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T11:14:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T12:29:34Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [arthurlirui/AIRobotSim](https://github.com/arthurlirui/AIRobotSim)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T02:56:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS reconstruction-based robot swarm/comm/interaction research platform
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/arthurlirui/AIRobotSim

### [KuoFengYuan/splatrig](https://github.com/KuoFengYuan/splatrig)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:08:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Handheld GoPro MAX2 + Livox Mid-360S capture to COLMAP datasets for 3D Gaussian splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KuoFengYuan/splatrig

### [2wrd6/multimodal-indoor-reconstruction](https://github.com/2wrd6/multimodal-indoor-reconstruction)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:02:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 多模态传感技术课程设计：基于手机视觉与 IMU 融合及 3DGS 的室内场景三维重建
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/2wrd6/multimodal-indoor-reconstruction

### [KFC111S/PicoPhotoSplat](https://github.com/KFC111S/PicoPhotoSplat)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:48:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 照片/视频 → SHARP 高斯重建 → 在 PICO 空间中以 3DGS 查看（PICO Spatial SDK · Kotlin · Compose）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KFC111S/PicoPhotoSplat

### [timeDNAtime/S2A-GS](https://github.com/timeDNAtime/S2A-GS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T02:03:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This is a project on 3D reconstruction of ceramics based on an improved 3DGS method.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/timeDNAtime/S2A-GS

### [fubukisama/GaussianSplattingWorkbench](https://github.com/fubukisama/GaussianSplattingWorkbench)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T07:27:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A native Windows workbench for Gaussian Splatting, photogrammetry, and 3D scene editing.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/fubukisama/GaussianSplattingWorkbench

### [playcanvas/engine](https://github.com/playcanvas/engine)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T11:52:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source web graphics engine built on WebGPU and WebGL2
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/playcanvas/engine

### [manycoretech/aholo-viewer](https://github.com/manycoretech/aholo-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:14:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A high performance 3DGS renderer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/manycoretech/aholo-viewer

### [longxiang-ai/awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T08:59:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This repository tracks the latest advancements in 3D Gaussian Splatting from Arxiv, with daily automated updates. Stay up-to-date with cutting-edge research in this exciting field!
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/longxiang-ai/awesome-gaussians

### [jaccen/Awesome-Gaussian-Skills](https://github.com/jaccen/Awesome-Gaussian-Skills)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T10:09:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 1000+ arXiv-verified 3DGS methods · 15 AI agent skills · MCP server (34 tools) · open ebook — the AI-native entry to 3D Gaussian Splatting research
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jaccen/Awesome-Gaussian-Skills

### [Xget7/splatkit](https://github.com/Xget7/splatkit)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T01:39:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Real-time Gaussian splatting SDKs for Android/Vulkan, iOS/Metal and React Native, sharing a C++17 engine.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Xget7/splatkit

### [LostBeard/SpawnScene](https://github.com/LostBeard/SpawnScene)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T11:56:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Create 3D gaussian splat scenes entirely in your browser. Built on .NET WebAssembly.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/LostBeard/SpawnScene

### [Zhroyn/coresplat](https://github.com/Zhroyn/coresplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:17:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** CoReSplat: Coverage-Aware Scaffold Refinement for Feed‑Forward 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Zhroyn/coresplat

### [yandex/ysplat](https://github.com/yandex/ysplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T10:23:39Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** CUDA accelerated rasterization of gaussian splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yandex/ysplat

### [Xget7/react-native-splatkit](https://github.com/Xget7/react-native-splatkit)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T01:38:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** React Native component for real-time Gaussian splatting: load an SPZ scene, pick a quality preset, and walk through it from JavaScript.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Xget7/react-native-splatkit

### [alanssoares/ufba-3dgs-portos](https://github.com/alanssoares/ufba-3dgs-portos)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T12:29:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/alanssoares/ufba-3dgs-portos

### [ambbasa/clawmancer](https://github.com/ambbasa/clawmancer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T12:27:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Clawmancer — 3D Pixel-Art Gaussian Splat Claw Machine x Auto-Battler Defense
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ambbasa/clawmancer

### [zhc-bit/sparse-3dgs](https://github.com/zhc-bit/sparse-3dgs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T12:20:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zhc-bit/sparse-3dgs

### [Matoi647/SplatWorlds-web](https://github.com/Matoi647/SplatWorlds-web)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T11:59:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Project website for SplatWorlds: Scaling Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Matoi647/SplatWorlds-web

### [tardis7732/google-streetview-gaussian](https://github.com/tardis7732/google-streetview-gaussian)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T10:38:07Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Google Street View to Gaussian Splatting: month filtering, ground repair, panorama extraction and paired PNG capture
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tardis7732/google-streetview-gaussian

### [twatanabe-afk/3DGS-Web-Viewer](https://github.com/twatanabe-afk/3DGS-Web-Viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:52:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/twatanabe-afk/3DGS-Web-Viewer

### [isovists-org/splat_isovists](https://github.com/isovists-org/splat_isovists)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:49:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An app that leverages Gaussian Splatting to compute isovists in real-time from massive real-world data sets
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/isovists-org/splat_isovists

### [zhouluosxxy/regiongauss_official](https://github.com/zhouluosxxy/regiongauss_official)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T09:43:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Region-aware 3D Gaussian Splatting for scenes with moving distractors.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zhouluosxxy/regiongauss_official

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T07:55:34Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [tritruongarch/veil-tower-3dgs](https://github.com/tritruongarch/veil-tower-3dgs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T01:13:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tritruongarch/veil-tower-3dgs

### [qq445200103-hub/ai-product-architecture-and-research](https://github.com/qq445200103-hub/ai-product-architecture-and-research)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-07T21:06:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** AI product architecture specs, 3DGS/demo utility scripts, hardware RFCs & indie developer research | AI 产品架构规格、3DGS/演示轻脚本、硬件/音乐 RFC 与独立开发者研究合集
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/qq445200103-hub/ai-product-architecture-and-research

### [SongDonghan/person-in-scene](https://github.com/SongDonghan/person-in-scene)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T04:33:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 把一个人放进一个场景：手机拍场景 + 手机拍人，3DGS 布景与骨骼网格合成，光照匹配的虚拟预览与出片。Windows 原生，单张 8 GB 显卡。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/SongDonghan/person-in-scene

### [joezgao/seen-from-twelve-sides](https://github.com/joezgao/seen-from-twelve-sides)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T12:15:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A 3D Gaussian Splatting fit written from scratch in NumPy, shown in the browser.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/joezgao/seen-from-twelve-sides

### [changlin312/changlin312.github.io](https://github.com/changlin312/changlin312.github.io)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T11:00:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 刘长麟 · AI 创意设计师综合作品集（Blender 3D / AIGC / 3DGS / Vibe Coding）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/changlin312/changlin312.github.io

### [Vochsel/splat-people](https://github.com/Vochsel/splat-people)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T10:59:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** One image of a person in, a 3D Gaussian splat out. HumanOrbit + gsplat on Modal.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Vochsel/splat-people

### [Lamaglama39/lambda-only-3dgs-saas](https://github.com/Lamaglama39/lambda-only-3dgs-saas)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T10:27:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Lamaglama39/lambda-only-3dgs-saas

### [basakmelisocal/conformal-3dgs](https://github.com/basakmelisocal/conformal-3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T10:15:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/basakmelisocal/conformal-3dgs

### [ZGWhh/globe-atlas-workbench](https://github.com/ZGWhh/globe-atlas-workbench)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T07:23:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Interactive globe atlas and 3DGS scene workbench
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZGWhh/globe-atlas-workbench

### [lzy030313/lzy-3dgs](https://github.com/lzy030313/lzy-3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T05:58:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lzy030313/lzy-3dgs

### [Qmoliang/ultrashape-3dgs-guide](https://github.com/Qmoliang/ultrashape-3dgs-guide)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-08T01:36:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** From 3DGS & Fast-PGSR fundamentals to modified UltraShape 1.0 (512^3) printable 4K workflow
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Qmoliang/ultrashape-3dgs-guide

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 10 |
| GitHub | ok: 62 |
| Hugging Face | ok: 0 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 0 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 10/10 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

