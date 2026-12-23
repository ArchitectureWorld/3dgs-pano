---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-22T08:18:51Z
window_end_utc: 2026-12-23T08:08:52Z
generated_at_utc: 2026-12-23T08:08:52Z
item_count: 80
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-23

**统计窗口：** 2026-12-22T08:18:51Z — 2026-12-23T08:08:52Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **80** 项去重后的有效线索：真正新增论文 **8** 项、实质论文修订 **4** 项、代码/版本/项目更新 **67** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting](https://arxiv.org/abs/2612.37051v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis](https://arxiv.org/abs/2612.37198v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v1) | 真正新增 | arXiv | R1/E0 | P0 |

## 分类详述

### [SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting](https://arxiv.org/abs/2612.37051v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T13:37:52Z
- **更新判定：** 真正新增
- **核心内容：** A Gaussian with zero gradient can still move under Adam because its momentum persists. This motion complicates sparse optimization in Gaussian splatting, where the renderer needs the geometry to decide which Gaussians are visible. We introduce \textbf{\method{}}, which represents each geometric parameter by the value it would approach if all future gradients vanished. In these \emph{equilibrium coordinates}, the renderer can test visibility without updating inactive geometry. Rendering from the new coordinates changes the gradients seen during training. We retain dense Adam for opacity to avoid premature pruning after resets and update spherical harmonic coefficients using only second moments. Across 11 public 3D Gaussian splatting scenes, \method{} in FP32 reduced mean training time from 1,024 to 844 seconds, with mean PSNR of 28.180 versus 28.135\,dB for dense Adam. On an aerial scene with 28.33 million Gaussians, \method{} with stochastically rounded BF16 appearance moments reduced…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.37051v1

### [LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T15:19:16Z
- **更新判定：** 真正新增
- **核心内容：** In embodied visual tracking (EVT), robots reason over scenes, target history, and actions to follow a language-specified person amid occlusions and distractors. Textual chain-of-thought (CoT) supports such reasoning at a decoding cost; compact localization or target-selection outputs lack intermediate semantic supervision. We present LatentTrack, a structured latent CoT framework that represents scene analysis, history summary, tracking progress, and action reasoning with four role-specific latents. Given a target description and RGB observations, LatentTrack sequentially predicts and feeds back latents to generate trajectories without intermediate text. To train the model, we propose a two-stage strategy that learns a latent read/write interface before jointly optimizing role-wise semantic alignment and trajectory prediction with CoT supervision. We further introduce LaT-Bench, built from 3DGS reconstructions to evaluate tracking capabilities in real outdoor scenes. With monocular in…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.37273v1

### [Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T17:22:22Z
- **更新判定：** 真正新增
- **核心内容：** 3D Gaussian Splatting (3DGS) has emerged as a powerful scene representation for visual localization, enabling direct matching between 2D image keypoints and 3D Gaussian primitives as well as efficient rendering for pose refinement. Existing direct matching methods typically assign the center of a matched Gaussian to the query keypoint. However, a Gaussian represents a volumetric region, and its center generally differs from the observed scene point. That is to say, a correct Gaussian match can therefore yield an inaccurate 3D coordinate, compromising PnP-based pose estimation. To address this limitation, we propose ReCoLoc, a region-to-coordinate framework that explicitly separates region retrieval from point prediction by equipping Gaussian landmarks with query-conditioned coordinate functions. Specifically, contribution-weighted identity encoding aggregates multiview descriptors using Gaussian rendering contributions, yielding reliable regional identities for retrieval. Query-condit…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.37525v1

### [DriveReGen: Generating Driving Scenes as Gaussians in Reconstruction Space](https://arxiv.org/abs/2612.36641v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T09:36:05Z
- **更新判定：** 真正新增
- **核心内容：** Collecting real driving data is costly. Video models offer an alternative by generating driving scenes from text and layouts, yet they control these layouts only in 2D space and cannot ensure consistent geometry across frames and views. Recent methods generate Gaussian scenes from generated videos or video latents, but the reconstructed geometry may not fully match the generated appearance. General-scene methods instead generate in feed-forward reconstruction state space to jointly model geometry and appearance. However, metric driving layouts require scene-specific scale and decoder FOVs. We introduce DriveReGen, which generates driving scenes in reconstruction space with scene-specific scale and decoder fields of view for metric layout conditioning. Our two-stage layout control first aligns content with projected HD maps and actor tracks, then uses decoded calibration to encode metric layouts as reconstruction rays and depths. To directly constrain decoded outputs, Hierarchical Deco…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.36641v1

### [EARMS: Exploring Unknown Radio Fields via 3DGS-Guided Active Data Acquisition](https://arxiv.org/abs/2612.36877v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T11:58:24Z
- **更新判定：** 真正新增
- **核心内容：** Radio maps support reliable robot communication, but collecting measurements is costly. Active radio mapping improves map accuracy by selecting informative locations under a travel budget. Existing methods often separate data collection from model learning or rely on offline-trained priors. We propose EARMS, a framework that couples online Gaussian radio-field learning with active data acquisition. Using a 3D Gaussian Splatting-based representation, EARMS incrementally fits the current scene from mission-acquired received radio signal strength (RSS) measurements. An approximate expected information gain criterion guides measurement selection, and local TSP planning orders the selected locations to reduce travel distance. To accommodate the different time scales of planning and learning, EARMS maintains planning uncertainty asynchronously by accounting for measurements awaiting assimilation and recalibrating uncertainty when an updated model is published. Simulation and real-world UAV…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.36877v1

### [OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T09:27:17Z
- **更新判定：** 真正新增
- **核心内容：** Radiance fields are a data modality where an object is stored as a function of space. Recent encoders read that function directly to perform classification, retrieval, segmentation, and language-based tasks. A radiance field is commonly stored in one of two formats: Neural Radiance Fields (NeRFs) or 3D Gaussian Splatting (3DGS). These formats exhibit a different trade-off between memory footprint and rendering speed: NeRFs are memory-efficient but slow to render, whereas 3DGS enable fast rendering at a substantially higher memory cost. Existing encoders can process only one format, i.e., a model trained on NeRF weights does not read Gaussian primitives, and vice versa. Yet, the two formats can be trained on the same rendered views of an object. Thus, they differ in the representation used to model the object, not in the object they encode. OneField is an encoder that maps both formats into a common embedding space, aligned across formats by a contrastive objective, and with a shared d…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.36625v1

### [Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes](https://arxiv.org/abs/2612.21437v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T08:19:01Z
- **更新判定：** 实质修订
- **核心内容：** 4D Gaussian Splatting (4DGS) enables high-quality dynamic novel-view synthesis with real-time rendering, yet reconstruction remains slow due to large-scale spatiotemporal optimization. Existing 4DGS methods largely rely on iteration-intensive first-order optimizers such as Adam. Although recent work has explored second-order optimization to accelerate static 3DGS, extending them to 4DGS is non-trivial: global solvers are prohibitively expensive, whereas attribute-wise local solvers ignore structured couplings induced by motion and temporal visibility. To this end, we present Fast4DGS, a structure-aware second-order optimization framework for efficient 4DGS reconstruction. Our observation is that the local Hessian of each dynamic Gaussian exhibits a clear block structure, with dominant second-order interactions concentrated within a few parameter groups and weaker interactions across groups. We therefore partition each Gaussian parameters into compact blocks and solve the resulting loc…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.21437v2

### [Flow Distillation Sampling: Regularizing 3D Gaussians with Pre-trained Matching Priors](https://arxiv.org/abs/2502.07615v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T15:23:37Z
- **更新判定：** 实质修订
- **核心内容：** 3D Gaussian Splatting (3DGS) has achieved excellent rendering quality with fast training and rendering speed. However, its optimization process lacks explicit geometric constraints, leading to suboptimal geometric reconstruction in regions with sparse or no observational input views. In this work, we try to mitigate the issue by incorporating a pre-trained matching prior to the 3DGS optimization process. We introduce Flow Distillation Sampling (FDS), a technique that leverages pre-trained geometric knowledge to bolster the accuracy of the Gaussian radiance field. Our method employs a strategic sampling technique to target unobserved views adjacent to the input views, utilizing the optical flow calculated from the matching model (Prior Flow) to guide the flow analytically calculated from the 3DGS geometry (Radiance Flow). Comprehensive experiments in depth rendering, mesh reconstruction, and novel view synthesis showcase the significant advantages of FDS over state-of-the-art methods.…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2502.07615v2

### [OmniCone: Beyond Dense Depth with Compact Panoramic Geometry for Lightweight Omnidirectional Autonomous Flight](https://arxiv.org/abs/2612.33360v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T12:40:35Z
- **更新判定：** 实质修订
- **核心内容：** We present OmniCone, a framework for omnidirectional flight on small aerial robots. A single compact panoramic free-space field supports local guidance, trajectory generation, and verification. For each angular cone, an ordinal survival function estimates the probability that free space extends to a queried distance. We reduce swept-volume containment in this field to one distance comparison per intersected cone and bound the additional clearance required by finite angular and radial resolution. From four fisheye images, a network predicts the field and proposes stopping trajectories using 2.8\,GMAC per frame. A verification-aware loss penalizes candidates that exceed the predicted bounds. We train the network solely on simulated scenes and public panoramas and deploy it without fine-tuning on the test scenes. We conducted real-world flight experiments in a parking garage and building passages unseen during training. Our quadrotor flew safely at speeds up to 3.1\,m/s. On board, a sing…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.33360v2

### [VGGT-X: From Scalable 3D Foundation Model Inference to COLMAP-Free Gaussian Splatting](https://arxiv.org/abs/2509.25191v3)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T09:05:52Z
- **更新判定：** 实质修订
- **核心内容：** Reconstructing 3D scenes from dense, uncalibrated images with 3D Gaussian Splatting (3DGS) often relies on slow and brittle Structure-from-Motion (SfM) initialization. Feed-forward 3D Foundation Models (3DFMs) directly predict camera poses and dense depth maps, but scaling to hundreds or thousands of views poses two challenges: cross-view attention exceeds single-GPU memory, and residual pose errors misalign photometric supervision, degrading novel view synthesis. We introduce VGGT-X, a three-stage framework for scalable, COLMAP-free 3DGS reconstruction. First, VGGT-X distributes VGGT-$Ω$ cross-view attention across GPUs using context and sequence parallelism without approximation. At 1,024 frames, it reduces per-GPU memory use by 65% and achieves a $5.85\times$ inference speedup. With four NVIDIA H20 GPUs, it increases inference capacity from 1,920 to 6,400 frames. Second, before depth back-projection, Correspondence-Weighted Camera Global Alignment combines density-weighted pairwise…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2509.25191v3

### [Skip exit handlers when a headless run ends (#586) The GPU device and instance live in statics, so they are still alive when main returns. The NVIDIA driver's exit handler then tears the driver down while its own worker threads run, which occasionally segfaults in libnvidia-glvkspirv after training has finished. A headless run now flushes stdout and stderr and ends with _exit.](https://github.com/ArthurBrussee/brush/commit/f0c682ccd370c4d1b7fa6ef60c02531587de82d2)

- **主题：** 训练与优化
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-22T14:24:24Z
- **更新判定：** 代码实质更新
- **核心内容：** Skip exit handlers when a headless run ends (#586) The GPU device and instance live in statics, so they are still alive when main returns. The NVIDIA driver's exit handler then tears the driver down while its own worker threads run, which occasionally segfaults in libnvidia-glvkspirv after training has finished. A headless run now flushes stdout and stderr and ends with _exit.
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:31:39Z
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
- **发布时间/更新时间：** 2026-12-23T01:38:58Z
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
- **发布时间/更新时间：** 2026-12-22T22:04:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code for "InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jonggul2/InstantGS

### [POBIM/po3dgs-web](https://github.com/POBIM/po3dgs-web)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:08:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source in-browser Photo/Video-to-3D Gaussian Splatting (Rust WASM + WebGPU SfM & Trainer + TypeScript SDK)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/POBIM/po3dgs-web

### [KuoFengYuan/lichtfeld-capture-bridge](https://github.com/KuoFengYuan/lichtfeld-capture-bridge)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:51:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** LichtFeld Studio plugin for photos, videos and 360° captures, from reconstruction to Gaussian splat training.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KuoFengYuan/lichtfeld-capture-bridge

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:40:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)

- **主题：** 动态与4D
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T16:29:04Z
- **更新判定：** 真正新增
- **核心内容：** Dynamic 3D Gaussian Splatting (3DGS) is becoming an important representation for dynamic scene rendering and reusable 3D content. Yet most existing dynamic-scene resources are released as videos or synchronized multi-view observations rather than as native Gaussian assets. This limits their utility for asset-level studies, where researchers operate directly on reconstructed dynamic Gaussian primitives and would otherwise need to introduce an additional reconstruction and export stage before any asset-level study can begin. We present DyGS-Dataset, a native dynamic 3DGS dataset in which each sequence is represented as a temporally organized collection of explicit per-frame Gaussian assets. DyGS-Dataset is built through a two-stage pipeline: we first reconstruct a temporally coherent anchor-based teacher sequence and then convert each frame into standard native 3DGS primitives. This design preserves strong visual quality while improving the temporal stability of the released assets. In…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.37418v1

### [imgengineer/splatax](https://github.com/imgengineer/splatax)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T04:33:08Z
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
- **发布时间/更新时间：** 2026-12-23T06:12:13Z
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
- **发布时间/更新时间：** 2026-12-23T05:42:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Daily automated 3DGS / 4DGS research, open-source ecosystem, and engineering radar.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/l646773422/3dgs-radar

### [Justike001/4DGSOnUnity](https://github.com/Justike001/4DGSOnUnity)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T02:38:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 4D Gaussian Splatting on Unity 6 XR: spatial album, passthrough, walk-through portal into a reconstructed dorm with 4DGS characters
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Justike001/4DGSOnUnity

### [3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis](https://arxiv.org/abs/2612.37198v1)

- **主题：** 压缩与轻量化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-22T14:42:27Z
- **更新判定：** 真正新增
- **核心内容：** Recent advances in 3D scene synthesis based on Neural Radiance Fields (NeRF) and 3D Gaussian Splatting (3DGS) raise concerns about their potential misuse in fraudulent operations, such as deepfake crimes involving photorealistic yet malicious face swapping and scene manipulation. To counter this threat, we first ask whether rendered imagery carries an intrinsic spectral characteristic that separates it from camera-captured photographs. Our analysis across various NeRF/3DGS methods reveals that rendered images exhibit broad and variable spectral discrepancies, enabling reliable real-vs-rendered classification. Second, building on these spectral cues, we demonstrate unmodified renders can be distinguished from manipulated ones across both NeRF and 3DGS editing methods. To this end, we propose the first approach for learning compact one-dimensional spectral distributions, dubbed 3D-Forensics, a lightweight spectral framework. On the real-vs-rendered task, our detector reaches a mean accu…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.37198v1

### [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T08:05:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance 3D Gaussian Splatting (3DGS) renderer for Three.js with WebGPU and WebGL2 support. Includes a converter to build streamable RAD or SOG scenes with multiple lods.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite

### [sakorman/3dgs-mesh-compare](https://github.com/sakorman/3dgs-mesh-compare)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T02:12:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 同一组真实照片，对比 3DGS 与传统 Stereo + Poisson Mesh 的重建效果、浏览器性能和资源成本。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sakorman/3dgs-mesh-compare

### [gh26550/world_GS2](https://github.com/gh26550/world_GS2)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T08:02:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Current prompt-to-room mesh-guided 3DGS pipeline, reproducible environment records and Unity coordinate export
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/gh26550/world_GS2

### [cameornh/bardo](https://github.com/cameornh/bardo)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T04:13:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A gaussian splatting / sdf physics sandbox
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cameornh/bardo

### [fdawnxl/GSCA-Net](https://github.com/fdawnxl/GSCA-Net)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T02:24:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** GSCA-Net is an end-to-end Transformer that converts 3D Gaussian Splatting reconstructions directly into physics-ready compound convex colliders, replacing the brittle mesh-extraction-then-decompose pipeline with a single robust and differentiable network.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/fdawnxl/GSCA-Net

### [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:41:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SfM, MVS, visual-inertial SLAM, 3D Gaussian Splatting and map-based localization in Rust
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rsasaki0109/visloc-rs

### [Draftmode25/FeedForward-for-LichtFeld-Studio](https://github.com/Draftmode25/FeedForward-for-LichtFeld-Studio)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:06:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FeedForward for LichtFeld Studio turns video and photos into COLMAP datasets for Gaussian splatting using LingBot-Map, VGGT-Omega or LoopMap.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Draftmode25/FeedForward-for-LichtFeld-Studio

### [Vadim200116/T-3DGS](https://github.com/Vadim200116/T-3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T15:37:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Removing Transient Objects for 3D Scene Reconstruction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Vadim200116/T-3DGS

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T02:12:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [ZizhuoLi/ReCoLoc](https://github.com/ZizhuoLi/ReCoLoc)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:51:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [ICLR 2027] Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZizhuoLi/ReCoLoc

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:58:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [Fanwu-long/spatial-imc](https://github.com/Fanwu-long/spatial-imc)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:42:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Multi-scene 3D reconstruction & 3DGS ingest engine: Two-Pass Clean BA, Depth Anything 3 (ICLR'26), CGRSB spectral bisection, Sim(3) submap fusion & FastAPI Binary .PLY service.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Fanwu-long/spatial-imc

### [CypressLi01/SpecGS](https://github.com/CypressLi01/SpecGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:41:39Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SpecGS: Frequency-guided 3D Gaussian Splatting for large-scale scene reconstruction.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/CypressLi01/SpecGS

### [tejaswi-jain2007/hawkvision](https://github.com/tejaswi-jain2007/hawkvision)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T05:25:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** AI-Powered 3D Environment Reconstruction & First-Person Exploration Platform (FastAPI, COLMAP, Depth-Anything-V2, 3D Gaussian Splatting, Three.js)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tejaswi-jain2007/hawkvision

### [linlianjiang/trace-gs](https://github.com/linlianjiang/trace-gs)

- **主题：** 少视角与前馈
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:08:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** TRACE-GS: On-Policy Trajectory Distillation with Privileged Geometric Conditioning for Sparse-View 3DGS Restoration (AAAI 2027)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合减少采集成本、缩短建模周期或探索前馈式重建。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/linlianjiang/trace-gs

### [Saqoosha/SplatShell](https://github.com/Saqoosha/SplatShell)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:29:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Native macOS app for viewing and editing huge 3D Gaussian Splatting scenes, built around SuperSplat
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Saqoosha/SplatShell

### [longxiang-ai/awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T03:59:11Z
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
- **发布时间/更新时间：** 2026-12-23T02:13:08Z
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
- **发布时间/更新时间：** 2026-12-23T01:58:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 1000+ arXiv-verified 3DGS methods · 15 AI agent skills · MCP server (34 tools) · open ebook — the AI-native entry to 3D Gaussian Splatting research
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jaccen/Awesome-Gaussian-Skills

### [nandometzger/metal-gauss](https://github.com/nandometzger/metal-gauss)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T05:28:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Metal-native differentiable 3D Gaussian Splatting for Apple Silicon: fused forward+backward rasterizer on PyTorch MPS, no CUDA anywhere.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nandometzger/metal-gauss

### [AndriiShramko/ShramkoGSFPV](https://github.com/AndriiShramko/ShramkoGSFPV)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:13:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source browser FPV drone simulator for 3D Gaussian Splatting scans (SuperSplat): quadcopter physics with Betaflight rates and PID, swept voxel collision with real crashes, EdgeTX radio over WebHID, gamepad or touch. WebGPU + PlayCanvas. Fly: gsfpv.flyreelstudio.eu
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/AndriiShramko/ShramkoGSFPV

### [Saqoosha/ghostline](https://github.com/Saqoosha/ghostline)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T04:37:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Recover FPV flight paths from goggle DVR on a 3DGS scan, and replay them
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Saqoosha/ghostline

### [affromero/splattie](https://github.com/affromero/splattie)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T17:20:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Generate rigged interactive 3D Gaussian assets for the web.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/affromero/splattie

### [laurigates/shoreline-recon](https://github.com/laurigates/shoreline-recon)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:55:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Water-aware photogrammetry and Gaussian splatting for shoreline structures
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/laurigates/shoreline-recon

### [BlenderAPI/render-labs](https://github.com/BlenderAPI/render-labs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T18:13:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Zero-dependency TypeScript graphics math kernels, UV solvers, OpenUSD LIVRPS, and 3D file header inspection tools built by BlenderAPI.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/BlenderAPI/render-labs

### [affromero/splattie-widget](https://github.com/affromero/splattie-widget)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T15:40:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Interactive rigged 3D Gaussian Splatting web component - like Rive/Lottie for 3D.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/affromero/splattie-widget

### [NickAcPT/vrchat-3d-capture](https://github.com/NickAcPT/vrchat-3d-capture)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T15:17:39Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An assortment of random bits and pieces that I use on my gaussian splatting workflow for VRChat.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/NickAcPT/vrchat-3d-capture

### [ruby898/snowfall-card](https://github.com/ruby898/snowfall-card)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:58:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 🎄 纯 WebGL2 3D 高斯泼溅（Gaussian Splatting）可交互圣诞贺卡｜星尘粒子凝聚、小动物伴舞、Web Audio 欢快圣诞音乐、零依赖单文件
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ruby898/snowfall-card

### [wilsonmcfee/darilux-viewer](https://github.com/wilsonmcfee/darilux-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T05:45:45Z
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
- **发布时间/更新时间：** 2026-12-23T07:19:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Clawmancer — 3D Pixel-Art Gaussian Splat Claw Machine x Auto-Battler Defense
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ambbasa/clawmancer

### [Jazzalar/bharati](https://github.com/Jazzalar/bharati)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:58:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** a gaussian splat of india's south pole station at antartica
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Jazzalar/bharati

### [Sarthak90210/splat-scanner](https://github.com/Sarthak90210/splat-scanner)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T05:56:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turns iPhone photos into 3D Gaussian splat maps on a Windows laptop
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Sarthak90210/splat-scanner

### [caballerodelespejo123-netizen/ToolsPortal](https://github.com/caballerodelespejo123-netizen/ToolsPortal)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T04:17:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 独立桌面与跨端软件交互展台 — WebGL 3DGS 高斯泼溅粒子背景 + 3D 浮雕 Bento 展台（纯静态零构建）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/caballerodelespejo123-netizen/ToolsPortal

### [AndriiShramko/shramko-gigasplat](https://github.com/AndriiShramko/shramko-gigasplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T04:02:45Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Detail where people look: open-source orchestrator for huge, detail-controlled 3D Gaussian Splatting worlds from one image, photos or a 3DGS scan via the World Labs Atlas API and Blender. Camera planner, checks of every generated view, budget-safe batches, PLY/SPZ/SOG/RAD. Early: first real runs done, no finished world yet.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/AndriiShramko/shramko-gigasplat

### [diegofornalha/meu-bot-video-generativo](https://github.com/diegofornalha/meu-bot-video-generativo)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T03:51:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Vídeo generativo do meu-bot: um vídeo a partir de uma frase, gerado por código (3DGS, ASCII, pixel art, combinado e sprite stacking). Instale colando o link em Módulos.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/diegofornalha/meu-bot-video-generativo

### [fumimatsu/fpv-course-kit](https://github.com/fumimatsu/fpv-course-kit)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T03:34:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Reconstruct FPV race courses from 360 video or 3DGS, review DVR gate passes and build local VelociDrone tracks. Python CLI and Codex skill.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/fumimatsu/fpv-course-kit

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T02:51:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [twatanabe-afk/3DGS-Web-Viewer](https://github.com/twatanabe-afk/3DGS-Web-Viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T01:46:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/twatanabe-afk/3DGS-Web-Viewer

### [achyut/google-to-digitaltwin](https://github.com/achyut/google-to-digitaltwin)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T01:14:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Bharatpur, Chitwan Nepal 3D Digital Twin — Google Maps references + OSM OGC 3D Tiles 1.1 + CesiumJS viewer + Colab Pro/Ultra Drone-to-3DGS notebook
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/achyut/google-to-digitaltwin

### [harangdrone/H-SpatialStudio](https://github.com/harangdrone/H-SpatialStudio)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T23:12:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Create 3DGS data
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/harangdrone/H-SpatialStudio

### [OnourImpram/tria-rs](https://github.com/OnourImpram/tria-rs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T22:19:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pure-Rust 3D engine and WebGPU/WASM renderer built as a modern alternative to Three.js (zero first-party unsafe, PBR, CSM, IBL, physics, 3DGS, shader graph)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OnourImpram/tria-rs

### [yyeboah/Awesome-Text-to-3D](https://github.com/yyeboah/Awesome-Text-to-3D)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T19:21:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A growing curation of Text-to-3D, Diffusion-to-3D works.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yyeboah/Awesome-Text-to-3D

### [MapMindAI/EasyGaussianSplatting](https://github.com/MapMindAI/EasyGaussianSplatting)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:38:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** From insta360/DJI to Gaussian Splatting Easy and Direct
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MapMindAI/EasyGaussianSplatting

### [CypressLi01/EffGS](https://github.com/CypressLi01/EffGS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:24:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** EffGS: Efficient and High-Fidelity Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/CypressLi01/EffGS

### [dodosann2024/island-stone-skipping](https://github.com/dodosann2024/island-stone-skipping)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:44:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 海岛打水漂 — Three.js + 3D Gaussian Splat interactive watercolor island
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/dodosann2024/island-stone-skipping

### [Alpineotter-boku/scene-memory](https://github.com/Alpineotter-boku/scene-memory)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T07:34:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Virtual memories in film-location digital twins (3DGS) - HCI Korea demo
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Alpineotter-boku/scene-memory

### [Hregl/gs-env-nerf-emitter](https://github.com/Hregl/gs-env-nerf-emitter)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:42:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS environment emitter validation on the NeRF Emitter Head scene
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Hregl/gs-env-nerf-emitter

### [Mugen3DDev/3dgs-interactive-visual-content](https://github.com/Mugen3DDev/3dgs-interactive-visual-content)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:22:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A technical perspective on 3D Gaussian Splatting for interactive visual
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Mugen3DDev/3dgs-interactive-visual-content

### [Deeps-Touch/3DGS-PLPro-B](https://github.com/Deeps-Touch/3DGS-PLPro-B)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:02:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS · PLPro — B 库｜备用 3D Gaussian Splatting 展示（GitHub Pages 在线查看器 + 上传模板）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Deeps-Touch/3DGS-PLPro-B

### [Deeps-Touch/3DGS-PLPro-A](https://github.com/Deeps-Touch/3DGS-PLPro-A)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T06:01:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS · PLPro — A 库｜武汉光谷科技会展中心 3D Gaussian Splatting 展示（GitHub Pages 在线查看器 + 上传模板）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Deeps-Touch/3DGS-PLPro-A

### [f1845232372-lab/3dgs-rover-planning-control](https://github.com/f1845232372-lab/3dgs-rover-planning-control)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-23T03:44:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/f1845232372-lab/3dgs-rover-planning-control

### [209816254a-png/shironoie-3dgs](https://github.com/209816254a-png/shironoie-3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T23:42:14Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/209816254a-png/shironoie-3dgs

### [haochuan1982/3DGS-enable](https://github.com/haochuan1982/3DGS-enable)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T23:41:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/haochuan1982/3DGS-enable

### [i-am-mushfiq/3dgs-brain-ct-visualisation](https://github.com/i-am-mushfiq/3dgs-brain-ct-visualisation)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T19:47:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian Splatting adapted for orthographic brain CT visualisation on consumer-class devices — thesis implementation
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/i-am-mushfiq/3dgs-brain-ct-visualisation

### [michael-031/calorie-scanner-backend](https://github.com/michael-031/calorie-scanner-backend)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T15:48:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FastAPI + Python ML/3DGS Pipeline C backend for AI Calorie & Nutrition Scanner
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/michael-031/calorie-scanner-backend

### [transient-3dgs/transient-3dgs.github.io](https://github.com/transient-3dgs/transient-3dgs.github.io)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T15:33:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/transient-3dgs/transient-3dgs.github.io

### [RhynoWu/celltower-top-3dgs](https://huggingface.co/spaces/RhynoWu/celltower-top-3dgs)

- **主题：** 其他
- **来源：** Hugging Face 交互演示
- **发布时间/更新时间：** 2026-12-22T23:00:27Z
- **更新判定：** 交互演示更新
- **核心内容：** 近期更新的交互演示；标签：static, region:us。
- **成熟度：** E1
- **是否开源：** 以页面许可为准
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 12 |
| GitHub | ok: 67 |
| Hugging Face | ok: 1 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 0 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 12/12 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

