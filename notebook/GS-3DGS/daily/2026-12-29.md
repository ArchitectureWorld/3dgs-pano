---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-28T09:09:04Z
window_end_utc: 2026-12-29T08:58:46Z
generated_at_utc: 2026-12-29T08:58:46Z
item_count: 76
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-29

**统计窗口：** 2026-12-28T09:09:04Z — 2026-12-29T08:58:46Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **76** 项去重后的有效线索：真正新增论文 **4** 项、实质论文修订 **1** 项、代码/版本/项目更新 **70** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [SemChartGS: Semantic Chart-Conditioned Reconstruction of Textured Mesh Assets from Gaussian Splatting](https://arxiv.org/abs/2612.44729v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [SPARSE: Training-Free Splat Pruning And Merging with Ray and Spatial Error Bounds](https://arxiv.org/abs/2612.45159v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second](https://arxiv.org/abs/2612.45186v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [PanoFix: Scaffold-Conditioned Restoration for Poisson-Rendered Panoramas](https://arxiv.org/abs/2612.44574v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [4DSurf: High-Fidelity Dynamic Scene Surface Reconstruction](https://arxiv.org/abs/2603.28064v3) | 实质修订 | arXiv | R2/E0 | P1 |

## 分类详述

### [SemChartGS: Semantic Chart-Conditioned Reconstruction of Textured Mesh Assets from Gaussian Splatting](https://arxiv.org/abs/2612.44729v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-28T12:11:57Z
- **更新判定：** 真正新增
- **核心内容：** Gaussian Splatting enables high-quality novel-view synthesis, but its unconnected primitives lack the face connectivity, UV coordinates, and texture maps required by standard mesh assets. Existing Gaussian-to-mesh methods recover increasingly accurate surfaces but do not jointly address compact, regular tessellation, UV parameterization, and explicit textures. This limitation stems from handling geometry, topology, UVs, and appearance separately, without a shared structure linking Gaussian evidence to mesh faces and texture domains. We therefore present SemChartGS, which reconstructs UV-textured mesh assets from calibrated multi-view images using a trained Gaussian Splatting representation. Our key insight is to organize Gaussian geometry and semantic features into semantically guided surface charts shared by mesh refinement and UV parameterization. Building on this shared representation, our chart-conditioned mesh refinement jointly optimizes geometry and topology under multi-view an…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.44729v1

### [SPARSE: Training-Free Splat Pruning And Merging with Ray and Spatial Error Bounds](https://arxiv.org/abs/2612.45159v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-28T17:05:15Z
- **更新判定：** 真正新增
- **核心内容：** Reducing a trained 3D Gaussian Splatting (3DGS) scene to a deployment budget requires two decisions: which primitives contribute little to the chosen views, and which visible neighbors can be represented together. Pruning and merging address these two redundancies, but neither alone preserves quality across scenes at small budgets. We relate both operations to rendering error through bounds on changes in the opacity and color fields. A single removal changes each pixel channel by at most its blending weight. For merging, moment matching minimizes the KL shape term of a spatial field bound. These observations motivate SPARSE, which first prunes low-contribution primitives to a count derived from blending-weight coverage, then merges neighboring survivors into moment-matched Gaussians. Given a trained scene, target camera poses and intrinsics, and a primitive budget, SPARSE produces a reduced scene without images or fine-tuning. At 10 % of the original primitives on 3DGS-MCMC scenes, SP…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.45159v1

### [Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second](https://arxiv.org/abs/2612.45186v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-28T17:22:37Z
- **更新判定：** 真正新增
- **核心内容：** Training a 3D Gaussian Splatting model now takes less than a second, but computing the camera poses it needs still takes minutes. We present a structure-from-motion system in which almost all computation, from decoding the photos to bundle adjustment, runs in large batches on one GPU. It uses classical components and no learned ones: SIFT, pair selection by votes of coarse features, the 5-point algorithm, rotation averaging, convex position estimation and dense Schur-complement bundle adjustment. On the nine scenes of Mip-NeRF~360, it computes the poses from the photo files in 0.42 s on average on an RTX~4090. Combined with InstantGS, it turns photo files into a trained model in 0.95 s on average over 13 standard scenes, or in 1.81 s with a setting that gives higher quality. This is much faster than existing methods. Code: https://github.com/harryzhangzhx/FlashSfM
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.45186v1

### [PanoFix: Scaffold-Conditioned Restoration for Poisson-Rendered Panoramas](https://arxiv.org/abs/2612.44574v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-28T10:01:32Z
- **更新判定：** 真正新增
- **核心内容：** Sparse panoramic RGB-D capture enables efficient indoor scene digitization from only a few stations, yet the resulting 3D assets often fail to produce photorealistic novel-view renderings. Existing diffusion-based methods initialize generation from corrupted renderings, creating an inherent trade-off: preserving the rendering retains its artifacts, whereas stronger noising destroys useful target-aligned structure. We present PanoFix, which generates target panoramas from noise while using degraded renderings as spatial conditions rather than as generative initializations. To resolve the geometric challenges of panoramic scaffold conditioning, we introduce panorama-aware Plücker conditioning to model spherical cross-view geometry and camera relationships, together with a Target-Aligned Cue Adapter (TACA) that injects spatially aligned scaffold information. To support this reconstruction-restoration setting, we construct over 90,000 degraded-reference-target triplets from 9,000 RealSee3…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.44574v1

### [4DSurf: High-Fidelity Dynamic Scene Surface Reconstruction](https://arxiv.org/abs/2603.28064v3)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-28T16:39:38Z
- **更新判定：** 实质修订
- **核心内容：** This paper addresses the problem of dynamic scene surface reconstruction using Gaussian Splatting (GS), aiming to recover temporally consistent geometry. While existing GS-based dynamic surface reconstruction methods can yield superior reconstruction, they are typically limited to either a single object or objects with only small deformations, struggling to maintain temporally consistent surface reconstruction of large deformations over time. We propose ``\textit{4DSurf}'', a novel and unified framework for generic dynamic surface reconstruction that does not require specifying the number or types of objects in the scene, can handle large surface deformations and temporal inconsistency in reconstruction. The key innovation of our framework is the introduction of Gaussian deformations induced Signed Distance Function Flow Regularization that constrains the motion of Gaussians to align with the evolving surface. To handle large deformations, we introduce an Overlapping Segment Partition…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2603.28064v3

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:15:55Z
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
- **发布时间/更新时间：** 2026-12-29T05:07:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Cross-vendor 3D Gaussian Splatting trainer - video to splat to mesh, Vulkan or CUDA.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/harry7557558/spirula-studio

### [Fabric-Project/Gossamer](https://github.com/Fabric-Project/Gossamer)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:11:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** State of the Art Gaussian Splat training for Apple Silicon
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Fabric-Project/Gossamer

### [sepahead/melkor](https://github.com/sepahead/melkor)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-28T22:34:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian-splat pipelines: validates and converts scenes with loss logs.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sepahead/melkor

### [VincentChoi33/gaussian-splatting-pipeline](https://github.com/VincentChoi33/gaussian-splatting-pipeline)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:49:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Reproducible, quality-first pipeline from video or photos to trained and compressed Gaussian Splatting assets
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/VincentChoi33/gaussian-splatting-pipeline

### [dull-bird/InstantGS-Metal](https://github.com/dull-bird/InstantGS-Metal)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:23:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Native clean-room 3D Gaussian Splatting training & 120Hz viewer on Apple Silicon (C++20 / Metal 3.1 / SwiftUI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/dull-bird/InstantGS-Metal

### [lamnhuthoa/scene_reconstructor](https://github.com/lamnhuthoa/scene_reconstructor)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:14:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Photos to 3D without the cloud: your images, scenes and models stay on your machine. Self-hosted COLMAP + Gaussian splatting (3DGUT, Brush) on your own GPU. Plug in your own trainer or image-to-3D model with one engine.toml. Exports PLY and PBR GLB. No account needed.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lamnhuthoa/scene_reconstructor

### [KuoFengYuan/lichtfeld-capture-bridge](https://github.com/KuoFengYuan/lichtfeld-capture-bridge)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:53:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** LichtFeld Studio plugin for photos, videos and 360° captures, from reconstruction to Gaussian splat training.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KuoFengYuan/lichtfeld-capture-bridge

### [waynetian4-cpu/python-3dgs-training](https://github.com/waynetian4-cpu/python-3dgs-training)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T03:53:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/waynetian4-cpu/python-3dgs-training

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-28T19:39:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [zju3dv/MeGAS](https://github.com/zju3dv/MeGAS)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:31:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [ECCV 2026] MeGAS: Thermomechanical Dynamic Gaussian Splatting for Thermophysical Scene Editing
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zju3dv/MeGAS

### [22elix3r/TalkingHeadAvatar](https://github.com/22elix3r/TalkingHeadAvatar)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:10:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Audio-driven 3D Gaussian Splatting talking head avatar with FLAME, VHAP tracking, HuBERT motion, TTS, and virtual camera output.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/22elix3r/TalkingHeadAvatar

### [chanchoen/phase_reconstruction](https://github.com/chanchoen/phase_reconstruction)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:54:33Z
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
- **发布时间/更新时间：** 2026-12-29T05:45:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Daily automated 3DGS / 4DGS research, open-source ecosystem, and engineering radar.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/l646773422/3dgs-radar

### [Eecornwell/atlas-scanner](https://github.com/Eecornwell/atlas-scanner)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:38:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A low cost, DIY, open source hardware and software system for capturing 3D environments using sensor fusion and a variety of capture methods including terrestrial, mobile, and SLAM in preparation for downstream processing such as 3D Gaussian Splatting and spatial intelligence tasks grounded in real-world depth using LiDAR.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Eecornwell/atlas-scanner

### [jo-chemla/3dtiled-to-3dtiles](https://github.com/jo-chemla/3dtiled-to-3dtiles)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:52:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Utilities to convert HLOD tiled 3D formats (like ptc COPC, 3dgs RAD etc) to OGC-3D-tiles by reusing underlying hierarchy for faster reprocessing - purely translation of hierarchy metadata and underlying geometry)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jo-chemla/3dtiled-to-3dtiles

### [OpenGWM/GWM-Elysium](https://github.com/OpenGWM/GWM-Elysium)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:28:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official repository for GWM-Elysium-v1: An Agent-Driven Real-Time Streaming Interactive World Model (SII-OpenGWM Elysium Team).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OpenGWM/GWM-Elysium

### [animu-sphere/hydra-merlin](https://github.com/animu-sphere/hydra-merlin)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:36:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A lightweight, host-neutral raster renderer for USD Hydra, powered by Vulkan and Metal.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/animu-sphere/hydra-merlin

### [Zhihao-Lai/3dgs-full-assets-outdoor](https://github.com/Zhihao-Lai/3dgs-full-assets-outdoor)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:07:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Full-resolution outdoor Gaussian streaming assets
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Zhihao-Lai/3dgs-full-assets-outdoor

### [Zhihao-Lai/3dgs-full-assets-indoor](https://github.com/Zhihao-Lai/3dgs-full-assets-indoor)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:07:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Full-resolution indoor Gaussian streaming assets
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Zhihao-Lai/3dgs-full-assets-indoor

### [muhammedaliaka/hibrit-3d-yakala](https://github.com/muhammedaliaka/hibrit-3d-yakala)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:14:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Unified mobile Camera2 3D capture, LAN HTTPS/UDP receiver, FUSED ALIKED+LightGlue+COLMAP pipeline, patched restoration repos & Colab L4 3DGS notebooks
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/muhammedaliaka/hibrit-3d-yakala

### [LyLyTM/c3splat-lab](https://github.com/LyLyTM/c3splat-lab)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-28T22:23:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Exact rational toy model of causal cross-view entropy conditioning for feed-forward 3DGS compression
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/LyLyTM/c3splat-lab

### [TTAWDTT/Feedforward-Reconstruction](https://github.com/TTAWDTT/Feedforward-Reconstruction)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:50:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Feed-forward indoor 3D reconstruction with MapAnything, LiDAR-assisted geometry and 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/TTAWDTT/Feedforward-Reconstruction

### [sakorman/3dgs-mesh-compare](https://github.com/sakorman/3dgs-mesh-compare)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T04:46:48Z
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
- **发布时间/更新时间：** 2026-12-29T06:11:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A gaussian splatting / sdf physics sandbox
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cameornh/bardo

### [veronicaflint/afterimage-shader](https://github.com/veronicaflint/afterimage-shader)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T04:55:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A real-time shader toolkit that brings Gaussian splat aesthetics and Kirlian-inspired electrical auras to traditional 3D geometry. Built for Unity, Unreal Engine 5, and WebGL with artist-friendly controls and interactive examples.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/veronicaflint/afterimage-shader

### [3D-Vision-World/awesome-NeRF-and-3DGS-SLAM](https://github.com/3D-Vision-World/awesome-NeRF-and-3DGS-SLAM)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:24:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A comprehensive list of Implicit Representations, NeRF and 3D Gaussian Splatting papers relating to SLAM/Robotics domain, including papers, videos, codes, and related websites
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/3D-Vision-World/awesome-NeRF-and-3DGS-SLAM

### [jagennath-hari/RGBD-3DGS-SLAM](https://github.com/jagennath-hari/RGBD-3DGS-SLAM)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:29:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** RGBD-3DGS-SLAM is a monocular SLAM system leveraging 3D Gaussian Splatting (3DGS) for accurate point cloud and visual odometry estimation. By integrating neural networks, it estimates depth and camera intrinsics from RGB images alone, with optional support for additional camera information and depth maps.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jagennath-hari/RGBD-3DGS-SLAM

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:46:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [Skeegan123/bloodspatial](https://github.com/Skeegan123/bloodspatial)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:57:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Local 3D reconstruction and Gaussian splatting in Blood, with native dual-fisheye support, visual SLAM and a macOS viewer.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Skeegan123/bloodspatial

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T04:02:48Z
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
- **发布时间/更新时间：** 2026-12-29T08:25:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZhouYi109/3DGS-SLAM

### [abhistorm/splat-agent-twinearth](https://github.com/abhistorm/splat-agent-twinearth)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:10:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Agentic AI for 3D Gaussian Splatting + real-world digital twins: multi-agent COLMAP/GLOMAP/QA pipeline, satellite orthomosaic + DEM + OSM 3D model, live dashboard
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/abhistorm/splat-agent-twinearth

### [ReSk1N/dust3r-pose-and-instantsplat-3dgs](https://github.com/ReSk1N/dust3r-pose-and-instantsplat-3dgs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:14:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Wide-baseline and video-interpolated camera pose estimation with DUSt3R and sparse-view 3D Gaussian Splatting with InstantSplat
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ReSk1N/dust3r-pose-and-instantsplat-3dgs

### [fubukisama/GaussianSplattingWorkbench](https://github.com/fubukisama/GaussianSplattingWorkbench)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:43:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A native Windows workbench for Gaussian Splatting, photogrammetry, and 3D scene editing.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/fubukisama/GaussianSplattingWorkbench

### [rsasaki0109/Create3D](https://github.com/rsasaki0109/Create3D)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:31:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** AI-native, GPU-native 3D creation platform in Rust. SceneDB + ECS editor with GLB import, point clouds, and Gaussian splat viewport rendering.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rsasaki0109/Create3D

### [colddsam/Aether](https://github.com/colddsam/Aether)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:58:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Modular cross-platform Rust game engine & wgpu editor with a 3D studio, GPU-driven renderer, 3DGS, physics, Rhai scripting, VM testing, and native MCP server.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/colddsam/Aether

### [alestrami/ResearchAlert](https://github.com/alestrami/ResearchAlert)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-28T20:39:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Weekly Telegram digest of new papers on 3D Gaussian Splatting and 3D generation (arXiv + awesome-3DGS + Semantic Scholar)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/alestrami/ResearchAlert

### [manycoretech/aholo-viewer](https://github.com/manycoretech/aholo-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:12:02Z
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
- **发布时间/更新时间：** 2026-12-29T05:15:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This repository tracks the latest advancements in 3D Gaussian Splatting from Arxiv, with daily automated updates. Stay up-to-date with cutting-edge research in this exciting field!
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/longxiang-ai/awesome-gaussians

### [Favio8/keepspace](https://github.com/Favio8/keepspace)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:35:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source, local-first 3D Gaussian Splatting spatial memory album built to last a decade (Intel iGPU friendly + Android/Tablet offline viewer)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Favio8/keepspace

### [shlee929/virtual-village](https://github.com/shlee929/virtual-village)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:24:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Virtual village: 360/3DGS learning tour for Nepali Grade 2 (Tharu -> Nepali)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/shlee929/virtual-village

### [leo-frank/LocusGS_viewer](https://github.com/leo-frank/LocusGS_viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T02:36:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/leo-frank/LocusGS_viewer

### [charter-worlds/charter-worlds](https://github.com/charter-worlds/charter-worlds)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:57:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Local-first 3DGS & Living Worlds studio — bake Apache-2.0 rooms locally or on Colab, author standees, props, combat, quests, saves & -18 LUFS voices, publish a sub-27 KiB Web Player, and export Godot 4, Unity 6, UE5 & glTF packs
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/charter-worlds/charter-worlds

### [rohan836/RJC-library-3d](https://github.com/rohan836/RJC-library-3d)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:53:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Interactive 3D CAD & Gaussian Splat preview viewer for R. J. Chavre School Library (32 numbered racks, search, walking route guidance, and reading hall).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rohan836/RJC-library-3d

### [OnourImpram/tria-rs](https://github.com/OnourImpram/tria-rs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:43:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pure-Rust 3D engine and WebGPU/WASM renderer built as a modern alternative to Three.js (zero first-party unsafe, PBR, CSM, IBL, physics, 3DGS, shader graph)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OnourImpram/tria-rs

### [AndriiShramko/shramko-gigasplat](https://github.com/AndriiShramko/shramko-gigasplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:23:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Detail where people look: open-source orchestrator for huge, detail-controlled 3D Gaussian Splatting worlds from one image, photos or a 3DGS scan via the World Labs Atlas API and Blender. Camera planner, checks of every generated view, budget-safe batches, PLY/SPZ/SOG/RAD. Early: first real runs done, no finished world yet.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/AndriiShramko/shramko-gigasplat

### [mingxian9527/harmonyos7-splatatlas](https://github.com/mingxian9527/harmonyos7-splatatlas)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:00:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** HarmonyOS 7 3DGS 端侧重建界面示例：重建进度、高斯点云与端侧耗时
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mingxian9527/harmonyos7-splatatlas

### [CypressLi01/CypressLi01.github.io](https://github.com/CypressLi01/CypressLi01.github.io)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:49:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Changbai Li | PhD student at Beihang University researching 3D Gaussian Splatting and embodied intelligence (VLA and WAM).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/CypressLi01/CypressLi01.github.io

### [ambbasa/clawmancer](https://github.com/ambbasa/clawmancer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:23:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Clawmancer — 3D Pixel-Art Gaussian Splat Claw Machine x Auto-Battler Defense
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ambbasa/clawmancer

### [wyf5200/edgelivo-gs](https://github.com/wyf5200/edgelivo-gs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T05:33:14Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** EdgeLIVO-GS: Real-Time Outdoor LiDAR-Inertial-Visual Gaussian Splatting (Project Page)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wyf5200/edgelivo-gs

### [tritruongarch/verdant-twin-towers-3dgs](https://github.com/tritruongarch/verdant-twin-towers-3dgs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T04:50:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tritruongarch/verdant-twin-towers-3dgs

### [tritruongarch/tritruongarch.github.io](https://github.com/tritruongarch/tritruongarch.github.io)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T04:39:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Main portfolio — TristanArchDigitalAI · Eco Architecture, 3D Visualisation, AI Creative, 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tritruongarch/tritruongarch.github.io

### [UCR-CISL/SplatAnywhere](https://github.com/UCR-CISL/SplatAnywhere)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T04:39:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [ICLR 2027] SplatAnywhere: 3D Gaussian Splatting from Sparse and Inconsistent Street Panoramas
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/UCR-CISL/SplatAnywhere

### [caimingjie4-sudo/splat-clearance](https://github.com/caimingjie4-sudo/splat-clearance)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T04:10:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Measure moving body clearance in calibrated 3D Gaussian splat scenes and replay the closest moment offline.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/caimingjie4-sudo/splat-clearance

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T03:37:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [rogerfan48/3DGS-rendering](https://github.com/rogerfan48/3DGS-rendering)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T02:12:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Fast 3D Gaussian Splatting Rendering on a Single GPU
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rogerfan48/3DGS-rendering

### [verylowfreq/easy3dgs_webapp](https://github.com/verylowfreq/easy3dgs_webapp)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T00:56:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** スマホ動画から 3DGS を作るための Spirula Studio のコマンドを組み立てる Web ページ（試作・非公式）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/verylowfreq/easy3dgs_webapp

### [kazu107/3dgs-viewer](https://github.com/kazu107/3dgs-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T00:32:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kazu107/3dgs-viewer

### [raymondlo84/bear-xmas-3d](https://github.com/raymondlo84/bear-xmas-3d)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T00:14:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** iPhone video -> 3D Gaussian Splat scene + headless-WebGL flythrough capture (bear-xmas job): pipeline scripts, QA evidence, replication guide
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/raymondlo84/bear-xmas-3d

### [meu-bot-modulos/meu-bot-video-generativo](https://github.com/meu-bot-modulos/meu-bot-video-generativo)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-28T21:59:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Vídeo generativo do meu-bot: um vídeo a partir de uma frase, gerado por código (3DGS, ASCII, pixel art, combinado e sprite stacking). Instale colando o link em Módulos.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/meu-bot-modulos/meu-bot-video-generativo

### [Abhigyan-Mohanty/splatinator-rs](https://github.com/Abhigyan-Mohanty/splatinator-rs)

- **主题：** GPU与加速实现
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:32:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Video or photos to a Gaussian splat, in Rust, tuned for small NVIDIA GPUs on Linux. The original Python/Windows GUI is on the python branch.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合在现有训练或渲染链路中直接做内核级基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Abhigyan-Mohanty/splatinator-rs

### [kennyfs/toyosato-3dgs](https://github.com/kennyfs/toyosato-3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-28T18:31:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** People-free 3D Gaussian Splatting walk-throughs of old Japanese school buildings, from 360° video (Insta360 ONE X2, DJI Osmo 360)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kennyfs/toyosato-3dgs

### [MapMindAI/EasyGaussianSplatting](https://github.com/MapMindAI/EasyGaussianSplatting)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:50:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** From insta360/DJI to Gaussian Splatting Easy and Direct
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MapMindAI/EasyGaussianSplatting

### [Vaessenlu/splat-kamera](https://github.com/Vaessenlu/splat-kamera)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T08:58:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** iPhone-App zum Fotografieren für Gaussian Splatting: feste Kameraeinstellungen, 48-MP-RAW, Fotopositionen im Raum
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Vaessenlu/splat-kamera

### [zupersun/splat](https://github.com/zupersun/splat)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T07:21:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** gaussian splat your favourite objects
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zupersun/splat

### [Mugen3DDev/3dgs-interactive-visual-content](https://github.com/Mugen3DDev/3dgs-interactive-visual-content)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T06:50:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A technical perspective on 3D Gaussian Splatting for interactive visual
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Mugen3DDev/3dgs-interactive-visual-content

### [changlin312/changlin312.github.io](https://github.com/changlin312/changlin312.github.io)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T05:05:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 刘长麟 · AI 创意设计师综合作品集（Blender 3D / AIGC / 3DGS / Vibe Coding）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/changlin312/changlin312.github.io

### [virtual-merri/3DGS_Geolocator](https://github.com/virtual-merri/3DGS_Geolocator)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-28T21:53:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A tool to roughly geolocate 3DGS scans by picking control points on the splat and on a map.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/virtual-merri/3DGS_Geolocator

### [navgeocom/splathub](https://github.com/navgeocom/splathub)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-28T18:17:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SplatHub by NAVGEOCOM | 3D Gaussian Splatting (3DGS) and BIM in the browser. User guides, camera links, file formats and videos in English and Russian.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/navgeocom/splathub

### [RhynoWu/celltower-top-3dgs](https://huggingface.co/spaces/RhynoWu/celltower-top-3dgs)

- **主题：** 其他
- **来源：** Hugging Face 交互演示
- **发布时间/更新时间：** 2026-12-28T12:07:55Z
- **更新判定：** 交互演示更新
- **核心内容：** 近期更新的交互演示；标签：static, region:us。
- **成熟度：** E1
- **是否开源：** 以页面许可为准
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 5 |
| GitHub | ok: 70 |
| Hugging Face | ok: 1 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 0 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 5/5 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

