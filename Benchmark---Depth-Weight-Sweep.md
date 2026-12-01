# Benchmark - Depth Weight Sweep

The depth loss weight was swept on the Wuxi Chongansi drone scene with [`mapping/benchmark/depth_lambda_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/depth-lambda-sweep/mapping/benchmark/depth_lambda_sweep.sh) from [PR #65](https://github.com/MapMindAI/EasyGaussianSplatting/pull/65). Every run starts from the same depth point cloud; only the depth loss weight differs.

**Result:** weights up to 0.003 match weight 0, and 0.01 is within noise. Larger weights cost PSNR. Starting high and decreasing to 0.01 is worse than holding 0.01 throughout. On this scene the depth loss adds nothing measurable; the depth point cloud initialization is what the depth stage contributes. A second scene, [`wuxi_chongansi_low`](#second-scene-wuxi_chongansi_low), agrees: 0.003 is at most marginally better than 0 on held-out views, and 0.03 and 0.1 cost PSNR.

## Setup

| | |
| --- | --- |
| Scene | `wuxi_chongansi_complete`: 8,052 cube-face images, 1920 × 1920, `data_factor: 1` |
| Validation | Every 64th image: 126 views |
| Strategy | MCMC, `cap_max: 20000000`, `min_opacity: 0.1`, `sh_degree: 0` |
| Schedule | 50,000 iterations, `refine_stop_iter: 40000` |
| Initialization | 259,458 SfM points and 15,740,542 of 71,275,875 VGGT-Omega depth points (16M Gaussians) |
| Depth loss | Disparity L1 on pixels with confidence ≥ 0.9, sky masked, no Canny edge filter |
| Schedules | `begin_to_final`: `depth_lambda_begin` decreases linearly to `depth_lambda_final` at `refine_stop_iter`, then holds |

## Scoring with the sky masked

Training masks the sky, so the model never draws it and renders it black. gsplat's evaluation scores the whole image, sky included, which is 32% of the validation pixels. That puts every run at about 9.5 dB PSNR and hides the differences between them.

The table therefore rescores the saved validation renders over unmasked pixels only, using the same masks as training. Recomputing the whole-image PSNR the same way reproduces gsplat's value (9.480 vs 9.481 for weight 0), so the views and masks line up. "Change" is the mean per-view difference from weight 0, with its standard error; "better views" counts the views where the run beats weight 0.

| Depth weight | PSNR, sky masked ↑ | Change (dB) | Better views | gsplat PSNR ↑ | gsplat SSIM ↑ | gsplat LPIPS ↓ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 21.420 | — | — | 9.481 | 0.4885 | 0.4752 |
| 0.001 | 21.423 | +0.003 ± 0.030 | 75 / 126 | 9.508 | 0.4901 | 0.4699 |
| **0.003** | **21.440** | **+0.020 ± 0.035** | **82 / 126** | **9.525** | **0.4910** | 0.4662 |
| 0.01 | 21.379 | −0.042 ± 0.037 | 59 / 126 | 9.501 | 0.4907 | 0.4660 |
| 0.03 | 21.187 | −0.234 ± 0.051 | 41 / 126 | 9.488 | 0.4889 | 0.4673 |
| 0.1 | 20.806 | −0.614 ± 0.063 | 18 / 126 | 9.423 | 0.4823 | 0.4782 |
| 0.05 → 0.01 | 21.206 | −0.214 ± 0.052 | 42 / 126 | 9.494 | 0.4895 | **0.4657** |
| 0.1 → 0.01 | 21.040 | −0.380 ± 0.056 | 30 / 126 | 9.470 | 0.4875 | 0.4690 |
| 0.2 → 0.01 | 20.854 | −0.567 ± 0.062 | 19 / 126 | 9.434 | 0.4839 | 0.4742 |

gsplat's SSIM and LPIPS also include the sky and are given for reference only.

![PSNR change from weight 0 per depth weight, sky masked](images/wuxi-chongansi-depth-weight-sweep.png)

*Error bars are one standard error over the 126 views. Decreasing schedules are plotted at their starting weight.*

## Findings

1. **Small weights are neutral.** 0.001, 0.003 and 0.01 are all within about one standard error of weight 0.
2. **Larger weights cost PSNR**, roughly in proportion: −0.23 dB at 0.03 and −0.61 dB at 0.1, with weight 0 better on most views.
3. **Decreasing the weight does not recover.** Each schedule ends at 0.01 and holds it for the last 10,000 iterations, yet all three score below constant 0.01, and the higher the start the bigger the loss. The early heavy depth term leaves lasting damage rather than a useful geometric prior.
4. The same trend appeared on `VID_20260902_113042_00_006` ([PR #65 comment](https://github.com/MapMindAI/EasyGaussianSplatting/pull/65#issuecomment-7128833786)): PSNR fell from 0.01 upward, while the depth point cloud improved LPIPS.

Training wall time ranged from 3,815 to 8,983 s with no trend by weight, so it is not compared here.

## The run without depth failed

The `no_depth` run (no depth points and no depth loss) crashed at step 6,600 and is not in the table. Starting from only the 259,458 SfM points and growing 5% per refinement towards 20M, more and more of the cloned Gaussians fell below `min_opacity: 0.1`: 1% dead at step 1,000, 66% at 5,500 and 95% (4.84M of 5.09M) at 6,600. Relocating 4.84M Gaussians from the 248k survivors then failed in `torch.multinomial` with `CUDA error: invalid configuration argument`. The depth runs started at 16M Gaussians, reached the cap by step 1,000 and relocated at most 0.3% per refinement at the steps checked.

A depth-free baseline on this scene needs `min_opacity` near gsplat's 0.005 or a much lower `cap_max`, which then differs from the depth runs in more than the depth input.

## Second scene: `wuxi_chongansi_low`

Swept later at master [`8e5442b`](https://github.com/MapMindAI/EasyGaussianSplatting/commit/8e5442bfef10acb6869bc90befb7cc8dbe5e7765) with `mapping/benchmark/grid_sweep.sh depth_lambda_begin=0.0,0.003,0.03,0.1` and re-evaluated at every 8th image with `evaluate_sweep.sh`.

| | |
| --- | --- |
| Scene | `wuxi_chongansi_low`: 1,248 cube-face images, 1920 × 1920, `data_factor: 1` |
| Validation | Held out: every 64th image, 20 views. Every 8th: 156 views, of which 136 were trained on |
| Strategy | MCMC, `cap_max: 10000000`, `min_opacity: 0.01`, `sh_degree: 0`, pruned to 90% at 15,000 and 25,000 (8.1M Gaussians) |
| Schedule | 50,000 iterations, `refine_stop_iter: 40000` |
| Initialization | 44,896 SfM points and 7,955,104 VGGT-Omega depth points |
| Masks | None (`mask_people` and `mask_sky` off), so gsplat's metrics need no rescoring |

"Change" is the mean per-view PSNR difference from weight 0, with its standard error, and "better views" counts the views where the run beats weight 0.

| Depth weight | PSNR, held out ↑ | Change, held out (dB) | Better views | SSIM ↑ | LPIPS ↓ | PSNR, every 8th ↑ | Change, trained views (dB) | Better views |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 26.590 | — | — | 0.8809 | 0.1632 | **27.425** | — | — |
| **0.003** | **26.719** | **+0.129 ± 0.050** | **15 / 20** | **0.8815** | **0.1617** | 27.386 | −0.064 ± 0.030 | 60 / 136 |
| 0.03 | 26.455 | −0.135 ± 0.079 | 5 / 20 | 0.8784 | 0.1663 | 27.128 | −0.320 ± 0.037 | 25 / 136 |
| 0.1 | 26.057 | −0.533 ± 0.130 | 3 / 20 | 0.8727 | 0.1737 | 26.728 | −0.721 ± 0.048 | 10 / 136 |

SSIM and LPIPS are on the held-out views. Training took 4,538–4,817 s per run.

1. **0.003 helps held-out views slightly and trained views not at all.** +0.13 dB on held-out views is about 2.6 standard errors, but on only 20 views; on the 136 trained views it is −0.06 dB. The depth term trades a little fit to the training images for generalization, if anything.
2. **0.03 and 0.1 cost PSNR, SSIM and LPIPS** on both sets, as on `wuxi_chongansi_complete`.
3. **The every-8th average mostly measures fit.** 136 of its 156 views were trained on, and weight 0 scores 27.55 dB on them against 26.59 dB on the held-out ones, so it ranks weight 0 first. Compare weights on held-out views.

## Next tests

1. Rerun `no_depth` with `min_opacity: 0.005` to measure what the depth point cloud itself is worth on this scene.
2. Repeat weight 0 and 0.003 with other seeds: the gap is 0.02 dB on `wuxi_chongansi_complete` and 0.13 dB over only 20 held-out views on `wuxi_chongansi_low`.
3. Evaluate with the sky masked in gsplat itself, so the reported metrics need no rescoring.
