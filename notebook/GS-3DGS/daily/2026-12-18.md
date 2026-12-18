---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-17T07:57:16Z
window_end_utc: 2026-12-18T07:36:33Z
generated_at_utc: 2026-12-18T07:36:33Z
item_count: 83
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-18

**统计窗口：** 2026-12-17T07:57:16Z — 2026-12-18T07:36:33Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **83** 项去重后的有效线索：真正新增论文 **4** 项、实质论文修订 **4** 项、代码/版本/项目更新 **75** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing](https://arxiv.org/abs/2612.29054v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [Panode: World Exploration via Incremental Panoramic Node Generation](https://arxiv.org/abs/2612.28675v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [Graft: Scaling Gaussian Splatting Training through Gradient Factorization](https://arxiv.org/abs/2612.28181v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v2) | 实质修订 | arXiv | R2/E0 | P1 |

## 分类详述

### [SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing](https://arxiv.org/abs/2612.29054v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-17T16:18:08Z
- **更新判定：** 真正新增
- **核心内容：** We propose SceneRoll, a Diffusion Forcing model for unbounded indoor 3D Gaussian scene generation. Existing methods for large-scale 3D scene generation generate scenes by conditioning each new window on previously generated content that remains fixed. Errors in earlier windows therefore cannot be corrected and propagate to later ones. To generate scenes of arbitrary size, we apply Diffusion Forcing to a dense latent canvas of 3D scenes, assigning an individual noise level to every token. This allows overlapping regions to remain partially noisy, such that existing content can still be refined while new windows are generated. To this end, we introduce a wavefront sampler that traverses the scene at a constant cost per window, together with Wavefront Forcing, a training scheme that matches the noise levels seen during training to those of the sampler. As a result, a single model supports unconditional generation, scene completion, and scene extension. Through extensive experiments, we d…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.29054v1

### [Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-17T15:59:49Z
- **更新判定：** 真正新增
- **核心内容：** Articulable object modeling is fundamental for interactive digital twins in VR/AR, robotics, and simulation. While 3D Gaussian Splatting enables high-fidelity novel-view rendering, existing methods are largely designed for static scenes and struggle to provide controllable, part-level articulation with compact model size. This gap is especially critical for real-world objects, where multi-part structures, cross-state occlusion, and mixed joint types make joint learning and geometry reconstruction difficult. In this work, we present Multi-Part Triplane-based Gaussian Splatting (MP-TVGS), a unified framework for efficient and controllable articulated-object modeling from multi-state, multi-view images. Our key idea is to leverage a triplane-based representation for efficiency while decoupling the canonical representation from motion. Specifically, we learn anchors and triplane features in a canonical space and apply explicit part-wise forward kinematics to generate articulated states. T…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.29009v1

### [Panode: World Exploration via Incremental Panoramic Node Generation](https://arxiv.org/abs/2612.28675v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-17T13:35:38Z
- **更新判定：** 真正新增
- **核心内容：** Generating explorable worlds from a single image is a foundational capability for interactive content creation. Existing methods mostly expand the world through perspective video generation, leading to error accumulation over long-range exploration. To address this, we present Panode, which recasts world exploration as sparse panoramic node generation. Instead of densely sampling frames, we build up the world from a sequence of panoramic nodes, each producing a full 360 observation. At each node, a generative model jointly completes the panoramic RGB and depth, yielding a geometry-consistent omnidirectional observation. The new RGB-D panorama is then lifted into a 3D Gaussian scene and refined via sliding-window optimization over recent nodes. For efficient exploration, we further design an active trajectory planner that chooses the next node by balancing exploration value against motion feasibility. By tightly coupling generation, reconstruction, and planning, Panode progressively ex…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.28675v1

### [Graft: Scaling Gaussian Splatting Training through Gradient Factorization](https://arxiv.org/abs/2612.28181v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-17T08:34:29Z
- **更新判定：** 真正新增
- **核心内容：** Host offloading enables 3D Gaussian Splatting (3DGS) training beyond GPU memory capacity by storing appearance parameters (81% of all Gaussian parameters) and their optimizer states in host memory. However, full-gradient transfers and coarse-grained synchronization leave the GPU compute-idle for 79.8% and 48.8% of a training step in GS-Scale (batch size 1) and CLM (batch size 8), respectively, on a 28.2M-Gaussian scene. We present Graft, a host-offloading system that aligns gradient representation and scheduling with the per-primitive dependencies of sparse 3DGS training. Graft reduces each per-view appearance gradient from 48 to 6 FP32 values and fuses gradient reconstruction with host optimizer updates to reduce host memory traffic. It further overlaps host updates with backward computation and first-use appearance restoration with the subsequent forward pass. Across six scenes with up to 39.4M Gaussians, Graft achieves geometric-mean throughput speedups of 3.27x over GS-Scale and 1…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.28181v1

### [FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-17T13:03:12Z
- **更新判定：** 实质修订
- **核心内容：** Gaussian Splatting has become a widely adopted 3D scene representation, combining high visual fidelity with fast rendering. Although the local appearance of primitives is relatively straightforward to optimize, allocating a finite set of primitives across an entire scene is a challenging global optimization problem. Per-scene optimization techniques typically address this through heuristics for initialization, densification, and pruning. In feed-forward reconstruction, where these heuristics are difficult to apply, primitive allocation often relies on pixel-aligned prediction or decoders with learned queries that have fixed budgets. We introduce FlowSplat, a feed-forward scene reconstruction model that learns to predict a global primitive allocation by modeling a scene-conditioned continuous distribution over 3D space. We represent this distribution using normalizing flows, trained end-to-end from rendering losses without direct 3D supervision. By sampling primitive positions from a c…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2611.41893v2

### [Gaussian-JEPA: Probabilistic Latent Prediction for Self-Supervised Learning on 3D Gaussian Splats](https://arxiv.org/abs/2608.15651v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-17T15:40:43Z
- **更新判定：** 实质修订
- **核心内容：** 3D Gaussian Splatting is becoming a standard format for 3D assets, yet it is unclear what a self-supervised encoder of object-level splats should learn. Unlike a point cloud, which samples a surface, a splat is the solution of an inverse-rendering problem, and one object admits many solutions. We show that this makes masked reconstruction, the prevailing pretext for splats, parameterization-dependent: its target changes with the parameterization even when the object does not. Predicting representations reduces this dependence but exposes a second difficulty: a hidden region is genuinely uncertain, and a regressor returns the average of the possibilities without saying how far the visible part determines it. We therefore propose Gaussian-JEPA, which predicts a distribution over the representation of each hidden region; its mean has the direct gradient of latent regression, and its variance tracks prediction error, measuring how predictable the region is. Its target is three to five tim…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2608.15651v2

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:29:09Z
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
- **发布时间/更新时间：** 2026-12-17T17:43:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Cross-vendor 3D Gaussian Splatting trainer - video to splat to mesh, Vulkan or CUDA.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/harry7557558/spirula-studio

### [HKUST-SAIL/tinyexp](https://github.com/HKUST-SAIL/tinyexp)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:28:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Single-file PyTorch experiments for modern deep learning. Diffusion, Flow Matching, LLM alignment, 3D Gaussian Splatting and more. From CPU demos to multi-GPU training.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/HKUST-SAIL/tinyexp

### [CHU-ZP/TexMesh2GS](https://github.com/CHU-ZP/TexMesh2GS)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T03:28:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Convert textured Blender meshes to 3D Gaussian Splatting (3DGS) PLY files without training. Includes a Blender add-on, a CPU/CUDA CLI, and PBR relighting.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/CHU-ZP/TexMesh2GS

### [KashyapRajpal/Sabercat](https://github.com/KashyapRajpal/Sabercat)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T01:24:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Render, train and relight 3D Gaussian splats on the GPU. Differentiable Vulkan engine with ray-traced shadows, a C ABI, a viewer and an editor.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KashyapRajpal/Sabercat

### [ZhangChen2022/VanishGS-code](https://github.com/ZhangChen2022/VanishGS-code)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T04:35:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [ICLR 2027] VanishGS: Dual-Path Modeling of Primitive Disappearance for Pruning 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZhangChen2022/VanishGS-code

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T01:09:11Z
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
- **发布时间/更新时间：** 2026-12-17T20:24:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Direct your gaussian splat into a completely controllable video. A free skill for Claude Code and other AI coding agents, rendering with Remotion, HyperFrames or PlayCanvas.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/michaelrubloff/splat-walkthrough

### [zju3dv/PhysStudio](https://github.com/zju3dv/PhysStudio)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T05:42:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A vibe-coded world simulator for recreating and exploring physics-based animation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zju3dv/PhysStudio

### [BinCVER/Flash4DGS](https://github.com/BinCVER/Flash4DGS)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T04:29:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering (ICLR 2027)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/BinCVER/Flash4DGS

### [Justike001/4DGSOnUnity](https://github.com/Justike001/4DGSOnUnity)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T02:25:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 4D Gaussian Splatting on Unity 6 XR: spatial album, passthrough, walk-through portal into a reconstructed dorm with 4DGS characters
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Justike001/4DGSOnUnity

### [GSIP-QA: Gaussian Structural Information Perception for No-Reference 3D Gaussian Splatting Quality Assessment](https://arxiv.org/abs/2612.21627v2)

- **主题：** 压缩与轻量化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-17T11:27:07Z
- **更新判定：** 实质修订
- **核心内容：** No-reference 3D Gaussian Splatting (3DGS) quality assessment predicts the perceptual quality of reconstructed scenes without a pristine reference. Existing methods mainly rely on rendered-view and native Gaussian representations, but provide only limited explicit modeling of local relational geometry among neighboring Gaussian primitives. To address this gap, we introduce Gaussian Relational Geometry (GRG), which organizes local relation instances as chain and closure relations. GRG characterizes spatial separation, relative orientation, and directional evolution using log edge length, unsigned normal angle, and direction drift, respectively. Representative relation selection and type-wise aggregation yield a compact sample-level GRG descriptor. A structured readout then maps this descriptor to a GRG representation. Building on GRG, GSIP-QA combines rendered-view, native Gaussian, and GRG representations for quality prediction. Experiments on 3DGS-QA and MUGSQA show that GSIP-QA outpe…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.21627v2

### [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T00:44:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance 3D Gaussian Splatting (3DGS) renderer for Three.js with WebGPU and WebGL2 support. Loads PLY and SPZ files and supports LOD streaming for SOG, RAD, and LCC2 scenes. Includes a Node.js cli tool that converts PLY or SPZ files into streamable RAD or SOG scenes with multiple lods.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite

### [Decode SPZ v4 streams as their bytes arrive (#524) * Decode SPZ v4 streams as their bytes arrive The v4 decoder waited for the whole file, decoded all ZSTD streams into one buffer, and only then ran the section parser. That parser drains 64K-splat chunks from the front of the buffer, which moves the remaining bytes each time, so large files spent most of their load time copying, and the wasm memory held the file and all decoded streams at once. Each stream is now decoded with zrip's push decoder as its bytes arrive, at most 1 MiB per call, and each piece goes straight to the section parser. Only the bytes not yet decoded are kept. A stream may hold several frames, and skippable frames are skipped, as with ZSTD_decompress in Niantic's reader. Bytes after the last stream are still ignored. * Rename next to stream_index in the SPZ v4 stream stage](https://github.com/sparkjsdev/spark/commit/fb6c0bccf264d9d709c9228ea130bbb128d0055a)

- **主题：** 压缩与轻量化
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-17T14:03:07Z
- **更新判定：** 代码实质更新
- **核心内容：** Decode SPZ v4 streams as their bytes arrive (#524) * Decode SPZ v4 streams as their bytes arrive The v4 decoder waited for the whole file, decoded all ZSTD streams into one buffer, and only then ran the section parser. That parser drains 64K-splat chunks from the front of the buffer, which moves the remaining bytes each time, so large files spent most of their load time copying, and the wasm memory held the file and all decoded streams at once. Each stream is now decoded with zrip's push decoder as its bytes arrive, at most 1 MiB per call, and each piece goes straight to the section parser. Only the bytes not yet decoded are kept. A stream may hold several frames, and skippable frames are skipped, as with ZSTD_decompress in Niantic's reader. Bytes after the last stream are still ignored. * Rename next to stream_index in the SPZ v4 stream stage
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [jo-chemla/3dtiled-to-3dtiles](https://github.com/jo-chemla/3dtiled-to-3dtiles)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T23:45:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Utilities to convert HLOD tiled 3D formats (like ptc COPC, 3dgs RAD etc) to OGC-3D-tiles by reusing underlying hierarchy for faster reprocessing - purely translation of hierarchy metadata and underlying geometry)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jo-chemla/3dtiled-to-3dtiles

### [eternity0126/FeCoSplat](https://github.com/eternity0126/FeCoSplat)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:20:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [ICLR 2027] Feedback-Guided Compression for Feed-Forward 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/eternity0126/FeCoSplat

### [moholo-ai/universal-gaussian-splatting-unity](https://github.com/moholo-ai/universal-gaussian-splatting-unity)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T04:01:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source 3D Gaussian splatting for Unity 6. View PLY, SPLAT, KSPLAT, SPZ, SOG, glTF and OpenUSD captures, stream scenes and play sequences.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/moholo-ai/universal-gaussian-splatting-unity

### [Embodied-AD: Industrial Anomaly Detection through Robotic View Acquisition](https://arxiv.org/abs/2612.24290v2)

- **主题：** 几何/材质/光照
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-17T12:48:28Z
- **更新判定：** 实质修订
- **核心内容：** Industrial anomaly detection is an important component of industrial automation because it can identify defects after learning only from defect-free products. Most existing methods are nevertheless designed for fixed viewpoints or isolated object scans, which do not reflect how a robot observes products from reachable viewpoints in a cluttered factory scene. We introduce RoboIAD-40, a 40-category simulated benchmark in which a 7-DoF manipulator with a controllable wrist-mounted camera observes industrial objects with subtle defects in a conveyor environment. We further introduce Embodied-AD, a unified framework for passive and active robotic inspection that conditions a 2D feature-reconstruction detector on pose-aligned normal references rendered from 3D Gaussian templates, combining 3D viewpoint consistency with the sensitivity of 2D features to subtle appearance defects. Its passive mode aggregates anomaly evidence across acquired views, while its active mode reuses the same percept…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.24290v2

### [sakorman/3dgs-mesh-compare](https://github.com/sakorman/3dgs-mesh-compare)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T00:10:33Z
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
- **发布时间/更新时间：** 2026-12-18T07:18:28Z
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
- **发布时间/更新时间：** 2026-12-18T06:52:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A gaussian splatting / sdf physics sandbox
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cameornh/bardo

### [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:25:03Z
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
- **发布时间/更新时间：** 2026-12-18T07:32:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [Draftmode25/FeedForward-for-LichtFeld-Studio](https://github.com/Draftmode25/FeedForward-for-LichtFeld-Studio)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T06:18:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FeedForward for LichtFeld Studio turns video and photos into COLMAP datasets for Gaussian splatting using LingBot-Map, VGGT-Omega or LoopMap.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Draftmode25/FeedForward-for-LichtFeld-Studio

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:26:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [magic-meer/ThreeDee](https://github.com/magic-meer/ThreeDee)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T05:59:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A modular 3D scene reconstruction platform exploring NeRF and 3D Gaussian Splatting from multi-view images and video.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/magic-meer/ThreeDee

### [Woo-Jeonghyeon/hw4-reality-view](https://github.com/Woo-Jeonghyeon/hw4-reality-view)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T04:43:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Independent Tesla-inspired research on six-camera HW4 scene reconstruction, 3D Gaussian splatting, road projection and vehicle tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Woo-Jeonghyeon/hw4-reality-view

### [atharvsalvi/astra-spatial-engine](https://github.com/atharvsalvi/astra-spatial-engine)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:26:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Video to 3D reconstruction with COLMAP, VGGT and Gaussian splatting, with a React and Three.js viewer.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/atharvsalvi/astra-spatial-engine

### [KFC111S/PicoPhotoSplat](https://github.com/KFC111S/PicoPhotoSplat)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T06:30:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 照片/视频 → SHARP 高斯重建 → 在 PICO 空间中以 3DGS 查看（PICO Spatial SDK · Kotlin · Compose）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KFC111S/PicoPhotoSplat

### [aman1208-coder/geospatial-3d-ai-platform](https://github.com/aman1208-coder/geospatial-3d-ai-platform)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T06:21:39Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Intelligent Geospatial Mapping, 3D Gaussian Splatting Reconstruction, Computer Vision & Predictive Routing Platform (PostGIS, Elasticsearch, FastAPI, Next.js, OSRM, PyTorch)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/aman1208-coder/geospatial-3d-ai-platform

### [majid-khorramgah/bosch-cabin-sparse-view-3dgs](https://github.com/majid-khorramgah/bosch-cabin-sparse-view-3dgs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T19:59:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A research project on sparse-view 3D Gaussian Splatting for in-cabin human reconstruction.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/majid-khorramgah/bosch-cabin-sparse-view-3dgs

### [Luproject-maker/cv-3dgs-demo](https://github.com/Luproject-maker/cv-3dgs-demo)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T17:20:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Single-Object 3D Reconstruction with COLMAP, BiRefNet-lite, and gsplat (3DGS)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Luproject-maker/cv-3dgs-demo

### [hbycswt/pointgauss](https://github.com/hbycswt/pointgauss)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T03:38:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** The code for "PointGauss: Point Cloud-Guided Multi-Object Segmentation for Gaussian Splatting"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/hbycswt/pointgauss

### [RuyeRuye/UnitySplatCollision](https://github.com/RuyeRuye/UnitySplatCollision)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:12:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A collision-only Unity package for Gaussian splatting scenes. It loads SuperSplat SVOs and performs SVO-based spatial/collision queries—independent of Unity Physics and without rendering splats—to enable walk/fly navigation, layered placement, Unity APIs, and editor previews.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/RuyeRuye/UnitySplatCollision

### [3171228612/RectGS](https://github.com/3171228612/RectGS)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T03:14:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official implementation of "RectGS: Ultra-Few-Step 3D Gaussian Splatting Generation via Cross-Framework SNR-Aligned Flow Matching Distillation" (Neurocomputing).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/3171228612/RectGS

### [manycoretech/aholo-viewer](https://github.com/manycoretech/aholo-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T03:20:07Z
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
- **发布时间/更新时间：** 2026-12-18T03:09:23Z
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
- **发布时间/更新时间：** 2026-12-18T02:13:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source web graphics engine built on WebGPU and WebGL2
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/playcanvas/engine

### [lueluelue12138/sharp-gui](https://github.com/lueluelue12138/sharp-gui)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T16:00:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A Beautiful 3D Spark GUI for apple ml-sharp
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lueluelue12138/sharp-gui

### [jaccen/Awesome-Gaussian-Skills](https://github.com/jaccen/Awesome-Gaussian-Skills)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T01:14:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 1000+ arXiv-verified 3DGS methods · 15 AI agent skills · MCP server (34 tools) · open ebook — the AI-native entry to 3D Gaussian Splatting research
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jaccen/Awesome-Gaussian-Skills

### [Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@5464c3a532836abf1237e32fc821e6e1ec160397/dist/spark.module.js)](https://github.com/sparkjsdev/spark/commit/091eff72921d3d4dc26a3a3380ebf124291f770f)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-17T14:05:17Z
- **更新判定：** 代码实质更新
- **核心内容：** Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@5464c3a532836abf1237e32fc821e6e1ec160397/dist/spark.module.js)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [hjpark83/Consistent-Scene-Understanding-in-3DGS-via-MCM](https://github.com/hjpark83/Consistent-Scene-Understanding-in-3DGS-via-MCM)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T05:37:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code for the ICPR 2026 paper: Consistent Scene Understanding in 3D Gaussian Splatting via Multi-Cue Mask Refinement
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/hjpark83/Consistent-Scene-Understanding-in-3DGS-via-MCM

### [ZaychikLiu/tpu-rtx](https://github.com/ZaychikLiu/tpu-rtx)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T02:51:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** TPU-RTX: Zero-Copy RTX-Class Ray Tracing, Multi-Bounce Path Tracing, 3DGS, OpenUSD/Blender Compiler & Physical AI Rendering natively on Google Cloud TPU v5p
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZaychikLiu/tpu-rtx

### [laurigates/shoreline-recon](https://github.com/laurigates/shoreline-recon)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T04:53:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Water-aware photogrammetry and Gaussian splatting for shoreline structures
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/laurigates/shoreline-recon

### [Delee0209/SlangPy-3DGS-renderer](https://github.com/Delee0209/SlangPy-3DGS-renderer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T05:06:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Real-time viewer for 3DGS scene (.ply) implemented in python with SlangPy and Slang shaders
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Delee0209/SlangPy-3DGS-renderer

### [lailiazizi/vortex-xr-lab](https://github.com/lailiazizi/vortex-xr-lab)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:29:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Vortex XR Lab Gaussian splat viewer - desktop, VR and AR (WebXR, PlayCanvas)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lailiazizi/vortex-xr-lab

### [ambbasa/clawmancer](https://github.com/ambbasa/clawmancer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:18:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Clawmancer — 3D Pixel-Art Gaussian Splat Claw Machine x Auto-Battler Defense
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ambbasa/clawmancer

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:10:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [TanGuilin520/wechat-tech-skills](https://github.com/TanGuilin520/wechat-tech-skills)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T06:51:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** WeChat hardcore-tech science-communication Agent Skills (3DGS, VLA, JEPA, GNSS/INS, Kalman Filter, MPC/LQR/PID)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/TanGuilin520/wechat-tech-skills

### [bahumanyarg11/trisplat](https://github.com/bahumanyarg11/trisplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T06:33:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D fruit and potatoes from 3 photos (top, left, right): pixelSplat-style Gaussian splatting + silhouette fitting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/bahumanyarg11/trisplat

### [OERI-SeaLab/VISA-VDOT-Span46](https://github.com/OERI-SeaLab/VISA-VDOT-Span46)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T06:24:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Test repository of a Gaussian Splat Viewer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OERI-SeaLab/VISA-VDOT-Span46

### [RikiArtha77/splatforgesupportcpu](https://github.com/RikiArtha77/splatforgesupportcpu)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T05:26:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SplatForge adalah aplikasi desktop untuk mengelola, memproses, dan menampilkan 3D Gaussian Splat. Ini dibangun dengan fokus pada performa, kemudahan penggunaan, dan pengelolaan aset pribadi.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/RikiArtha77/splatforgesupportcpu

### [tritruongarch/arch-tristan-3d-visual-ai](https://github.com/tritruongarch/arch-tristan-3d-visual-ai)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T03:55:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Arch Tristan — 3D Visual AI: a portfolio of eco-architecture concepts, interactive 3D Gaussian Splatting scenes and AI-assisted architectural visualisation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tritruongarch/arch-tristan-3d-visual-ai

### [Daniel-Harrington/PulseGS](https://github.com/Daniel-Harrington/PulseGS)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T02:00:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Adaptive stereo Gaussian splatting for Unreal Engine 5.7. Independent MIT fork of NanoGS by Tim Chen and contributors.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Daniel-Harrington/PulseGS

### [harangdrone/H-SpatialStudio](https://github.com/harangdrone/H-SpatialStudio)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T23:51:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Create 3DGS data
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/harangdrone/H-SpatialStudio

### [EdVenty/3dgs-web](https://github.com/EdVenty/3dgs-web)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T23:30:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Yet another 3DGS web renderer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/EdVenty/3dgs-web

### [Lumorian/Web-3DGS](https://github.com/Lumorian/Web-3DGS)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T15:57:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Lumorian/Web-3DGS

### [rogerfan48/3DGS-rendering](https://github.com/rogerfan48/3DGS-rendering)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T14:36:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Fast 3D Gaussian Splatting Rendering on a Single GPU
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rogerfan48/3DGS-rendering

### [kgomez4734/sidefx-houdini-20-5](https://github.com/kgomez4734/sidefx-houdini-20-5)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T16:49:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Builds procedural 3D simulations and VFX pipelines with node-based workflows in the Windows release of Sidefx Houdini 20 5.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kgomez4734/sidefx-houdini-20-5

### [averylshifflett/3dgs-guide](https://github.com/averylshifflett/3dgs-guide)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T23:32:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Guide to using a 360 camera to create 3dgs splat in spirula studio
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/averylshifflett/3dgs-guide

### [Avery-git613/LiteGS-Studio](https://github.com/Avery-git613/LiteGS-Studio)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T16:29:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 轻量级 3DGS 感知压缩与交互式全栈工作台
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Avery-git613/LiteGS-Studio

### [caiyuanhao1998/X-Gaussian](https://github.com/caiyuanhao1998/X-Gaussian)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T02:22:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** "Radiative Gaussian Splatting for Efficient X-ray Novel View Synthesis" (ECCV 2024)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/caiyuanhao1998/X-Gaussian

### [Bump dist build](https://github.com/sparkjsdev/spark/commit/5464c3a532836abf1237e32fc821e6e1ec160397)

- **主题：** 其他
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-17T14:05:17Z
- **更新判定：** 代码实质更新
- **核心内容：** Bump dist build
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [mintdotgg/mint-blender-addon](https://github.com/mintdotgg/mint-blender-addon)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T05:40:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Browse and import Mint 3D models, asset packs, and Gaussian splat worlds in Blender.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mintdotgg/mint-blender-addon

### [manycoretech/egs](https://github.com/manycoretech/egs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T03:10:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Mirror
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/manycoretech/egs

### [wangqww/CylinderSplat](https://github.com/wangqww/CylinderSplat)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T02:58:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Offical code for CYLINDERSPLAT: 3D GAUSSIAN SPLATTING WITH CYLINDRICAL TRIPLANES FOR PANORAMIC NOVEL VIEW SYNTHESIS (ICLR2026)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wangqww/CylinderSplat

### [suzuha-takaki/RD-3DGS](https://github.com/suzuha-takaki/RD-3DGS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:30:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/suzuha-takaki/RD-3DGS

### [haochuan1982/3DGS-enable](https://github.com/haochuan1982/3DGS-enable)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T07:10:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/haochuan1982/3DGS-enable

### [michael-031/calorie-scanner-backend](https://github.com/michael-031/calorie-scanner-backend)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T06:51:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FastAPI + Python ML/3DGS Pipeline C backend for AI Calorie & Nutrition Scanner
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/michael-031/calorie-scanner-backend

### [wyx-png/mask-decoupled-3dgs](https://github.com/wyx-png/mask-decoupled-3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T06:00:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wyx-png/mask-decoupled-3dgs

### [Ulteraa/GaugeLock-GS](https://github.com/Ulteraa/GaugeLock-GS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T05:05:34Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Code for GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Ulteraa/GaugeLock-GS

### [nyan222727/memory-orbs-unreal](https://github.com/nyan222727/memory-orbs-unreal)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-18T04:19:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 《可遊可居》：以 3DGS 校園場景和記憶球互動為核心的 Unreal Engine 原型。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nyan222727/memory-orbs-unreal

### [LUCID-Forest/3DGS-Guide](https://github.com/LUCID-Forest/3DGS-Guide)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T23:16:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/LUCID-Forest/3DGS-Guide

### [giniiipig/NCSN-3DGS](https://github.com/giniiipig/NCSN-3DGS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T18:48:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/giniiipig/NCSN-3DGS

### [Hregl/gs-env-nerf-emitter](https://github.com/Hregl/gs-env-nerf-emitter)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T17:45:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS environment emitter validation on the NeRF Emitter Head scene
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Hregl/gs-env-nerf-emitter

### [yqzhou886/activehd-world-showcase](https://github.com/yqzhou886/activehd-world-showcase)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T16:30:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** ActiveHD-World (exp18a) 100% Zero-Leakage Trajectory-Agnostic 3DGS Showcase & Blind Patrol Videos
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yqzhou886/activehd-world-showcase

### [kuangre123/three-body-beyond-time](https://github.com/kuangre123/three-body-beyond-time)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-17T15:50:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** THREE-BODY: BEYOND TIME — 20-Era Interactive 3D & 3DGS Sci-Fi Epic (CN/EN Bilingual)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kuangre123/three-body-beyond-time

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 8 |
| GitHub | ok: 75 |
| Hugging Face | ok: 0 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 0 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 8/8 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

