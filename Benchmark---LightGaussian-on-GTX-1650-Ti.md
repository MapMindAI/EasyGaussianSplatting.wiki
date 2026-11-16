# Benchmark - LightGaussian on GTX 1650 Ti

Local pruning and recovery pilot, 2026-11-14. Follows the [research directions and experiment plan](Research---Paper-Directions-and-Local-GPU-Experiments).

## How LightGaussian compresses a model

LightGaussian starts with a trained 3D Gaussian Splatting model. Each Gaussian stores position, scale, rotation, opacity, and spherical harmonics (SH) coefficients for view-dependent color. Compression proceeds through **pruning and recovery → SH distillation → VecTree attribute compression**. It retains the Gaussian representation throughout. See the authors' [method overview](https://lightgaussian.github.io/#method-overview).

### 1. Prune Gaussians, then recover appearance

Render the training cameras and accumulate each Gaussian's contribution across pixels and views. Combine this with opacity and an adjusted volume factor to estimate global significance; remove the lowest-ranked Gaussians. This considers scene coverage rather than opacity alone. Fine-tune the surviving Gaussians against the original training photographs, without further densification, so they compensate for the removed primitives. Fewer Gaussians reduce storage and rendering work. See [paper §3.2](https://arxiv.org/html/2311.17245v4#S3.SS2).

Our pilot estimates significance from 120 sampled views and tests retaining 50%, 34%, and 20%, followed by separate 500-step recovery runs. These sampling and recovery budgets are local experiment settings.

### 2. Reduce color coefficients through SH distillation

