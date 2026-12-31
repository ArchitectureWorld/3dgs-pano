---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-30T08:52:49Z
window_end_utc: 2026-12-31T08:51:26Z
generated_at_utc: 2026-12-31T08:51:26Z
item_count: 87
---

# Gaussian Splatting（GS/3DGS）技术情报｜2026-12-31

**统计窗口：** 2026-12-30T08:52:49Z — 2026-12-31T08:51:26Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **87** 项去重后的有效线索：真正新增论文 **7** 项、实质论文修订 **1** 项、代码/版本/项目更新 **79** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis](https://arxiv.org/abs/2612.48734v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [DriveWeave: Feed-Forward Dynamic Scene Geometry for Autonomous Driving](https://arxiv.org/abs/2612.48186v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks](https://arxiv.org/abs/2612.49141v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction](https://arxiv.org/abs/2612.48844v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [ChartSplat: Local Geometry from Correspondences for Feedforward Gaussian Splatting](https://arxiv.org/abs/2612.48076v1) | 真正新增 | arXiv | R1/E0 | P0 |

## 分类详述

### [Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis](https://arxiv.org/abs/2612.48734v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-30T16:06:53Z
- **更新判定：** 真正新增
- **核心内容：** 3D Gaussian splatting (3DGS) enables photorealistic scene reconstruction and real-time rendering of novel views. Conventional 3DGS pipelines typically rely on computationally expensive structure from motion to estimate camera poses and initialize scene geometry. LiDAR-camera systems, however, can directly leverage existing trajectories and point clouds for initialization. Even with accurate initialization, photometric optimization can move Gaussians away from measured surfaces to compensate for errors in supervision or sensor alignment. To address this problem, we introduce Lightning-GS, an offline 3DGS framework that uses LiDAR geometry throughout reconstruction. First, we adapt Gaussian sampling to local surface geometry and impose direction-dependent bounds on center displacement. Second, the framework projects the map into training views to correct semantic masks and exclude occluded points from depth supervision. Third, spatiotemporal self-calibration accounts for shared extrinsi…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.48734v1

### [DriveWeave: Feed-Forward Dynamic Scene Geometry for Autonomous Driving](https://arxiv.org/abs/2612.48186v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-30T10:35:09Z
- **更新判定：** 真正新增
- **核心内容：** Reconstructing dynamic driving scenes requires jointly modeling 3D geometry and its temporal evolution. Existing paradigms typically estimate geometry and motion independently, lacking explicit mechanisms to couple their evolution and resulting in spatiotemporal scale drift and structural misalignment. We present DriveWeave, a unified feed-forward foundation paradigm for autonomous driving that predicts metric depth, optical flow, 6-DoF ego-motion, and 3D Gaussian primitives from surround-view videos in a single pass. To resolve the quadratic complexity of dense 4D attention, we introduce 4D Synchronized Register Attention (4D-SyncAttn), which leverages view-frame register synchronization to enable efficient global context aggregation. Furthermore, we formulate a flow-driven spatiotemporal evolution mechanism that enforces complementary differentiable photometric and geometric constraints across frames, encouraging a unified and temporally consistent representation of geometry, motion…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.48186v1

### [Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks](https://arxiv.org/abs/2612.49141v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-30T18:57:00Z
- **更新判定：** 真正新增
- **核心内容：** Immersive 3D scene streaming over fifth-generation and beyond (5G/B5G) networks is expected to support demanding applications such as extended reality, holographic communication,and interactive volumetric visualization.Gaussian-based scene representations, including 3D Gaussian Splatting and its dynamic extensions, provide high visual quality and real-time rendering capabilities, but their deployment over mobile networks remains constrained by large data volumes, reconstruction complexity,and stringent delivery requirements.In this context, compression is essential not only to reduce storage and transmission overhead, but also to enable scalable immersive content delivery under bandwidth and concurrency constraints. This paper presents an end-to-end evaluation of compression-aware delivery strategies for Gaussian-based immersive scene streaming over a free5GC-based 5G/B5G user-plane platform. The evaluation considers application-layer HTTP delivery through the Data Network--UPF--gNB/R…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.49141v1

### [CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction](https://arxiv.org/abs/2612.48844v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-30T16:50:27Z
- **更新判定：** 真正新增
- **核心内容：** Feed-forward Gaussian Splatting enables efficient surface reconstruction from sparse views, yet the geometry of its predicted primitives remains ambiguous under rendering-driven supervision. Specifically, distinct primitive configurations can produce similar renderings, as geometric errors can be compensated for by adjustments to appearance parameters. To resolve this ambiguity, we propose CoSplat, a feed-forward 2DGS framework that explicitly constrains surfel geometry. We first introduce Geometry-Calibrated Normal Supervision to directly regularize primitive orientations and mitigate geometric drift caused by geometry-appearance compensation. Since local normal constraints are insufficient to recover globally coherent geometry from sparse views, we further propose Confidence-Guided Tangent-Plane Depth Propagation, which translates reliable local orientations into surface-aligned depth hypotheses and validates them using multi-view geometric evidence, thereby promoting globally coher…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.48844v1

### [ChartSplat: Local Geometry from Correspondences for Feedforward Gaussian Splatting](https://arxiv.org/abs/2612.48076v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-30T09:23:51Z
- **更新判定：** 真正新增
- **核心内容：** Feedforward 2D Gaussian splatting reconstructs scenes from two posed images by predicting Gaussian centers in each source view. Since training is mainly driven by target-view reconstruction, these centers receive weak and indirect geometric supervision. To strengthen center supervision, sparse cross-view correspondences offer reliable triangulated points, but this geometry is available only at matched pixels. The remaining challenge is to propagate such match-level geometry to nearby unmatched centers on the same surface. We propose ChartSplat, which converts each verified match into a local surface chart and propagates its geometric signal to neighboring centers during training. ChartSplat constructs a shared local chart and two independently sampled source-side center sets, and supervises their centers with three complementary constraints: seed localization anchors the matched 3D point, plane adherence constrains unmatched centers within the local chart, and cross-view set alignment…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.48076v1

### [Hiding in Plain Sight: Test-Time Invisible Watermark Attack in Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.48688v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-30T15:47:23Z
- **更新判定：** 真正新增
- **核心内容：** Feed-forward 3D Gaussian Splatting (3DGS) enables rapid novel view synthesis from sparse context views, making the models practical for deployment. This accessibility also creates a security risk: unauthorized content manipulations. Existing 3DGS watermark methods primarily address owner-side protection by embedding ownership watermarks during training or fine-tuning, yet leave the offensive attacker-side misuse largely unexplored, where an attacker may inject unauthorized watermark without modifying a publicly deployed feed-forward model. In this paper, we present TWGS-Attack, the first test-time invisible watermark against feed-forward 3DGS, in which stealthy perturbations on input context views are disguised as ordinary user inputs, leading frozen models to render the attacked novel views faithfully. Our pipeline develops basic and stealthy attacks, proposing adversarial watermark with stealth-preserving optimization to balance watermark decoding accuracy and rendering fidelity. Ex…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.48688v1

### [GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement](https://arxiv.org/abs/2612.48566v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-30T14:48:38Z
- **更新判定：** 真正新增
- **核心内容：** Recovering editable materials and illumination from 3D Gaussian scenes is challenging because photometric fitting can entangle these factors, while dense material supervision incurs substantial generation costs. We propose GaIR-Agent, the first agentic framework for Gaussian inverse rendering, which couples visual reasoning with physically based optimization to adapt supervision and fitting to scene evidence. A Scene Analysis Agent initializes illumination and groups related views for joint material-target generation. An Evaluator Agent diagnoses attribute-specific defects through explicit scoring rules, while a Planner Agent integrates visual evidence, optimization feedback, and fitting priors to select group-attribute supervision and configure the optimization strategy for each round. Emitter-Aware Physical Optimization (EAPO) further improves material-lighting separation through source calibration and scene-specific light transport under accumulated material constraints. On FIPT-Sy…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.48566v1

### [Completion-Aware Compression for Progressive 3D Gaussian Splatting](https://arxiv.org/abs/2611.32628v2)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-30T13:34:18Z
- **更新判定：** 实质修订
- **核心内容：** 3D Gaussian Splatting (3DGS) enables high-quality novel-view rendering, but its large scene representations are costly to transmit. Pruning and compression reduce file sizes, yet progressive delivery also requires usable reconstructions before the full scene arrives. Existing progressive representations provide partial scenes, but level-based updates are limited by predefined coding boundaries. This paper presents a progressive 3DGS codec that balances attribute fidelity with the image benefit of making Gaussians available earlier. Its single compact stream supports partial 3D reconstruction and adds newly decoded Gaussians as more bytes arrive. The stream supports fine-grained updates at arbitrary received-byte budgets, without separate encodings or later attribute refinement. At matched complete-file sizes and received bytes, completion-aware allocation improves 1/8 PSNR over attribute-only allocation by 0.48-1.43 dB. The proposed codec compresses original 3DGS representations by 62…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2611.32628v2

### [Don't fold the 3D-filter floor into the splats at every refine (#592) refine() baked the Mip-Splatting floor into the raw scales and opacities, then attached a new floor that the next refine baked in again. The effect compounded, so splats kept growing and fading. Keep the raw params and only replace the attached floor. Pruning still uses the filtered opacity and scale. The floor now also stays attached and refreshed for the last 10% of training, where it used to be baked in. Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>](https://github.com/ArthurBrussee/brush/commit/edc7b67e32598fd9092007f90597e222333108f3)

- **主题：** 训练与优化
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-30T23:09:25Z
- **更新判定：** 代码实质更新
- **核心内容：** Don't fold the 3D-filter floor into the splats at every refine (#592) refine() baked the Mip-Splatting floor into the raw scales and opacities, then attached a new floor that the next refine baked in again. The effect compounded, so splats kept growing and fading. Keep the raw params and only replace the attached floor. Pruning still uses the filtered opacity and scale. The floor now also stays attached and refreshed for the last 10% of training, where it used to be baked in. Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [Run wasm constructors once at startup (fixes ~50x slower web training) (#580) * Run wasm constructors once at startup Without an explicit call to __wasm_call_ctors, wasm-ld treats the module as command-style and inserts a call to it at the start of every exported function. Since the CubeCL port pulled in pliron (which registers its types through inventory), every JS -> wasm callback re-ran all those constructors. In the browser this made a training step take ~1.5 s instead of ~30 ms on an RTX 3070. Calling it once from the wasm-bindgen start function makes the linker stop inserting the per-export calls. * Run wasm constructors once in brush-js too --------- Co-authored-by: KcUp <238320638+thomaspurviance123-a11y@users.noreply.github.com> Co-authored-by: Arthur Brussee <arthur.brussee@gmail.com>](https://github.com/ArthurBrussee/brush/commit/965e7d15e00d0911b8e6f31d294a5ae86055de00)

- **主题：** 训练与优化
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-30T22:39:45Z
- **更新判定：** 代码实质更新
- **核心内容：** Run wasm constructors once at startup (fixes ~50x slower web training) (#580) * Run wasm constructors once at startup Without an explicit call to __wasm_call_ctors, wasm-ld treats the module as command-style and inserts a call to it at the start of every exported function. Since the CubeCL port pulled in pliron (which registers its types through inventory), every JS -> wasm callback re-ran all those constructors. In the browser this made a training step take ~1.5 s instead of ~30 ms on an RTX 3070. Calling it once from the wasm-bindgen start function makes the linker stop inserting the per-export calls. * Run wasm constructors once in brush-js too --------- Co-authored-by: KcUp <238320638+thomaspurviance123-a11y@users.noreply.github.com> Co-authored-by: Arthur Brussee <arthur.brussee@gmail.com>
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [harry7557558/spirula-studio](https://github.com/harry7557558/spirula-studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T01:53:09Z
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
- **发布时间/更新时间：** 2026-12-30T22:05:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Train, inspect, edit, automate, and export 3D Gaussian Splatting scenes from a single native application.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MrNeRF/LichtFeld-Studio

### [Keep the fisheye focal exact when the KB4 polynomial folds inside the image (#581) Camera stores its intrinsics as a field of view and recovers the focal with fov_to_focal on every render. Since #538, kb4_invert_d clamps any target past the fold of the distortion polynomial to the fold. That is right for the cull, but it makes focal -> fov -> focal lossy when the image edge lies past the fold: the focal comes back as (pixels / 2) / d(fold). For one lens of a dual-fisheye 360 camera that folds 1861 px from the centre of a 3840 px frame, that is 1081.47 instead of 1048.10, so every view of that camera trains and renders magnified by 3.2 %. Convert the image edge through two helpers that continue d past the fold with unit slope. Up to the fold they are kb4_d and kb4_invert_d, so cameras that do not fold inside the image take the same path as before. Past it the fov is no longer an angle the lens can see, only an encoding of the focal. Projection and the angular cull, which is capped at max_render_theta, are unchanged. The ultrawide round-trip test asserted the saturation; it now asserts the round trip. New tests load the 360 lens through the COLMAP loader and check the focal in camera.rs for KB4 and thin-prism. Fixes #564 Co-authored-by: Rohan Thanedar <8039421+rthaneda@users.noreply.github.com> Co-authored-by: Arthur Brussee <arthur.brussee@gmail.com>](https://github.com/ArthurBrussee/brush/commit/362c51fda95f951261820aca726efdb4a5c12d57)

- **主题：** 训练与优化
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-30T23:08:43Z
- **更新判定：** 代码实质更新
- **核心内容：** Keep the fisheye focal exact when the KB4 polynomial folds inside the image (#581) Camera stores its intrinsics as a field of view and recovers the focal with fov_to_focal on every render. Since #538, kb4_invert_d clamps any target past the fold of the distortion polynomial to the fold. That is right for the cull, but it makes focal -> fov -> focal lossy when the image edge lies past the fold: the focal comes back as (pixels / 2) / d(fold). For one lens of a dual-fisheye 360 camera that folds 1861 px from the centre of a 3840 px frame, that is 1081.47 instead of 1048.10, so every view of that camera trains and renders magnified by 3.2 %. Convert the image edge through two helpers that continue d past the fold with unit slope. Up to the fold they are kb4_d and kb4_invert_d, so cameras that do not fold inside the image take the same path as before. Past it the fov is no longer an angle the lens can see, only an encoding of the focal. Projection and the angular cull, which is capped at m…
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [nerficg-project/EViL](https://github.com/nerficg-project/EViL)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T04:20:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code release for the paper "EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nerficg-project/EViL

### [lw-xiong/splat-gs](https://github.com/lw-xiong/splat-gs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T13:50:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SPLAT-GS: empirical paired study of the densification splat budget (B150 vs B650) in sparse-view 3D Gaussian Splatting on LLFF — paper, code, results.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/lw-xiong/splat-gs

### [SPSS46/igc-score](https://github.com/SPSS46/igc-score)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:47:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** IGC-Score: headset-free geometric consistency auditing for 3D Gaussian Splatting (metric, differentiable loss, synthetic and real-scene results)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/SPSS46/igc-score

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:39:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [DDarion/compressed-gaussians-colab](https://github.com/DDarion/compressed-gaussians-colab)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T03:55:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Compressing 3D Gaussian Splatting models on a free Colab T4, evaluated on a phone-captured dataset. Pruning/quantization vs. quality, size, and Gaussian count.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/DDarion/compressed-gaussians-colab

### [Matt-V50/3dgs-mcmc](https://github.com/Matt-V50/3dgs-mcmc)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T03:04:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Reproduction copy of ubc-vision/3dgs-mcmc (NeurIPS 2024); same history + protocol changes
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Matt-V50/3dgs-mcmc

### [mlslabs/MLSLabsGaussianSplattingRenderer-UE](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T06:19:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A high-performance Unreal Engine 5 (UE5) plugin developed by MaLanShan Audio & Video Laboratory, designed for real-time visualization, management, and scalable rendering of 3D Gaussian Splatting (3DGS) and dynamic Volumetric Video (4DGS).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE

### [jagennath-hari/RGBD-3DGS-SLAM](https://github.com/jagennath-hari/RGBD-3DGS-SLAM)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:47:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Build 3D Gaussian maps and track camera motion from RGB video with FoundationGeo and SplatSLAM. Includes semantic regions, a live 3D viewer, ROS 2 camera support, and Docker and Kaggle demos.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jagennath-hari/RGBD-3DGS-SLAM

### [dvt3d/maplibre-three-plugin](https://github.com/dvt3d/maplibre-three-plugin)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T05:36:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** a bridge plugin that cleverly connects MapLibre GL JS with Three.js, enabling developers to implement 3D rendering and animation on maps.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/dvt3d/maplibre-three-plugin

### [nerficg-project/4EVER](https://github.com/nerficg-project/4EVER)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T04:20:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code release for the paper "4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nerficg-project/4EVER

### [mlslabs/MLSLabsGaussianSplattingRenderer-Unity](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-Unity)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T02:26:18Z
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
- **发布时间/更新时间：** 2026-12-31T01:51:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance JAX, Flax NNX, Pallas Mosaic GPU, and CuTe DSL library for differentiable Gaussian Splatting with immutable pytrees and pure functions (3DGS, 2DGS, 3DGUT, LiDAR, 4DGS)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/imgengineer/splatax

### [chanchoen/phase_reconstruction](https://github.com/chanchoen/phase_reconstruction)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T02:05:09Z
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
- **发布时间/更新时间：** 2026-12-31T05:52:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Daily automated 3DGS / 4DGS research, open-source ecosystem, and engineering radar.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/l646773422/3dgs-radar

### [Keep the 3D-filter floor aligned when decimating for LOD (#596)](https://github.com/ArthurBrussee/brush/commit/395e506c9a5f586dd4f08fbec6952af1cbc69e60)

- **主题：** 压缩与轻量化
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-30T22:47:45Z
- **更新判定：** 代码实质更新
- **核心内容：** Keep the 3D-filter floor aligned when decimating for LOD (#596)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [OpenGWM/GWM-Elysium](https://github.com/OpenGWM/GWM-Elysium)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T14:21:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official repository for GWM-Elysium-v1: An Agent-Driven Real-Time Streaming Interactive World Model (SII-OpenGWM Elysium Team).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OpenGWM/GWM-Elysium

### [nerficg-project/efficient-gaussian-appearance](https://github.com/nerficg-project/efficient-gaussian-appearance)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T04:20:38Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Faster-GS with JIT-compiled view-dependent appearance models and a WebGL viewer, described in the 3DV'27 paper "Compact Neural Appearance Models for Efficient Gaussian Splatting"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/nerficg-project/efficient-gaussian-appearance

### [LeeJUNhao791/splatgate](https://github.com/LeeJUNhao791/splatgate)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T03:19:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Don't ship 200MB NaN-exploded Gaussian Splats to mobile WebGPU: audit .ply, .spz, and KHR_gaussian_splatting glTFs for SH bloat, scale anomalies, and VRAM budgets in 50ms.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/LeeJUNhao791/splatgate

### [firede/gshl](https://github.com/firede/gshl)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T04:07:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Learning-Free Compression of 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/firede/gshl

### [Schordinger-Ronin/ConvertGS-J6-R69](https://github.com/Schordinger-Ronin/ConvertGS-J6-R69)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T02:06:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** ConvertGS • Ordered 3DGS to compact, sort-free WSR with J6 calibration and a frozen R69 graph network.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Schordinger-Ronin/ConvertGS-J6-R69

### [muhammedaliaka/hibrit-3d-yakala](https://github.com/muhammedaliaka/hibrit-3d-yakala)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T22:10:45Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Unified mobile Camera2 3D capture, LAN HTTPS/UDP receiver, FUSED ALIKED+LightGlue+COLMAP pipeline, patched restoration repos & Colab L4 3DGS notebooks
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/muhammedaliaka/hibrit-3d-yakala

### [gokayfem/spectral](https://github.com/gokayfem/spectral)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T22:45:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Edit Gaussian splats with GLSL in the browser. Change materials, replace objects, relight a scene and export Gaussian PLY or SPLAT.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/gokayfem/spectral

### [veronicaflint/afterimage-shader](https://github.com/veronicaflint/afterimage-shader)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T03:30:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A real-time shader toolkit that brings Gaussian splat aesthetics and Kirlian-inspired electrical auras to traditional 3D geometry. Built for Unity, Unreal Engine 5, and WebGL with artist-friendly controls and interactive examples.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/veronicaflint/afterimage-shader

### [cameornh/bardo](https://github.com/cameornh/bardo)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:07:17Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A gaussian splatting / sdf physics sandbox
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/cameornh/bardo

### [liuyifan22/shadow](https://github.com/liuyifan22/shadow)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T06:36:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official Repo for the paper "Patronus: Lighting as Geometric Supervision for 3D Gaussian Splatting"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/liuyifan22/shadow

### [Project thin-prism fisheye distortion on the equidistant plane, like COLMAP (#593) * Project thin prism fisheye distortion on the equidistant plane like COLMAP The tangential (p1, p2) and thin-prism (sx1, sy1) terms were evaluated on the pinhole plane (x/z, y/z). COLMAP evaluates them on the equidistant plane theta*(x, y)/r. Forward projection, Jacobian and VJP now follow COLMAP; a GPU test checks them against an f64 COLMAP reference and finite differences. The fix was written by another Brush user who asked not to be named and asked me to submit it. Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com> * Rename iz to inv_z for the typos check Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com> --------- Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com> Co-authored-by: Arthur Brussee <arthur.brussee@gmail.com>](https://github.com/ArthurBrussee/brush/commit/2f4f1da1eab9cedf3501abeebe1679804f29ba91)

- **主题：** SLAM与重建
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-30T22:26:23Z
- **更新判定：** 代码实质更新
- **核心内容：** Project thin-prism fisheye distortion on the equidistant plane, like COLMAP (#593) * Project thin prism fisheye distortion on the equidistant plane like COLMAP The tangential (p1, p2) and thin-prism (sx1, sy1) terms were evaluated on the pinhole plane (x/z, y/z). COLMAP evaluates them on the equidistant plane theta*(x, y)/r. Forward projection, Jacobian and VJP now follow COLMAP; a GPU test checks them against an f64 COLMAP reference and finite differences. The fix was written by another Brush user who asked not to be named and asked me to submit it. Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com> * Rename iz to inv_z for the typos check Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com> --------- Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com> Co-authored-by: Arthur Brussee <arthur.brussee@gmail.com>
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [Load COLMAP SIMPLE_FISHEYE and FISHEYE cameras (#595) * Load COLMAP SIMPLE_FISHEYE and FISHEYE cameras * Name the model id when cameras.bin has an unsupported camera](https://github.com/ArthurBrussee/brush/commit/e884c46c11d5ee23f210db9b0de53e5bdd918d1e)

- **主题：** SLAM与重建
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-30T22:38:08Z
- **更新判定：** 代码实质更新
- **核心内容：** Load COLMAP SIMPLE_FISHEYE and FISHEYE cameras (#595) * Load COLMAP SIMPLE_FISHEYE and FISHEYE cameras * Name the model id when cameras.bin has an unsupported camera
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [NVIDIA/NuRec](https://github.com/NVIDIA/NuRec)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T14:58:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** NVIDIA Omniverse NuRec provides neural reconstruction APIs and libraries to reconstruct and render interactive simulations from real-world data.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/NVIDIA/NuRec

### [darshmenon/rosnav](https://github.com/darshmenon/rosnav)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:04:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Full-stack ROS 2 autonomous navigation: Nav2, SLAM Toolbox, RTAB-Map & ORB-SLAM3 VSLAM, Gazebo Harmonic, Docker, multi-robot fleet coordination, collaborative loop closure, coordinated frontier exploration, MPPI controller, behavior trees, waypoint following & Gaussian Splatting capture on Humble/Jazzy.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/darshmenon/rosnav

### [sou350121/Spatial-Intelligence-Handbook](https://github.com/sou350121/Spatial-Intelligence-Handbook)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T02:13:03Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [eetmie/spark-projects](https://github.com/eetmie/spark-projects)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T19:33:58Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Personal DGX Spark (GB10) ML/robotics playbooks: LLM inference |VLA fine-tune/export/inference | 3DGS scene reconstruction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/eetmie/spark-projects

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:42:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [hi-jeongwonlee/Time-Resolved-3D-Gaussian-Splatting](https://github.com/hi-jeongwonlee/Time-Resolved-3D-Gaussian-Splatting)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T05:57:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Time-Resolved Gaussian Splatting for Multi-Layer and Thin Structure Reconstruction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/hi-jeongwonlee/Time-Resolved-3D-Gaussian-Splatting

### [ZhouYi109/3DGS-SLAM](https://github.com/ZhouYi109/3DGS-SLAM)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T03:16:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZhouYi109/3DGS-SLAM

### [Roykoeniig/Robust-3DGS](https://github.com/Roykoeniig/Robust-3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T18:43:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Robustness of 3D Gaussian Splatting to camera pose errors and image degradation. RGB-D experiments, pose correction and reproducible result tables on TUM and Replica.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Roykoeniig/Robust-3DGS

### [ry-yoshida-dev/CameraParameter](https://github.com/ry-yoshida-dev/CameraParameter)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T14:54:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Camera intrinsics, extrinsics and full camera parameters as arrays for photogrammetry and 3DGS, with COLMAP models and handedness tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ry-yoshida-dev/CameraParameter

### [ziplab/VolSplat](https://github.com/ziplab/VolSplat)

- **主题：** 少视角与前馈
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:55:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** [ECCV 2026] VolSplat: Rethinking Feed-Forward 3D Gaussian Splatting with Voxel-Aligned Prediction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合减少采集成本、缩短建模周期或探索前馈式重建。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ziplab/VolSplat

### [CGGS-26/CGGS](https://github.com/CGGS-26/CGGS)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:50:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** CGGS: Consistency-Augmented Geometric Gaussian Splatting for Ego-Centric 3D Scene Generation (TIP 2026)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/CGGS-26/CGGS

### [alexzhenglong/Ortho-3DGS](https://github.com/alexzhenglong/Ortho-3DGS)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T19:37:05Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** True Digital Orthophoto Generation From Unmanned Aerial Vehicle Imagery Using the Depth-Regulated 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/alexzhenglong/Ortho-3DGS

### [Mistale/gausswerk](https://github.com/Mistale/gausswerk)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T14:54:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A modular toolbox for viewing, cleaning up and editing Gaussian splats
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Mistale/gausswerk

### [fubukisama/GaussianSplattingWorkbench](https://github.com/fubukisama/GaussianSplattingWorkbench)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:49:59Z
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
- **发布时间/更新时间：** 2026-12-31T08:33:30Z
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
- **发布时间/更新时间：** 2026-12-31T02:34:42Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting viewer and editor: open, crop, clean up, merge and convert 3DGS files (PLY, SPZ) and render stills. Open source, Rust + wgpu.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sandraschi/gaussiancraft

### [colddsam/Aether](https://github.com/colddsam/Aether)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T05:03:08Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Modular cross-platform Rust game engine & wgpu editor with a 3D studio, GPU-driven renderer, 3DGS, physics, Rhai scripting, VM testing, and native MCP server.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/colddsam/Aether

### [santosh589/Vision-Language-Models-and-3DGS-for-Spatial-Scene-Understanding-in-Augmented-Reality](https://github.com/santosh589/Vision-Language-Models-and-3DGS-for-Spatial-Scene-Understanding-in-Augmented-Reality)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T18:19:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Vision-Language Models and 3D Gaussian Splatting for Spatial Scene Understanding in Augmented Reality
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/santosh589/Vision-Language-Models-and-3DGS-for-Spatial-Scene-Understanding-in-Augmented-Reality

### [manycoretech/aholo-viewer](https://github.com/manycoretech/aholo-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:23:10Z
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
- **发布时间/更新时间：** 2026-12-31T04:17:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** This repository tracks the latest advancements in 3D Gaussian Splatting from Arxiv, with daily automated updates. Stay up-to-date with cutting-edge research in this exciting field!
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/longxiang-ai/awesome-gaussians

### [xgrids/LCC-Web-SDK](https://github.com/xgrids/LCC-Web-SDK)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:45:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** LCC Web SDK is a 3DGS (3D Gaussian Splatting) software development kit developed by XGRIDS for the Three.js and Cesium.js engines. The SDK encapsulates a series of functions related to rendering, ray casting, and other features and services.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/xgrids/LCC-Web-SDK

### [Yu-Zhengcheng-11/ParkingWorld](https://github.com/Yu-Zhengcheng-11/ParkingWorld)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T15:41:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** ParkingWorld: End-to-End Autonomous Parking Reinforcement Learning from Human Experience in 3DGS Simulation
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Yu-Zhengcheng-11/ParkingWorld

### [affromero/splattie](https://github.com/affromero/splattie)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T03:00:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Generate rigged interactive 3D Gaussian assets for the web.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/affromero/splattie

### [Littlefish202306/Awesome-Watermarking-Code](https://github.com/Littlefish202306/Awesome-Watermarking-Code)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:44:18Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Curated collection of watermarking papers with open-source code (LLM, Image, Diffusion, Audio, Video, 3D/NeRF/3DGS, Model/Dataset) — interactive demos & weekly arXiv auto-tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Littlefish202306/Awesome-Watermarking-Code

### [raymondlo84/video-to-3dgs](https://github.com/raymondlo84/video-to-3dgs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T02:18:55Z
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
- **发布时间/更新时间：** 2026-12-30T17:51:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Real-time viewer for 3DGS scene (.ply) implemented in python with SlangPy and Slang shaders
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Delee0209/SlangPy-3DGS-renderer

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:50:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [OnourImpram/tria-rs](https://github.com/OnourImpram/tria-rs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:10:43Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pure-Rust 3D engine and WebGPU/WASM renderer built as a modern alternative to Three.js (zero first-party unsafe, PBR, CSM, IBL, physics, 3DGS, shader graph)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OnourImpram/tria-rs

### [tritruongarch/tritruongarch.github.io](https://github.com/tritruongarch/tritruongarch.github.io)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:59:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Main portfolio — TristanArchDigitalAI · Eco Architecture, 3D Visualisation, AI Creative, 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tritruongarch/tritruongarch.github.io

### [samaust/openftgs-xr](https://github.com/samaust/openftgs-xr)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:38:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** VR/desktop player for openftgs models
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/samaust/openftgs-xr

### [capncook2009/30-days-of-gaussian-splatting](https://github.com/capncook2009/30-days-of-gaussian-splatting)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:22:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 30 days of hands-on learning about Gaussian splatting and spatial video.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/capncook2009/30-days-of-gaussian-splatting

### [TheSpy/open-vilnius-3d](https://github.com/TheSpy/open-vilnius-3d)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:19:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source 3D Vilnius pilot: DuckDB/GeoParquet urban base + BYO-compute phone-to-3DGS (.spz) Colab pipeline + MapLibre/SparkJS viewer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/TheSpy/open-vilnius-3d

### [crispvane-labs/plinthroam](https://github.com/crispvane-labs/plinthroam)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:02:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Plinthroam — Local-first, zero-PII interactive first-person 3D Gaussian Splat explorer built with React, Three.js, and @sparkjsdev/spark.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/crispvane-labs/plinthroam

### [Jambity11/Tongji-RT-Splatting](https://github.com/Jambity11/Tongji-RT-Splatting)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T06:51:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 同济大学 软件工程 2026秋 计算机图形学 期末项目 | Reproducing RT-Splatting (CVPR 2026 Highlight) on the Van scene and a glass display case at Tongji University. Includes a 3DGS comparison and novel-view flythroughs.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Jambity11/Tongji-RT-Splatting

### [caballerodelespejo123-netizen/ToolsPortal](https://github.com/caballerodelespejo123-netizen/ToolsPortal)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T06:42:31Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 独立桌面与跨端软件交互展台 — WebGL 3DGS 高斯泼溅粒子背景 + 3D 浮雕 Bento 展台（纯静态零构建）
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/caballerodelespejo123-netizen/ToolsPortal

### [holynova/gaussian-splatting-lab](https://github.com/holynova/gaussian-splatting-lab)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T04:22:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 环视 8K 画室与音乐厅，结合翠鸟、水母与土星交互讲解三维高斯泼溅 · Explore 8K interiors and 3D scenes to learn Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/holynova/gaussian-splatting-lab

### [afrizalnehemia/TAD-GS](https://github.com/afrizalnehemia/TAD-GS)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T04:18:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** TAD-GS: turntable 3D Gaussian splatting for measuring plant height and crown width in a hydroponic rack with a fixed webcam
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/afrizalnehemia/TAD-GS

### [anotherlongname/splat-viewer](https://github.com/anotherlongname/splat-viewer)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T04:12:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splat viewer for VR headsets that works offline
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/anotherlongname/splat-viewer

### [rogervendrell/single-frame-3DGS](https://github.com/rogervendrell/single-frame-3DGS)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T17:25:24Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turns one photo of a person into a static 3D Gaussian splat (.ply), locally. You can monitor each step of the process through a web app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rogervendrell/single-frame-3DGS

### [stevenhuynh87/khanhnam-3dgs-nav](https://github.com/stevenhuynh87/khanhnam-3dgs-nav)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-30T14:47:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Đề tài phát triển giải thuật và mô hình học máy cho planning an toàn trên bản đồ 3D Gaussian Splatting có nhãn ngữ nghĩa, chỉ dùng simulation trên GPU của trường (không robot, camera, LiDAR hay mua thiết bị).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/stevenhuynh87/khanhnam-3dgs-nav

### [Load nerfstudio datasets with a PINHOLE camera model (#589) Co-authored-by: Egbertjing <junma2981@gmail.com>](https://github.com/ArthurBrussee/brush/commit/64c2a47de2ede3589e3ee710b2c202f4d67546ca)

- **主题：** 数据集与评测
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-30T20:55:54Z
- **更新判定：** 代码实质更新
- **核心内容：** Load nerfstudio datasets with a PINHOLE camera model (#589) Co-authored-by: Egbertjing <junma2981@gmail.com>
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 可用于补齐内部验收集、指标和横向对比基线。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [Clamp negative radicand in decode_quat to prevent NaN (#591)](https://github.com/ArthurBrussee/brush/commit/c1362529b1a9fcc49ac963f12b624bc9c2f0f5b1)

- **主题：** 其他
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-30T20:53:58Z
- **更新判定：** 代码实质更新
- **核心内容：** Clamp negative radicand in decode_quat to prevent NaN (#591)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [manycoretech/egs](https://github.com/manycoretech/egs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T02:45:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Mirror
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/manycoretech/egs

### [dodosann2024/island-stone-skipping](https://github.com/dodosann2024/island-stone-skipping)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T08:15:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 海岛打水漂 — Three.js + 3D Gaussian Splat interactive watercolor island
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/dodosann2024/island-stone-skipping

### [jzh001/gs-mini](https://github.com/jzh001/gs-mini)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T07:02:29Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jzh001/gs-mini

### [anniebelly/a-day-as-tudigong](https://github.com/anniebelly/a-day-as-tudigong)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T05:39:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 土地公爺爺的一天：Unreal Engine × 3D Gaussian Splatting 第一人稱敘事作品檔案
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/anniebelly/a-day-as-tudigong

### [Atange2023/sculta-3dgs-midi-scene](https://github.com/Atange2023/sculta-3dgs-midi-scene)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T04:48:25Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Agent Skill: Sculta 3D + Three.js PBR + 3D Gaussian Splatting + gm.dls MIDI + unstretched 16:9 flythrough pipeline
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Atange2023/sculta-3dgs-midi-scene

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 8 |
| GitHub | ok: 79 |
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

