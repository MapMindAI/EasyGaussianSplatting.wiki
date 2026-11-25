# Benchmark - Depth Weight Sweep

The depth loss weight was swept on the Wuxi Chongansi drone scene with [`mapping/benchmark/depth_lambda_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/depth-lambda-sweep/mapping/benchmark/depth_lambda_sweep.sh) from [PR #65](https://github.com/MapMindAI/EasyGaussianSplatting/pull/65). Every run starts from the same depth point cloud; only the depth loss weight differs.

**Result:** weights up to 0.003 match weight 0, and 0.01 is within noise. Larger weights cost PSNR. Starting high and decreasing to 0.01 is worse than holding 0.01 throughout. On this scene the depth loss adds nothing measurable; the depth point cloud initialization is what the depth stage contributes.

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

## Next tests

1. Rerun `no_depth` with `min_opacity: 0.005` to measure what the depth point cloud itself is worth on this scene.
2. Repeat weight 0 and 0.003 with other seeds; the 0.02 dB gap is well inside the noise.
3. Evaluate with the sky masked in gsplat itself, so the reported metrics need no rescoring.
