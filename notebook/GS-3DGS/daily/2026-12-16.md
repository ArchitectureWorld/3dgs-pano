---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-15T21:02:13Z
window_end_utc: 2026-12-16T13:03:01Z
generated_at_utc: 2026-12-16T13:03:01Z
item_count: 82
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-16

**统计窗口：** 2026-12-15T21:02:13Z — 2026-12-16T13:03:01Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **82** 项去重后的有效线索：真正新增论文 **0** 项、实质论文修订 **0** 项、代码/版本/项目更新 **80** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [Replace ruzstd with zrip for SPZ v4 ZSTD decompression (#513) * Replace ruzstd with zrip for SPZ v4 ZSTD decompression SPZ v4 files store each attribute as its own ZSTD stream. The decoder now inflates them with zrip, a pure-Rust ZSTD library that builds for wasm32 without a C compiler, as ruzstd did. One DecompressContext serves all streams of a file, and each call decodes the first frame of its stream, as ruzstd's StreamingDecoder did. zrip needs Rust 1.89, so the workspace rust-version moves from 1.82. The locked dependencies already needed 1.88 (image 0.25.10). * Fix clippy lints enabled by the rust-version bump With rust-version 1.89, clippy suggests `is_multiple_of` (stable since 1.87) and `as_chunks` (stable since 1.88). Use them at the three odd-length checks and in the three unrolled radix sort loops. The sort loops read the same keys in the same order; `as_chunks` hands out `[T; 8]` arrays instead of slices.](https://github.com/sparkjsdev/spark/commit/de2bebb66c6c294a051b49d6d598594ef37d26d4) | 代码实质更新 | GitHub · sparkjsdev/spark | E2 | P2 |
| 2 | [Add `trimAccumulators` for reclaiming VRAM of oversized `SplatAccumulators` (#505)](https://github.com/sparkjsdev/spark/commit/8bfd00dfe1ab0d8137cdab3fe86d3904f026825c) | 代码实质更新 | GitHub · sparkjsdev/spark | E2 | P2 |
| 3 | [Fix encodeExtSh12Rgb reading degree-2 coefficients at stride 5 (#470) Each degree-2 SH coefficient is an RGB triple, but the loop indexed sh2Rgb at k * 5, so coefficients 1-3 came from the wrong slots and coefficient 4 read past the 15-value array (NaN). Index at k * 3. Claude-Session: https://claude.ai/code/session_01JtbHkmUpoNeo1EwbHiLihG Co-authored-by: jesus luque <jesus.luque@lucab.co.uk> Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>](https://github.com/sparkjsdev/spark/commit/9e092401e2073fe950b4a824f06214ea2c1592bb) | 代码实质更新 | GitHub · sparkjsdev/spark | E2 | P2 |
| 4 | [Exit nonzero when training panics in the CLI (#582) Keep the trainer's join handle and await it after the UI loop, so a panic in the trainer is re-raised instead of ending the run as a normal exit.](https://github.com/ArthurBrussee/brush/commit/28ee6eef8a2af35cafdfc78850bf7799a604bf1c) | 代码实质更新 | GitHub · ArthurBrussee/brush | E2 | P2 |
| 5 | [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio) | 新项目/近期活跃 | GitHub Search | E1 | P2 |

## 分类详述

### [Exit nonzero when training panics in the CLI (#582) Keep the trainer's join handle and await it after the UI loop, so a panic in the trainer is re-raised instead of ending the run as a normal exit.](https://github.com/ArthurBrussee/brush/commit/28ee6eef8a2af35cafdfc78850bf7799a604bf1c)

- **主题：** 训练与优化
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-16T11:02:44Z
- **更新判定：** 代码实质更新
- **核心内容：** Exit nonzero when training panics in the CLI (#582) Keep the trainer's join handle and await it after the UI loop, so a panic in the trainer is re-raised instead of ending the run as a normal exit.
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:50:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Train, inspect, edit, automate, and export 3D Gaussian Splatting scenes from a single native application.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MrNeRF/LichtFeld-Studio

### [HKUST-SAIL/tinyexp](https://github.com/HKUST-SAIL/tinyexp)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:43:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Single-file PyTorch experiments for modern deep learning. Diffusion, Flow Matching, LLM alignment, 3D Gaussian Splatting and more. From CPU demos to multi-GPU training.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/HKUST-SAIL/tinyexp

### [krullmensch/Sweetsplat](https://github.com/krullmensch/Sweetsplat)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T10:24:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** One 3D Gaussian Splat, several pictures: each appears only from its own sweet spot. Rust/Brush trainer, desktop app and studio.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/krullmensch/Sweetsplat

### [cnsdqd-dyb/MG4D](https://github.com/cnsdqd-dyb/MG4D)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:52:22Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** MG4D · Training-Free Spatiotemporal Multigrid Optimization for Online 4D Gaussian Splatting | Project website
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cnsdqd-dyb/MG4D

### [rjjrrr/gaussaudit-3dgs](https://github.com/rjjrrr/gaussaudit-3dgs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:31:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Risk-certified counterfactual densification auditing for 3D Gaussian Splatting.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rjjrrr/gaussaudit-3dgs

### [Yuefan-Zhang-Liberty/budgetGS](https://github.com/Yuefan-Zhang-Liberty/budgetGS)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T10:02:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Quantization-aware 3D Gaussian Splatting compression under a hard byte budget - optimize decoded (landed) quality, not the live model.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Yuefan-Zhang-Liberty/budgetGS

### [Niloux/GeosunSplat](https://github.com/Niloux/GeosunSplat)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T09:16:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Native C++23/CUDA 3D Gaussian Splatting trainer and Win32/D3D11 viewer (derived from LichtFeld Studio)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Niloux/GeosunSplat

### [michaelrubloff/splat-walkthrough](https://github.com/michaelrubloff/splat-walkthrough)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T02:04:04Z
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
- **发布时间/更新时间：** 2026-12-16T04:33:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A vibe-coded world simulator for recreating and exploring physics-based animation.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zju3dv/PhysStudio

### [nixliuxin/Awesome-Gaussian-Splatting-Artists](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:31:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Curated gallery of the world's best Gaussian Splatting, NeRF & 3D/4D capture artists. The Volumography movement.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists

### [wyunqing/KineticGS](https://github.com/wyunqing/KineticGS)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T08:18:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [ECCV2026] KineticGS: Momentum-driven Coherent 4D Gaussian Splatting for Monocular Dynamic Scene Reconstruction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wyunqing/KineticGS

### [mlslabs/MLSLabsGaussianSplattingRenderer-Unity](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-Unity)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T02:04:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A high-performance Unity plugin developed by MaLanShan Audio & Video Laboratory, designed for real-time visualization, management, and scalable rendering of 3D Gaussian Splatting (3DGS) and dynamic Volumetric Video (4DGS).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-Unity

### [imgengineer/splatax](https://github.com/imgengineer/splatax)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T04:51:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance JAX, Flax NNX, Pallas Mosaic GPU, and CuTe DSL library for differentiable Gaussian Splatting with a gsplat-compatible API (3DGS, 2DGS, 3DGUT, LiDAR, 4DGS)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/imgengineer/splatax

### [Aniket-Gujarathi/video4d-gs](https://github.com/Aniket-Gujarathi/video4d-gs)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:07:22Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a casual phone video into a photorealistic 4D (space + time) scene. 3D Gaussian Splatting plus a HexPlane deformation field, with COLMAP poses and one-command video to 4D. Renders novel-view videos at any moment and has a web viewer with a time slider.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Aniket-Gujarathi/video4d-gs

### [SamueleMara/RigEuler3DGS](https://github.com/SamueleMara/RigEuler3DGS)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:36:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Dynamic RigEuler 3D Gaussian Splatting with joint motion estimation
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/SamueleMara/RigEuler3DGS

### [gcanformail-cloud/3d-video-eval-kit](https://github.com/gcanformail-cloud/3d-video-eval-kit)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:30:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Lightweight 3D (Mesh/3DGS) & Video Generation Evaluation Kit: topology redlines, anti-static motion gate, position-debiased VLM-as-a-Judge, and Elo/Bootstrap/Kappa/Alpha/Spearman stats.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/gcanformail-cloud/3d-video-eval-kit

### [Replace ruzstd with zrip for SPZ v4 ZSTD decompression (#513) * Replace ruzstd with zrip for SPZ v4 ZSTD decompression SPZ v4 files store each attribute as its own ZSTD stream. The decoder now inflates them with zrip, a pure-Rust ZSTD library that builds for wasm32 without a C compiler, as ruzstd did. One DecompressContext serves all streams of a file, and each call decodes the first frame of its stream, as ruzstd's StreamingDecoder did. zrip needs Rust 1.89, so the workspace rust-version moves from 1.82. The locked dependencies already needed 1.88 (image 0.25.10). * Fix clippy lints enabled by the rust-version bump With rust-version 1.89, clippy suggests `is_multiple_of` (stable since 1.87) and `as_chunks` (stable since 1.88). Use them at the three odd-length checks and in the three unrolled radix sort loops. The sort loops read the same keys in the same order; `as_chunks` hands out `[T; 8]` arrays instead of slices.](https://github.com/sparkjsdev/spark/commit/de2bebb66c6c294a051b49d6d598594ef37d26d4)

- **主题：** 压缩与轻量化
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-16T03:53:21Z
- **更新判定：** 代码实质更新
- **核心内容：** Replace ruzstd with zrip for SPZ v4 ZSTD decompression (#513) * Replace ruzstd with zrip for SPZ v4 ZSTD decompression SPZ v4 files store each attribute as its own ZSTD stream. The decoder now inflates them with zrip, a pure-Rust ZSTD library that builds for wasm32 without a C compiler, as ruzstd did. One DecompressContext serves all streams of a file, and each call decodes the first frame of its stream, as ruzstd's StreamingDecoder did. zrip needs Rust 1.89, so the workspace rust-version moves from 1.82. The locked dependencies already needed 1.88 (image 0.25.10). * Fix clippy lints enabled by the rust-version bump With rust-version 1.89, clippy suggests `is_multiple_of` (stable since 1.87) and `as_chunks` (stable since 1.88). Use them at the three odd-length checks and in the three unrolled radix sort loops. The sort loops read the same keys in the same order; `as_chunks` hands out `[T; 8]` arrays instead of slices.
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T06:52:15Z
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
- **发布时间/更新时间：** 2026-12-16T12:45:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Utilities to convert HLOD tiled 3D formats (like ptc COPC, 3dgs RAD etc) to OGC-3D-tiles by reusing underlying hierarchy for faster reprocessing - purely translation of hierarchy metadata and underlying geometry)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jo-chemla/3dtiled-to-3dtiles

### [ZehuiWU2009/sgdc-objectgs](https://github.com/ZehuiWU2009/sgdc-objectgs)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T07:17:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code for "Semantic-Guided Density Control for Compact Semantic 3D Gaussian Splatting" (Computers & Graphics), anchor-based instantiation on ObjectGS
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZehuiWU2009/sgdc-objectgs

### [yuweidong/sgdc-gs](https://github.com/yuweidong/sgdc-gs)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T08:16:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [Computers & Graphics] Official code for "Semantic-Guided Density Control for Compact Semantic 3D Gaussian Splatting"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yuweidong/sgdc-gs

### [Dispose SplatMesh and Box3Helper instances before removing them from the scene in editor example (#504)](https://github.com/sparkjsdev/spark/commit/e9fc5838811a26ab38bbc3a09937e036234345e6)

- **主题：** 几何/材质/光照
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-16T03:47:06Z
- **更新判定：** 代码实质更新
- **核心内容：** Dispose SplatMesh and Box3Helper instances before removing them from the scene in editor example (#504)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [yeehengwang/PC-TGS](https://github.com/yeehengwang/PC-TGS)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T08:29:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** PC-TGS: Point-cloud-assisted tangent Gaussian splatting for learning wireless scatterers and extrapolating angular power spectra from dense LiDAR geometry and sparse radio measurements.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yeehengwang/PC-TGS

### [MiroRavaProj/Aertak-Reality-Studio](https://github.com/MiroRavaProj/Aertak-Reality-Studio)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:19:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Drone photos to aligned cameras, Gaussian splat models, orthophotos and surface models on any Vulkan or D3D12 GPU
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MiroRavaProj/Aertak-Reality-Studio

### [sakorman/3dgs-mesh-compare](https://github.com/sakorman/3dgs-mesh-compare)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T00:06:44Z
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
- **发布时间/更新时间：** 2026-12-16T12:27:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A gaussian splatting / sdf physics sandbox
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cameornh/bardo

### [Sixion/3DGS-Mesh-Video-Only-Cesium-](https://github.com/Sixion/3DGS-Mesh-Video-Only-Cesium-)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T08:26:34Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Sixion/3DGS-Mesh-Video-Only-Cesium-

### [zhiyingcodx/Compus_3DGS](https://github.com/zhiyingcodx/Compus_3DGS)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T07:08:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Campus 3D Gaussian Splatting reconstruction, geometry-aware 1D despiking, PlaneFrame Z-axis hole filling, and cross-platform SparkJS viewer.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zhiyingcodx/Compus_3DGS

### [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:41:54Z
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
- **发布时间/更新时间：** 2026-12-16T08:21:35Z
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
- **发布时间/更新时间：** 2026-12-16T02:12:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [Shakthi-Bala/Deep_vio](https://github.com/Shakthi-Bala/Deep_vio)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T09:05:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** PyTorch visual–inertial odometry for 6-DoF relative pose estimation. Uses FiLM to fuse monocular images and IMU data, and compares against vision-only and IMU-only baselines on synthetic sequences from Blender and 3D Gaussian Splatting.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Shakthi-Bala/Deep_vio

### [Woo-Jeonghyeon/hw4-reality-view](https://github.com/Woo-Jeonghyeon/hw4-reality-view)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T08:15:04Z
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
- **发布时间/更新时间：** 2026-12-16T06:49:10Z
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
- **发布时间/更新时间：** 2026-12-16T05:30:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS reconstruction-based robot swarm/comm/interaction research platform
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/arthurlirui/AIRobotSim

### [macunaimaa/room-from-video](https://github.com/macunaimaa/room-from-video)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:44:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Build editable 3D interiors from phone video and measurements. A Codex skill with guides for PyCOLMAP, Gaussian splatting and Blender.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/macunaimaa/room-from-video

### [Draftmode25/FeedForward-for-LichtFeld-Studio](https://github.com/Draftmode25/FeedForward-for-LichtFeld-Studio)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:02:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FeedForward for LichtFeld Studio turns video and photos into COLMAP datasets for Gaussian splatting using LingBot-Map, VGGT-Omega or LoopMap.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Draftmode25/FeedForward-for-LichtFeld-Studio

### [timeDNAtime/S2A-GS](https://github.com/timeDNAtime/S2A-GS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T10:24:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This is a project on 3D reconstruction of ceramics based on an improved 3DGS method.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/timeDNAtime/S2A-GS

### [sakorman/Text2Splat-Agent](https://github.com/sakorman/Text2Splat-Agent)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T07:28:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Text-to-3DGS agent with built-in MCP, free image-model adapters, and local COLMAP + Brush reconstruction. 造物方舟：文字驱动的本地 3DGS Agent。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sakorman/Text2Splat-Agent

### [mekashef/DataRig-iphone](https://github.com/mekashef/DataRig-iphone)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T02:44:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** iPhone multi-sensor 3D capture & calibration rig for COLMAP, 3DGS, and NeRFs
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mekashef/DataRig-iphone

### [kylevirtuous1211/SplatServe-Serving-Live-Feed-Forward-3D-Gaussian-Splatting-to-Many-Users-on-One-GPU](https://github.com/kylevirtuous1211/SplatServe-Serving-Live-Feed-Forward-3D-Gaussian-Splatting-to-Many-Users-on-One-GPU)

- **主题：** 少视角与前馈
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:53:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Multi-user live feed-forward 3D Gaussian Splatting on one GPU: capacity, latency and quality
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合减少采集成本、缩短建模周期或探索前馈式重建。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kylevirtuous1211/SplatServe-Serving-Live-Feed-Forward-3D-Gaussian-Splatting-to-Many-Users-on-One-GPU

### [Muhammad-Yunus/AeroTower](https://github.com/Muhammad-Yunus/AeroTower)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:49:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Airborne Drone 3D Gaussian Splatting, SAM 3.1 Auto-Segmentation & Multi-Operator RF Asset Intelligence Platform
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Muhammad-Yunus/AeroTower

### [whu-wkn/source-anchored-3dgs-demo](https://github.com/whu-wkn/source-anchored-3dgs-demo)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:14:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Project page demo: Source-Anchored 3DGS Vehicle Completion for Controllable Driving Video Generation
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/whu-wkn/source-anchored-3dgs-demo

### [Add `trimAccumulators` for reclaiming VRAM of oversized `SplatAccumulators` (#505)](https://github.com/sparkjsdev/spark/commit/8bfd00dfe1ab0d8137cdab3fe86d3904f026825c)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-16T03:49:41Z
- **更新判定：** 代码实质更新
- **核心内容：** Add `trimAccumulators` for reclaiming VRAM of oversized `SplatAccumulators` (#505)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [Fix encodeExtSh12Rgb reading degree-2 coefficients at stride 5 (#470) Each degree-2 SH coefficient is an RGB triple, but the loop indexed sh2Rgb at k * 5, so coefficients 1-3 came from the wrong slots and coefficient 4 read past the 15-value array (NaN). Index at k * 3. Claude-Session: https://claude.ai/code/session_01JtbHkmUpoNeo1EwbHiLihG Co-authored-by: jesus luque <jesus.luque@lucab.co.uk> Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>](https://github.com/sparkjsdev/spark/commit/9e092401e2073fe950b4a824f06214ea2c1592bb)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-16T03:48:24Z
- **更新判定：** 代码实质更新
- **核心内容：** Fix encodeExtSh12Rgb reading degree-2 coefficients at stride 5 (#470) Each degree-2 SH coefficient is an RGB triple, but the loop indexed sh2Rgb at k * 5, so coefficients 1-3 came from the wrong slots and coefficient 4 read past the 15-value array (NaN). Index at k * 3. Claude-Session: https://claude.ai/code/session_01JtbHkmUpoNeo1EwbHiLihG Co-authored-by: jesus luque <jesus.luque@lucab.co.uk> Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [playcanvas/engine](https://github.com/playcanvas/engine)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:37:09Z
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
- **发布时间/更新时间：** 2026-12-16T11:29:29Z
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
- **发布时间/更新时间：** 2026-12-16T10:37:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This repository tracks the latest advancements in 3D Gaussian Splatting from Arxiv, with daily automated updates. Stay up-to-date with cutting-edge research in this exciting field!
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/longxiang-ai/awesome-gaussians

### [playcanvas/splat-transform](https://github.com/playcanvas/splat-transform)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T09:57:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** CLI tool and library for 3D Gaussian splat processing and conversion
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/playcanvas/splat-transform

### [jaccen/Awesome-Gaussian-Skills](https://github.com/jaccen/Awesome-Gaussian-Skills)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T09:42:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 1000+ arXiv-verified 3DGS methods · 15 AI agent skills · MCP server (34 tools) · open ebook — the AI-native entry to 3D Gaussian Splatting research
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jaccen/Awesome-Gaussian-Skills

### [Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@7b4e972541921f1bc352eb323ef4fc11b1356730/dist/spark.module.js)](https://github.com/sparkjsdev/spark/commit/f2dc8acaeda0575aa6648375ba2feae8590bbd31)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-16T03:55:52Z
- **更新判定：** 代码实质更新
- **核心内容：** Update main CDN URL. (https://cdn.jsdelivr.net/gh/sparkjsdev/spark@7b4e972541921f1bc352eb323ef4fc11b1356730/dist/spark.module.js)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [Generate types from spark-rs for Packed-/ExtSplatsResult (#508)](https://github.com/sparkjsdev/spark/commit/f5ad2f62839a6571578d3577aa6942d400bc49cf)

- **主题：** 实时渲染与展示
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-16T03:52:25Z
- **更新判定：** 代码实质更新
- **核心内容：** Generate types from spark-rs for Packed-/ExtSplatsResult (#508)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/sparkjsdev/spark

### [getgameable/gameable-engine](https://github.com/getgameable/gameable-engine)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T09:51:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A browser game engine where the world is a gaussian splat, the renderer is WebGPU, and all game logic is a WebAssembly component.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/getgameable/gameable-engine

### [kubus-project/kubus-node](https://github.com/kubus-project/kubus-node)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T09:10:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Local Gaussian splatting + IPFS spatial archive node for art.kubus. Process spatial captures on your own GPU, use distributed GPU compute, and contribute storage to a decentralised public art network.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kubus-project/kubus-node

### [saemranian/abu-xr](https://github.com/saemranian/abu-xr)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T05:30:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Abu XR — Native iOS RealityKit AR Viewer for Abu Pages, 60Hz ARKit VIO + LiDAR Camera Tracking, Sub-ms Abu Clock SMPTE Sync, DSLR 3DGS Photogrammetry & UE5/Omniverse Live Composite Suite.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/saemranian/abu-xr

### [muq9738/uav-tools](https://github.com/muq9738/uav-tools)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:31:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** JingGou — Local-first 3D photogrammetry workbench: native OSGB to 3D Tiles 1.1, GeoTIFF orthophotos, photo-to-3DGS, DJI Terra Link, video frame extraction, and offline Cesium/Three.js viewer.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/muq9738/uav-tools

### [IxxyXR/marble-archive](https://github.com/IxxyXR/marble-archive)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:47:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Local Marble Gaussian splat archive, PlayCanvas browser and World Radio
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/IxxyXR/marble-archive

### [lailiazizi/vortex-xr-lab](https://github.com/lailiazizi/vortex-xr-lab)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T09:32:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Vortex XR Lab Gaussian splat viewer - desktop, VR and AR (WebXR, PlayCanvas)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lailiazizi/vortex-xr-lab

### [twatanabe-afk/3DGS-Web-Viewer](https://github.com/twatanabe-afk/3DGS-Web-Viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T08:11:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/twatanabe-afk/3DGS-Web-Viewer

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T07:28:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [Delee0209/SlangPy-3DGS-renderer](https://github.com/Delee0209/SlangPy-3DGS-renderer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T04:43:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A real-time viewer for 3DGS scene implemented in python with SlangPy and Slang shaders
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Delee0209/SlangPy-3DGS-renderer

### [MAdrid1011/FlowGS](https://github.com/MAdrid1011/FlowGS)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T03:09:39Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FlowGS: Depth-Staged Hybrid Dataflow and Scheduling for Distributed Edge 3DGS Rendering
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MAdrid1011/FlowGS

### [XGRIDS Advances the VR Content Ecosystem with Open 3DGS Technology and Cross-Platform XR Integration](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b228c1d2744422e858b9f76c375d06d&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2farticles%2fxgrids-advances-vr-content-ecosystem-110400037.html&c=13716248830504102110&mkt=en-us)

- **主题：** 实时渲染与展示
- **来源：** Bing News
- **发布时间/更新时间：** 2026-12-16T03:04:00Z
- **更新判定：** 行业/媒体动态
- **核心内容：** As the XR industry looks beyond hardware toward richer content, XGRIDS, the spatial intelligence company, is connecting real-world environments with immersive experiences. At United XR 2026, XGRIDS ...
- **成熟度：** 二次来源
- **是否开源：** 不适用
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 属于二次来源或社区线索，只能作为发现入口，必须回查论文、代码或官方公告。

### [mengyan258/3dgs-studio](https://github.com/mengyan258/3dgs-studio)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:41:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 基于 Tauri 2、React 与 Rust 的 3D Gaussian Splatting 桌面工作台：几何重建、分割、原生 Brush 训练、预览与导出。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mengyan258/3dgs-studio

### [Update serde_json to 1.0.157 (#583) Resolves RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659.](https://github.com/ArthurBrussee/brush/commit/37850e4dc2188125c1ecccad0302a02875b72ebe)

- **主题：** 其他
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-16T10:35:56Z
- **更新判定：** 代码实质更新
- **核心内容：** Update serde_json to 1.0.157 (#583) Resolves RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659.
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [Bump dist build](https://github.com/sparkjsdev/spark/commit/7b4e972541921f1bc352eb323ef4fc11b1356730)

- **主题：** 其他
- **来源：** GitHub · sparkjsdev/spark
- **发布时间/更新时间：** 2026-12-16T03:55:52Z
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
- **发布时间/更新时间：** 2026-12-16T13:02:46Z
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
- **发布时间/更新时间：** 2026-12-16T08:03:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Offical code for CYLINDERSPLAT: 3D GAUSSIAN SPLATTING WITH CYLINDRICAL TRIPLANES FOR PANORAMIC NOVEL VIEW SYNTHESIS (ICLR2026)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wangqww/CylinderSplat

### [SongDonghan/person-in-scene](https://github.com/SongDonghan/person-in-scene)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T03:24:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 把一个人放进一个场景：手机拍场景 + 手机拍人，3DGS 布景与骨骼网格合成，光照匹配的虚拟预览与出片。Windows 原生，单张 8 GB 显卡。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/SongDonghan/person-in-scene

### [iiiiiiiword/DCGS](https://github.com/iiiiiiiword/DCGS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:36:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [AAAI 2027] DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/iiiiiiiword/DCGS

### [nicholaslu/gaussian_splatting](https://github.com/nicholaslu/gaussian_splatting)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:55:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian Splatting package for ROS 2
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nicholaslu/gaussian_splatting

### [KongDeShang/stdu-iron-horse](https://github.com/KongDeShang/stdu-iron-horse)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T12:50:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 铁大铁骑 — 石家庄铁道大学校本部 3D 校园摩托战术射击游戏（Three.js / 3DGS）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/KongDeShang/stdu-iron-horse

### [kioshiotani/3dgs-from-scratch](https://github.com/kioshiotani/3dgs-from-scratch)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T11:52:46Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kioshiotani/3dgs-from-scratch

### [wkgreat/gsplatlab](https://github.com/wkgreat/gsplatlab)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T07:39:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** gaussian splat (3dgs) lab
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wkgreat/gsplatlab

### [Cruxia-Labs/cruxia-unreal-pack](https://github.com/Cruxia-Labs/cruxia-unreal-pack)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T07:22:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Drop-in pure-FP32 .ush HLSL shaders for Unreal Engine 5.4-5.6: LWC planet rays, Zero-LUT Substrate multi-scatter BRDF, and 100,000:1 3DGS conics with 20 Lean 4 proofs (CRUXIA-SOURCE-EVAL-1.0)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Cruxia-Labs/cruxia-unreal-pack

### [jiu-afk/3dgs](https://github.com/jiu-afk/3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T06:09:22Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jiu-afk/3dgs

### [LEESB17/gaussian-splatting-robot-task-planning](https://github.com/LEESB17/gaussian-splatting-robot-task-planning)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T03:43:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian Splatting 기반 로봇 태스크 플래닝 — 객체 단위 3DGS 디지털 트윈으로 계획 결과를 미리 렌더링해 실행할 계획을 고름 (MuJoCo Franka · Isaac Sim Stretch 3 · Gemini)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/LEESB17/gaussian-splatting-robot-task-planning

### [Mugen3DDev/3dgs-interactive-visual-content](https://github.com/Mugen3DDev/3dgs-interactive-visual-content)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T01:33:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A technical perspective on 3D Gaussian Splatting for interactive visual
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Mugen3DDev/3dgs-interactive-visual-content

### [yqzhou886/activehd-world-showcase](https://github.com/yqzhou886/activehd-world-showcase)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T01:16:45Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** ActiveHD-World (exp18a) 100% Zero-Leakage Trajectory-Agnostic 3DGS Showcase & Blind Patrol Videos
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yqzhou886/activehd-world-showcase

### [jchen35-UMBC/3DGS](https://github.com/jchen35-UMBC/3DGS)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-16T00:00:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jchen35-UMBC/3DGS

### [Mendileyev21/modelacion-3dgs](https://huggingface.co/spaces/Mendileyev21/modelacion-3dgs)

- **主题：** 其他
- **来源：** Hugging Face 交互演示
- **发布时间/更新时间：** 2026-12-16T05:31:29Z
- **更新判定：** 交互演示更新
- **核心内容：** 近期更新的交互演示；标签：static, gaussian-splatting, 3d, digital-twin, region:us。
- **成熟度：** E1
- **是否开源：** 以页面许可为准
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 0 |
| GitHub | ok: 80 |
| Hugging Face | ok: 1 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 2 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 0 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

