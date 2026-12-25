---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-24T08:06:49Z
window_end_utc: 2026-12-25T08:25:13Z
generated_at_utc: 2026-12-25T08:25:13Z
item_count: 79
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-25

**统计窗口：** 2026-12-24T08:06:49Z — 2026-12-25T08:25:13Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **79** 项去重后的有效线索：真正新增论文 **7** 项、实质论文修订 **4** 项、代码/版本/项目更新 **68** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model](https://arxiv.org/abs/2612.41122v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.41138v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.40948v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](https://arxiv.org/abs/2612.40864v1) | 真正新增 | arXiv | R1/E0 | P0 |

## 分类详述

### [Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T09:47:39Z
- **更新判定：** 真正新增
- **核心内容：** 4D Gaussian Splatting (4DGS) enables high-fidelity reconstruction and real-time rendering of dynamic scenes. Despite advances in feed-forward methods that avoid costly per-scene optimization, producing compact, spatiotemporally consistent representations of long multi-view sequences remains challenging. We present a pose-free, feed-forward framework that reconstructs a unified, compact 4D Gaussian representation from unposed videos captured by static, synchronized cameras. First, we introduce an autoregressive reconstruction scheme that combines efficient chunk-wise processing with reference and previous-chunk memories maintained in a key--value (KV) cache. These memories promote spatial and temporal consistency without the computational overhead of global attention across the entire sequence. Second, inspired by the predict-and-correct principle of video compression, we reuse previously reconstructed Gaussians and allocate new ones only where reconstruction errors indicate they are n…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.40687v1

### [HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model](https://arxiv.org/abs/2612.41122v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T15:27:44Z
- **更新判定：** 真正新增
- **核心内容：** Gaussian Splatting (GS) enables SLAM systems to construct dense maps with high-quality rendering, but balancing localization accuracy, rendering quality, and computational efficiency remains challenging. Classical sparse SLAM provides efficient localization but limited geometric priors for Gaussian mapping, while learning-based dense visual estimation introduces substantial computational costs. Geometric foundation models (GFMs) offer an alternative by providing dense geometric priors through feed-forward inference. Therefore, we propose HyViGS-SLAM, an efficient hybrid GS-SLAM system that combines classical visual-inertial estimation with GFM in an asynchronous architecture. A classical visual-inertial estimator provides real-time pose estimates, while a GFM predicts dense geometric priors. The Gaussian mapper incrementally constructs and optimizes the map using these geometric priors. To further improve mapping efficiency, we organize Gaussian map expansion and optimization at the b…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.41122v1

### [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.40948v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T13:06:26Z
- **更新判定：** 真正新增
- **核心内容：** Vision-language-action (VLA) models and visuomotor policies have advanced robot manipulation, yet their generalization to unseen environments remains limited by the lack of environment diversity in training data. Real-world data collection is costly, while existing synthetic data generation approaches often struggle to simultaneously achieve environment diversity, visual realism, scalability, and efficiency. We introduce SplatWorlds, a generative robot data engine built on 3D Gaussian Splatting (3DGS) world model that efficiently scales visual environment diversity. Our key insight is to decouple static visual environments from dynamic robot-object interactions. SplatWorlds automatically generates diverse and visually realistic 3DGS scenes, converts them into robot manipulation environments, collects physics-grounded interaction seeds once, and reuses them across multiple environments through low-cost offline environment recomposition. On a single H20 GPU, offline recomposition takes…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.40948v1

### [Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](https://arxiv.org/abs/2612.40864v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T12:05:47Z
- **更新判定：** 真正新增
- **核心内容：** Near real-time semantic TDOM (True Digital Orthophoto Map) generation from UAV imagery is crucial for disaster response, demanding active, low-latency processing during image acquisition. We present Semantic-ATDOM, a novel framework that actively generates semantic 2D panoramic maps via integrating online SfM, incremental 3D Gaussian Splatting (3DGS) optimization, and 2D open-vocabulary segmentation. Specifically, we enhance incremental 3D Gaussian optimization with a hierarchical structure, propagating pixel-wise semantic labels from foundation models to 3D Gaussians via reliability-weighted mapping. To address inconsistent cross-view semantic labels, we introduce a multi-view fusion mechanism that incrementally updates semantic states of Gaussians using historical and incoming image contexts. For robust orthographic output, a heuristic strategy eliminates Gaussians with excessive scale and insufficient viewing-direction support. Experiments show that our framework achieves competiti…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.40864v1

### [Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation](https://arxiv.org/abs/2612.41358v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T18:11:28Z
- **更新判定：** 真正新增
- **核心内容：** 3D scene segmentation aims to assign consistent instance labels to each element of a 3D representation, enabling applications like scene editing. Recent approaches built on 3D Gaussian Splatting (3DGS) achieve this by augmenting each Gaussian with a learnable feature vector. Since obtaining consistent instance annotations across multiple views is costly, these approaches commonly rely on 2D pseudo-labels from zero-shot tracking models to supervise Gaussian features and lift 2D instance identities into 3D representations. However, these pseudo-labels are not guaranteed to be consistent across views: the same object can be assigned different instance IDs, particularly at occlusions and viewpoint transitions. Under conflicting supervision, Gaussian features struggle to converge to a single instance representation. Moreover, $α$-blending poses a challenge at the pixel level: when different Gaussian features are blended along a ray, the weighted aggregation produces less discriminative pix…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.41358v1

### [Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction](https://arxiv.org/abs/2612.40857v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T11:58:35Z
- **更新判定：** 真正新增
- **核心内容：** 3D Gaussian Splatting (3DGS) enables real-time novel view synthesis with high fidelity, but existing methods commit to a single primitive type uniformly across the scene, paying its representational cost everywhere regardless of whether local content warrants it. We introduce Adaptive Multi-Primitive Splatting (AMPS), a framework to adaptively reassign splatting primitives across heterogeneous types during training within a unified system. AMPS assigns primitives based on local geometry and appearance, guided by scene-specific signals including specular, depth, visibility, and edge information. Our unified rasterizer renders all primitive types in a single pass, along with heterogeneous densification and an adaptive budget for capacity allocation. We evaluate AMPS using Gaussian, Beta, and Triangle primitives across diverse indoor and outdoor scenes, matching or exceeding state-of-the-art baselines in reconstruction quality with fewer primitives. These results suggest that adaptive he…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.40857v1

### [DIP-GS: Deep Image Prior For Gaussian Splatting Sparse View Recovery](https://arxiv.org/abs/2508.07372v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T15:01:17Z
- **更新判定：** 实质修订
- **核心内容：** 3D Gaussian Splatting (3DGS) produces high-quality reconstructions with real-time rendering, but struggles in sparse-view settings: it fits the few input views without recovering the correct geometry, causing artifacts from novel viewpoints. We propose DIP-GS, which generates the Gaussians with Deep Image Prior (DIP) networks instead of optimizing them directly. DIP-GS organizes the Gaussians in a ray-aligned layered structure, where each camera ray of a set of anchor views holds a small stack of Gaussians at increasing depths, and convolutional networks generate all their attributes. Their inductive bias acts directly on scene geometry, favoring coherent depth and appearance across neighboring rays. DIP-GS operates either without any pretrained model or with pretrained priors that complement its architectural prior, and extends to 4D reconstruction of dynamic scenes. It achieves state-of-the-art PSNR on most static benchmarks and outperforms prior methods on dynamic scenes, while pro…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2508.07372v2

### [BlitzGS: City-Scale Gaussian Splatting at Lightning Speed](https://arxiv.org/abs/2605.13794v3)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T18:13:56Z
- **更新判定：** 实质修订
- **核心内容：** 3D Gaussian Splatting underpins digital twins, simulation, and aerial mapping, yet city-scale training stays expensive even on multiple GPUs: every iteration must preprocess, communicate, and rasterize an overly dense set of primitives. At each iteration only a small fraction contributes to the loss, and the rest add pure storage, communication, and rasterization overhead. Existing methods target individual costs but not the underlying question: which Gaussians to store on each GPU, render for each view, and keep after early geometry forms? We present BlitzGS, a distributed 3DGS framework that reduces the active Gaussian workload at three coupled levels. At the system level, it shards Gaussians across GPUs by index parity rather than spatial blocks, avoiding cross-block redundancy, and distributes each render through one cross-GPU exchange to the tile owners. At the model level, it controls the population from both ends of densification: importance-scoring passes prune redundant Gauss…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2605.13794v3

### [HumanoidVLN: A Physics-Grounded Simulator and Benchmark for Vision-Language Navigation Across Diverse Humanoid Embodiments](https://arxiv.org/abs/2608.12860v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T17:13:37Z
- **更新判定：** 实质修订
- **核心内容：** Vision-Language Navigation (VLN) for humanoid robots poses challenges existing benchmarks fail to address: bipedal locomotion imposes physical constraints absent from wheeled agents, humanoid morphologies vary across platforms, and egocentric observations are distorted by locomotion-induced camera dynamics. We present HumanoidVLN, a physics-grounded simulator and benchmark for VLN across diverse humanoid embodiments. Built on NVIDIA Isaac Sim, our platform supports an extensible set of humanoid configurations, demonstrated on four robots (Unitree G1, Unitree H1, Internal-A, Internal-B) spanning 10-12 lower-body DoF and heights from 1.17m to 1.80m, via a hierarchical control stack combining a reinforcement learning locomotion policy with interchangeable PD or MPC path trackers. New robots and VLN models integrate with minimal effort; we demonstrate compatibility with NaVILA, DualVLN, StreamVLN, and JanusVLN. Environments are drawn from artist-designed scenes and 3D Gaussian Splatting r…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2608.12860v2

### [EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T12:20:04Z
- **更新判定：** 实质修订
- **核心内容：** Physical AI requires learning both how the physical world evolves and how embodied agents can act within it. Scaling these capabilities calls for diverse, physically grounded experience and computational models that support prediction, interaction, and decision-making. We present EmbodiChain, a unified platform that connects Generative Simulation with neural policy and dynamics model learning. EmbodiChain unifies Real2Sim and Gen2Sim to construct simulation-ready worlds and expand the range of simulated interactions through structured variations in assets, scenes, and robot motions. DexSim provides high-performance multiphysics simulation and high-fidelity, high-throughput multimodal batch rendering, including differentiable 3D Gaussian Splatting and relightable Gaussian-mesh rendering. The DexUni Solver supports rigid, articulated, deformable, and fluid dynamics through compositional and coupled implicit backends. A shared task execution layer binds declarative robot task specificati…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.18550v2

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:58:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Train, inspect, edit, automate, and export 3D Gaussian Splatting scenes from a single native application.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MrNeRF/LichtFeld-Studio

### [nerficg-project/Lagrangian-CT](https://github.com/nerficg-project/Lagrangian-CT)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T16:33:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code release of the CT framework from the paper "EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nerficg-project/Lagrangian-CT

### [nerficg-project/EViL](https://github.com/nerficg-project/EViL)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T16:33:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code release for the paper "EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nerficg-project/EViL

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T04:26:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [Radiance-ICE-22/Radiance-Research-Docs](https://github.com/Radiance-ICE-22/Radiance-Research-Docs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T02:28:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Semantic embedded 3DGS simulation trained visuomotor policies
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Radiance-ICE-22/Radiance-Research-Docs

### [michaelrubloff/splat-walkthrough](https://github.com/michaelrubloff/splat-walkthrough)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:35:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Direct your gaussian splat into a completely controllable video. A free skill for Claude Code and other AI coding agents, rendering with Remotion, HyperFrames or PlayCanvas.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/michaelrubloff/splat-walkthrough

### [NorrisHe/Orbelio](https://github.com/NorrisHe/Orbelio)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:52:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A unified Windows viewer and editor for 3D and 4D Gaussian Splatting with a separable 4D representation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/NorrisHe/Orbelio

### [justianbuilds/OpenPersonGS](https://github.com/justianbuilds/OpenPersonGS)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T05:54:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source single-photo to 3D Gaussian Splatting (3DGS) human avatar & portrait pipeline for a single GPU (RTX 3090/4090/5090). Turn 1 image into a 1.63M-splat 60fps 3D human — includes Codex/Claude skill, QA sweep & offline WebGL viewer.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/justianbuilds/OpenPersonGS

### [imgengineer/splatax](https://github.com/imgengineer/splatax)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T01:56:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance JAX, Flax NNX, Pallas Mosaic GPU, and CuTe DSL library for differentiable Gaussian Splatting with a gsplat-compatible API (3DGS, 2DGS, 3DGUT, LiDAR, 4DGS)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/imgengineer/splatax

### [l646773422/3dgs-radar](https://github.com/l646773422/3dgs-radar)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T05:49:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Daily automated 3DGS / 4DGS research, open-source ecosystem, and engineering radar.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/l646773422/3dgs-radar

### [C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.41138v1)

- **主题：** 压缩与轻量化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-24T15:38:20Z
- **更新判定：** 真正新增
- **核心内容：** Recent feed-forward 3D Gaussian Splatting (3DGS) compression methods achieve substantial rate-distortion gains over directly compressing large sets of unordered Gaussian primitives by coding multi-view intermediate features. However, these view-wise latent streams are still entropy-coded independently, underexploiting cross-view redundancy and its strong dependence on inter-view geometry. To address this, we introduce C$^3$Splat, a Causal Cross-view Compression framework for feed-forward 3DGS, in which each view's entropy model is conditioned on previously decoded views and decoder-available geometry. C$^3$Splat aligns decoded reference features to the current view using predicted depth and camera geometry, adaptively aggregates references according to spatial reliability, and combines the resulting cross-view condition with the existing single-view hierarchical prior to refine the probability distribution used for arithmetic coding. On the 8-view DL3DV-Benchmark, C$^3$Splat achieves…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.41138v1

### [OpenGWM/GWM-Elysium](https://github.com/OpenGWM/GWM-Elysium)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:12:45Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official repository for GWM-Elysium-v1: An Agent-Driven Real-Time Streaming Interactive World Model (SII-GWM Team).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OpenGWM/GWM-Elysium

### [orangewk/wigner-splat](https://github.com/orangewk/wigner-splat)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:14:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting meets quantum optics: signed 3DGS-style splats and physical Gaussian-ket mixtures fitted to homodyne data for quantum state tomography -- with a complete, honest research log.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/orangewk/wigner-splat

### [animu-sphere/hydra-merlin](https://github.com/animu-sphere/hydra-merlin)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T04:19:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A lightweight, host-neutral raster renderer for USD Hydra, powered by Vulkan and Metal.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/animu-sphere/hydra-merlin

### [notcooler/potrgs](https://github.com/notcooler/potrgs)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T14:55:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Faithful Vulkan (no CUDA) Rust reimplementation of POTR 3DGS compression
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/notcooler/potrgs

### [leanhngua061201-droid/yuletide-memory-lodge](https://github.com/leanhngua061201-droid/yuletide-memory-lodge)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:09:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Yuletide Memory Lodge 1896 — Interactive 3D traditional vintage Christmas cabin built with Three.js r180, SparkJS 3DGS, Poly Haven PBR & Web Audio spatial soundscape.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/leanhngua061201-droid/yuletide-memory-lodge

### [lovepeacht/InstantGS-Windows-AMD-ROCm](https://github.com/lovepeacht/InstantGS-Windows-AMD-ROCm)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T02:30:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Unofficial Windows + AMD ROCm/HIP port of InstantGS (upstream: jonggul2/InstantGS @ 3badeb6), with standard 3DGS PLY and SOG v3 export
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lovepeacht/InstantGS-Windows-AMD-ROCm

### [sakorman/3dgs-mesh-compare](https://github.com/sakorman/3dgs-mesh-compare)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:14:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 同一组真实照片，对比 3DGS 与传统 Stereo + Poisson Mesh 的重建效果、浏览器性能和资源成本。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sakorman/3dgs-mesh-compare

### [LanternYU/3dgs-geometry-eval](https://github.com/LanternYU/3dgs-geometry-eval)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T02:34:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Evaluate rendered depth against LiDAR or dense references with a CPU-only synthetic demo of sampling bias.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/LanternYU/3dgs-geometry-eval

### [violet2-v/Cosplatad](https://github.com/violet2-v/Cosplatad)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T15:46:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Zero-shot dehazing for autonomous driving via surface-environment decoupled 3DGS. Per-Gaussian ASM + LiDAR residual offsets. Bias-driven β_min prevents collapse. +5dB PSNR on PandaSet & nuScenes. Built on neurad-studio.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/violet2-v/Cosplatad

### [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:57:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SfM, MVS, visual-inertial SLAM, 3D Gaussian Splatting and map-based localization in Rust
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rsasaki0109/visloc-rs

### [3D-Vision-World/awesome-NeRF-and-3DGS-SLAM](https://github.com/3D-Vision-World/awesome-NeRF-and-3DGS-SLAM)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:14:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A comprehensive list of Implicit Representations, NeRF and 3D Gaussian Splatting papers relating to SLAM/Robotics domain, including papers, videos, codes, and related websites
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/3D-Vision-World/awesome-NeRF-and-3DGS-SLAM

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T08:22:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [Fanwu-long/spatial-imc](https://github.com/Fanwu-long/spatial-imc)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:58:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Multi-scene 3D reconstruction & 3DGS ingest engine: Two-Pass Clean BA, Depth Anything 3 (ICLR'26), CGRSB spectral bisection, Sim(3) submap fusion & FastAPI Binary .PLY service.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Fanwu-long/spatial-imc

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T03:38:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [ZhouYi109/3DGS-SLAM](https://github.com/ZhouYi109/3DGS-SLAM)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:55:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZhouYi109/3DGS-SLAM

### [mirilias/casa3d-casablanca](https://github.com/mirilias/casa3d-casablanca)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T04:10:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pipeline 2026 de reconstruction 3D hyper-realiste de Casablanca (Maarif & Anfa) en Gaussian Splatting (gsplat 3DGUT + PPISP + Grounded-SAM 2 + GLOMAP/VGGT + NVIDIA Difix3D+ + Spark 2.0)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mirilias/casa3d-casablanca

### [NojoMcDybo/kugel](https://github.com/NojoMcDybo/kugel)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T01:18:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Vom 360°-Video zum Gaussian Splat – lokaler Windows-Prototyp (ffmpeg, COLMAP, Brush, Spark)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/NojoMcDybo/kugel

### [ry-yoshida-dev/CameraParameter](https://github.com/ry-yoshida-dev/CameraParameter)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T22:22:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Camera intrinsics, extrinsics and full camera parameters as arrays for photogrammetry and 3DGS, with COLMAP models and handedness tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ry-yoshida-dev/CameraParameter

### [timeDNAtime/S2A-GS](https://github.com/timeDNAtime/S2A-GS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T14:30:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This is a project on 3D reconstruction of ceramics based on an improved 3DGS method.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/timeDNAtime/S2A-GS

### [momaiyc/fillgauss](https://github.com/momaiyc/fillgauss)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:20:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Fine-Grained Filling-Aware Impact Sound Generation for 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/momaiyc/fillgauss

### [Rain-604/agri3dgs-sam3](https://github.com/Rain-604/agri3dgs-sam3)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T20:52:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Agricultural 3D Gaussian Splatting (3DGS) & SAM 3 Segmentation Pipeline — Final Year Project
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Rain-604/agri3dgs-sam3

### [aiplayground226/splat-edit](https://github.com/aiplayground226/splat-edit)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T16:44:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Local, scene-aware editor for 3D Gaussian splat PLY files: selections, cleanup, recolour, snow, clouds and fog. Ben Hayward / AI Playground LLC, assisted by Grok
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/aiplayground226/splat-edit

### [Fix inverted `ownsTimer` value in SparkRenderer (#538) Co-authored-by: jesusluque <jesusluquemuriel@gmail.com>](https://github.com/sparkjsdev/spark/commit/610ec482f44aeb4008fbc07d16a98f368cceb16b)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-24T14:33:52Z
- **更新判定：** 代码实质更新
- **核心内容：** Fix inverted `ownsTimer` value in SparkRenderer (#538) Co-authored-by: jesusluque <jesusluquemuriel@gmail.com>
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [longxiang-ai/awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T03:50:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This repository tracks the latest advancements in 3D Gaussian Splatting from Arxiv, with daily automated updates. Stay up-to-date with cutting-edge research in this exciting field!
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/longxiang-ai/awesome-gaussians

### [playcanvas/engine](https://github.com/playcanvas/engine)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T02:13:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source web graphics engine built on WebGPU and WebGL2
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/playcanvas/engine

### [Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@dc0e12a72b3b88dc8b6b675b055831c0d1afc10f/dist/spark.module.js)](https://github.com/sparkjsdev/spark/commit/71fa92749a8036ba8ff9d067a2e629b222645add)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-24T14:36:15Z
- **更新判定：** 代码实质更新
- **核心内容：** Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@dc0e12a72b3b88dc8b6b675b055831c0d1afc10f/dist/spark.module.js)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [AndriiShramko/ShramkoGSFPV](https://github.com/AndriiShramko/ShramkoGSFPV)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T05:47:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source browser FPV drone simulator for 3D Gaussian Splatting scans (SuperSplat): quadcopter physics with Betaflight rates and PID, swept voxel collision with real crashes, EdgeTX radio over WebHID, gamepad or touch. WebGPU + PlayCanvas. Fly: gsfpv.flyreelstudio.eu
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/AndriiShramko/ShramkoGSFPV

### [kallr/osg_3dgs](https://github.com/kallr/osg_3dgs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T04:33:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian Splatting osg qt viewer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kallr/osg_3dgs

### [affromero/splattie](https://github.com/affromero/splattie)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T01:49:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Generate rigged interactive 3D Gaussian assets for the web.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/affromero/splattie

### [sandeepnmenon/gsplat_mojo](https://github.com/sandeepnmenon/gsplat_mojo)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T03:47:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting rendering kernels in mojo
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sandeepnmenon/gsplat_mojo

### [laurigates/shoreline-recon](https://github.com/laurigates/shoreline-recon)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T05:50:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Water-aware photogrammetry and Gaussian splatting for shoreline structures
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/laurigates/shoreline-recon

### [saemranian/abu-xr](https://github.com/saemranian/abu-xr)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T02:58:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Abu XR — Native iOS RealityKit AR Viewer for Abu Pages, 60Hz ARKit VIO + LiDAR Camera Tracking, Sub-ms Abu Clock SMPTE Sync, DSLR 3DGS Photogrammetry & UE5/Omniverse Live Composite Suite.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/saemranian/abu-xr

### [Delee0209/SlangPy-3DGS-renderer](https://github.com/Delee0209/SlangPy-3DGS-renderer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T17:10:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Real-time viewer for 3DGS scene (.ply) implemented in python with SlangPy and Slang shaders
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Delee0209/SlangPy-3DGS-renderer

### [OnourImpram/tria-rs](https://github.com/OnourImpram/tria-rs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T08:23:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pure-Rust 3D engine and WebGPU/WASM renderer built as a modern alternative to Three.js (zero first-party unsafe, PBR, CSM, IBL, physics, 3DGS, shader graph)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OnourImpram/tria-rs

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:37:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [Gmingxin/splatlab](https://github.com/Gmingxin/splatlab)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:08:14Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting particle renderer experiments
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Gmingxin/splatlab

### [liwanghuan/gs-3D-cleaning](https://github.com/liwanghuan/gs-3D-cleaning)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:31:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This is a repo for my research for 3D gaussian splatting with data cleaning
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/liwanghuan/gs-3D-cleaning

### [5undura/FloorSplat](https://github.com/5undura/FloorSplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T05:51:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Indoor walkthrough videos or photos → one building-wide 3D Gaussian Splatting model. No floor plan needed; sections are placed and joined automatically.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/5undura/FloorSplat

### [anotherlongname/splat-viewer](https://github.com/anotherlongname/splat-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T03:56:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splat viewer for VR headsets that works offline
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/anotherlongname/splat-viewer

### [fumimatsu/fpv-course-kit](https://github.com/fumimatsu/fpv-course-kit)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T02:31:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Reconstruct FPV race courses from 360 video or 3DGS, review DVR gate passes and build local VelociDrone tracks. Python CLI and Codex skill.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/fumimatsu/fpv-course-kit

### [magikerwin/burn-nerf-guided-splats](https://github.com/magikerwin/burn-nerf-guided-splats)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T01:32:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An interactive, browser-based 3D differentiable renderer combining Volumetric Ray-Marched NeRF and 3D Gaussian Splatting. Built with Burn in Rust via WebGPU & WebAssembly. 🪐🦀
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/magikerwin/burn-nerf-guided-splats

### [splat3d/splatpack](https://github.com/splat3d/splatpack)

- **主题：** GPU与加速实现
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T21:11:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Packs 3D Gaussian splats (PLY) into SOG on the CPU, no GPU needed. Written in Blood.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合在现有训练或渲染链路中直接做内核级基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/splat3d/splatpack

### [kgomez4734/sidefx-houdini-20-5](https://github.com/kgomez4734/sidefx-houdini-20-5)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T15:30:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Builds procedural 3D simulations and VFX pipelines with node-based workflows in the Windows release of Sidefx Houdini 20 5.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kgomez4734/sidefx-houdini-20-5

### [michael-L-i/splat-local](https://github.com/michael-L-i/splat-local)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T01:25:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Video → 3D Gaussian splat. In your browser, or fully local on Apple Silicon. No cloud, no upload.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/michael-L-i/splat-local

### [huoliren2010/lumina-3dgs](https://github.com/huoliren2010/lumina-3dgs)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T05:20:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** LUMINA 3DGS — Clean-room Interactive 3D Gaussian Splatting Fashion Showroom & Photo-to-Splat Studio
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/huoliren2010/lumina-3dgs

### [ntworm/splatdeck](https://github.com/ntworm/splatdeck)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T03:11:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Opens Gaussian splatting captures in the browser, moves a camera through them and puts light, fog, lines, expansion and glitch on their points. Played by MIDI, records up to 4K.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ntworm/splatdeck

### [Bump dist build](https://github.com/sparkjsdev/spark/commit/dc0e12a72b3b88dc8b6b675b055831c0d1afc10f)

- **主题：** 其他
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-24T14:36:15Z
- **更新判定：** 代码实质更新
- **核心内容：** Bump dist build
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [manycoretech/egs](https://github.com/manycoretech/egs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:02:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Mirror
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/manycoretech/egs

### [nicholaslu/gaussian_splatting](https://github.com/nicholaslu/gaussian_splatting)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T05:16:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian Splatting package for ROS 2
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nicholaslu/gaussian_splatting

### [ZEHUEI/RotorAI](https://github.com/ZEHUEI/RotorAI)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T16:28:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** just someone looking into 3DGS n NeRF : https://www.worldlabs.ai/ is my inspo
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZEHUEI/RotorAI

### [Fishing-me-Yupe/3DGS](https://github.com/Fishing-me-Yupe/3DGS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T08:21:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Fishing-me-Yupe/3DGS

### [nirvairsndhu/alberni-ph2-3d](https://github.com/nirvairsndhu/alberni-ph2-3d)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:21:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Interactive 3D Gaussian Splatting Walkthrough — PH2 1568 Alberni Street (Alberni by Kengo Kuma), Vancouver, BC
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nirvairsndhu/alberni-ph2-3d

### [zupersun/splat](https://github.com/zupersun/splat)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T07:12:39Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** gaussian splat your favourite objects
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zupersun/splat

### [f1845232372-lab/3dgs-rover-planning-control](https://github.com/f1845232372-lab/3dgs-rover-planning-control)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T06:05:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/f1845232372-lab/3dgs-rover-planning-control

### [Wy11111111111/PMT-GS](https://github.com/Wy11111111111/PMT-GS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T05:43:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Code and final results for PMT-GS: Persistent Multi-Component Transmittance for Anti-Aliased Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Wy11111111111/PMT-GS

### [autumn119/resource-efficient-3dgs](https://github.com/autumn119/resource-efficient-3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T03:22:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Resource-Efficient 3D Gaussian Splatting for Cultural Heritage Digitalization
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/autumn119/resource-efficient-3dgs

### [YIMENGLAOSHI/cavegs-audit](https://github.com/YIMENGLAOSHI/cavegs-audit)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-25T02:55:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS/NeRF ?????????:Chamfer/p95/?????? + ??????? + Cave-in-a-Box ??(scouting 04)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/YIMENGLAOSHI/cavegs-audit

### [michael-031/calorie-scanner-backend](https://github.com/michael-031/calorie-scanner-backend)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T15:39:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FastAPI + Python ML/3DGS Pipeline C backend for AI Calorie & Nutrition Scanner
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/michael-031/calorie-scanner-backend

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 11 |
| GitHub | ok: 68 |
| Hugging Face | ok: 0 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 0 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 11/11 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

