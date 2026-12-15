---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-14T16:41:20Z
window_end_utc: 2026-12-15T21:02:13Z
generated_at_utc: 2026-12-15T21:02:13Z
item_count: 71
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-15

**统计窗口：** 2026-12-14T16:41:20Z — 2026-12-15T21:02:13Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **71** 项去重后的有效线索：真正新增论文 **2** 项、实质论文修订 **0** 项、代码/版本/项目更新 **68** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining](https://arxiv.org/abs/2612.22742v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio) | 新项目/近期活跃 | GitHub Search | E1 | P2 |
| 4 | [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs) | 新项目/近期活跃 | GitHub Search | E1 | P2 |
| 5 | [harry7557558/spirula-studio](https://github.com/harry7557558/spirula-studio) | 新项目/近期活跃 | GitHub Search | E1 | P2 |

## 分类详述

### [Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-14T18:55:40Z
- **更新判定：** 真正新增
- **核心内容：** Generating camera-controllable 360° video from a few perspective images enables immersive exploration of real-world scenes. Existing novel-view synthesis (NVS) methods often combine 3D reconstruction with video diffusion priors, but generate perspective videos with a narrow field of view. Current 360° generative models either perform only panoramic outpainting or require a panorama as input, so they cannot use multiple unordered perspective images. We propose Surround, which generates camera-controllable 360° video from a variable number of unordered perspective images by fine-tuning a pretrained video diffusion model with minimal changes. Like recent perspective methods, Surround conditions on point-cloud renders instead of Plucker rays for more accurate camera control with less post-training. Perspective renders become empty when the camera leaves the input field of view, but 360° renders tend to keep the reconstructed points in view and thus continue to guide Surround. As the rende…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.22924v1

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T20:49:19Z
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
- **发布时间/更新时间：** 2026-12-15T20:07:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Cross-vendor 3D Gaussian Splatting trainer - video to splat to mesh, Vulkan or CUDA.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/harry7557558/spirula-studio

### [cnsdqd-dyb/MG4D](https://github.com/cnsdqd-dyb/MG4D)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T19:43:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** MG4D · Training-Free Spatiotemporal Multigrid Optimization for Online 4D Gaussian Splatting | Project website
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cnsdqd-dyb/MG4D

### [Somayeh-Bahrami/FlowSplat](https://github.com/Somayeh-Bahrami/FlowSplat)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T19:30:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Transport-constrained Gaussian splatting that recovers 3D vessel geometry, blood flow and FFR from dynamic X-ray angiography (synthetic evaluation; real data in progress).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Somayeh-Bahrami/FlowSplat

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T08:40:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [michaelrubloff/splat-walkthrough](https://github.com/michaelrubloff/splat-walkthrough)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:40:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Direct your gaussian splat into a completely controllable video. A free skill for Claude Code and other AI coding agents, rendering with Remotion, HyperFrames or PlayCanvas.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/michaelrubloff/splat-walkthrough

### [imgengineer/splatax](https://github.com/imgengineer/splatax)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:31:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance JAX, Flax NNX, Pallas Mosaic GPU, and CuTe DSL library for differentiable Gaussian Splatting with a gsplat-compatible API (3DGS, 2DGS, 3DGUT, LiDAR, 4DGS)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/imgengineer/splatax

### [mlslabs/MLSLabsGaussianSplattingRenderer-Unity](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-Unity)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T10:50:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A high-performance Unity plugin developed by MaLanShan Audio & Video Laboratory, designed for real-time visualization, management, and scalable rendering of 3D Gaussian Splatting (3DGS) and dynamic Volumetric Video (4DGS).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-Unity

### [lan-ensad/calipso-mocap](https://github.com/lan-ensad/calipso-mocap)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:44:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Motion capture dans un décor en gaussian splatting : Pose2Sim, MPFB, Godot et PlayCanvas
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lan-ensad/calipso-mocap

### [AimerReol/Adaptive-3DGS-Streaming](https://github.com/AimerReol/Adaptive-3DGS-Streaming)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T13:48:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Adaptive 3D Gaussian Splatting video streaming with saliency-aware tiling, neural deformation fields, and meta-learning-based bitrate adaptation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/AimerReol/Adaptive-3DGS-Streaming

### [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:26:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance 3D Gaussian Splatting (3DGS) renderer for Three.js with WebGPU and WebGL2 support. Loads PLY and SPZ files and supports LOD streaming for SOG, RAD, and LCC2 scenes. Includes a Node.js cli tool that converts PLY or SPZ files into streamable RAD or SOG scenes with multiple lods.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite

### [jo-chemla/3dtiled-to-3dtiles](https://github.com/jo-chemla/3dtiled-to-3dtiles)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T18:50:34Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Utilities to convert HLOD tiled 3D formats (like ptc COPC, 3dgs RAD etc) to OGC-3D-tiles by reusing underlying hierarchy for faster reprocessing - purely translation of hierarchy metadata and underlying geometry)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jo-chemla/3dtiled-to-3dtiles

### [HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining](https://arxiv.org/abs/2612.22742v1)

- **主题：** 几何/材质/光照
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-14T17:26:52Z
- **更新判定：** 真正新增
- **核心内容：** Single-image deraining aims to remove rain streaks of varying shapes and orientations while preserving scene textures and structural details. However, existing methods rely primarily on implicit feature representations and often struggle to capture both the geometric characteristics of rain streaks and their higher-order spatial dependencies. To address this challenge, we propose HGS-Former, a single-image deraining framework that integrates Hodge-filtered simplicial complex reasoning with two-dimensional (2D) Gaussian splatting. Specifically, multi-scale anisotropic Gaussian primitives explicitly represent the positions, shapes, orientations, opacities, and colors of rain streaks, from which rain-layer priors are generated through differentiable rendering. Outgoing and incoming triangle interactions model higher-order dependencies among these primitives, while Hodge decomposition separates edge flows into exact and coexact components. The resulting topological responses are incorpora…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.22742v1

### [fenghuayumo/photara-studio](https://github.com/fenghuayumo/photara-studio)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T03:49:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** a powerful and efficient 3d spatial capture tool , video/image to splat to mesh ,cross-vendor, Vulkan or CUDA
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/fenghuayumo/photara-studio

### [priest735/AffineGS](https://github.com/priest735/AffineGS)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T12:49:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [NeurIPS 2026] AffineGS: Unlocking Accurate Geometry in 3DGS via Spatially Varying Affine Rectification
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/priest735/AffineGS

### [MiroRavaProj/Aertak-Reality-Studio](https://github.com/MiroRavaProj/Aertak-Reality-Studio)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:02:04Z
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
- **发布时间/更新时间：** 2026-12-15T20:54:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A gaussian splatting / sdf physics sandbox
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cameornh/bardo

### [spotnack/on-device-ai-pipelines](https://github.com/spotnack/on-device-ai-pipelines)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T18:36:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** On-Device AI Inference Pipelines for Image-to-3D Mesh Generation and 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/spotnack/on-device-ai-pipelines

### [Sixion/3DGS-Mesh-Video-Three.js-Cesium](https://github.com/Sixion/3DGS-Mesh-Video-Three.js-Cesium)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T10:57:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Sixion/3DGS-Mesh-Video-Three.js-Cesium

### [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T20:40:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SfM, MVS, visual-inertial SLAM, 3D Gaussian Splatting and map-based localization in Rust
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rsasaki0109/visloc-rs

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T14:13:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [magic-meer/ThreeDee](https://github.com/magic-meer/ThreeDee)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T18:32:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A modular 3D scene reconstruction platform exploring NeRF and 3D Gaussian Splatting from multi-view images and video.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/magic-meer/ThreeDee

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T13:30:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [edhuang1/R-Splatting](https://github.com/edhuang1/R-Splatting)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T18:35:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** R-Splatting: From Restoration to Reconstruction — Rethinking 3D Gaussian Splatting for Underwater Scenes
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/edhuang1/R-Splatting

### [BinGO620/RoGS-Takeover](https://github.com/BinGO620/RoGS-Takeover)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:39:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Reference implementation of the lifecycle state consistency contract for cross-session map takeover in online 3DGS SLAM
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/BinGO620/RoGS-Takeover

### [zongwave/zongwave.github.io](https://github.com/zongwave/zongwave.github.io)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:04:07Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Zong Wei - personal & 3D reconstruction projects (VGGT / 3DGS / NeRF)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zongwave/zongwave.github.io

### [devbratajha/aria-3d-reconstruction](https://github.com/devbratajha/aria-3d-reconstruction)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T14:56:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Egocentric Meta Project Aria 3D Gaussian Splatting scene reconstruction and interactive WebGL viewers
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/devbratajha/aria-3d-reconstruction

### [erdemyilmz/BOUNverse](https://github.com/erdemyilmz/BOUNverse)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T14:56:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An immersive browser-based digital twin of Boğaziçi University, combining 3D reconstruction, Gaussian Splatting, geospatial data and real-time rendering.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/erdemyilmz/BOUNverse

### [timeDNAtime/S2A-GS](https://github.com/timeDNAtime/S2A-GS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T13:53:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This is a project on 3D reconstruction of ceramics based on an improved 3DGS method.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/timeDNAtime/S2A-GS

### [KFC111S/PicoPhotoSplat](https://github.com/KFC111S/PicoPhotoSplat)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T10:51:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 照片/视频 → SHARP 高斯重建 → 在 PICO 空间中以 3DGS 查看（PICO Spatial SDK · Kotlin · Compose）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KFC111S/PicoPhotoSplat

### [mnmly/mlx-swift-ml-sharp](https://github.com/mnmly/mlx-swift-ml-sharp)

- **主题：** 少视角与前馈
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:05:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** mlx-swift port of Apple's ml-sharp: a feed-forward predictor that turns a single RGB image into a 3D Gaussian Splatting scene.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合减少采集成本、缩短建模周期或探索前馈式重建。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mnmly/mlx-swift-ml-sharp

### [Daniellb12/Anti-Aliased-Voxel-Based-Feed-Forward-Gaussian-Splatting-on-a-Single-Consumer-GPU](https://github.com/Daniellb12/Anti-Aliased-Voxel-Based-Feed-Forward-Gaussian-Splatting-on-a-Single-Consumer-GPU)

- **主题：** 少视角与前馈
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:46:14Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Anti-Aliased Voxel-Based Feed-Forward Gaussian Splatting on a Single Consumer GPU
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合减少采集成本、缩短建模周期或探索前馈式重建。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Daniellb12/Anti-Aliased-Voxel-Based-Feed-Forward-Gaussian-Splatting-on-a-Single-Consumer-GPU

### [Muhammad-Yunus/AeroTower](https://github.com/Muhammad-Yunus/AeroTower)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T13:48:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Airborne Drone 3D Gaussian Splatting, SAM 3.1 Auto-Segmentation & Multi-Operator RF Asset Intelligence Platform
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Muhammad-Yunus/AeroTower

### [longxiang-ai/awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:35:52Z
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
- **发布时间/更新时间：** 2026-12-15T16:42:29Z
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
- **发布时间/更新时间：** 2026-12-15T15:56:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 1000+ arXiv-verified 3DGS methods · 15 AI agent skills · MCP server (34 tools) · open ebook — the AI-native entry to 3D Gaussian Splatting research
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jaccen/Awesome-Gaussian-Skills

### [sparkjsdev/radix](https://github.com/sparkjsdev/radix)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T20:32:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An advanced WebGPU 3D Gaussian Splatting renderer for THREE.js
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sparkjsdev/radix

### [pbkx/DirectXSplat](https://github.com/pbkx/DirectXSplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T10:22:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A C++/Direct3D 12 library for rendering 3D Gaussian Splats in D3D12.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/pbkx/DirectXSplat

### [Voluma-ai/vlam](https://github.com/Voluma-ai/vlam)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T10:03:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** VLAM! - A WebGPU Gaussian Splat viewer for three.js
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Voluma-ai/vlam

### [changruizhu96/Unity-XR-3DGS-Toolkit](https://github.com/changruizhu96/Unity-XR-3DGS-Toolkit)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T14:44:39Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Unity toolkit for 3D Gaussian Splatting (3DGS) in VR and mixed reality (XR), with Meta Quest registration, passthrough interaction, and spatial anchors. Ongoing development from MR-Compare.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/changruizhu96/Unity-XR-3DGS-Toolkit

### [mnmly/Satin-Spark](https://github.com/mnmly/Satin-Spark)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:18:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Satin port of [Spark](https://github.com/sparkjsdev/spark) — Gaussian Splat rendering for Apple platforms
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mnmly/Satin-Spark

### [linzaixing/Universal-3D-Viewer](https://github.com/linzaixing/Universal-3D-Viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:29:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** U3View (Universal 3D Viewer) — offline, single-file 3D viewer for 3DGS, CAD, point clouds and URDF. No upload, no install.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/linzaixing/Universal-3D-Viewer

### [MRYangY/3dgs-rendering-lab](https://github.com/MRYangY/3dgs-rendering-lab)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T09:18:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Interactive 3D Gaussian Splatting demos and articles for graphics engine developers.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MRYangY/3dgs-rendering-lab

### [IxxyXR/marble-archive](https://github.com/IxxyXR/marble-archive)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T19:40:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Local Marble Gaussian splat archive, PlayCanvas browser and World Radio
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/IxxyXR/marble-archive

### [stevenhuynh87/khanhnam-3dgs-nav](https://github.com/stevenhuynh87/khanhnam-3dgs-nav)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:07:07Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Đề tài phát triển giải thuật và mô hình học máy cho planning an toàn trên bản đồ 3D Gaussian Splatting có nhãn ngữ nghĩa, chỉ dùng simulation trên GPU của trường (không robot, camera, LiDAR hay mua thiết bị).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/stevenhuynh87/khanhnam-3dgs-nav

### [crgj/Wandering-Earth-Digital-Life-Lab](https://github.com/crgj/Wandering-Earth-Digital-Life-Lab)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:14:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An unofficial Three.js tribute to The Wandering Earth, with interactive Gaussian splat portraits and seven physics experiments in a six-story atrium.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/crgj/Wandering-Earth-Digital-Life-Lab

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T15:37:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [sidhantkaramchandani/RBE577_Final_Project](https://github.com/sidhantkaramchandani/RBE577_Final_Project)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T14:55:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Final Project for RBE 577 (Machine Learning for Robotics): 2D Gaussian Splatting for Rendering Height Maps and Detecting Safe Landing Zones for UAVs
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sidhantkaramchandani/RBE577_Final_Project

### [Delee0209/SlangPy-3DGS-renderer](https://github.com/Delee0209/SlangPy-3DGS-renderer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T14:46:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Delee0209/SlangPy-3DGS-renderer

### [sjwkane/3DGS-Polarimetric](https://github.com/sjwkane/3DGS-Polarimetric)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T13:57:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sjwkane/3DGS-Polarimetric

### [ylx026626-ops/astra-3d-demo](https://github.com/ylx026626-ops/astra-3d-demo)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T11:42:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Temporary public preview for Astra 3DGS WebGL viewer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ylx026626-ops/astra-3d-demo

### [twatanabe-afk/3DGS-Web-Viewer](https://github.com/twatanabe-afk/3DGS-Web-Viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T09:23:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/twatanabe-afk/3DGS-Web-Viewer

### [muq9738/uav-tools](https://github.com/muq9738/uav-tools)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T04:50:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** JingGou — Local-first 3D photogrammetry workbench: native OSGB to 3D Tiles 1.1, GeoTIFF orthophotos, photo-to-3DGS, DJI Terra Link, video frame extraction, and offline Cesium/Three.js viewer.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/muq9738/uav-tools

### [simontheuseful/gpu-pro26-3dgs](https://github.com/simontheuseful/gpu-pro26-3dgs)

- **主题：** GPU与加速实现
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:12:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合在现有训练或渲染链路中直接做内核级基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/simontheuseful/gpu-pro26-3dgs

### [PHYMUMYR/spatial-interaction-platform](https://github.com/PHYMUMYR/spatial-interaction-platform)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T10:41:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 三维空间交互平台 · 用浏览器或 Windows 桌面端浏览 3DGS 场景与三维模型，进行测量、标注、数字人漫游和无人车模拟巡检。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/PHYMUMYR/spatial-interaction-platform

### [yyeboah/Awesome-Text-to-3D](https://github.com/yyeboah/Awesome-Text-to-3D)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:58:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A growing curation of Text-to-3D, Diffusion-to-3D works.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yyeboah/Awesome-Text-to-3D

### [SongDonghan/person-in-scene](https://github.com/SongDonghan/person-in-scene)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T17:11:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 把一个人放进一个场景：手机拍场景 + 手机拍人，3DGS 布景与骨骼网格合成，光照匹配的虚拟预览与出片。Windows 原生，单张 8 GB 显卡。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/SongDonghan/person-in-scene

### [RealRaven/SplatForgePLY](https://github.com/RealRaven/SplatForgePLY)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T20:32:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** From-scratch PLY → GLB converter for 3D Gaussian Splatting. Local GUI + CLI, only numpy as a dependency.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/RealRaven/SplatForgePLY

### [neospacial/neosplat](https://github.com/neospacial/neosplat)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T19:59:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splat browser camera
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/neospacial/neosplat

### [5undura/3DGS](https://github.com/5undura/3DGS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T19:51:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/5undura/3DGS

### [AndreyPikes/KabanovoGaussian](https://github.com/AndreyPikes/KabanovoGaussian)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T19:20:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting presentation with Unity navigation
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/AndreyPikes/KabanovoGaussian

### [yqzhou886/activehd-world-showcase](https://github.com/yqzhou886/activehd-world-showcase)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:49:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** ActiveHD-World (exp18a) 100% Zero-Leakage Trajectory-Agnostic 3DGS Showcase & Blind Patrol Videos
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yqzhou886/activehd-world-showcase

### [nyan222727/memory-orbs-unreal](https://github.com/nyan222727/memory-orbs-unreal)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:43:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 《可遊可居》：以 3DGS 校園場景和記憶球互動為核心的 Unreal Engine 原型。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nyan222727/memory-orbs-unreal

### [BruniLiu/splat-count](https://github.com/BruniLiu/splat-count)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:20:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Crowd counting via 2D Gaussian splatting of head points, with a null-space analysis of why count accuracy and density map quality diverge
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/BruniLiu/splat-count

### [Knight-513/Bidirectional-Wireless-Gaussian-Splatting](https://github.com/Knight-513/Bidirectional-Wireless-Gaussian-Splatting)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T16:09:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** An official implementation of Bidirectional Wireless Gaussian Splatting using Pytorch and Taichi
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Knight-513/Bidirectional-Wireless-Gaussian-Splatting

### [QjaYo/3dgs-lab](https://github.com/QjaYo/3dgs-lab)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T14:26:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/QjaYo/3dgs-lab

### [Mugen3DDev/3dgs-interactive-visual-content](https://github.com/Mugen3DDev/3dgs-interactive-visual-content)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T10:46:22Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A technical perspective on 3D Gaussian Splatting for interactive visual
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Mugen3DDev/3dgs-interactive-visual-content

### [JeremyHo1123/drone-3dgs-nav](https://github.com/JeremyHo1123/drone-3dgs-nav)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T09:15:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/JeremyHo1123/drone-3dgs-nav

### [linoong/3dgs-from-scratch](https://github.com/linoong/3dgs-from-scratch)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-15T07:27:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/linoong/3dgs-from-scratch

### [zAxislabsAI/zaxis-3dgs](https://huggingface.co/zAxislabsAI/zaxis-3dgs)

- **主题：** 其他
- **来源：** Hugging Face 模型
- **发布时间/更新时间：** 2026-12-15T08:23:20Z
- **更新判定：** 模型更新
- **核心内容：** 近期更新的模型；标签：region:us。
- **成熟度：** E1
- **是否开源：** 以页面许可为准
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 2 |
| GitHub | ok: 68 |
| Hugging Face | ok: 1 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 0 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 2/2 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

