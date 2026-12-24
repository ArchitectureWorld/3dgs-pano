---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-23T08:08:52Z
window_end_utc: 2026-12-24T08:06:49Z
generated_at_utc: 2026-12-24T08:06:49Z
item_count: 83
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-24

**统计窗口：** 2026-12-23T08:08:52Z — 2026-12-24T08:06:49Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **83** 项去重后的有效线索：真正新增论文 **4** 项、实质论文修订 **1** 项、代码/版本/项目更新 **78** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS](https://arxiv.org/abs/2612.39566v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [Source-Face Authenticity Detection for 3D Gaussian Heads Reconstructed from a Single Portrait: A Benchmark and Dedicated Detector](https://arxiv.org/abs/2608.23984v2) | 实质修订 | arXiv | R2/E0 | P1 |

## 分类详述

### [GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-23T09:24:11Z
- **更新判定：** 真正新增
- **核心内容：** Feed-forward 4D Gaussian Splatting (4DGS) enables scalable driving-scene reconstruction, yet synthesizing high-fidelity novel views remains challenging as unconstrained attribute regression and low-dimensional appearance compression often lead to incoherent surface coverage and blurred high-frequency details. We present GoForward, a feed-forward framework that couples geometry-grounded Gaussian prediction with query-time source observation reuse for photorealistic novel-view synthesis. Leveraging depth priors from a 3D foundation model, our Geometry-Grounded Gaussian Head (GeoHead) anchors primitive orientation, scale, and opacity residuals to local surface geometry and projection scales to construct a structurally coherent base scene. Building on this geometric scaffold, our Observation-Guided Appearance Recovery module (ObsRec) selectively replaces source contributions at observed endpoints and applies gated residual blending at novel views, retaining the base rendering where corres…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.38685v1

### [WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-23T17:32:44Z
- **更新判定：** 真正新增
- **核心内容：** Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile video-diffusion world model unifying precise camera control, flexible view organization, and consistent cross-view synthesis through three designs. First, frame-wise VAE latents and bidirectional joint attention decouple views from sequential clips to compose discrete, continuous, and hybrid layouts in one pass. Second, Rank-Based Rotary Positional Encoding (RankRoPE) replaces frame indices with pose ranks for trajectory smoothness, permutation invariance, and spatial memory across revisits. Third, unified 3D rendering guidance injects point-cloud or 3D Gaussian Splatting (3…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.39578v1

### [EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS](https://arxiv.org/abs/2612.39566v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-23T17:27:58Z
- **更新判定：** 真正新增
- **核心内容：** Densification decides where the primitives of a radiance field are spent, yet 3D Gaussian Splatting (3DGS) still places them by heuristics on existing primitives. Error maps show where a reconstruction is wrong, but not at what depth along the pixel rays. Computed tomography (CT) resolves the same ambiguity for X-ray projections by reconstructing a volume from many views. We introduce EViL, a densification method that follows this idea by maintaining a tomographically reconstructed 3D error volume in the loop. The error volume is fitted to the per-pixel training loss of every iteration. Gaussians are then densified according to the error the volume projects onto them and their positional gradients. At equal primitive budgets, EViL improves over 3DGS-MCMC and per-pixel error-aware densification. This in-the-loop reconstruction is enabled by Lagrangian-CT, a new cone-beam CT framework with exact ray integration of ellipsoidal primitives, a sorting-free tile-based differentiable renderer…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.39566v1

### [Source-Face Authenticity Detection for 3D Gaussian Heads Reconstructed from a Single Portrait: A Benchmark and Dedicated Detector](https://arxiv.org/abs/2608.23984v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-23T14:52:35Z
- **更新判定：** 实质修订
- **核心内容：** Recent advances in single-image 3D Gaussian head reconstruction have enabled highly realistic and freely renderable digital heads from a single portrait. However, reconstruction and rendering can weaken the forgery traces in the source portrait, making the resulting 3D face difficult to classify whether its underlying face is real or fake, and thereby posing risks to identity authentication and face privacy. To study this problem, we introduce the first large-scale benchmark for this task by collecting real portraits and fake portraits from multiple sources and evaluate representative existing detectors on this benchmark, revealing their lack of explicit mechanisms for retaining fine-grained information and maintaining feature consistency across rendered views. To directly address these two limitations, we propose a detector trained with a two-stage strategy. In Stage I, masked autoencoding encourages the visual backbone to retain the fine-grained appearance information required for l…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2608.23984v2

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T19:48:11Z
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
- **发布时间/更新时间：** 2026-12-23T17:07:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Cross-vendor 3D Gaussian Splatting trainer - video to splat to mesh, Vulkan or CUDA.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/harry7557558/spirula-studio

### [jonggul2/InstantGS](https://github.com/jonggul2/InstantGS)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:50:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code for "InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jonggul2/InstantGS

### [MrNeRF/lichtfeld-blender-plugin](https://github.com/MrNeRF/lichtfeld-blender-plugin)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T22:41:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian Splatting in Blender: train 3D Gaussian Splats from your Blender scene with LichtFeld Studio and import splats from the LichtFeld Portal.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MrNeRF/lichtfeld-blender-plugin

### [charles-masse/Maya-CameraArray](https://github.com/charles-masse/Maya-CameraArray)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T15:29:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A renderer-agnostic plugin for Maya that creates an array of cameras for the purpose of training Gaussian Splatting.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/charles-masse/Maya-CameraArray

### [Benevision/SplatWork](https://github.com/Benevision/SplatWork)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T16:38:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Make, train, view and edit 3D Gaussian splats on your own Mac, iPhone and Linux GPU machines — native Metal trainer and renderer, CUDA worker, multi-device block training.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Benevision/SplatWork

### [gegezong/dara](https://github.com/gegezong/dara)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:45:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** DARA: Dual-Axis Rendering-Aware Feature Aggregation for Open-Vocabulary Scene Understanding in 3D Gaussian Splatting. A training-free framework featuring reliable feature association and query-conditioned graph-cut refinement for accurate 3D localization and segmentation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/gegezong/dara

### [KuoFengYuan/lichtfeld-capture-bridge](https://github.com/KuoFengYuan/lichtfeld-capture-bridge)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T06:07:45Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** LichtFeld Studio plugin for photos, videos and 360° captures, from reconstruction to Gaussian splat training.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KuoFengYuan/lichtfeld-capture-bridge

### [POBIM/po3dgs-web](https://github.com/POBIM/po3dgs-web)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T06:05:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source in-browser Photo/Video-to-3D Gaussian Splatting (Rust WASM + WebGPU SfM & Trainer + TypeScript SDK)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/POBIM/po3dgs-web

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:39:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [White-YC/GaussianSelector](https://github.com/White-YC/GaussianSelector)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:41:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Project page of "GaussianSelector: Lightweight Human-Guided Object Selection in 3D Gaussian Splatting with Graph Optimization"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/White-YC/GaussianSelector

### [damanimc/Blitz](https://github.com/damanimc/Blitz)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T19:40:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Fast self-contained C++/CUDA 4D Gaussian Splatting (4DGS) reconstruction, training, and editing studio
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/damanimc/Blitz

### [S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1)

- **主题：** 动态与4D
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-23T16:31:39Z
- **更新判定：** 真正新增
- **核心内容：** Drones routinely survey the same area at different times of day. We aim to reconstruct such a scene once and re-render it at any time within the captured span, with cast shadows that follow the sun. This requires an albedo with minimal cast-shadow contamination and a sun direction determined by time rather than fitted to the pixels: methods that absorb changing light into a flexible sky or a per-image appearance code can reproduce the inputs while leaving the sun non-physical, so relighting to a new time can fail. Our key idea is that this variation is itself the signal: because a surface keeps one albedo across flights, factoring out its time-invariant contribution leaves a shadow trace that reveals the sun through its motion over time. Matching this trace to the shadows predicted by the geometry recovers a time-indexed solar trajectory without GPS or provided sun-direction metadata, while a fit-quality diagnostic flags potentially unreliable calibrations. S$^3$C-GS then fixes this s…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.39461v1

### [zju3dv/PhysStudio](https://github.com/zju3dv/PhysStudio)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:40:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A vibe-coded world simulator for recreating and exploring physics-based animation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zju3dv/PhysStudio

### [imgengineer/splatax](https://github.com/imgengineer/splatax)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T01:52:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance JAX, Flax NNX, Pallas Mosaic GPU, and CuTe DSL library for differentiable Gaussian Splatting with a gsplat-compatible API (3DGS, 2DGS, 3DGUT, LiDAR, 4DGS)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/imgengineer/splatax

### [chanchoen/phase_reconstruction](https://github.com/chanchoen/phase_reconstruction)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T23:57:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Fast end-to-end 3D reconstruction from images and videos using C++ and Vulkan. Structure from Motion (SfM), depth estimation, and 3D Gaussian Splatting (3DGS).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/chanchoen/phase_reconstruction

### [l646773422/3dgs-radar](https://github.com/l646773422/3dgs-radar)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T05:40:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Daily automated 3DGS / 4DGS research, open-source ecosystem, and engineering radar.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/l646773422/3dgs-radar

### [MiguelPeFr/MiguelPeFr.github.io](https://github.com/MiguelPeFr/MiguelPeFr.github.io)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T22:10:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Notes on 4DGS, 3DGS and agent harnesses
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MiguelPeFr/MiguelPeFr.github.io

### [mathzhuang/mobile-4dgs-demo](https://github.com/mathzhuang/mobile-4dgs-demo)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T16:32:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Splat Studio | Interactive 3DGS and 4DGS scene gallery
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mathzhuang/mobile-4dgs-demo

### [ziplab/ZPressor](https://github.com/ziplab/ZPressor)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:56:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [NeurIPS 2025] ZPressor: Bottleneck-Aware Compression for Scalable Feed-Forward 3DGS
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ziplab/ZPressor

### [jo-chemla/3dtiled-to-3dtiles](https://github.com/jo-chemla/3dtiled-to-3dtiles)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T22:58:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Utilities to convert HLOD tiled 3D formats (like ptc COPC, 3dgs RAD etc) to OGC-3D-tiles by reusing underlying hierarchy for faster reprocessing - purely translation of hierarchy metadata and underlying geometry)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jo-chemla/3dtiled-to-3dtiles

### [Pack SplatEditSdf data on a single texture and re-use them between SplatMeshes (#527) * Pack SplatEditSdf data on a single texture and re-use them between SplatMeshes * Fix type in SplatAccumulator options and export SplatEditsSdfTexture * Let SplatAccumulator traverse scene graph once and determine localEdits for SplatMeshes](https://github.com/sparkjsdev/spark/commit/e96cf281398764fe97f111a326486171d240a9ea)

- **主题：** 几何/材质/光照
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-23T15:03:29Z
- **更新判定：** 代码实质更新
- **核心内容：** Pack SplatEditSdf data on a single texture and re-use them between SplatMeshes (#527) * Pack SplatEditSdf data on a single texture and re-use them between SplatMeshes * Fix type in SplatAccumulator options and export SplatEditsSdfTexture * Let SplatAccumulator traverse scene graph once and determine localEdits for SplatMeshes
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [tuallen/GOFish](https://github.com/tuallen/GOFish)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:55:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** GOFish reconstructs simulation-ready 3D digital twins directly from fisheye imagery, combining photorealistic Gaussian Splatting over the camera's full field of view with an aligned mesh for collisions.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tuallen/GOFish

### [sakorman/3dgs-mesh-compare](https://github.com/sakorman/3dgs-mesh-compare)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:00:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 同一组真实照片，对比 3DGS 与传统 Stereo + Poisson Mesh 的重建效果、浏览器性能和资源成本。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sakorman/3dgs-mesh-compare

### [cameornh/bardo](https://github.com/cameornh/bardo)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T05:08:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A gaussian splatting / sdf physics sandbox
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cameornh/bardo

### [gh26550/world_GS2](https://github.com/gh26550/world_GS2)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T03:02:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Current prompt-to-room mesh-guided 3DGS pipeline, reproducible environment records and Unity coordinate export
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/gh26550/world_GS2

### [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T08:01:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SfM, MVS, visual-inertial SLAM, 3D Gaussian Splatting and map-based localization in Rust
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rsasaki0109/visloc-rs

### [luohongk/Embodied-AI-Daily](https://github.com/luohongk/Embodied-AI-Daily)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T03:55:14Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 📚这个仓库是在arxiv上收集的有关VLN，VLA，World Model，SLAM，Gaussian Splatting,非线性优化等相关论文。每天都会自动更新！issue区域是最新10篇论文
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/luohongk/Embodied-AI-Daily

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:13:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [guiwangAI/HLCU](https://github.com/guiwangAI/HLCU)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:12:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Heterogeneity-Guided Local Consensus Gaussian Splatting for Underwater Reconstruction and Rendering
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/guiwangAI/HLCU

### [edhuang1/R-Splatting](https://github.com/edhuang1/R-Splatting)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:44:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** R-Splatting: From Restoration to Reconstruction — Rethinking 3D Gaussian Splatting for Underwater Scenes
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/edhuang1/R-Splatting

### [Fanwu-long/spatial-imc](https://github.com/Fanwu-long/spatial-imc)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:43:03Z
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
- **发布时间/更新时间：** 2026-12-24T02:00:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [Andrymar02/ProgettoAML](https://github.com/Andrymar02/ProgettoAML)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:27:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pose-agnostic anomaly detection con Gaussian Splatting: SplatPose + difetti sintetici (AML 2026)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Andrymar02/ProgettoAML

### [ChenHongshan333/cp4281-as1](https://github.com/ChenHongshan333/cp4281-as1)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T05:43:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** CP4281 (AI for Graphics, AY26/27 Sem 1) Assignment 1. 3D Gaussian Splatting from photos on a laptop RTX 4060: COLMAP camera recovery + gsplat, four scenes including a self-captured one.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ChenHongshan333/cp4281-as1

### [2wrd6/multimodal-indoor-reconstruction](https://github.com/2wrd6/multimodal-indoor-reconstruction)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T05:20:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 多模态传感技术课程设计：基于手机视觉与 IMU 融合及 3DGS 的室内场景三维重建
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/2wrd6/multimodal-indoor-reconstruction

### [ry-yoshida-dev/CameraParameter](https://github.com/ry-yoshida-dev/CameraParameter)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T01:15:33Z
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
- **发布时间/更新时间：** 2026-12-23T16:11:22Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This is a project on 3D reconstruction of ceramics based on an improved 3DGS method.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/timeDNAtime/S2A-GS

### [JamChaos/InsSplat](https://github.com/JamChaos/InsSplat)

- **主题：** 少视角与前馈
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:38:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code for paper “InstanceSplat: Instance-Aware Feed-Forward 3D Gaussian Splatting for Scene Understanding“
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合减少采集成本、缩短建模周期或探索前馈式重建。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/JamChaos/InsSplat

### [RuyeRuye/UnitySplatCollision](https://github.com/RuyeRuye/UnitySplatCollision)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T08:00:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A collision-only Unity package for Gaussian splatting scenes. It loads SuperSplat SVOs and performs SVO-based spatial/collision queries—independent of Unity Physics and without rendering splats—to enable walk/fly navigation, layered placement, Unity APIs, and editor previews.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/RuyeRuye/UnitySplatCollision

### [longxiang-ai/awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:03:29Z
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
- **发布时间/更新时间：** 2026-12-24T02:13:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source web graphics engine built on WebGPU and WebGL2
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/playcanvas/engine

### [jaccen/Awesome-Gaussian-Skills](https://github.com/jaccen/Awesome-Gaussian-Skills)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T14:55:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 1000+ arXiv-verified 3DGS methods · 15 AI agent skills · MCP server (34 tools) · open ebook — the AI-native entry to 3D Gaussian Splatting research
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jaccen/Awesome-Gaussian-Skills

### [Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@ddfa6430da142f7c030c7e929fc0a21b251cc538/dist/spark.module.js)](https://github.com/sparkjsdev/spark/commit/9beee2f3fb68940ea85e60d4a895f2d7e0ee9634)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-23T15:06:25Z
- **更新判定：** 代码实质更新
- **核心内容：** Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@ddfa6430da142f7c030c7e929fc0a21b251cc538/dist/spark.module.js)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [Read the file magic from the array view in getSplatFileType (#529) getSplatFileType built its DataView over fileBytes.buffer, so a Uint8Array view at a non-zero byteOffset was detected from the wrong bytes. Use the view range, and return undefined for input shorter than a magic number instead of throwing a RangeError.](https://github.com/sparkjsdev/spark/commit/6dffe7559d25f62d883174fc6f375295c83c45c9)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-23T15:04:25Z
- **更新判定：** 代码实质更新
- **核心内容：** Read the file magic from the array view in getSplatFileType (#529) getSplatFileType built its DataView over fileBytes.buffer, so a Uint8Array view at a non-zero byteOffset was detected from the wrong bytes. Use the view range, and return undefined for input shorter than a magic number instead of throwing a RangeError.
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [Introduce sortPrecision option for SparkRenderer for float16 sorting (#510)](https://github.com/sparkjsdev/spark/commit/f65261fb69accfc4bc433811914b62d17452fa3c)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-23T15:03:50Z
- **更新判定：** 代码实质更新
- **核心内容：** Introduce sortPrecision option for SparkRenderer for float16 sorting (#510)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [ruby898/snowfall-card](https://github.com/ruby898/snowfall-card)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:41:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 🎄 纯 WebGL2 3D 高斯泼溅（Gaussian Splatting）可交互圣诞贺卡｜星尘粒子凝聚、小动物伴舞、Web Audio 欢快圣诞音乐、零依赖单文件
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ruby898/snowfall-card

### [laurigates/shoreline-recon](https://github.com/laurigates/shoreline-recon)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T06:32:14Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Water-aware photogrammetry and Gaussian splatting for shoreline structures
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/laurigates/shoreline-recon

### [Favio8/keepspace](https://github.com/Favio8/keepspace)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T08:06:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source, local-first 3D Gaussian Splatting spatial memory album built to last a decade (Intel iGPU friendly + Android/Tablet offline viewer)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Favio8/keepspace

### [wilsonmcfee/darilux-viewer](https://github.com/wilsonmcfee/darilux-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:51:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Darilux Studio — interactive 3D Gaussian splat viewer template build
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wilsonmcfee/darilux-viewer

### [ambbasa/clawmancer](https://github.com/ambbasa/clawmancer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:52:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Clawmancer — 3D Pixel-Art Gaussian Splat Claw Machine x Auto-Battler Defense
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ambbasa/clawmancer

### [5undura/FloorSplat](https://github.com/5undura/FloorSplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:18:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Indoor walkthrough videos or photos → one building-wide 3D Gaussian Splatting model. No floor plan needed; sections are placed and joined automatically.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/5undura/FloorSplat

### [AndriiShramko/shramko-gigasplat](https://github.com/AndriiShramko/shramko-gigasplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:17:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Detail where people look: open-source orchestrator for huge, detail-controlled 3D Gaussian Splatting worlds from one image, photos or a 3DGS scan via the World Labs Atlas API and Blender. Camera planner, checks of every generated view, budget-safe batches, PLY/SPZ/SOG/RAD. Early: first real runs done, no finished world yet.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/AndriiShramko/shramko-gigasplat

### [stevenhuynh87/khanhnam-3dgs-nav](https://github.com/stevenhuynh87/khanhnam-3dgs-nav)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T06:29:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Đề tài phát triển giải thuật và mô hình học máy cho planning an toàn trên bản đồ 3D Gaussian Splatting có nhãn ngữ nghĩa, chỉ dùng simulation trên GPU của trường (không robot, camera, LiDAR hay mua thiết bị).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/stevenhuynh87/khanhnam-3dgs-nav

### [GakuFujiwara/3dgs-webxr-exhibition](https://github.com/GakuFujiwara/3dgs-webxr-exhibition)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:48:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Meta Quest 3 WebXR 3D Gaussian Splatting exhibition viewer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/GakuFujiwara/3dgs-webxr-exhibition

### [373-A/campus-spatial-platform](https://github.com/373-A/campus-spatial-platform)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:54:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Full-stack Spatial Content & VR/3D/Gaussian Splatting Platform (Three.js/WebGL + WASM + MiniProgram) with Grok AI integration roadmap
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/373-A/campus-spatial-platform

### [Deeps-Touch/3DGS1224_Bird-Nest_v0.1](https://github.com/Deeps-Touch/3DGS1224_Bird-Nest_v0.1)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:27:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS 1224 Bird-Nest v0.1 (SuperSplat standalone viewer)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Deeps-Touch/3DGS1224_Bird-Nest_v0.1

### [caballerodelespejo123-netizen/ToolsPortal](https://github.com/caballerodelespejo123-netizen/ToolsPortal)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T01:58:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 独立桌面与跨端软件交互展台 — WebGL 3DGS 高斯泼溅粒子背景 + 3D 浮雕 Bento 展台（纯静态零构建）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/caballerodelespejo123-netizen/ToolsPortal

### [junharyu/lachesis](https://github.com/junharyu/lachesis)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T01:55:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Mitigating SM-Level Load Imbalance in 3D Gaussian Splatting on GPUs
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/junharyu/lachesis

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T01:55:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [agiatdonguri/gauss-splatting-demo](https://github.com/agiatdonguri/gauss-splatting-demo)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T01:51:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Web demo showcasing my implementation of Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/agiatdonguri/gauss-splatting-demo

### [Deeps-Touch/v1so-splat](https://github.com/Deeps-Touch/v1so-splat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T19:01:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 丰川祥子头壳 3DGS 高斯泼溅 V1sO · SuperSplat Viewer 单文件网页（WebGL2/WebGPU）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Deeps-Touch/v1so-splat

### [awesome-os/demos](https://github.com/awesome-os/demos)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T16:12:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Sparse no-cone monorepo of standalone Awesome-OS architecture demos (PDP-11/40, Phosphor 3D Task Manager, VisBuf/ORCA/3DGS Graphics)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/awesome-os/demos

### [KusMar00/camera-sonar-3dgs](https://github.com/KusMar00/camera-sonar-3dgs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T15:20:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KusMar00/camera-sonar-3dgs

### [ntworm/splatdeck](https://github.com/ntworm/splatdeck)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T06:30:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Opens Gaussian splatting captures in the browser, moves a camera through them and puts light, fog, lines, expansion and glitch on their points. Played by MIDI, records up to 4K.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ntworm/splatdeck

### [q103413/AI-STUDIO-SaaS](https://github.com/q103413/AI-STUDIO-SaaS)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T16:37:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 综合 AI STUDIO AGENT SaaS + 专业前沿技术实验室。既保留商业化图片、视频和 Agent 业务，又通过 3DGS、3D、Astra、多模态等功能形成独特的产品竞争力。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/q103413/AI-STUDIO-SaaS

### [Bump dist build](https://github.com/sparkjsdev/spark/commit/ddfa6430da142f7c030c7e929fc0a21b251cc538)

- **主题：** 其他
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-23T15:06:25Z
- **更新判定：** 代码实质更新
- **核心内容：** Bump dist build
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [1207koo/gaussian_blending](https://github.com/1207koo/gaussian_blending)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T05:51:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [AAAI 2026] Gaussian Blending: Rethinking Alpha Blending in 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/1207koo/gaussian_blending

### [manycoretech/egs](https://github.com/manycoretech/egs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:12:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Mirror
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/manycoretech/egs

### [Splattr-app/gaussian-converter](https://github.com/Splattr-app/gaussian-converter)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:04:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting conversion tool
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Splattr-app/gaussian-converter

### [kaushikb258/Real2Sim-SAM3D](https://github.com/kaushikb258/Real2Sim-SAM3D)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:28:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SAM 3D and 3DGS assets, MuJoCo pick-and-place simulation, and demonstration collection for future VLA policies.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kaushikb258/Real2Sim-SAM3D

### [olicy666/Nuxel](https://github.com/olicy666/Nuxel)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:04:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Nuxel v2.0 — The Interaction-Native 3D World Representation for Physical AI (334-byte canonical physical brain between VLMs, 3DGS & MuJoCo)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/olicy666/Nuxel

### [hung-mecha/ComfyUI-SplatKit-World](https://github.com/hung-mecha/ComfyUI-SplatKit-World)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T02:07:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn one image or prompt into a walkable 3D Gaussian splat world in ComfyUI, fully local, with MoGe depth and Wan fly-throughs.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/hung-mecha/ComfyUI-SplatKit-World

### [pansan0404/rokehan-sim](https://github.com/pansan0404/rokehan-sim)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T07:37:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian Splatting のモデルの中で構図を試す、ロケハン用の撮影シミュレーター
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/pansan0404/rokehan-sim

### [Alpineotter-boku/scene-memory](https://github.com/Alpineotter-boku/scene-memory)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T06:42:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Virtual memories in film-location digital twins (3DGS) - HCI Korea demo
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Alpineotter-boku/scene-memory

### [StoneHub/splat-tools](https://github.com/StoneHub/splat-tools)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T04:00:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Browser-first Gaussian splat tools hub (tools.monroes.space): /merge, /flight, /inspect
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/StoneHub/splat-tools

### [f1845232372-lab/3dgs-rover-planning-control](https://github.com/f1845232372-lab/3dgs-rover-planning-control)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-24T03:12:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/f1845232372-lab/3dgs-rover-planning-control

### [Hregl/gs-env-nerf-emitter](https://github.com/Hregl/gs-env-nerf-emitter)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T16:51:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS environment emitter validation on the NeRF Emitter Head scene
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Hregl/gs-env-nerf-emitter

### [michael-031/calorie-scanner-backend](https://github.com/michael-031/calorie-scanner-backend)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T15:44:29Z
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
| arXiv | ok: 5 |
| GitHub | ok: 78 |
| Hugging Face | ok: 0 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 0 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 5/5 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

