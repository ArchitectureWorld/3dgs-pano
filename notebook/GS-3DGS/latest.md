---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-21T08:14:27Z
window_end_utc: 2026-12-22T08:18:51Z
generated_at_utc: 2026-12-22T08:18:51Z
item_count: 83
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-22

**统计窗口：** 2026-12-21T08:14:27Z — 2026-12-22T08:18:51Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **83** 项去重后的有效线索：真正新增论文 **9** 项、实质论文修订 **2** 项、代码/版本/项目更新 **72** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM](https://arxiv.org/abs/2612.34292v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.34987v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation](https://arxiv.org/abs/2612.34570v1) | 真正新增 | arXiv | R1/E0 | P0 |

## 分类详述

### [PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T11:41:55Z
- **更新判定：** 真正新增
- **核心内容：** Feed-forward Gaussian models reconstruct a 3D scene from a few photographs in one pass, but post-optimizing with sparse inputs leads to overfitting, because the learned prior is used only once at initialization. We present PriorGuard-GS (PGGS), a plug-and-play post-processing module that keeps the pretrained prior in the loop throughout optimization and adapts it to a new scene without retraining. Prior-Guided Geometry Adaptation updates the scene features with a shared geometry-focused low-rank transformation, and re-decodes them with the frozen pretrained decoder, so the prior shapes the geometry throughout optimization and the refined geometry remains an output of the pretrained decoder. Prior-Conditioned Compensation attaches separate rendering Gaussians to the decoded prior primitives, corrects their local geometry, decouples appearance from the prior, and adapts the scene capacity, so scene-specific detail is no longer bound to the pretrained feature layout. PGGS delivers large…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.34582v1

### [PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T11:25:53Z
- **更新判定：** 真正新增
- **核心内容：** Video generation and 4D Gaussian reconstruction provide complementary capabilities for modeling dynamic worlds: the former offers strong temporal priors but lacks explicit geometry and cross-view consistency, while the latter recovers a structured, renderable scene but struggles to infer continuous motion at unobserved times from sparse observations. We present PixWorld4D, a unified framework that combines video generation and 4D reconstruction. Given sparse observations from a monocular video, a shared video backbone jointly predicts RGB frames and optical flow, while a Gaussian head predicts depth and per-pixel 3D Gaussians. To establish consistent correspondences between generated pixels and a time-varying 3D scene representation, we propose Gaussian transport, which combines pixel correspondences from the generated flow with reconstructed depth to propagate Gaussians from observed times to target times. This transport converts generated pixel motion into explicit scene dynamics. T…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.34562v1

### [HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM](https://arxiv.org/abs/2612.34292v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T08:37:34Z
- **更新判定：** 真正新增
- **核心内容：** Underwater scattering, attenuation, weak texture, and limited visibility make cross-view depth estimation unreliable, even when incremental tracking remains feasible. In Gaussian SLAM, inconsistent depths can leave gaps or duplicate surfaces. We present HistGeo-SLAM, a monocular underwater Gaussian splatting SLAM system that decouples pose updates from historical geometry fusion. An underwater-adapted MASt3R front end maintains camera poses and local depth, while a covisibility memory retrieves earlier keyframes for multi-view depth inference with an adapted \OmegaModel{} model. The mapper aligns multi-view depth to the tracker scale and admits it only when confidence, cross-model depth agreement, and historical reprojection checks pass; rejected pixels retain valid front-end depth. Verified non-water depth initializes Gaussians, and a calibrated frozen-depth prior regularizes rendered depth and relative surface ordering. On four SeaThru-NeRF scenes and common valid MIMIR-UW targets,…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.34292v1

### [DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.34987v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T15:12:56Z
- **更新判定：** 真正新增
- **核心内容：** Dynamic Gaussian Splatting reconstructs time-varying scenes efficiently, but its renders do not indicate where predictions are likely to be inaccurate or where the training observations provide insufficient evidence. To study when the two failure modes separate and when they should be combined, we introduce DUET, a framework that attaches two post-hoc outputs to a frozen dynamic Gaussian reconstruction. One score estimates predictive error from model-derived uncertainty signals, and the other score measures observation support from training-view evidence. We evaluate each output against its corresponding task to understand whether predicting rendering error also reveals insufficient observation support. Across three backbones on DyCheck, the two signals capture different failure modes. The predictive error score is strong for ranking rendering error but weak in identifying lack of support, while the support score reaches $0.85$--$0.91$ AUROC against image-derived covisibility labels.…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.34987v1

### [NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation](https://arxiv.org/abs/2612.34570v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T11:35:50Z
- **更新判定：** 真正新增
- **核心内容：** Cutting deformable objects is common in daily life, but the resulting displacement discontinuities pose significant challenges for reduced-order simulation. We introduce NeuralCut, a novel data-free learning framework for reduced-order cut simulation of deformable 3D objects. NeuralCut uses neural skinning to represent full-space deformation in a compact subspace. To represent cut-induced displacement discontinuities, we develop a geometry-derived lifting-and-restriction formulation that augments spatial coordinates with a cut-dependent scalar lifting coordinate. This coordinate separates opposite sides of the cut while smoothly vanishing at its boundary, enabling discontinuous deformation across the cut and continuous deformation at the boundary. We learn the skinning fields through physics-informed self-supervision without costly full-space simulation trajectories. Our training objective minimizes expected potential energy estimated by cut-aware Monte Carlo importance sampling, prom…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.34570v1

### [3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T09:25:52Z
- **更新判定：** 真正新增
- **核心内容：** Gaussian Splatting enables realistic scene reconstruction and efficient rendering, but its appearance-based representation makes object-level interaction difficult. Inserting mesh objects offers a practical way to enrich these scenes with editable and interactive content. However, achieving consistent lighting remains challenging because Gaussian appearance does not explicitly describe the scene illumination. A single environment map cannot fully capture spatial lighting changes, while independently estimated HDR maps may have inconsistent brightness and colors. We propose a method that reconstructs a shared spatial lighting field from multiple HDR probes using virtual point lights (VPL). Semantic light-source constraints guide direct lighting, while additional point lights approximate indirect illumination. We first optimize light energy, then refine light colors while encouraging spatial consistency. The resulting lighting field supports mesh placement and movement, with material-aw…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.34372v1

### [CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.35100v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T16:08:04Z
- **更新判定：** 真正新增
- **核心内容：** Online dynamic scene reconstruction updates a 3D Gaussian scene frame by frame from multi-view videos under a tight per-frame time budget. At each frame, it must decide which Gaussians to update, how existing Gaussians move, and how new Gaussians are initialized. We observe that video codecs already answer these questions in 2D: when compressing a frame, a codec records which blocks cannot be predicted from earlier frames, where each block moved from, and which earlier content it refers to. Since multi-view videos are usually transmitted in compressed form, this information is available at decoding time with almost no extra computation. We present CodecSplat, which turns these codec records into 3D Gaussian updates through three contributions: (1) codec-evidence-driven update allocation, which uses prediction errors and coding modes to select Gaussians in regions that earlier frames cannot explain; (2) multi-view verified motion initialization, which combines per-view codec motion vec…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.35100v1

### [Latent Bridge Trajectory Distillation for 3D Super-Resolution](https://arxiv.org/abs/2612.34705v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T12:54:00Z
- **更新判定：** 真正新增
- **核心内容：** Synthesizing high-resolution (HR) novel views from given low-resolution (LR) observations with known camera poses is intrinsically ill-posed. Existing 3D Gaussian Splatting (3DGS) super-resolution (SR) methods typically incorporate pretrained restoration priors into the optimization process. However, conventional diffusion-based restoration methods follow a noise-to-HR trajectory that is poorly aligned with the 3DGS optimization initialized from LR observations, and HR details inferred independently across views can be inconsistent. To address these issues, we propose Latent Bridge Trajectory Distillation (LBTD), which progressively distills restoration knowledge along an LR-anchored restoration trajectory into the 3D representation. Specifically, a multi-view latent bridge transports LR observations directly toward the HR distribution, while a cross-view adapter enables pose-nearest views to exchange complementary information for more consistent detail recovery. Trajectory distillati…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.34705v1

### [SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling](https://arxiv.org/abs/2612.34595v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T11:48:14Z
- **更新判定：** 真正新增
- **核心内容：** Feed-forward 3D Gaussian Splatting enables rapid scene reconstruction, but pixel-aligned Gaussian allocation couples representation capacity to input resolution and view count, preventing adaptive allocation of the Gaussian budget according to scene complexity. To address this limitation, we present SampleSplat, a feed-forward framework that decouples Gaussian generation from the input pixel grid through scene-aware probabilistic sampling. Given 3D anchors constructed from image features and estimated geometry, our sampling module jointly learns anchor selection and spatial offsets, enabling Gaussians to be adaptively allocated and positioned under a shared budget. The module is trained end-to-end using only reconstruction supervision, without handcrafted complexity measures or auxiliary allocation labels. As a result, SampleSplat supports variable-view inputs, including monocular input, and flexible input resolutions within a single model, while enabling adaptive allocation under a c…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.34595v1

### [VolSplat: Rethinking Feed-Forward 3D Gaussian Splatting with Voxel-Aligned Prediction](https://arxiv.org/abs/2509.19297v4)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T15:19:38Z
- **更新判定：** 实质修订
- **核心内容：** Feed-forward 3D Gaussian Splatting (3DGS) has emerged as a highly effective solution for novel view synthesis. Existing methods predominantly rely on a \emph{pixel-aligned} Gaussian prediction paradigm, where each 2D pixel is mapped to a 3D Gaussian. We rethink this widely adopted formulation and identify several inherent limitations: it renders the reconstructed 3D models heavily dependent on the number of input views, leads to view-biased density distributions, and introduces alignment errors, particularly when source views contain occlusions or low texture. To address these challenges, we introduce VolSplat, a new multi-view feed-forward paradigm that replaces pixel alignment with voxel-aligned Gaussians. By directly predicting Gaussians from a predicted 3D voxel grid, it overcomes pixel alignment's reliance on error-prone 2D feature matching, ensuring robust multi-view consistency. Furthermore, it enables adaptive control over density based on 3D scene complexity, yielding more fa…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2509.19297v4

### [harry7557558/spirula-studio](https://github.com/harry7557558/spirula-studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:37:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Cross-vendor 3D Gaussian Splatting trainer - video to splat to mesh, Vulkan or CUDA.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/harry7557558/spirula-studio

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T22:43:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Train, inspect, edit, automate, and export 3D Gaussian Splatting scenes from a single native application.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MrNeRF/LichtFeld-Studio

### [husseinhafez1/3dgs-rs](https://github.com/husseinhafez1/3dgs-rs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T16:18:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Real-time 3D Gaussian Splatting renderer (Rust + wgpu) with Python training scripts for video and COLMAP input
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/husseinhafez1/3dgs-rs

### [jonggul2/InstantGS](https://github.com/jonggul2/InstantGS)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:22:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code for "InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jonggul2/InstantGS

### [charles-masse/Maya-CameraArray](https://github.com/charles-masse/Maya-CameraArray)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T03:38:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A renderer-agnostic plug-in for Maya that creates an array of cameras for the purpose of training Gaussian Splatting.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/charles-masse/Maya-CameraArray

### [Benevision/SplatWork](https://github.com/Benevision/SplatWork)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T03:11:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Make, train, view and edit 3D Gaussian splats on your own Mac, iPhone and Linux GPU machines — native Metal trainer and renderer, CUDA worker, multi-device block training.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Benevision/SplatWork

### [POBIM/po3dgs-web](https://github.com/POBIM/po3dgs-web)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:42:54Z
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
- **发布时间/更新时间：** 2026-12-22T08:17:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [aakashshahani/splatforge](https://github.com/aakashshahani/splatforge)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:16:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian Splatting from scratch: hand-written CUDA forward/backward kernels, trained on a 4 GB laptop GPU
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/aakashshahani/splatforge

### [anhaoXie/3dgs-cpu-port](https://github.com/anhaoXie/3dgs-cpu-port)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T00:48:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 无 NVIDIA GPU 的 3DGS 复现：纯 PyTorch CPU 可微光栅器与 distCUDA2，官方 train.py / render.py / metrics.py 未改；留出集 PSNR 15.40（论文 23.14，未达论文）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/anhaoXie/3dgs-cpu-port

### [Radiance-ICE-22/Radiance-Research-Docs](https://github.com/Radiance-ICE-22/Radiance-Research-Docs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T16:51:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Semantic embedded 3DGS simulation trained visuomotor policies
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Radiance-ICE-22/Radiance-Research-Docs

### [Zhanpeng1202/Instant4D](https://github.com/Zhanpeng1202/Instant4D)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T04:59:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [NeurIPS 2025] Instant4D: 4D Gaussian Splatting in Minutes
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Zhanpeng1202/Instant4D

### [imgengineer/splatax](https://github.com/imgengineer/splatax)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:19:16Z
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
- **发布时间/更新时间：** 2026-12-22T05:51:31Z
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
- **发布时间/更新时间：** 2026-12-22T05:44:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 4D Gaussian Splatting on Unity 6 XR: spatial album, passthrough, walk-through portal into a reconstructed dorm with 4DGS characters
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Justike001/4DGSOnUnity

### [myliguanqi/WebAvatar](https://github.com/myliguanqi/WebAvatar)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T17:25:22Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Zero-build WebGL 2 real-time 4K photorealistic virtual human & expression studio (GNM v4 + 4K Multi-View PBR + SH-1 3DGS Hair)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/myliguanqi/WebAvatar

### [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T02:56:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance 3D Gaussian Splatting (3DGS) renderer for Three.js with WebGPU and WebGL2 support. Includes a converter to build streamable RAD or SOG scenes with multiple lods.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite

### [WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin](https://github.com/WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T22:46:45Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splat tile plugin for 3d-tiles-renderer that streams Gaussian Splats content in Three.js
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin

### [jo-chemla/3dtiled-to-3dtiles](https://github.com/jo-chemla/3dtiled-to-3dtiles)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T20:27:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Utilities to convert HLOD tiled 3D formats (like ptc COPC, 3dgs RAD etc) to OGC-3D-tiles by reusing underlying hierarchy for faster reprocessing - purely translation of hierarchy metadata and underlying geometry)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jo-chemla/3dtiled-to-3dtiles

### [FluidWeave: Reconstructing Physical Fields from Sparse Sensors via Gaussian Primitives](https://arxiv.org/abs/2605.18866v3)

- **主题：** 几何/材质/光照
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-21T13:50:40Z
- **更新判定：** 实质修订
- **核心内容：** Reconstructing continuous physical fields from sparse surface-mounted sensors is central to scientific monitoring, engineering design, and digital-twin systems. Many neural reconstructors predict queried field values through latent features that do not themselves define a field over the target domain. To make this spatial structure explicit, we introduce FluidWeave, an end-to-end framework built around a shared spatial state that couples a continuously queryable field proposal with its residual correction. Inspired by 3D Gaussian Splatting, we instantiate this state as $K$ anisotropic Gaussian primitives predicted from the unordered sensor set, whose centers, covariances, and amplitudes encode location, support, and field value, respectively. Their partition-of-unity aggregation forms the normalized proposal, while the full primitive state conditions the correction decoder. To analyze this proposal--correction mechanism, we derive a coverage--amplitude error bound, decompose local sen…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2605.18866v3

### [MiroRavaProj/Aertak-Reality-Studio](https://github.com/MiroRavaProj/Aertak-Reality-Studio)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T08:14:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Drone photos to aligned cameras, Gaussian splat models, orthophotos and surface models on any Vulkan or D3D12 GPU
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MiroRavaProj/Aertak-Reality-Studio

### [cameornh/bardo](https://github.com/cameornh/bardo)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:59:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A gaussian splatting / sdf physics sandbox
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cameornh/bardo

### [tiantutu798-bit/GeoReg3DGS-TomatoInternode](https://github.com/tiantutu798-bit/GeoReg3DGS-TomatoInternode)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:42:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code, frozen protocols, reference ledgers, summary tables, and figure scripts for Geometry-Regularized 3D Gaussian Splatting and Topological Decoupling (COMPAG).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tiantutu798-bit/GeoReg3DGS-TomatoInternode

### [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T08:00:28Z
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
- **发布时间/更新时间：** 2026-12-22T06:01:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FeedForward for LichtFeld Studio turns video and photos into COLMAP datasets for Gaussian splatting using LingBot-Map, VGGT-Omega or LoopMap.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Draftmode25/FeedForward-for-LichtFeld-Studio

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T02:13:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [leo-frank/LocusGS](https://github.com/leo-frank/LocusGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:17:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [ICLR 2027] Query-based feed-forward 3DGS reconstruction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/leo-frank/LocusGS

### [Woo-Jeonghyeon/hw4-reality-view](https://github.com/Woo-Jeonghyeon/hw4-reality-view)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:48:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Independent Tesla-inspired research on six-camera HW4 scene reconstruction, 3D Gaussian splatting, road projection and vehicle tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Woo-Jeonghyeon/hw4-reality-view

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T04:36:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [sakorman/Text2Splat-Agent](https://github.com/sakorman/Text2Splat-Agent)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:24:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Text-to-3DGS agent with built-in MCP, free image-model adapters, and local COLMAP + Brush reconstruction. 造物方舟：文字驱动的本地 3DGS Agent。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sakorman/Text2Splat-Agent

### [ry-yoshida-dev/CameraParameter](https://github.com/ry-yoshida-dev/CameraParameter)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:02:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Camera intrinsics, extrinsics and full camera parameters as arrays for photogrammetry and 3DGS, with COLMAP models and handedness tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ry-yoshida-dev/CameraParameter

### [zongwave/zongwave.github.io](https://github.com/zongwave/zongwave.github.io)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T17:22:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Zong Wei - personal & 3D reconstruction projects (VGGT / 3DGS / NeRF)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zongwave/zongwave.github.io

### [kylevirtuous1211/SplatServe](https://github.com/kylevirtuous1211/SplatServe)

- **主题：** 少视角与前馈
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:03:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Multi-user live feed-forward 3D Gaussian Splatting on one GPU: capacity, latency and quality
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合减少采集成本、缩短建模周期或探索前馈式重建。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kylevirtuous1211/SplatServe

### [Eurusnvd/cs172-3dgs-editing](https://github.com/Eurusnvd/cs172-3dgs-editing)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:02:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** CS172 project website: interactive editing and completion for 3D Gaussian scenes
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Eurusnvd/cs172-3dgs-editing

### [alestrami/ResearchAlert](https://github.com/alestrami/ResearchAlert)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T19:41:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Weekly Telegram digest of new papers on 3D Gaussian Splatting and 3D generation (arXiv + awesome-3DGS + Semantic Scholar)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/alestrami/ResearchAlert

### [longxiang-ai/awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T04:49:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This repository tracks the latest advancements in 3D Gaussian Splatting from Arxiv, with daily automated updates. Stay up-to-date with cutting-edge research in this exciting field!
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/longxiang-ai/awesome-gaussians

### [manycoretech/aholo-viewer](https://github.com/manycoretech/aholo-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T03:51:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A high performance 3DGS renderer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/manycoretech/aholo-viewer

### [playcanvas/engine](https://github.com/playcanvas/engine)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T02:13:07Z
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
- **发布时间/更新时间：** 2026-12-22T03:03:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 1000+ arXiv-verified 3DGS methods · 15 AI agent skills · MCP server (34 tools) · open ebook — the AI-native entry to 3D Gaussian Splatting research
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jaccen/Awesome-Gaussian-Skills

### [Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@7eb83d80b18957b663f151115991c53641b42c7f/dist/spark.module.js)](https://github.com/sparkjsdev/spark/commit/71a53cd8e92351ff247288136e7bec4b4d5ac4cf)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-22T00:16:46Z
- **更新判定：** 代码实质更新
- **核心内容：** Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@7eb83d80b18957b663f151115991c53641b42c7f/dist/spark.module.js)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [Use `renderer.state.pixelStorei/getParameter` if available (#528)](https://github.com/sparkjsdev/spark/commit/ffb10baefdda5f109ed5e9cdfe3117f31d5bf50d)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-22T00:13:48Z
- **更新判定：** 代码实质更新
- **核心内容：** Use `renderer.state.pixelStorei/getParameter` if available (#528)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [HKUST-SAIL/tinyexp](https://github.com/HKUST-SAIL/tinyexp)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:46:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** One file. One CPU. One minute. Single-file PyTorch experiments to understand deep learning algorithms and test your own ideas. CPU benchmarks: 3D Gaussian splatting (10s), TinyVLM (25s), Tiny GPT (35s) on 1–2 threads after installation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/HKUST-SAIL/tinyexp

### [NickAcPT/vrchat-3d-capture](https://github.com/NickAcPT/vrchat-3d-capture)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T23:18:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An assortment of random bits and pieces that I use on my gaussian splatting workflow for VRChat.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/NickAcPT/vrchat-3d-capture

### [Pat0x01/nvolConv](https://github.com/Pat0x01/nvolConv)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:23:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Convert Volinga .nvol Gaussian splat files to LCC2 bundles with SPZ payloads. Python 3.9+, NumPy only, with a local web front end.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Pat0x01/nvolConv

### [gamail767yo-a11y/splat-passport](https://github.com/gamail767yo-a11y/splat-passport)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T08:17:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Reproducible local PLY Gaussian splat comparisons across two renderers.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/gamail767yo-a11y/splat-passport

### [OnourImpram/tria-rs](https://github.com/OnourImpram/tria-rs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T08:10:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pure-Rust 3D engine and WebGPU/WASM renderer built as a modern alternative to Three.js (zero first-party unsafe, PBR, CSM, IBL, physics, 3DGS, shader graph)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OnourImpram/tria-rs

### [sjwkane/3DGS-Polarimetric](https://github.com/sjwkane/3DGS-Polarimetric)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:47:34Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sjwkane/3DGS-Polarimetric

### [elmercheng911-png/xiaoyoukeng-3dgs-drive](https://github.com/elmercheng911-png/xiaoyoukeng-3dgs-drive)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:18:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Xiaoyoukeng 0-509m 3D Gaussian Splatting photoreal web driving game (5090 Blender OptiX -> Brush 3DGS -> Three.js)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/elmercheng911-png/xiaoyoukeng-3dgs-drive

### [ambbasa/clawmancer](https://github.com/ambbasa/clawmancer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:11:07Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Clawmancer — 3D Pixel-Art Gaussian Splat Claw Machine x Auto-Battler Defense
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ambbasa/clawmancer

### [fumimatsu/fpv-course-kit](https://github.com/fumimatsu/fpv-course-kit)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:30:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Public Preview · Reconstruct FPV race courses from 360 video or 3DGS, review DVR gate passes and build local VelociDrone tracks. Python CLI and Codex skill.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/fumimatsu/fpv-course-kit

### [caballerodelespejo123-netizen/ToolsPortal](https://github.com/caballerodelespejo123-netizen/ToolsPortal)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:15:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 独立桌面与跨端软件交互展台 — WebGL 3DGS 高斯泼溅粒子背景 + 3D 浮雕 Bento 展台（纯静态零构建）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/caballerodelespejo123-netizen/ToolsPortal

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T03:44:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [TrendPioneerAI/one-earth](https://github.com/TrendPioneerAI/one-earth)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T03:15:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 一眼地球 · One Earth — 12 秒交互式高斯泼溅作品与复现实验室。An interactive WebGL 2 artwork and hands-on Gaussian splatting lab.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/TrendPioneerAI/one-earth

### [KusMar00/camera-sonar-3dgs](https://github.com/KusMar00/camera-sonar-3dgs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T16:02:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KusMar00/camera-sonar-3dgs

### [simontheuseful/gpu-pro26-3dgs](https://github.com/simontheuseful/gpu-pro26-3dgs)

- **主题：** GPU与加速实现
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T21:58:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合在现有训练或渲染链路中直接做内核级基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/simontheuseful/gpu-pro26-3dgs

### [mengyan258/3dgs-studio](https://github.com/mengyan258/3dgs-studio)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:35:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 基于 Tauri 2、React 与 Rust 的 3D Gaussian Splatting 桌面工作台：几何重建、分割、原生 Brush 训练、预览与导出。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mengyan258/3dgs-studio

### [jwhaley5/splat](https://github.com/jwhaley5/splat)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T03:21:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Splat Studio: a Gaussian splatting capture and viewing project
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jwhaley5/splat

### [yyeboah/Awesome-Text-to-3D](https://github.com/yyeboah/Awesome-Text-to-3D)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T22:16:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A growing curation of Text-to-3D, Diffusion-to-3D works.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yyeboah/Awesome-Text-to-3D

### [Bump dist build](https://github.com/sparkjsdev/spark/commit/7eb83d80b18957b663f151115991c53641b42c7f)

- **主题：** 其他
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-22T00:16:46Z
- **更新判定：** 代码实质更新
- **核心内容：** Bump dist build
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [Include .js file extension in relative import statements, enforce this using biome linter rule (#501)](https://github.com/sparkjsdev/spark/commit/22c00ff093216a29e18c30abc939229bb327efe9)

- **主题：** 其他
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-22T00:13:13Z
- **更新判定：** 代码实质更新
- **核心内容：** Include .js file extension in relative import statements, enforce this using biome linter rule (#501)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [mintdotgg/mint-blender-addon](https://github.com/mintdotgg/mint-blender-addon)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:08:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Browse and import 8,529 free CC0 Mint 3D models (9,251 total on mint.gg; GLB/glTF, no account) plus your Mint AI assets, packs, and Gaussian splat worlds in Blender.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mintdotgg/mint-blender-addon

### [manycoretech/egs](https://github.com/manycoretech/egs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T03:37:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Mirror
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/manycoretech/egs

### [MapMindAI/EasyGaussianSplatting](https://github.com/MapMindAI/EasyGaussianSplatting)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:03:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** From insta360/DJI to Gaussian Splatting Easy and Direct
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MapMindAI/EasyGaussianSplatting

### [SongDonghan/person-in-scene](https://github.com/SongDonghan/person-in-scene)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-21T15:15:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 把一个人放进一个场景：手机拍场景 + 手机拍人，3DGS 布景与骨骼网格合成，光照匹配的虚拟预览与出片。Windows 原生，单张 8 GB 显卡。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/SongDonghan/person-in-scene

### [Saqoosha/VDGS](https://github.com/Saqoosha/VDGS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:52:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian Splatting inside VelociDrone
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Saqoosha/VDGS

### [furqantawas454-sketch/SplatSeal-3DGS-encryption](https://github.com/furqantawas454-sketch/SplatSeal-3DGS-encryption)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T08:08:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Order-free and range-preserving encryption of 3D Gaussian splatting scenes
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/furqantawas454-sketch/SplatSeal-3DGS-encryption

### [a052cWyzHp/splat-sense](https://github.com/a052cWyzHp/splat-sense)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:54:34Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An attempt at native 3d gaussian splat modality for open weights
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/a052cWyzHp/splat-sense

### [wenson0106/jetbot-3dgs-explorer](https://github.com/wenson0106/jetbot-3dgs-explorer)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T07:29:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wenson0106/jetbot-3dgs-explorer

### [Hyz617/3DGS-BOST](https://github.com/Hyz617/3DGS-BOST)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:36:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Hyz617/3DGS-BOST

### [isaac-mason/making-splats-move-radix](https://github.com/isaac-mason/making-splats-move-radix)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T06:04:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splat scenes brought to life, drawn with Radix
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/isaac-mason/making-splats-move-radix

### [Hregl/gs-env-nerf-emitter](https://github.com/Hregl/gs-env-nerf-emitter)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:54:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS environment emitter validation on the NeRF Emitter Head scene
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Hregl/gs-env-nerf-emitter

### [Ulteraa/GaugeLock-GS](https://github.com/Ulteraa/GaugeLock-GS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T05:53:22Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Code for GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Ulteraa/GaugeLock-GS

### [rafaelgscc/3dgs-pipeline-resources](https://github.com/rafaelgscc/3dgs-pipeline-resources)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-22T03:39:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Resources, codes and other stuff about Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rafaelgscc/3dgs-pipeline-resources

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 11 |
| GitHub | ok: 72 |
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