Lower the SH degree and train the smaller student to match renders from a frozen, higher-degree teacher. The original method adds synthetic camera positions near training views to supervise appearance between captured viewpoints. Distillation helps recover view-dependent effects lost by simply truncating coefficients. See [paper §3.3](https://arxiv.org/html/2311.17245v4#S3.SS3).

In the implementation's degree convention, each Gaussian has `3 × (degree + 1)²` color coefficients: degree 3 uses 48 floats; degree 2 uses 27. Geometry and opacity do not shrink just by lowering SH degree. See the [upstream attribute layout](https://github.com/VITA-Group/LightGaussian/blob/6676b983e77baadd909effc56a6aaadafa964dcc/vectree/vectree.py).

Our SH2 branch starts from the **306k pruned model before RGB recovery**, freezes geometry and opacity, and fits only appearance to the original 900k teacher for 500 steps. It uses no synthetic pseudo-views. Its 46.51 MB result is therefore a separate branch from the 72.22 MB RGB-recovered model below.

### 3. Encode attributes with VecTree

VecTree applies vector quantization to less-significant Gaussians' SH vectors: store a shared codebook and a small index per vector. More-significant SH vectors, scale, rotation, and opacity use float16; the paper describes lossless octree coding for positions. See [paper §3.4](https://arxiv.org/html/2311.17245v4#S3.SS4).

The checked-out [quantization script](https://github.com/VITA-Group/LightGaussian/blob/6676b983e77baadd909effc56a6aaadafa964dcc/vectree/vectree.py) packages codebooks, packed indices, masks, reduced-precision attributes, and positions in compressed NumPy files; it does not invoke the paper's octree position codec. Its encoded package and decoded float32 PLY have different sizes. **Neither VecTree encoding nor octree compression has been tested in this pilot.**

| Stage | What becomes smaller | Local coverage |
| --- | --- | --- |
| Pruning and recovery | Number of Gaussians | Completed at three retention ratios |
| SH distillation | Color coefficients per Gaussian | Short degree-3 → degree-2 adaptation |
| VecTree | Storage needed to encode remaining attributes | Untested |

Pruning and SH reduction shrink our ordinary PLY files. Encoded package size and peak training VRAM require separate measurements: compression of an existing model does not establish that training it from scratch fits in 4 GB.

## Relevance to our MCMC training and research direction

The target is fewer Gaussian primitives and lower training memory while preserving appearance. VecTree is outside this experiment direction: it includes lossy attribute quantization, but does not reduce primitive count, and its encoded file size does not establish training VRAM savings. The method description above records it for completeness.

### SH degree is already configurable

The repository exposes `sh_degree` in [JobParameters defaults](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/gsplat_server/config/gsplat_train_defaults.proto.txt). Training directly at degree 2 is an essential baseline. LightGaussian adds teacher supervision and pseudo-views after reducing degree; selecting a lower degree alone is existing functionality, not a new contribution.

### MCMC relocation does not shrink the population

LightGaussian pruning and the original densify/prune rules both manage the Gaussian population, but use different criteria and schedules. LightGaussian ranks global significance across views and deletes weak contributors before recovery. This can be applied after MCMC training without requiring the original split/clone strategy. See [LightGaussian §3.2](https://arxiv.org/html/2311.17245v4#S3.SS2).

| Mechanism | Treatment of weak Gaussians | Population change |
| --- | --- | --- |
| MCMC relocation | Move low-opacity Gaussians to locations sampled from live Gaussians; adjust opacity and scale | None |
| MCMC growth | Add Gaussians while below `cap_max` | Increases |
| LightGaussian pruning | Delete Gaussians with low global significance | Decreases |

In the checked-out [MCMC implementation](https://github.com/nerfstudio-project/gsplat/blob/512d366b67073d77ca099ede742683c165dfc23b/gsplat/strategy/mcmc.py), growth computes `target = min(cap_max, int(1.05 * current_count))` and adds `max(0, target - current_count)`. **Lowering `cap_max` on an existing 900k model does not shrink it.** Raising `min_opacity` triggers more relocation rather than deletion; `prune_opa` belongs to DefaultStrategy.

MCMC allocates its available population through opacity-based relocation and optimization. It does not explicitly seek the smallest population preserving appearance. Global significance pruning therefore tests for redundancy that MCMC may leave; its benefit remains an empirical question.

### Proposed comparison

1. Score the completed MCMC model across training views.
2. Physically remove low-significance Gaussians, for example 900k → 306k, updating parameter tensors and optimizer state consistently.
3. Recover against photographs with growth, relocation, and positional noise disabled. Otherwise growth may refill the population. In this implementation, `refine_stop_iter` stops relocation and growth but does not itself stop noise injection; noise has a separate control.
4. Compare with MCMC trained directly at 306k, holding SH degree, image split, renderer, resolution, and loss settings constant. Include an unpruned recovery control, report optimization budgets, and measure quality, rendering speed, ordinary PLY size, and peak memory across the entire workflow.

**Research question:** does training a larger population and then shrinking it preserve more quality than training directly at the final budget? The current pilot does not answer this comparison. It also does not establish that the larger initial training run fits in 4 GB.

A candidate paper direction is to reduce the budget during MCMC training while preserving quality and keeping the entire run within 4 GB. This requires a defined removal rule and budget schedule, evaluation against fixed-budget MCMC, and a literature review before claiming novelty. Adding existing LightGaussian pruning after MCMC training is a useful baseline, but alone does not establish a new contribution. Any claim that deletion preserves MCMC's theoretical transition properties needs separate justification.

## Hardware and source

- GPU: NVIDIA GeForce GTX 1650 Ti, 4,096 MiB VRAM, compute capability 7.5.
- Driver: 580.178.04. Container: `ghcr.io/mapmindai/gaussiansplatting:latest`; PyTorch 2.9.1+cu128, CUDA toolkit 12.8 for extension compilation.
- Source: `data/VID_20260904_155849_009/gsplat.ply`, 900,000 Gaussians, SH degree 3, 212,401,477 bytes. The source and capture were mounted read-only.
- Source SHA-256: `a56b54cc362fc7dba482c25ffae75d7a74d36606239fb451fe872d0ed6fa6ce8`.
- [LightGaussian](https://github.com/VITA-Group/LightGaussian) revision: `6676b983e77baadd909effc56a6aaadafa964dcc`; rasterizer revision: `240618bbc5fb21c270a0c5babb292615011a2f15`.

This is a pilot using LightGaussian's scoring, renderer, and optimizer, not a full reproduction of its paper. A short SH distillation adaptation is included below; VecTree quantization has not been tested.

## Protocol

The original scene has 2,040 registered cube-face images, each 1000 x 1000 pixels. Evaluation uses 24 evenly sampled images from panorama frame numbers divisible by 8. Scoring and recovery exclude **all faces** of those panoramas.

The source model's original training split is unverified: call these evaluation views, not unseen test views. Compare variants on the same cameras, images, black background, and renderer. The baseline is visibly blurred before compression.

LightGaussian's global significance is estimated on 120 evenly sampled training images at 500 x 500 pixels, then adjusted by volume with exponent 0.1. Retain exactly 50%, 34%, or 20% of the ranked primitives. On those sampled views, 38.26% of source primitives have zero measured importance; that does not establish invisibility from every viewpoint.

Recovery runs 500 steps at 500 x 500, with CPU-resident images, existing per-image masks, SSIM weight 0.5, fixed Gaussian population, and no depth loss. Position learning rate decays from 0.000016 to 0.0000016, scaled by scene extent; other optimizer settings come from LightGaussian. All variants use the same seeded camera sequence. An unpruned model receives the same 500 steps as a control.

Final evaluation reloads each saved PLY and renders at the original 1000 x 1000 resolution. PSNR, SSIM, and AlexNet LPIPS below compare against RGB photographs without masking; masks are used during recovery. File sizes use decimal MB and preserve the source PLY schema, with SH degree 3 throughout.

## Results at original resolution

| Variant | Gaussians | PLY MB | PSNR up | SSIM up | LPIPS down |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original | 900,000 | 212.40 | 15.8066 | 0.5604 | 0.6213 |
| Keep 50%, no recovery | 450,000 | 106.20 | 15.8083 | 0.5603 | 0.6213 |
| Keep 34%, no recovery | 306,000 | 72.22 | 15.7971 | 0.5576 | 0.6227 |
| Keep 20%, no recovery | 180,000 | 42.48 | 15.6046 | 0.5469 | 0.6348 |
| Original + 500 steps, control | 900,000 | 212.40 | 17.4739 | 0.5801 | 0.5950 |
| Keep 50% + 500 steps | 450,000 | 106.20 | 17.4441 | 0.5798 | 0.5952 |
| Keep 34% + 500 steps | 306,000 | 72.22 | 17.4333 | 0.5781 | 0.5959 |
| Keep 20% + 500 steps | 180,000 | 42.48 | 17.3075 | 0.5701 | 0.6095 |

Appearance preservation against the **uncompressed render**, before recovery:

| Retained | Reference PSNR up | Reference SSIM up | Reference LPIPS down |
| --- | ---: | ---: | ---: |
| 50% | 58.398 | 0.99974 | 0.00037 |
| 34% | 43.609 | 0.99292 | 0.00928 |
| 20% | 33.895 | 0.96142 | 0.04829 |

Use the local JSON files for full precision. Reference metrics isolate compression's change to the existing appearance; photograph metrics include the source reconstruction's existing errors.

## Local recovery memory and time

| Retained | 500-step training seconds | Peak allocated MiB | Peak reserved MiB |
| --- | ---: | ---: | ---: |
| 100%, control | 49.8 | 1,278.4 | 1,388 |
| 50% | 36.7 | 673.9 | 800 |
| 34% | 33.1 | 477.0 | 632 |
| 20% | 28.8 | 311.4 | 636 |

These are PyTorch allocator measurements, not total GPU usage: driver/context memory and CPU RAM are excluded. Timings exclude setup, model loading, scoring, and evaluation. All runs completed on the actual 4 GB GPU; this demonstrates recovery of this existing scene, not large-scene training from scratch.

## SH degree 2 appearance distillation

Keep the 306k pruned primitives and reduce SH degree from 3 to 2. The ordinary PLY shrinks from 72.22 MB to **46.51 MB**, approximately **4.57x smaller** than the original 212.40 MB model.

First truncate the degree-3 coefficients, then freeze geometry and opacity and train only appearance against the original 900k teacher's renders. Use 500 steps at 500 x 500, the same training-frame exclusion, L1/SSIM weight 0.5, and learning rates 0.0025 for the DC coefficients and 0.000125 for the remaining SH coefficients. No synthetic pseudo-views are used; this is an adaptation rather than the complete LightGaussian distillation recipe.

Evaluation uses the same 24 views at 1000 x 1000:

| Variant | MB | RGB PSNR up | RGB SSIM up | RGB LPIPS down | Reference SSIM up | Reference LPIPS down |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SH2 truncation | 46.51 | 15.8869 | 0.5585 | 0.6207 | 0.98841 | 0.02891 |
| SH2 + appearance distillation | 46.51 | 15.8834 | 0.5587 | 0.6208 | 0.99080 | 0.02219 |

Reference columns compare with the original Gaussian render. Distillation improves preservation of that appearance over truncation, while reducing directional appearance capacity can change behaviour from other viewing directions. Photograph scores alone do not reveal that change.

The distillation pass took 32.6 s, with 700.6 MiB peak allocated and 1,520 MiB peak reserved by PyTorch, including the resident teacher, metric network, and allocator cache. These are measurements of this process, not a minimum memory requirement.

## Interpretation

- A 2.94x smaller PLY nearly preserves the original appearance on these views: PSNR against photographs changes by -0.0095 dB before recovery.
- A 5x smaller PLY remains usable for this pilot but loses more detail: -0.2021 dB PSNR, lower SSIM, and higher LPIPS before recovery.
- Recovery improves compressed and uncompressed models. Compare like-for-like recovery: keeping 34% loses 0.0406 dB against the recovered full model; keeping 20% loses 0.1665 dB and more perceptual detail.
- The source has substantial measured redundancy and existing blur. Repeat on a stronger source model, more views, and the larger drone scene before generalizing.
- Reducing appearance capacity on the 306k model gives a different trade-off from removing more geometry: the 46.51 MB SH2 model preserves reference SSIM/LPIPS better than the 42.48 MB degree-3 model with only 180k primitives on these views.
- These results support further Gaussian compression experiments. They do not establish a fundamental Gaussian representation limit or a reason to switch representation yet.

## Compatibility and artifacts

LightGaussian needed two source compatibility fixes for the newer toolchain: add `<cfloat>` in `simple-knn/simple_knn.cu` and `<cstdint>` in the rasterizer's `rasterizer_impl.h`. Its extensions were compiled for compute capability 7.5.

The repository Docker installer builds gsplat for 8.0, 8.6, 8.9, and 9.0, omitting this GPU. The shipped native renderer failed during the cross-renderer check; a local 7.5 rebuild is being validated separately. The results above use the working LightGaussian renderer; comparisons across renderers or antialiasing modes require separate validation.

The native build continues in the isolated container, limited to 18 GiB of host RAM and two compilation workers. `finish_native.py` waits for a successful build, then runs a native forward/backward/Adam smoke check and evaluates the saved PLYs in classic and antialiased modes. `native_status.json` records progress or failure; `native_evaluation/summary.json` receives successful measurements. The local report is regenerated after successful checks. These pending checks are not included in the completed LightGaussian results above.

Artifacts remain local under `/home/yeliu/Development/gaussian-compression-experiments/`:

- `report.html`: tables, plots, comparisons, and model links.
- `insta360_lightgaussian_pilot/`: source manifest, importance scores, 500-pixel metrics, and pruned/recovered PLYs.
- `insta360_recovery_control/`: unpruned recovery control.
- `insta360_full_resolution/`: original-resolution per-view metrics and matched images.
- `insta360_sh2_distillation/`: truncated and distilled SH2 PLYs, protocol, and full-resolution metrics.
- `run_lightgaussian.py`, `evaluate_models.py`, `make_report.py`: experiment scripts.
- `hardware.txt`, `packages.txt`, `lightgaussian_compatibility.patch`, and build/run logs.

The isolated container is `easygs-lightgaussian-1650ti`; `/workspace` is the repository mounted read-only, `/lightgaussian` is the separate upstream checkout, and `/experiments` is the output directory.

## Next experiments

1. Finish the native gsplat cross-renderer check; separate import/rendering changes from compression.
2. Compare direct training at SH degree 2 with SH distillation; compare direct small-budget MCMC with pruning and recovery from a larger model. Exclude VecTree from this experiment direction.
3. Test a stronger source model and more camera trajectories; distinguish the source quality ceiling from compression damage.
4. Extend the workflow to the large drone model within 4 GB, measuring context, gradients, optimizer, rasterization, and evaluation memory.
