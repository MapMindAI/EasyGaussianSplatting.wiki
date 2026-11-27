# Benchmark - Opacity Grid Sweep

A grid of the MCMC opacity settings, `opacities_lr × min_opacity × opacity_reg_weight × depth_lambda_begin`, trained on `wuxi_chongansi_low` with [`mapping/benchmark/grid_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/mapping/benchmark/grid_sweep.sh) and re-evaluated every 8th view with [`evaluate_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/pull/69). Of the 36 combinations, 26 trained and 10 failed. A third `opacities_lr` value (0.01) was stopped before its first run finished and is left out.

**Result:** `opacity_reg_weight` matters most, and how much depends on the opacity learning rate. At `opacities_lr 0.005` with `min_opacity 0.01`, weight 0.01 is best: **26.80 dB held-out PSNR, LPIPS 0.156**. That is +1.44 dB over no regularization, and it is better on all 20 held-out views. The same weight at `opacities_lr 0.05` runs out of memory or collapses. Raising `min_opacity` above 0.01 never helps when the regularizer is on, and `depth_lambda_begin 0.003` beats 0.03 in 10 of 12 pairs. Use `opacities_lr: 0.005`, `min_opacity: 0.01`, `opacity_reg_weight: 0.01` and `depth_lambda_begin: 0.003`. The best values sit at the edge of the grid, so the next sweep should go further in the same directions (see [Next tests](#next-tests)).

## Setup

| | |
| --- | --- |
| Scene | `wuxi_chongansi_low`: the `DJI_20261026125945_0013_D` and `DJI_20261026130336_0016_D` videos of `wuxi_chongansi_complete`, 208 frames × 6 cube faces = 1,248 images, 1920 × 1920, `data_factor: 1` |
| Initialization | 44,896 SfM points and 7,955,104 of 18,567,256 depth points |
| Strategy | MCMC, `cap_max: 10000000` (every run fills it), `sh_degree: 0`, `scale_reg_weight: 0.01` |
| Schedule | 50,000 iterations, `refine_stop_iter: 40000`, `depth_lambda_final: 0` |
| Masks | None (`mask_people` and `mask_sky` off) |
| Swept | `opacities_lr` 0.005, 0.05 · `min_opacity` 0.01, 0.05, 0.1 · `opacity_reg_weight` 0, 0.001, 0.01 · `depth_lambda_begin` 0.003, 0.03 |
| GPU | 80 GB; 29–60 min per run |

The sweep trained with `test_every: 64`, which holds out only 20 views. `evaluate_sweep.sh 8` re-rendered every run's final checkpoint on every 8th image (156 views) into `<run>/renders_test_every_8/`, with per-view metrics in `stats/val_step49999_per_image.csv`. Every 8th of those 156 views is one of the original 20 that were never trained on. The other 136 were training views.

- **Held-out PSNR / SSIM / LPIPS:** the 20 never-trained views. It matches the sweep's own evaluation to within 0.01 dB.
- **156-view PSNR / LPIPS:** all views. The trained views rank the runs the same way as the held-out ones (Spearman 0.996), but this score sits 0.3–0.75 dB higher because most of the views were trained on.

## Results at a glance

![Held-out PSNR and LPIPS for every combination; failures hatched](images/wuxi-chongansi-low-opacity-grid-heatmap.png)

*Each cell is one run. Rows are `opacities_lr` and `min_opacity`; columns are `opacity_reg_weight` and `depth_lambda_begin`. The orange box marks the best run. Hatched cells failed (see [Failures](#failures)).*

![Held-out PSNR against opacity_reg_weight, per opacities_lr](images/wuxi-chongansi-low-opacity-grid-interaction.png)

*The regularizer pays off only at the low learning rate with `min_opacity 0.01`. At `opacities_lr 0.05` it pays off only up to 0.001 with `min_opacity 0.01`; everywhere else, every step up in weight makes the result worse.*

## What the regularizer fixes

Below are two held-out views at `opacities_lr 0.005`, `min_opacity 0.01` and `depth_lambda_begin 0.003`, plus the best run without regularization at `opacities_lr 0.05`. Each crop is the 480 × 480 window where `opacity_reg_weight 0.01` beats 0 by the largest margin.

![Up view: ground truth, reg 0.01, reg 0.001, reg 0, lr 0.05 / min_opacity 0.1 / reg 0](images/wuxi-chongansi-low-opacity-grid-crop-up.jpg)

*`up/000629.jpg`: the view with the largest gain (+3.67 dB). Without the regularizer, the facade is smeared along the viewing direction.*

![Front view: ground truth, reg 0.01, reg 0.001, reg 0, lr 0.05 / min_opacity 0.1 / reg 0](images/wuxi-chongansi-low-opacity-grid-crop-front.jpg)

*`front/000677.jpg` (+2.77 dB): without the regularizer, the trees and distant towers break into long, translucent streaks.*

Without the regularizer, many large, low-opacity Gaussians fit the training views but break up into streaks from new viewpoints. The regularizer pushes unused Gaussians below `min_opacity`, and MCMC then moves them to where they are needed, so the same 10M budget most likely gives sharper geometry. Three of the four largest per-view gains (+2.1 to +3.7 dB) are `up` views, where thin building edges against the sky show floaters the most.

## All runs

PSNR change is the mean per-view difference on the 20 held-out views from the best run, ± one standard error.

| `opacities_lr` | `min_opacity` | `opacity_reg_weight` | `depth_lambda_begin` | Held-out PSNR ↑ | Change (dB) | Held-out SSIM ↑ | Held-out LPIPS ↓ | 156-view PSNR | 156-view LPIPS | Minutes |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **0.005** | **0.01** | **0.01** | **0.003** | **26.80** | — | **0.8842** | **0.156** | **27.55** | **0.140** | 45 |
| 0.005 | 0.01 | 0.01 | 0.03 | 26.52 | −0.28 ± 0.08 | 0.8809 | 0.160 | 27.22 | 0.144 | 42 |
| 0.05 | 0.01 | 0.001 | 0.003 | 26.32 | −0.48 ± 0.12 | 0.8816 | 0.169 | 26.92 | 0.156 | 39 |
| 0.05 | 0.01 | 0.001 | 0.03 | 26.31 | −0.49 ± 0.14 | 0.8790 | 0.175 | 26.83 | 0.162 | 43 |
| 0.005 | 0.01 | 0.001 | 0.003 | 26.06 | −0.74 ± 0.16 | 0.8677 | 0.174 | 26.70 | 0.158 | 36 |
| 0.005 | 0.01 | 0.001 | 0.03 | 25.75 | −1.05 ± 0.22 | 0.8649 | 0.178 | 26.44 | 0.162 | 35 |
| 0.005 | 0.1 | 0 | 0.003 | 25.74 | −1.07 ± 0.17 | 0.8585 | 0.186 | 26.28 | 0.172 | 32 |
| 0.005 | 0.05 | 0 | 0.003 | 25.41 | −1.39 ± 0.18 | 0.8496 | 0.196 | 25.91 | 0.182 | 31 |
| 0.005 | 0.1 | 0 | 0.03 | 25.39 | −1.42 ± 0.23 | 0.8563 | 0.189 | 25.94 | 0.175 | 32 |
| 0.005 | 0.01 | 0 | 0.003 | 25.36 | −1.44 ± 0.21 | 0.8476 | 0.199 | 25.85 | 0.184 | 32 |
| 0.005 | 0.05 | 0 | 0.03 | 25.19 | −1.61 ± 0.21 | 0.8499 | 0.196 | 25.72 | 0.181 | 32 |
| 0.005 | 0.01 | 0 | 0.03 | 25.17 | −1.63 ± 0.21 | 0.8483 | 0.198 | 25.73 | 0.184 | 31 |
| 0.05 | 0.01 | 0 | 0.003 | 25.15 | −1.65 ± 0.16 | 0.8481 | 0.215 | 25.65 | 0.202 | 29 |
| 0.05 | 0.01 | 0 | 0.03 | 25.09 | −1.71 ± 0.17 | 0.8475 | 0.215 | 25.51 | 0.202 | 29 |
| 0.05 | 0.05 | 0 | 0.03 | 24.91 | −1.90 ± 0.16 | 0.8391 | 0.251 | 25.32 | 0.239 | 30 |
| 0.05 | 0.05 | 0 | 0.003 | 24.87 | −1.93 ± 0.14 | 0.8387 | 0.252 | 25.41 | 0.241 | 30 |
| 0.05 | 0.1 | 0 | 0.003 | 24.46 | −2.34 ± 0.18 | 0.8271 | 0.282 | 24.86 | 0.271 | 30 |
| 0.05 | 0.1 | 0 | 0.03 | 24.45 | −2.36 ± 0.18 | 0.8275 | 0.280 | 24.90 | 0.270 | 29 |
| 0.05 | 0.05 | 0.001 | 0.03 | 24.35 | −2.46 ± 0.30 | 0.8343 | 0.277 | 24.79 | 0.267 | 46 |
| 0.05 | 0.05 | 0.001 | 0.003 | 24.09 | −2.71 ± 0.29 | 0.8320 | 0.275 | 24.63 | 0.267 | 47 |
| 0.05 | 0.1 | 0.001 | 0.003 | 23.96 | −2.84 ± 0.31 | 0.8200 | 0.305 | 24.22 | 0.299 | 46 |
| 0.05 | 0.1 | 0.001 | 0.03 | 23.76 | −3.04 ± 0.35 | 0.8172 | 0.312 | 24.24 | 0.301 | 45 |
| 0.05 | 0.05 | 0.01 | 0.03 | 22.85 | −3.95 ± 0.31 | 0.7968 | 0.359 | 23.29 | 0.350 | 53 |
| 0.05 | 0.1 | 0.01 | 0.003 | 22.28 | −4.53 ± 0.38 | 0.7725 | 0.410 | 22.63 | 0.402 | 48 |
| 0.05 | 0.1 | 0.01 | 0.03 | 22.06 | −4.74 ± 0.51 | 0.7811 | 0.389 | 22.76 | 0.385 | 47 |
| 0.05 | 0.05 | 0.01 | 0.003 | 15.17 | −11.63 ± 0.42 | 0.6365 | 0.707 | 15.47 | 0.692 | 60 |

The best run beats every other run on at least 16 of the 20 held-out views. Its runner-up is the same setting with `depth_lambda_begin 0.03`.

## Failures

| `opacities_lr` | `min_opacity` | `opacity_reg_weight` | `depth_lambda_begin` | Failure | Step |
| ---: | ---: | ---: | ---: | --- | ---: |
| 0.005 | 0.05 | 0.001 | 0.003 / 0.03 | `CUDA error: invalid configuration argument` | 28,400 / 28,600 |
| 0.005 | 0.05 | 0.01 | 0.003 / 0.03 | `CUDA error: invalid configuration argument` | 9,300 / 11,900 |
| 0.005 | 0.1 | 0.001 | 0.003 / 0.03 | `CUDA error: invalid configuration argument` | 31,700 / 19,400 |
| 0.005 | 0.1 | 0.01 | 0.003 | `CUDA error: invalid configuration argument` | 21,200 |
| 0.005 | 0.1 | 0.01 | 0.03 | Out of memory (80 GB) | 7,804 |
| 0.05 | 0.01 | 0.01 | 0.003 / 0.03 | Out of memory (80 GB) | 36,001 / 36,802 |

Every failure has a positive `opacity_reg_weight`. At the low learning rate, any `min_opacity` above 0.01 fails once the regularizer is on. A likely cause is that the regularizer pushes many Gaussians below the threshold at once, MCMC relocates them all, and the rasterizer is launched with an invalid grid. At the high learning rate the opacities move fast enough to keep up, so those runs finish but score poorly. With `opacity_reg_weight 0.01` and `min_opacity 0.01` they run out of memory instead; the one run that finished at 0.01 and collapsed peaked at 19.4 GB against 3.8 GB for a normal run. A working setting can sit right next to a crash: both runs with the best run's settings but a higher `min_opacity` fail.

## Findings

1. **`opacity_reg_weight` is the strongest lever.** At `opacities_lr 0.005` and `min_opacity 0.01`, going from 0 to 0.001 to 0.01 gives 25.36 → 26.06 → 26.80 dB, and LPIPS drops from 0.199 to 0.156. The gain shows up as sharper edges and fewer floaters in held-out views.
2. **It interacts with `opacities_lr`.** At 0.05, weight 0.001 helps only with `min_opacity 0.01` (+1.17 dB), and weight 0.01 always hurts or fails. Low learning rate plus strong regularization works; high learning rate plus strong regularization does not.
3. **`min_opacity` should stay at 0.01.** Higher values help slightly only when there is no regularizer at the low learning rate (+0.38 dB at 0.1), and they fail or lose whenever the regularizer is on.
4. **`depth_lambda_begin 0.003` beats 0.03** in 10 of 12 pairs, by 0.27 dB on average at `opacities_lr 0.005`. At 0.05 the two are within noise.
5. **The regularizer costs time.** With it on, runs take 35–60 min against 29–32 min without, likely from more MCMC relocation.

## Next tests

1. Extend past the edge of the grid around the best run: `opacity_reg_weight` 0.02, 0.03 and `opacities_lr` 0.003, 0.002, keeping `min_opacity 0.01` and `depth_lambda_begin 0.003`. Watch for the crashes seen at the neighboring cells.
2. Try `min_opacity 0.005` with `opacity_reg_weight 0.01`, the one direction from the best run the grid did not test.
3. Re-check the winner on `wuxi_chongansi_complete` with `cap_max: 20000000`, where the [anisotropy](Benchmark---Anisotropy-Weight-Sweep) and [depth weight](Benchmark---Depth-Weight-Sweep) sweeps used `opacity_reg_weight 0.001`.
4. Find the cause of `CUDA error: invalid configuration argument` (log the Gaussian count and relocation count before the crash), so that a bad setting fails clearly instead of crashing mid-run.
