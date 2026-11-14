# Benchmark - LightGaussian on GTX 1650 Ti

Local pruning and recovery pilot, 2026-11-14. Follows the [research directions and experiment plan](Research---Paper-Directions-and-Local-GPU-Experiments).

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
2. Extend SH distillation to more views and test attribute quantization independently of pruning.
3. Test a stronger source model and more camera trajectories; distinguish the source quality ceiling from compression damage.
4. Extend the workflow to the large drone model within 4 GB, measuring context, gradients, optimizer, rasterization, and evaluation memory.
