---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-29T08:58:46Z
window_end_utc: 2026-12-30T08:52:49Z
generated_at_utc: 2026-12-30T08:52:49Z
item_count: 75
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-30

**统计窗口：** 2026-12-29T08:58:46Z — 2026-12-30T08:52:49Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **75** 项去重后的有效线索：真正新增论文 **1** 项、实质论文修订 **4** 项、代码/版本/项目更新 **69** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [Imagine a World with an Evolving Panoramic Memory](https://arxiv.org/abs/2612.47188v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [PanopticQuery: Unified Query-Time Reasoning for 4D Scenes](https://arxiv.org/abs/2604.05638v2) | 实质修订 | arXiv | R2/E0 | P1 |
| 3 | [Characterizing Detectability in 3DGS Poisoning: A Stage-wise Benchmark](https://arxiv.org/abs/2606.03499v2) | 实质修订 | arXiv | R2/E0 | P1 |
| 4 | [DIP-GS: Deep Image Prior For Gaussian Splatting Sparse View Recovery](https://arxiv.org/abs/2508.07372v3) | 实质修订 | arXiv | R2/E0 | P1 |
| 5 | [OmniRaindrop: A Comprehensive Benchmark for Dual-Focused Raindrop Removal under Day and Night Scenes](https://arxiv.org/abs/2510.17719v4) | 实质修订 | arXiv | R2/E0 | P1 |

## 分类详述

### [PanopticQuery: Unified Query-Time Reasoning for 4D Scenes](https://arxiv.org/abs/2604.05638v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-29T16:30:39Z
- **更新判定：** 实质修订
- **核心内容：** Understanding dynamic 4D environments through natural language queries requires not only accurate scene reconstruction but also robust semantic grounding across space, time, and viewpoints. While recent methods using neural representations have advanced 4D reconstruction, they remain limited in contextual reasoning, especially for complex semantics such as interactions, temporal actions, and spatial relations. A key challenge lies in transforming noisy, view-dependent predictions into globally consistent 4D interpretations. We introduce PanopticQuery, a framework for unified query-time reasoning in 4D scenes. Our approach builds on 4D Gaussian Splatting for high-fidelity dynamic reconstruction and introduces a multi-view semantic consensus mechanism that grounds natural language queries by aggregating 2D semantic predictions across multiple views and time frames. This process filters inconsistent outputs, enforces geometric consistency, and lifts 2D semantics into structured 4D ground…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2604.05638v2

### [Characterizing Detectability in 3DGS Poisoning: A Stage-wise Benchmark](https://arxiv.org/abs/2606.03499v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-29T14:48:41Z
- **更新判定：** 实质修订
- **核心内容：** 3D Gaussian Splatting (3DGS) has rapidly emerged as a leading representation for real-time novel view synthesis, but recent work shows it is vulnerable to diverse poisoning attacks, including illusory object injection, computation cost amplification, and post hoc model watermarking. Despite this expanding threat surface, existing studies focus mainly on attack success, while defense and detection remain underexplored. From a detection perspective, a key challenge and opportunity arise from the multi-stage nature of the 3DGS reconstruction pipeline, which produces heterogeneous intermediate representations. Forensic signals for detecting poisoning are inherently stage dependent: an attack introduced at one stage may produce signals that emerge only at later stages. This motivates a stage-wise view of detectability that goes beyond single-stage evaluation. We introduce Poison-3DGS, a benchmark for stage-wise characterization of poisoning detection in 3DGS. It exposes stage-specific arti…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2606.03499v2

### [DIP-GS: Deep Image Prior For Gaussian Splatting Sparse View Recovery](https://arxiv.org/abs/2508.07372v3)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-29T10:24:34Z
- **更新判定：** 实质修订
- **核心内容：** 3D Gaussian Splatting (3DGS) produces high-quality reconstructions with real-time rendering, but struggles in sparse-view settings: it fits the few input views without recovering the correct geometry, causing artifacts from novel viewpoints. We propose DIP-GS, which generates the Gaussians with Deep Image Prior (DIP) networks instead of optimizing them directly. DIP-GS organizes the Gaussians in a ray-aligned layered structure, where each camera ray of a set of anchor views holds a small stack of Gaussians at increasing depths, and convolutional networks generate all their attributes. Their inductive bias acts directly on scene geometry, favoring coherent depth and appearance across neighboring rays. DIP-GS operates either without any pretrained model or with pretrained priors that complement its architectural prior, and extends to 4D reconstruction of dynamic scenes. It achieves state-of-the-art PSNR on most static benchmarks and outperforms prior methods on dynamic scenes, while pro…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2508.07372v3

### [OmniRaindrop: A Comprehensive Benchmark for Dual-Focused Raindrop Removal under Day and Night Scenes](https://arxiv.org/abs/2510.17719v4)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-29T17:29:52Z
- **更新判定：** 实质修订
- **核心内容：** Adherent raindrops on camera lenses are a pervasive source of real-world image degradation, undermining outdoor visual perception for downstream applications such as robotics and 3D scene reconstruction. However, most existing raindrop datasets and methods target only background-focused 2D images, overlooking the equally common raindrop-focused case and the impact of raindrops on 3D scene reconstruction. Moreover, they are almost exclusively daytime, lacking the complex artificial lighting and reflections of nighttime raindrop scenes. To address these issues, we introduce OmniRaindrop, a real-world dataset and benchmark that jointly evaluates 2D raindrop removal and 3D scene reconstruction across raindrop-focused and background-focused captures, under both daytime and nighttime conditions. OmniRaindrop provides spatially aligned raindrop-focused, background-focused, and rain-free ground-truth image sets: a 2D subset of 15,186 aligned pairs/triplets and a 3D subset of 40 real-world sce…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2510.17719v4

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:48:48Z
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
- **发布时间/更新时间：** 2026-12-30T05:15:23Z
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
- **发布时间/更新时间：** 2026-12-30T04:14:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** State of the Art Gaussian Splat training for Apple Silicon
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Fabric-Project/Gossamer

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:07:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [hungnguyen311299/AutoOpti3DGS](https://github.com/hungnguyen311299/AutoOpti3DGS)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T06:45:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Automatic coarse-to-fine frequency modulation, based on Learnable DWT, of 3DGS input images to optimize Gaussian counts.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/hungnguyen311299/AutoOpti3DGS

### [cnsdqd-dyb/gradrelay](https://github.com/cnsdqd-dyb/gradrelay)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:36:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** GradRelay · Whose Gradient Moves a Gaussian? Few-Step Online Optimization for 4D Gaussian Splatting | Project website
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cnsdqd-dyb/gradrelay

### [NguyenHuuPhat2203/lens-aware-gs](https://github.com/NguyenHuuPhat2203/lens-aware-gs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:35:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Lens-aware 3D Gaussian Splatting for drone novel view synthesis: training on raw photos through a differentiable radial-distortion + vignetting camera model instead of COLMAP-undistorted images (CO3133 Deep Learning course project.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/NguyenHuuPhat2203/lens-aware-gs

### [raymondlo84/dec24-train-3dgs](https://github.com/raymondlo84/dec24-train-3dgs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T23:07:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Interactive 3D Gaussian Splatting flythrough of a holiday train display, reconstructed from handheld 4K video (COLMAP 3.11 + Brush)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/raymondlo84/dec24-train-3dgs

### [trap-fish/3dgs-pruning-hcc](https://github.com/trap-fish/3dgs-pruning-hcc)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T22:25:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/trap-fish/3dgs-pruning-hcc

### [imgengineer/splatax](https://github.com/imgengineer/splatax)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T05:59:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance JAX, Flax NNX, Pallas Mosaic GPU, and CuTe DSL library for differentiable Gaussian Splatting with immutable pytrees and pure functions (3DGS, 2DGS, 3DGUT, LiDAR, 4DGS)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/imgengineer/splatax

### [ivanvoid/text2DGS](https://github.com/ivanvoid/text2DGS)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:55:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** trying to made a pipe for text to Dynamic Gaussian splatting (animations)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ivanvoid/text2DGS

### [l646773422/3dgs-radar](https://github.com/l646773422/3dgs-radar)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T05:46:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Daily automated 3DGS / 4DGS research, open-source ecosystem, and engineering radar.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/l646773422/3dgs-radar

### [mathzhuang/mobile-4dgs-demo](https://github.com/mathzhuang/mobile-4dgs-demo)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T00:52:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Splat Studio | Interactive 3DGS and 4DGS scene gallery
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mathzhuang/mobile-4dgs-demo

### [Imagine a World with an Evolving Panoramic Memory](https://arxiv.org/abs/2612.47188v1)

- **主题：** 压缩与轻量化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-29T18:59:44Z
- **更新判定：** 真正新增
- **核心内容：** We present GenFusion360, a method that generates and progressively revises explorable 3D scenes through an evolving panoramic memory. This memory consists of a compact set of panoramas at distinct camera centers, preserving image-space appearance across rounds while providing broad coverage, parallax, and complementary visibility. Given unposed perspective photographs, a feed-forward model reconstructs an initial scene, whose renderings guide a diffusion model to jointly generate the panoramas. As exploration proceeds, the diffusion model jointly revises relevant panoramas and generates additional ones, allowing existing and new content to be coordinated. New input images, whether captured or edited, guide revisions to the relevant scene memory, while the retained memory provides appearance context. The same reconstruction model converts the panoramic memory into an explorable 3D Gaussian scene in a feed-forward pass. Experiments demonstrate improved novel-view quality and scene cover…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.47188v1

### [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T21:01:07Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance 3D Gaussian Splatting (3DGS) renderer for Three.js with WebGPU and WebGL2 support. Includes a converter to build streamable RAD or SOG scenes with multiple lods.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite

### [OpenGWM/GWM-Elysium](https://github.com/OpenGWM/GWM-Elysium)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:21:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official repository for GWM-Elysium-v1: An Agent-Driven Real-Time Streaming Interactive World Model (SII-OpenGWM Elysium Team).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OpenGWM/GWM-Elysium

### [POSTECH team compresses 3D Gaussian Splatting data by 90 percent without losing image quality](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b34c66b3325420690a0bb318c714844&url=https%3a%2f%2fwww.dongascience.com%2fen%2fnews%2f81642&c=14942188256896688979&mkt=en-us)

- **主题：** 压缩与轻量化
- **来源：** Bing News
- **发布时间/更新时间：** 2026-12-29T09:01:00Z
- **更新判定：** 行业/媒体动态
- **核心内容：** A technology has been developed that can cut the data pieces making up a three-dimensional (3D) virtual space down to one-tenth while keeping the original image quality crisp and ...
- **成熟度：** 二次来源
- **是否开源：** 不适用
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 属于二次来源或社区线索，只能作为发现入口，必须回查论文、代码或官方公告。

### [sakorman/3dgs-mesh-compare](https://github.com/sakorman/3dgs-mesh-compare)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T01:45:16Z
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
- **发布时间/更新时间：** 2026-12-30T08:18:54Z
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
- **发布时间/更新时间：** 2026-12-30T08:41:24Z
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
- **发布时间/更新时间：** 2026-12-30T07:19:28Z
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
- **发布时间/更新时间：** 2026-12-30T03:38:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** RGBD-3DGS-SLAM is a monocular SLAM system leveraging 3D Gaussian Splatting (3DGS) for accurate point cloud and visual odometry estimation. By integrating neural networks, it estimates depth and camera intrinsics from RGB images alone, with optional support for additional camera information and depth maps.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jagennath-hari/RGBD-3DGS-SLAM

### [morishuz/adaptive-frame-extractor](https://github.com/morishuz/adaptive-frame-extractor)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:13:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Adaptive video frame extraction for SfM, Gaussian Splatting, and photogrammetry.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/morishuz/adaptive-frame-extractor

### [Skeegan123/bloodspatial](https://github.com/Skeegan123/bloodspatial)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T06:38:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Local 3D reconstruction and Gaussian splatting in Blood, with native dual-fisheye support, visual SLAM and a macOS viewer.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Skeegan123/bloodspatial

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T02:13:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [arthurlirui/AIRobotSim](https://github.com/arthurlirui/AIRobotSim)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T02:55:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS reconstruction-based robot swarm/comm/interaction research platform
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/arthurlirui/AIRobotSim

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T02:21:02Z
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
- **发布时间/更新时间：** 2026-12-30T08:34:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZhouYi109/3DGS-SLAM

### [vishwagw/gym-pybullet-drones-camera](https://github.com/vishwagw/gym-pybullet-drones-camera)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:22:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** osed onboard camera recording for gym-pybullet-drones: RGB frames with exact camera-to-world poses, pinhole intrinsics and metric depth, for visual odometry, SLAM, NeRF/3D Gaussian Splatting (3DGS) and world-model datasets.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/vishwagw/gym-pybullet-drones-camera

### [aadyabubber/sparse-view-3dgs-depth-priors](https://github.com/aadyabubber/sparse-view-3dgs-depth-priors)

- **主题：** 少视角与前馈
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:13:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** With only 3 to 6 photos, 3D Gaussian Splatting falls apart, so I started it from depth estimates instead, which gave +2.03 dB PSNR at 6 views.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合减少采集成本、缩短建模周期或探索前馈式重建。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/aadyabubber/sparse-view-3dgs-depth-priors

### [fubukisama/GaussianSplattingWorkbench](https://github.com/fubukisama/GaussianSplattingWorkbench)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T05:21:01Z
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
- **发布时间/更新时间：** 2026-12-30T06:14:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** AI-native, GPU-native 3D creation platform in Rust. SceneDB + ECS editor with GLB import, point clouds, and Gaussian splat viewport rendering.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rsasaki0109/Create3D

### [sandraschi/gaussiancraft](https://github.com/sandraschi/gaussiancraft)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T02:36:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting viewer and editor: open, crop, clean up, merge and convert 3DGS files (PLY, SPZ) and render stills. Open source, Rust + wgpu.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sandraschi/gaussiancraft

### [Mistale/gausswerk](https://github.com/Mistale/gausswerk)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:27:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A modular toolbox for viewing, cleaning up and editing Gaussian splats
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Mistale/gausswerk

### [bhubbard/lyra-rs](https://github.com/bhubbard/lyra-rs)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T06:06:54Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pure Rust fork and high-performance engine for NVIDIA Project Lyra: Open Generative 3D World Models and Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/bhubbard/lyra-rs

### [colddsam/Aether](https://github.com/colddsam/Aether)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:45:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Modular cross-platform Rust game engine & wgpu editor with a 3D studio, GPU-driven renderer, 3DGS, physics, Rhai scripting, VM testing, and native MCP server.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/colddsam/Aether

### [longxiang-ai/awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:05:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This repository tracks the latest advancements in 3D Gaussian Splatting from Arxiv, with daily automated updates. Stay up-to-date with cutting-edge research in this exciting field!
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/longxiang-ai/awesome-gaussians

### [nandometzger/metal-gauss](https://github.com/nandometzger/metal-gauss)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:31:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Metal-native differentiable 3D Gaussian Splatting for Apple Silicon: fused forward+backward rasterizer on PyTorch MPS, no CUDA anywhere.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nandometzger/metal-gauss

### [xgrids/LCC-Web-SDK](https://github.com/xgrids/LCC-Web-SDK)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T01:48:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** LCC Web SDK is a 3DGS (3D Gaussian Splatting) software development kit developed by XGRIDS for the Three.js and Cesium.js engines. The SDK encapsulates a series of functions related to rendering, ray casting, and other features and services.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/xgrids/LCC-Web-SDK

### [affromero/splattie](https://github.com/affromero/splattie)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T23:43:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Generate rigged interactive 3D Gaussian assets for the web.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/affromero/splattie

### [xinghuoQ/fitmirror](https://github.com/xinghuoQ/fitmirror)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:08:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** FitMirror Atelier — 浏览器端虚拟试衣与数字衣橱工作台：360° 动态试衣镜、WebGL 3DGS 高斯渲染、三维量体尺码、本地智能去背与 AB 分屏对比
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/xinghuoQ/fitmirror

### [Favio8/keepspace](https://github.com/Favio8/keepspace)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T03:45:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source, local-first 3D Gaussian Splatting spatial memory album built to last a decade (Intel iGPU friendly + Android/Tablet offline viewer)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Favio8/keepspace

### [DisplayXR/displayxr-demo-gaussiansplat](https://github.com/DisplayXR/displayxr-demo-gaussiansplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:35:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** DisplayXR demo — real-time 3D Gaussian Splatting viewer for glasses-free 3D displays (OpenXR + Vulkan, Windows & macOS).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/DisplayXR/displayxr-demo-gaussiansplat

### [itswinther/valkeajoulu](https://github.com/itswinther/valkeajoulu)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:49:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Type the year you were born: was it a white Christmas in Helsinki? Old museum photos dissolve into a 3D Gaussian splat of Senate Square, with the snow measured that Christmas Eve. Runs on a phone.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/itswinther/valkeajoulu

### [raymondlo84/video-to-3dgs](https://github.com/raymondlo84/video-to-3dgs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:07:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Phone video → interactive 3D Gaussian Splatting. Torch-free (Brush/Rust+wgpu) pipeline + patched web viewer with byte-based download progress. Replicable: every stage has a verification gate.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/raymondlo84/video-to-3dgs

### [Delee0209/SlangPy-3DGS-renderer](https://github.com/Delee0209/SlangPy-3DGS-renderer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:39:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Real-time viewer for 3DGS scene (.ply) implemented in python with SlangPy and Slang shaders
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Delee0209/SlangPy-3DGS-renderer

### [Littlefish202306/Awesome-Watermarking-Code](https://github.com/Littlefish202306/Awesome-Watermarking-Code)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T00:53:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Curated collection of watermarking papers with open-source code (LLM, Image, Diffusion, Audio, Video, 3D/NeRF/3DGS, Model/Dataset) — interactive demos & weekly arXiv auto-tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Littlefish202306/Awesome-Watermarking-Code

### [lorryjovens-hub/splat-card](https://github.com/lorryjovens-hub/splat-card)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:46:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 单张图片 → 3D 高斯泼溅卡片：浏览器深度估计 + WebGL2 3DGS 渲染，可选 SHARP 后端输出百万级高斯
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lorryjovens-hub/splat-card

### [banjun/USD3DGS](https://github.com/banjun/USD3DGS)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:45:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS USD file reader for RealityKit GaussianSplatComponent, and provides custom compatible 3DGS renderer for Simulator
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/banjun/USD3DGS

### [ldphu1/3dgs-low-vram](https://github.com/ldphu1/3dgs-low-vram)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:57:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ldphu1/3dgs-low-vram

### [wanghaonan5555-stack/harbin-3d-landmarks](https://github.com/wanghaonan5555-stack/harbin-3d-landmarks)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:54:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 哈尔滨双地标（哈尔滨大剧院 & 圣索菲亚教堂）3DGS 移动端自适应展示
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/wanghaonan5555-stack/harbin-3d-landmarks

### [vats1126/3droom-](https://github.com/vats1126/3droom-)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:39:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn any room or corridor into a walkable 3D Gaussian Splat from a standard phone RGB camera (no LiDAR, no ARCore) — Colab T4 + Brush + Three.js Spark
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/vats1126/3droom-

### [OnourImpram/tria-rs](https://github.com/OnourImpram/tria-rs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:34:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pure-Rust 3D engine and WebGPU/WASM renderer built as a modern alternative to Three.js (zero first-party unsafe, PBR, CSM, IBL, physics, 3DGS, shader graph)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OnourImpram/tria-rs

### [TheSpy/open-vilnius-3d](https://github.com/TheSpy/open-vilnius-3d)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:16:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source 3D Vilnius pilot: DuckDB/GeoParquet urban base + BYO-compute phone-to-3DGS (.spz) Colab pipeline + MapLibre/SparkJS viewer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/TheSpy/open-vilnius-3d

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:15:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [dengyangyan0210/CrabCity-SortieGS](https://github.com/dengyangyan0210/CrabCity-SortieGS)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T06:54:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** CrabCity UAV and airborne LiDAR benchmark for incremental aerial 3D Gaussian Splatting. SortieGS uses depth-guided seeding, closed-form plasticity gating and Chrono-Solar.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/dengyangyan0210/CrabCity-SortieGS

### [raymondlo84/bear-xmas-3d](https://github.com/raymondlo84/bear-xmas-3d)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T06:43:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** iPhone video -> 3D Gaussian Splat scene + headless-WebGL flythrough capture (bear-xmas job): pipeline scripts, QA evidence, replication guide
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/raymondlo84/bear-xmas-3d

### [charter-worlds/charter-worlds](https://github.com/charter-worlds/charter-worlds)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T06:30:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Local-first 3DGS & Living Worlds studio — bake Apache-2.0 rooms locally or on Colab, author standees, props, combat, quests, saves & -18 LUFS voices, publish a sub-27 KiB Web Player, and export Godot 4, Unity 6, UE5 & glTF packs
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/charter-worlds/charter-worlds

### [caballerodelespejo123-netizen/ToolsPortal](https://github.com/caballerodelespejo123-netizen/ToolsPortal)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T06:09:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 独立桌面与跨端软件交互展台 — WebGL 3DGS 高斯泼溅粒子背景 + 3D 浮雕 Bento 展台（纯静态零构建）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/caballerodelespejo123-netizen/ToolsPortal

### [tritruongarch/tritruongarch.github.io](https://github.com/tritruongarch/tritruongarch.github.io)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T05:08:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Main portfolio — TristanArchDigitalAI · Eco Architecture, 3D Visualisation, AI Creative, 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tritruongarch/tritruongarch.github.io

### [jammych/SplatViewer](https://github.com/jammych/SplatViewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:56:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A 3D Gaussian splatting viewer in WebGPU, TypeScript and WGSL. A learning exercise: I write the GPU shaders by hand, while Claude (AI) takes care of the rest.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jammych/SplatViewer

### [anotherlongname/splat-viewer](https://github.com/anotherlongname/splat-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:14:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splat viewer for VR headsets that works offline
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/anotherlongname/splat-viewer

### [llg84/gsphoto](https://github.com/llg84/gsphoto)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:10:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** GS相片 · Splat Photo — PICO 全空间 3DGS 照片应用（端侧 SHARP 推理 + 空间交互）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/llg84/gsphoto

### [gamail767yo-a11y/splat-passport](https://github.com/gamail767yo-a11y/splat-passport)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T18:36:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Compare local 3D Gaussian splat PLY files across Three.js and PlayCanvas renderers using reproducible browser evidence. TypeScript tooling.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/gamail767yo-a11y/splat-passport

### [kgomez4734/sidefx-houdini-20-5](https://github.com/kgomez4734/sidefx-houdini-20-5)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T22:18:56Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Builds procedural 3D simulations and VFX pipelines with node-based workflows in the Windows release of Sidefx Houdini 20 5.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/kgomez4734/sidefx-houdini-20-5

### [Kousei0329/HALO-GS](https://github.com/Kousei0329/HALO-GS)

- **主题：** 工业产品与平台
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:46:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** HALO-GS: Entropy Coding of 3D Gaussian Splatting with Neighboring-Anchor Context Complementing the Hash Grid (code to be released upon acceptance)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于判断产品集成、交互体验和商业化成熟度。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Kousei0329/HALO-GS

### [astrofra/splat-workbench](https://github.com/astrofra/splat-workbench)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T08:07:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian Splat Workbench
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/astrofra/splat-workbench

### [pietmas/3DGS-DEC](https://github.com/pietmas/3DGS-DEC)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:40:47Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/pietmas/3DGS-DEC

### [qwer10029/SplatLab](https://github.com/qwer10029/SplatLab)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T07:37:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 基于 3DGS 的虚实融合机器狗导航仿真 · Browser-based ground navigation, mixed reality replay, and reproducible experiments
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/qwer10029/SplatLab

### [enhansome/enhansome-3dgs](https://github.com/enhansome/enhansome-3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T04:01:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/enhansome/enhansome-3dgs

### [Deeps-Touch/worldwalk-3d-map](https://github.com/Deeps-Touch/worldwalk-3d-map)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-29T22:08:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 地球仪 + 3D 城市 + 街景 + 3DGS 交互地图：可行性评估、操作流程、手机长图与制作教程
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Deeps-Touch/worldwalk-3d-map

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 5 |
| GitHub | ok: 69 |
| Hugging Face | ok: 0 |
| Reddit | degraded: HTTPError: HTTP Error 403: Blocked |
| Bing News | ok: 2 |
| 模型综合研判 | skipped: 未配置兼容 OpenAI 的模型提供方 |
| 论文原文 | ok: 5/5 |

## 去重与可信度说明

- arXiv ID、GitHub commit/release/repository ID、Hugging Face资源ID和Reddit ID作为首要去重键。
- 标题一致时，原论文或正式发布优先于媒体、社区二次传播，并保留交叉来源名称。
- 数据源故障明确记录为 `degraded`，不会被伪装成“今日没有更新”。
- 未能核验的代码、产品和成熟度会明确标记，不生成虚构的开源状态或性能数字。

