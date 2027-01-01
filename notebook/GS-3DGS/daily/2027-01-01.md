---
schema: architectureworld/gs-intelligence/v1
window_start_utc: 2026-12-31T08:51:26Z
window_end_utc: 2027-01-01T09:07:14Z
generated_at_utc: 2027-01-01T09:07:14Z
item_count: 79
---

# Gaussian Splatting（GS/3DGS）技术情报｜2027-01-01

**统计窗口：** 2026-12-31T08:51:26Z — 2027-01-01T09:07:14Z  
**运行方式：** 每日自动增量；如发生停跑，则从上一份报告末端连续补齐，不丢失中间日期。

## 执行摘要

本轮保留 **79** 项去重后的有效线索：真正新增论文 **4** 项、实质论文修订 **1** 项、代码/版本/项目更新 **74** 项。
排序优先级为原始论文与正式发布，其次是实质代码更新；媒体与社区转发不会压过原始来源。

## 今日最重要的5项更新

| 排名 | 内容 | 类型 | 来源 | 成熟度 | 工程优先级 |
|---:|---|---|---|---|---|
| 1 | [FIRST: Faithful, Interactive, Realistic, Simulation-ready Twins](https://arxiv.org/abs/2612.51199v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 2 | [CATCH: Conservative Analytic Tile Coverage Hierarchy for Nonlinear 3D Gaussian Splatting](https://arxiv.org/abs/2612.51075v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 3 | [PrefixSplat: Shared Level of Detail for Multi-Camera Gaussian Splatting](https://arxiv.org/abs/2612.51054v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 4 | [WorldRW: Consistent Long-Range World Generation by Learning to Read and Write an Online 3D Gaussian Scene](https://arxiv.org/abs/2612.51197v1) | 真正新增 | arXiv | R1/E0 | P0 |
| 5 | [TRACE: High-Fidelity 3D Scene Editing via Tangible Reconstruction and Geometry-Aligned Contextual Video Masking](https://arxiv.org/abs/2604.01207v3) | 实质修订 | arXiv | R2/E0 | P1 |

## 分类详述

### [FIRST: Faithful, Interactive, Realistic, Simulation-ready Twins](https://arxiv.org/abs/2612.51199v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-31T18:59:55Z
- **更新判定：** 真正新增
- **核心内容：** Interactive digital twins must remain faithful to the captured world, even under physics and object rearrangement. Yet existing methods alter the observed geometry and appearance, leave objects incomplete, or produce physically unstable scenes. We present FIRST, a framework that reconstructs faithful, photorealistic, and simulation-ready indoor digital twins from a single RGB video. Our key idea is to preserve observed surfaces while completing unseen regions consistently with their surroundings. We reconstruct instance-level meshes and Gaussian splats, and build a Structure Graph encoding physical relations between objects. Generative priors complete the unseen geometry, which we refine under observation, contact, and support constraints to obtain complete, physically stable objects. We then jointly fit mesh-anchored Gaussians to real images and geometry-grounded synthesized views, extending the observed appearance consistently to unseen surfaces. On ScanNet++ and Seasoned Place, FIR…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.51199v1

### [CATCH: Conservative Analytic Tile Coverage Hierarchy for Nonlinear 3D Gaussian Splatting](https://arxiv.org/abs/2612.51075v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-31T18:24:31Z
- **更新判定：** 真正新增
- **核心内容：** CATCH (Conservative Analytic Tile Coverage Hierarchy) is a training-free method for deciding which image tiles a 3D Gaussian can reach through nonlinear and rolling-shutter cameras. It replaces 3DGUT's 7-point Unscented Transform (UT) so wide-angle fisheye, telephoto, and moving sensors used in autonomous vehicles, drones, and robotics do not lose visible geometry. A 7-point UT can miss the edges of large, peripheral, or moving Gaussians while running extra nonlinear projections on typical splats. Once a tile is discarded early, exact 3D-ray shading cannot recover what was dropped. CATCH reuses the camera derivative already computed for antialiasing on small splats, bounds difficult projections geometrically, and prunes empty tiles using the rays the camera actually samples. Across twelve static 4K SciArt views, CATCH matches its own unpruned reference pixel for pixel in both a research and a production renderer. In the research renderer, it sorts fewer splat-tile pairs than UT (93.67…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.51075v1

### [PrefixSplat: Shared Level of Detail for Multi-Camera Gaussian Splatting](https://arxiv.org/abs/2612.51054v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-31T18:15:19Z
- **更新判定：** 真正新增
- **核心内容：** PrefixSplat is a training-free level-of-detail algorithm for 3D Gaussian splatting. Its goal is to preserve more visible detail at the same rendering budget, using a single scene shared by many cameras, as in autonomous vehicles and drones. Sensor simulation for driving, aerial autonomy, and robotics renders city-scale scenes through wide-angle and telephoto cameras at the same time. Many level-of-detail methods retrain each scene, store separate levels, or apply one scene-wide cutoff. PrefixSplat orders the original splats once per spatial block. Every camera reads from the start of a block and stops where it needs, so the longest request contains all shorter ones. In four-camera tests, PrefixSplat lowered mean perceptual error relative to block-matched PRoGS in all nine combinations of three scenes and three lens groups at equal per-block counts. Sharing one range needed 25.7--29.8% fewer distinct original records than separate per-level copies. Across eight public scenes (57.2M spl…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.51054v1

### [WorldRW: Consistent Long-Range World Generation by Learning to Read and Write an Online 3D Gaussian Scene](https://arxiv.org/abs/2612.51197v1)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-31T18:59:43Z
- **更新判定：** 真正新增
- **核心内容：** Video world models can turn a single image into a long, camera-controlled exploration, but keeping the generated world consistent as it is extended remains difficult. This requires a memory of what has been generated, yet existing memories either hold no explicit scene or are accumulated from per-frame predictions of limited fidelity, and the errors that enter them early are rarely corrected. A 3D Gaussian scene, in contrast, provides an explicit, dense 3D prior and is differentiably renderable, so revising it can be learned directly from images. Building on this, we present WorldRW, a video world model that uses one consolidated 3D Gaussian scene as its memory and learns to read and write it throughout generation. A feed-forward scene updater writes each generated segment into the scene and revises the earlier content it overlaps. A generator trained in a closed loop reads the scene, taking the layout of the world from it and repairing its local errors instead of reproducing them. Th…
- **成熟度：** R1/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2612.51197v1

### [TRACE: High-Fidelity 3D Scene Editing via Tangible Reconstruction and Geometry-Aligned Contextual Video Masking](https://arxiv.org/abs/2604.01207v3)

- **主题：** 训练与优化
- **来源：** arXiv
- **发布时间/更新时间：** 2026-12-31T09:14:42Z
- **更新判定：** 实质修订
- **核心内容：** Existing 3D Gaussian Splatting (3DGS) editing methods primarily focus on appearance modification and often struggle to support flexible geometry editing while preserving structural integrity and scene-consistent appearance. To address this limitation, we present TRACE, a mesh-guided 3DGS editing framework that automatically aligns explicit 3D geometry with Gaussian scenes and decouples Geometric Anchoring from Appearance Harmonization. First, Multi-view 3D-Anchor Synthesis, trained on our MV-TRACE dataset for scene-coherent object addition and modification, generates geometrically aligned editing anchors, while Tangible Geometry Alignment (TGA) performs coarse-to-fine mesh-scene registration. Then, Contextual Video Masking (CVM) integrates projected 3D anchors into an autoregressive video diffusion pipeline, harmonizing their appearance with the surrounding scene while maintaining multi-view consistency. We evaluate TRACE on eight held-out scenes across six editing categories. TRACE c…
- **成熟度：** R2/E0
- **是否开源：** 代码状态待核验
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 预印本结果需等待代码、第三方复现和不同场景独立验证；自动任务不会把作者自报结果视为生产结论。
- **论文原文：** https://arxiv.org/pdf/2604.01207v3

### [fix(autograd): ensure non-contiguous upstream grad_output views are contiguous in _bwd ops (#1116) ### Summary Following the migration of `gsplat`'s C++ `torch::autograd::Function` implementations to Python `torch.library.register_autograd` in `gsplat/cuda/_wrapper.py` (`RegisterSphericalHarmonics`, `RegisterQuatScaleToCovarPreci`, `RegisterProjectionEWA*`, `RegisterRasterizeToPixels*`, etc.), each `Register*.backward` forwards upstream `v_*` gradient tensors directly to `_make_lazy_cuda_func(f"{cls.base}_bwd")(...)`, where the C++ bindings enforce `CHECK_CONTIGUOUS`. Common PyTorch loss reductions and spatial crops—such as `covars.sum().backward()`, `render_colors.mean().backward()`, or sliced ROI losses `render_colors[:, y0:y1, x0:x1, :].sum().backward()`—pass stride-0 `expand()` views or non-contiguous sliced `grad_output` tensors into `backward`, crashing immediately with `RuntimeError: ... must be contiguous` (whereas standard PyTorch autograd ops accept arbitrary strided upstream `grad_output` views). Caught via `cruxia qualify` (`Apache-2.0` 12-check `1D-5D` strided-view differential qualifier) and verified on NVIDIA H100. ### Fix - In `_make_lazy_cuda_func` (`gsplat/cuda/_wrapper.py`), coerce non-contiguous `Tensor` positional arguments to `.contiguous()` when `name.endswith("_bwd")` (zero-overhead check when upstream gradients are already contiguous, and fixes all 12 Python-migrated `Register*.backward` hooks uniformly). ### Minimal Reproducer ```python import torch from gsplat.cuda._wrapper import quat_scale_to_covar_preci quats = torch.randn(8, 4, device="cuda", requires_grad=True) scales = torch.rand(8, 3, device="cuda", requires_grad=True) covars, _ = quat_scale_to_covar_preci(quats, scales, True, False, False) # .sum() produces a stride-(0, 0, 0) expanded upstream grad_output view: covars.sum().backward() # Unpatched HEAD raises RuntimeError: v_covars must be contiguous ```](https://github.com/nerfstudio-project/gsplat/commit/399be6ee57e31cfe25320638e9830f4507b600da)

- **主题：** 训练与优化
- **来源：** GitHub · nerfstudio-project/gsplat
- **发布时间/更新时间：** 2026-12-31T09:18:39Z
- **更新判定：** 代码实质更新
- **核心内容：** fix(autograd): ensure non-contiguous upstream grad_output views are contiguous in _bwd ops (#1116) ### Summary Following the migration of `gsplat`'s C++ `torch::autograd::Function` implementations to Python `torch.library.register_autograd` in `gsplat/cuda/_wrapper.py` (`RegisterSphericalHarmonics`, `RegisterQuatScaleToCovarPreci`, `RegisterProjectionEWA*`, `RegisterRasterizeToPixels*`, etc.), each `Register*.backward` forwards upstream `v_*` gradient tensors directly to `_make_lazy_cuda_func(f"{cls.base}_bwd")(...)`, where the C++ bindings enforce `CHECK_CONTIGUOUS`. Common PyTorch loss reductions and spatial crops—such as `covars.sum().backward()`, `render_colors.mean().backward()`, or sliced ROI losses `render_colors[:, y0:y1, x0:x1, :].sum().backward()`—pass stride-0 `expand()` views or non-contiguous sliced `grad_output` tensors into `backward`, crashing immediately with `RuntimeError: ... must be contiguous` (whereas standard PyTorch autograd ops accept arbitrary strided upstrea…
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/nerfstudio-project/gsplat

### [harry7557558/spirula-studio](https://github.com/harry7557558/spirula-studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T03:57:00Z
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
- **发布时间/更新时间：** 2026-12-31T22:34:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Official code for "InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training"
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jonggul2/InstantGS

### [MrNeRF/LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T15:01:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Train, inspect, edit, automate, and export 3D Gaussian Splatting scenes from a single native application.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MrNeRF/LichtFeld-Studio

### [Fabric-Project/Gossamer](https://github.com/Fabric-Project/Gossamer)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T23:57:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** State of the Art Gaussian Splat training for Apple Silicon
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Fabric-Project/Gossamer

### [ZKHC-Lab/fly2twin](https://github.com/ZKHC-Lab/fly2twin)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T09:05:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Fly2Twin: A single drone flight gives you a 3D digital twin you can explore and train on.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZKHC-Lab/fly2twin

### [SPSS46/igc-score](https://github.com/SPSS46/igc-score)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:48:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** IGC-Score: headset-free geometric consistency auditing for 3D Gaussian Splatting (metric, differentiable loss, synthetic and real-scene results)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/SPSS46/igc-score

### [ry-yoshida-dev/GaussianSplatting](https://github.com/ry-yoshida-dev/GaussianSplatting)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:28:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Trains and renders 3D Gaussian Splatting on Apple Silicon, with interchangeable training engines, msplat and metal-gauss, behind one interface.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ry-yoshida-dev/GaussianSplatting

### [ojellyneck44/splatify](https://github.com/ojellyneck44/splatify)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T01:13:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turn a phone video into a 3D Gaussian splat and a printable 3D model. Trains on your own iPhone or computer, in the browser with WebGPU: no cloud, no app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ojellyneck44/splatify

### [brandfucker/posefree-ttt-3dgs](https://github.com/brandfucker/posefree-ttt-3dgs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T00:43:59Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pose-Free Sparse-View 3DGS with Looped TTT, Adaptive Densification, and Offline Diffusion Distillation
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/brandfucker/posefree-ttt-3dgs

### [chueh0000/scooter-3dgs](https://github.com/chueh0000/scooter-3dgs)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T13:28:04Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 4K iPhone Blackmagic Camera video to 3D Gaussian Splatting pipeline with GPU COLMAP, gsplat MCMC (6GB VRAM), and automatic background cropping
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/chueh0000/scooter-3dgs

### [Matt-V50/3dgs-mcmc](https://github.com/Matt-V50/3dgs-mcmc)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T12:21:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Reproduction copy of ubc-vision/3dgs-mcmc (NeurIPS 2024); same history + protocol changes
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Matt-V50/3dgs-mcmc

### [legndy/3dgs-hybrid-lab](https://github.com/legndy/3dgs-hybrid-lab)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T11:59:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SLAM x 3DGS Hybrid Lab: Feed-Forward (VGGT) + Fast TTO (gsplat MCMC) vs Per-Scene Optimization on nuScenes-mini
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/legndy/3dgs-hybrid-lab

### [SteveSun-qixing/3DGS-Renderer](https://github.com/SteveSun-qixing/3DGS-Renderer)

- **主题：** 训练与优化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T09:43:34Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Renderer: StationGS viewer/optimizer and libgs_display SDK
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合进入训练速度、显存、收敛稳定性和画质的A/B基准。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/SteveSun-qixing/3DGS-Renderer

### [justianbuilds/OpenPersonGS](https://github.com/justianbuilds/OpenPersonGS)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T03:11:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source single-photo to 3D Gaussian Splatting (3DGS) human avatar & portrait pipeline for 1x GPU (RTX 3090/4090/5090). 1.63M-splat 60fps 3D human with agent skill, QA sweep & offline WebGL viewer. Built by @justianbuilds.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/justianbuilds/OpenPersonGS

### [michaelrubloff/splat-walkthrough](https://github.com/michaelrubloff/splat-walkthrough)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T02:20:21Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Direct your gaussian splat into a completely controllable video. A free skill for Claude Code and other AI coding agents, rendering with Remotion, HyperFrames or PlayCanvas.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/michaelrubloff/splat-walkthrough

### [jagennath-hari/RGBD-3DGS-SLAM](https://github.com/jagennath-hari/RGBD-3DGS-SLAM)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T14:55:26Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Build 3D Gaussian maps and track camera motion from RGB video with FoundationGeo and SplatSLAM. Includes semantic regions, a live 3D viewer, ROS 2 camera support, and Docker and Kaggle demos.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jagennath-hari/RGBD-3DGS-SLAM

### [alejandro-soto-franco/governing-landscape](https://github.com/alejandro-soto-franco/governing-landscape)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:43:50Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Governing Generative Landscape Design: 4D Gaussian Splatting + Semantic Hypergraph Integration for Indigenous Heritage Reconstruction
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/alejandro-soto-franco/governing-landscape

### [l646773422/3dgs-radar](https://github.com/l646773422/3dgs-radar)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T05:45:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Daily automated 3DGS / 4DGS research, open-source ecosystem, and engineering radar.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/l646773422/3dgs-radar

### [CooperAndy/Semantic-Dynamic-3DGS-SLAM](https://github.com/CooperAndy/Semantic-Dynamic-3DGS-SLAM)

- **主题：** 动态与4D
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T14:15:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Source code and experiment configurations for Semantic Dynamic 3DGS-SLAM for Autonomous Driving.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于动态场景、Avatar、时序重建或可编辑运动表示预研。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/CooperAndy/Semantic-Dynamic-3DGS-SLAM

### [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T07:53:44Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** High-performance 3D Gaussian Splatting (3DGS) renderer for Three.js with WebGPU and WebGL2 support. Includes a converter to build streamable RAD or SOG scenes with multiple lods.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite

### [muhammedaliaka/hibrit-3d-yakala](https://github.com/muhammedaliaka/hibrit-3d-yakala)

- **主题：** 压缩与轻量化
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T17:52:28Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Unified mobile Camera2 3D capture, LAN HTTPS/UDP receiver, FUSED ALIKED+LightGlue+COLMAP pipeline, patched restoration repos & Colab L4 3DGS notebooks
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合评估Web、移动端、流传输、存储成本和LOD管线。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/muhammedaliaka/hibrit-3d-yakala

### [DJL1n/Online-Instant2DGS-public](https://github.com/DJL1n/Online-Instant2DGS-public)

- **主题：** 几何/材质/光照
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T04:39:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Online-Instant2DGS: Fast Online Surface Reconstruction with 2D Gaussian Splatting | Preprint and benchmarks
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于提升表面、法线、材质、反射或重照明能力。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/DJL1n/Online-Instant2DGS-public

### [rsasaki0109/visloc-rs](https://github.com/rsasaki0109/visloc-rs)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:01:57Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SfM, MVS, visual-inertial SLAM, 3D Gaussian Splatting and map-based localization in Rust
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rsasaki0109/visloc-rs

### [Handle perspective lens distortion that folds inside the image (#597) * Handle perspective lens distortion that folds inside the image, and test cameras against COLMAP * Move the COLMAP reference tests out and trim the fold code * Check the folding lenses against COLMAP too](https://github.com/ArthurBrussee/brush/commit/620863220612de8c727d75d7380c88424c643715)

- **主题：** SLAM与重建
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-31T11:42:53Z
- **更新判定：** 代码实质更新
- **核心内容：** Handle perspective lens distortion that folds inside the image (#597) * Handle perspective lens distortion that folds inside the image, and test cameras against COLMAP * Move the COLMAP reference tests out and trim the fold code * Check the folding lenses against COLMAP too
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [Test camera projections against COLMAP (#602)](https://github.com/ArthurBrussee/brush/commit/88b0d8a0575bacb309344bac28c252665ca588f9)

- **主题：** SLAM与重建
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-31T11:42:52Z
- **更新判定：** 代码实质更新
- **核心内容：** Test camera projections against COLMAP (#602)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [darshmenon/rosnav](https://github.com/darshmenon/rosnav)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T07:36:48Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Full-stack ROS 2 autonomous navigation: Nav2, SLAM Toolbox, RTAB-Map & ORB-SLAM3 VSLAM, Gazebo Harmonic, Docker, multi-robot fleet coordination, collaborative loop closure, coordinated frontier exploration, MPPI controller, behavior trees, waypoint following & Gaussian Splatting capture on Humble/Jazzy.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/darshmenon/rosnav

### [Skeegan123/bloodspatial](https://github.com/Skeegan123/bloodspatial)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T05:46:35Z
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
- **发布时间/更新时间：** 2027-01-01T09:01:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 空間智能的跨 embodiment 手冊 —— 把 SLAM / VIO / 3D 表徵 / 感測器堆疊 / 部署坑 在 機械臂 / 無人機 / 自駕 / 人形 / 水下 之間橫向比較，底層共用 3DGS / VGGT / depth foundation。照見三冊 perception 端（VLA-Handbook + Physics-Controllable-Generation-Handbook 姊妹倉）。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sou350121/Spatial-Intelligence-Handbook

### [koroltony/UCLA_Gateway_Plaza_3DGS](https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T04:18:51Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS Reconstruction of UCLA Gateway Plaza from unstaged outdoor scene video
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/koroltony/UCLA_Gateway_Plaza_3DGS

### [Draftmode25/SplatReel-Studio](https://github.com/Draftmode25/SplatReel-Studio)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T20:33:49Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SplatReel Studio turns 3D Gaussian splats and COLMAP camera paths into animated reveal videos in your browser.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Draftmode25/SplatReel-Studio

### [ry-yoshida-dev/CameraParameter](https://github.com/ry-yoshida-dev/CameraParameter)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T07:09:36Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Camera intrinsics, extrinsics and full camera parameters as arrays for photogrammetry and 3DGS, with COLMAP models and handedness tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ry-yoshida-dev/CameraParameter

### [haiminhtruongisavailable/phone-3d-scanner](https://github.com/haiminhtruongisavailable/phone-3d-scanner)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T03:48:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Phone camera -> Raspberry Pi 3 keyframe hub -> laptop COLMAP + 3D Gaussian Splatting scanner, with a measured baseline (v0).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/haiminhtruongisavailable/phone-3d-scanner

### [zongwave/zongwave.github.io](https://github.com/zongwave/zongwave.github.io)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T19:23:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Zong Wei - personal & 3D reconstruction projects (VGGT / 3DGS / NeRF)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zongwave/zongwave.github.io

### [RealMaker001/Jun-paper-tracker](https://github.com/RealMaker001/Jun-paper-tracker)

- **主题：** SLAM与重建
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T10:31:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Daily arXiv paper tracker: 3DGS, Visual Localization, SLAM, Keypoint Detection, Target Tracking
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合相机定位、在线建图、工程测绘和大场景重建验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/RealMaker001/Jun-paper-tracker

### [Mistale/gausswerk](https://github.com/Mistale/gausswerk)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T23:03:00Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A modular toolbox for viewing, cleaning up and editing Gaussian splats
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Mistale/gausswerk

### [rsasaki0109/Create3D](https://github.com/rsasaki0109/Create3D)

- **主题：** 编辑与生成
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:34:27Z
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
- **发布时间/更新时间：** 2026-12-31T16:50:15Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting viewer and editor: open, crop, clean up, merge and convert 3DGS files (PLY, SPZ) and render stills. Open source, Rust + wgpu.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 可用于对象提取、语义分层、内容编辑和生成式资产工作流。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/sandraschi/gaussiancraft

### [longxiang-ai/awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T04:36:33Z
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
- **发布时间/更新时间：** 2026-12-31T11:11:09Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A high performance 3DGS renderer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/manycoretech/aholo-viewer

### [Read nerfstudio lens intrinsics the way they are written (#599) * Read nerfstudio and instant-ngp lens intrinsics the way they are written * Keep the nerfstudio lens change small](https://github.com/ArthurBrussee/brush/commit/9b5f6509b0449e15fac5910f4542d9c5a8bc5160)

- **主题：** 实时渲染与展示
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-31T11:47:14Z
- **更新判定：** 代码实质更新
- **核心内容：** Read nerfstudio lens intrinsics the way they are written (#599) * Read nerfstudio and instant-ngp lens intrinsics the way they are written * Keep the nerfstudio lens change small
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [Share one shuffled view order across dataloader tasks (#601)](https://github.com/ArthurBrussee/brush/commit/3e7c1cbadfd33f1aa79ba376b8ebe5565bde4823)

- **主题：** 实时渲染与展示
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-31T11:22:11Z
- **更新判定：** 代码实质更新
- **核心内容：** Share one shuffled view order across dataloader tasks (#601)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [pbkx/DirectXSplat](https://github.com/pbkx/DirectXSplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:49:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A C++/Direct3D 12 library for rendering 3D Gaussian Splats in D3D12.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/pbkx/DirectXSplat

### [affromero/splattie](https://github.com/affromero/splattie)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T18:35:20Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Generate rigged interactive 3D Gaussian assets for the web.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/affromero/splattie

### [MAdrid1011/SCARF](https://github.com/MAdrid1011/SCARF)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T10:22:35Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Generalized 3DGS Inference Accerlator
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/MAdrid1011/SCARF

### [laurigates/shoreline-recon](https://github.com/laurigates/shoreline-recon)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T07:35:11Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Water-aware photogrammetry and Gaussian splatting for shoreline structures
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/laurigates/shoreline-recon

### [n1khy/hyper-splat-engine](https://github.com/n1khy/hyper-splat-engine)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T07:03:41Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian Splatting covariance math, depth sorting, and VRAM virtualization in TypeScript.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/n1khy/hyper-splat-engine

### [DisplayXR/displayxr-demo-gaussiansplat](https://github.com/DisplayXR/displayxr-demo-gaussiansplat)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T00:42:37Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** DisplayXR demo — real-time 3D Gaussian Splatting viewer for glasses-free 3D displays (OpenXR + Vulkan, Windows & macOS).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/DisplayXR/displayxr-demo-gaussiansplat

### [shlee929/virtual-village](https://github.com/shlee929/virtual-village)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T05:30:23Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Virtual village: 360/3DGS learning tour for Nepali Grade 2 (Tharu -> Nepali)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/shlee929/virtual-village

### [Littlefish202306/Awesome-Watermarking-Code](https://github.com/Littlefish202306/Awesome-Watermarking-Code)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T22:01:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Curated collection of watermarking papers with open-source code (LLM, Image, Diffusion, Audio, Video, 3D/NeRF/3DGS, Model/Dataset) — interactive demos & weekly arXiv auto-tracking.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Littlefish202306/Awesome-Watermarking-Code

### [OnourImpram/tria-rs](https://github.com/OnourImpram/tria-rs)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:50:02Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Pure-Rust 3D engine and WebGPU/WASM renderer built as a modern alternative to Three.js (zero first-party unsafe, PBR, CSM, IBL, physics, 3DGS, shader graph)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/OnourImpram/tria-rs

### [Gmingxin/splatlab](https://github.com/Gmingxin/splatlab)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:13:06Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Gaussian splatting particle renderer experiments
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Gmingxin/splatlab

### [tritruongarch/tritruongarch.github.io](https://github.com/tritruongarch/tritruongarch.github.io)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T08:10:22Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Main portfolio — TristanArchDigitalAI · Eco Architecture, 3D Visualisation, AI Creative, 3D Gaussian Splatting
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/tritruongarch/tritruongarch.github.io

### [savensale/cube160-xr](https://github.com/savensale/cube160-xr)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T07:11:13Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Cube160 — PlayCanvas Gaussian splat apartment tour with single-controller WebXR
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/savensale/cube160-xr

### [Weishi-corroding/VulkanTriangle](https://github.com/Weishi-corroding/VulkanTriangle)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T07:10:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 从三角形开始的 Vulkan 1.3 教学引擎 | C++17、GLSL、RenderGraph、3DGS、Tiny NeRF 与动画风格渲染，附 14 课中文讲义和测试
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Weishi-corroding/VulkanTriangle

### [takago/GaussianSplat-DotNet](https://github.com/takago/GaussianSplat-DotNet)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T05:25:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Experimental .NET Gaussian Splatting library and StereoKit viewer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/takago/GaussianSplat-DotNet

### [rohan836/RJC-library-3d](https://github.com/rohan836/RJC-library-3d)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T04:23:55Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Interactive 3D CAD & Gaussian Splat preview viewer for R. J. Chavre School Library (32 numbered racks, search, walking route guidance, and reading hall).
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rohan836/RJC-library-3d

### [Archerkattri/Archerkattri](https://github.com/Archerkattri/Archerkattri)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T02:57:12Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Research portfolio — certified/calibrated ML systems: 3DGS confidence (AURA), splat registration (splatreg), certified planning (CERT-FLOW), diffusion caching (HiCache++), robot action-interface adaptation (ActionShift/ActionABI)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/Archerkattri/Archerkattri

### [meu-bot-modulos/meu-bot-video-generativo](https://github.com/meu-bot-modulos/meu-bot-video-generativo)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T02:12:01Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Vídeo generativo do meu-bot: um vídeo a partir de uma frase, gerado por código (3DGS, ASCII, pixel art, combinado e sprite stacking). Instale colando o link em Módulos.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/meu-bot-modulos/meu-bot-video-generativo

### [matchcase/mirror](https://github.com/matchcase/mirror)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T23:09:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Real-time 3D Gaussian Splatting Pepper's Ghost hologram (MirrorFlow) and eye-tracked masked text diffusion (GAZE-TEXT)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/matchcase/mirror

### [TheSpy/open-vilnius-3d](https://github.com/TheSpy/open-vilnius-3d)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T22:47:30Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Open-source 3D Vilnius pilot: DuckDB/GeoParquet urban base + BYO-compute phone-to-3DGS (.spz) Colab pipeline + MapLibre/SparkJS viewer
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/TheSpy/open-vilnius-3d

### [rogervendrell/single-frame-3DGS](https://github.com/rogervendrell/single-frame-3DGS)

- **主题：** 实时渲染与展示
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T13:05:40Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Turns one photo of a person into a static 3D Gaussian splat (.ply), locally. You can monitor each step of the process through a web app.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 适合Web、移动端、VR/AR与实时Viewer的性能验证。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/rogervendrell/single-frame-3DGS

### [Add an opt-in CUDA backend (#604) * Add an opt-in CUDA backend * Read tensors through their layout instead of copying to contiguous](https://github.com/ArthurBrussee/brush/commit/7f66ff4f653dc6ff327b8728e7cd45a1e707a0ab)

- **主题：** GPU与加速实现
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-31T14:30:42Z
- **更新判定：** 代码实质更新
- **核心内容：** Add an opt-in CUDA backend (#604) * Add an opt-in CUDA backend * Read tensors through their layout instead of copying to contiguous
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合在现有训练或渲染链路中直接做内核级基准。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [Launch kernels unchecked (#605)](https://github.com/ArthurBrussee/brush/commit/532458cac6414a948b95e4fe388d3ce965b23655)

- **主题：** GPU与加速实现
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-31T14:30:42Z
- **更新判定：** 代码实质更新
- **核心内容：** Launch kernels unchecked (#605)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 适合在现有训练或渲染链路中直接做内核级基准。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [yyeboah/Awesome-Text-to-3D](https://github.com/yyeboah/Awesome-Text-to-3D)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T13:14:19Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** A growing curation of Text-to-3D, Diffusion-to-3D works.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yyeboah/Awesome-Text-to-3D

### [Place random splats in front of their camera (#600)](https://github.com/ArthurBrussee/brush/commit/ed76dfe5f53bf8a26cc822db5063d11ba507eb8f)

- **主题：** 其他
- **来源：** GitHub · ArthurBrussee/brush
- **发布时间/更新时间：** 2026-12-31T11:07:45Z
- **更新判定：** 代码实质更新
- **核心内容：** Place random splats in front of their camera (#600)
- **成熟度：** E2
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 单次提交或版本说明不等于端到端收益，需在目标GPU、数据集和完整管线中复测。
- **代码仓库：** https://github.com/ArthurBrussee/brush

### [ZhaoRunRunRun/3dgs-tracker](https://github.com/ZhaoRunRunRun/3dgs-tracker)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T10:16:53Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3DGS论文追踪器 - 实时追踪3D Gaussian Splatting最新论文
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/ZhaoRunRunRun/3dgs-tracker

### [jaylen-ca/gsps-demo](https://github.com/jaylen-ca/gsps-demo)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T07:54:32Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** GSPS Naked-Eye 3D Hologram Box Live Demo (3DGS + Off-Axis Head Tracking)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/jaylen-ca/gsps-demo

### [enhansome/enhansome-3dgs](https://github.com/enhansome/enhansome-3dgs)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T05:26:16Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 近期活跃的GS相关仓库。
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/enhansome/enhansome-3dgs

### [zupersun/splat](https://github.com/zupersun/splat)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2027-01-01T01:15:33Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** gaussian splat your favourite objects
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/zupersun/splat

### [AndriiShramko/shramko-gigasplat](https://github.com/AndriiShramko/shramko-gigasplat)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T19:41:27Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Detail where people look: open-source orchestrator for huge, detail-controlled 3D Gaussian Splatting worlds from one image, photos or a 3DGS scan via the World Labs Atlas API and Blender. Camera planner, checks of every generated view, budget-safe batches, PLY/SPZ/SOG/RAD. First street made from one picture: 18.9 M splats.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/AndriiShramko/shramko-gigasplat

### [qwerzaq56-sketch/360-3dgs-appendix](https://github.com/qwerzaq56-sketch/360-3dgs-appendix)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T15:07:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** Online appendix
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/qwerzaq56-sketch/360-3dgs-appendix

### [navgeocom/splathub](https://github.com/navgeocom/splathub)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T12:07:10Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** SplatHub by NAVGEOCOM | 3D Gaussian Splatting (3DGS) and BIM in the browser. User guides, camera links, file formats and videos in English and Russian.
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/navgeocom/splathub

### [yukinokawa/3dgs_minimanimo](https://github.com/yukinokawa/3dgs_minimanimo)

- **主题：** 其他
- **来源：** GitHub Search
- **发布时间/更新时间：** 2026-12-31T11:03:52Z
- **更新判定：** 新项目/近期活跃
- **核心内容：** 3D Gaussian Splatting (MediaProject)
- **成熟度：** E1
- **是否开源：** 是
- **开发价值：** 作为相邻技术线索进入持续跟踪池。
- **局限：** 近期活跃或可演示不代表工程稳定，应核对许可、测试、维护者活跃度和可复现性。
- **代码仓库：** https://github.com/yukinokawa/3dgs_minimanimo

## 数据源状态

| 数据源 | 状态 |
|---|---|
| arXiv | ok: 5 |
| GitHub | ok: 74 |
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

