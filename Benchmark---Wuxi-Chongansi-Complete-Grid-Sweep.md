# Benchmark - Wuxi Chongansi Complete Grid Sweep

Two grids trained on the full `wuxi_chongansi_complete` drone scene with [`mapping/benchmark/grid_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/mapping/benchmark/grid_sweep.sh), starting from [`gsplat_train_large.proto.txt`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/gsplat_server/config/gsplat_train_large.proto.txt): `means_lr × scales_lr × opacities_lr` at sh 0 and 30M Gaussians, and `sh_degree × cap_max` at the large config's learning rates. All 17 runs finished. Six earlier one-off runs on the same scene and split are listed under [Earlier runs](#earlier-runs).

**Result:** the large config's learning rates are not the best. `means_lr: 0.0001`, `scales_lr: 0.005`, `opacities_lr: 0.002` gives **23.84 dB held-out PSNR, SSIM 0.836, LPIPS 0.215**, against 23.50 / 0.823 / 0.241 for the large config (+0.34 ± 0.05 dB, better on 86 of 108 views), at the same size and cost. Its LPIPS is the best of every run, including sh 2 at 50M, which leads PSNR (23.99 dB) but needs a 7.6 GB PLY and 40 GB of GPU memory. Use `means_lr: 0.0001` and `opacities_lr: 0.002` in the large config. The best cell sits at a corner of the grid, so the next sweep should go further (see [Next tests](#next-tests)).

## Setup

| | |
| --- | --- |
| Scene | `wuxi_chongansi_complete`: 7 DJI videos, 1,342 frames × 6 cube faces = 7,926 images, 1920 × 1920, `data_factor: 1` |
| Training split | 6,867 images; the 1,059 in `excluded_images.txt` (sparse coverage and repeated views) are left out |
| Initialization | 260,386 SfM points plus depth points, together 0.8 × `cap_max` (23,739,614 of 72,144,325 depth points at 30M) |
| Strategy | MCMC, `opacity_reg_weight: 0.01`, `scale_reg_weight: 0.01`, `min_opacity: 0.005`, no significance pruning (`mcmc_prune_every: 0`) |
| Schedule | 80,000 iterations, `refine_stop_iter: 70000`, `ssim_lambda: 0.5`, `run_depth: true`, `depth_lambda_begin: 0.003`, `pose_opt: false` |
| Masks | None |
| Swept | Grid 1 (sh 0, cap 30M): `means_lr` 0.0001, 0.00016 · `scales_lr` 0.002, 0.005 · `opacities_lr` 0.001, 0.002. Grid 2 (large config's learning rates): `sh_degree` 0, 1, 2 · `cap_max` 15M, 30M, 50M |
| Runs | `/mnt/ml-experiment-data/yeliu/gaussian_splatting/wuxi_chongansi_complete/grid_sweep/` |

### Views

Training used `test_every: 64`, so the same 108 views never entered the photometric loss in any run. These are the held-out metrics below, taken from `stats/val_step79999_per_image.csv`. "Change" is the mean per-view PSNR difference from `sh_degree_0__cap_max_30000000` (the large config), ± one standard error, with the number of views on which the run is at least as good.

[`evaluate_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/mapping/benchmark/evaluate_sweep.sh) `8` re-rendered every run's final checkpoint on every 8th image into `<run>/renders_test_every_8/`: 874 views, the same 108 held-out views plus 766 training views. On the 108 the re-render matches the original evaluation to within 0.01 dB. The training views score only 0.33–0.42 dB above the held-out ones and rank the runs the same way, so the gap between fitting and generalizing is small on this scene.

As on the other `wuxi_chongansi` pages, the held-out views still contributed to the COLMAP poses, SfM points and `depth_points.ply`, so absolute numbers are somewhat optimistic; the comparison between runs is unaffected.

### Run-to-run noise

`means_lr_0.00016__scales_lr_0.005__opacities_lr_0.001` and `sh_degree_0__cap_max_30000000` have identical configs. They differ by +0.04 ± 0.03 dB PSNR, 0.0003 SSIM and 0.0001 LPIPS, so differences under about 0.05 dB are noise.

## Grid 1: learning rates

![Held-out PSNR change from the large config for each learning-rate combination](images/wuxi-chongansi-complete-lr-grid.png)

*Mean per-view change on the 108 held-out views from `sh_degree_0__cap_max_30000000`, ± one standard error. The gray point is the second run of the same config.*

| `means_lr` | `scales_lr` | `opacities_lr` | Held-out PSNR ↑ | Change (dB) | Held-out SSIM ↑ | Held-out LPIPS ↓ | Training-view PSNR | Hours |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **0.0001** | **0.005** | **0.002** | **23.84** | **+0.34 ± 0.05** (86/108) | **0.8359** | **0.2147** | **24.26** | 3.7 |
| 0.0001 | 0.005 | 0.001 | 23.72 | +0.22 ± 0.04 (80/108) | 0.8310 | 0.2240 | 24.11 | 3.5 |
| 0.00016 | 0.005 | 0.002 | 23.70 | +0.20 ± 0.04 (84/108) | 0.8292 | 0.2294 | 24.06 | 3.9 |
| 0.00016 | 0.005 | 0.001 *(large config)* | 23.54 | +0.04 ± 0.03 (59/108) | 0.8237 | 0.2410 | 23.90 | 3.7 |
| 0.0001 | 0.002 | 0.002 | 23.53 | +0.03 ± 0.05 (61/108) | 0.8310 | 0.2226 | 23.94 | 3.0 |
| 0.00016 | 0.002 | 0.002 | 23.44 | −0.06 ± 0.04 (46/108) | 0.8251 | 0.2366 | 23.86 | 3.2 |
| 0.0001 | 0.002 | 0.001 | 23.31 | −0.20 ± 0.05 (42/108) | 0.8245 | 0.2330 | 23.71 | 3.2 |
| 0.00016 | 0.002 | 0.001 | 23.21 | −0.29 ± 0.04 (23/108) | 0.8176 | 0.2496 | 23.57 | 3.1 |

Hours are wall time from `sweep_status.txt`. Every run fills 30M Gaussians: 1.68 GB PLY, 10.8 GB peak memory.

- **Every step toward the best corner helps, on all three metrics.** Averaged over the other two settings, `scales_lr` 0.002 → 0.005 gives +0.33 dB, `opacities_lr` 0.001 → 0.002 gives +0.18 dB, and `means_lr` 0.00016 → 0.0001 gives +0.13 dB.
- **The effects roughly add up.** No interaction reverses a direction. From the large config, lowering `means_lr` gives +0.18 dB and raising `opacities_lr` +0.16 dB (against its repeat run); both together give +0.30 dB.
- **`scales_lr` moves PSNR most; `means_lr` and `opacities_lr` move LPIPS most.** Averaged the same way, LPIPS falls by 0.016 for the lower `means_lr` and 0.011 for the higher `opacities_lr`, against 0.008 for the higher `scales_lr`.

## Grid 2: SH degree and Gaussian count

![Held-out PSNR and LPIPS against cap_max for each SH degree, with the best learning-rate run](images/wuxi-chongansi-complete-sh-cap.png)

*Each point is one run at the large config's learning rates. The star is the best learning-rate run (sh 0, 30M): it beats every SH degree at 30M in LPIPS, and every run in the grid.*

| `sh_degree` | `cap_max` | Held-out PSNR ↑ | Change (dB) | Held-out SSIM ↑ | Held-out LPIPS ↓ | PLY | Peak memory | Hours |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 15M | 23.36 | −0.14 ± 0.07 (39/108) | 0.8143 | 0.2586 | 0.84 GB | 5.6 GB | 2.4 |
| 0 | 30M *(large config)* | 23.50 | — | 0.8234 | 0.2409 | 1.68 GB | 10.8 GB | 3.4 |
| 0 | 50M | 23.65 | +0.15 ± 0.08 (65/108) | 0.8296 | 0.2298 | 2.80 GB | 17.9 GB | 4.8 |
| 1 | 15M | 23.55 | +0.05 ± 0.07 (52/108) | 0.8171 | 0.2543 | 1.38 GB | 8.1 GB | 2.7 |
| 1 | 30M | 23.71 | +0.21 ± 0.04 (85/108) | 0.8260 | 0.2372 | 2.76 GB | 15.8 GB | 4.2 |
| 1 | 50M | 23.74 | +0.24 ± 0.08 (72/108) | 0.8319 | 0.2263 | 4.60 GB | 26.2 GB | 6.1 |
| 2 | 15M | 23.80 | +0.30 ± 0.07 (72/108) | 0.8219 | 0.2500 | 2.28 GB | 12.3 GB | 1.7 |
| 2 | 30M | 23.93 | +0.43 ± 0.04 (94/108) | 0.8307 | 0.2327 | 4.56 GB | 24.2 GB | 4.9 |
| **2** | **50M** | **23.99** | **+0.49 ± 0.08** (79/108) | **0.8364** | **0.2216** | 7.60 GB | 40.1 GB | 4.2 |

- **SH degree raises PSNR; Gaussian count lowers LPIPS.** sh 0 → 2 adds about 0.4 dB at every cap but moves LPIPS by only 0.008–0.009. 15M → 50M cuts LPIPS by about 0.03 and adds 0.2–0.3 dB.
- **The cost grows faster than the gain.** sh 2 at 50M is 4.5× the large config's PLY and 3.7× its memory for +0.49 dB. Its per-view gains vary more (± 0.08), and it is better on only 79 of 108 views.
- **The best learning rates beat a larger model.** Against sh 2 at 50M, the best learning-rate run is 0.15 ± 0.07 dB lower in PSNR but 0.007 ± 0.002 better in LPIPS; against sh 2 at 30M it is 0.09 ± 0.05 dB lower and 0.018 ± 0.002 better in LPIPS. Against sh 0 at 50M it is better on both (+0.19 ± 0.07 dB, −0.015 LPIPS) at 60% of the size.
- **Wall times are not comparable.** sh 2 at 15M took 1.7 h and sh 2 at 50M took less than sh 2 at 30M; the runs shared GPUs.

## Per-face quality

Mean PSNR of the best learning-rate run on the 874-view re-render, per cube face:

| Face | `up` | `back` | `left` | `right` | `front` | `down` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| PSNR (dB) | 27.83 | 24.49 | 24.29 | 23.76 | 23.15 | 23.13 |

The large config and sh 2 at 50M rank the faces the same way. `down` (the ground under the drone) and `front` limit the scene most; the gains from the learning rates and from sh 2 at 50M are spread across all faces.

## Earlier runs

One-off runs in the same workspace before the sweep, on the same split and held-out views. "Change" is from `sh_degree_0__cap_max_30000000` as above.

| Run | Difference from the large config | Held-out PSNR ↑ | Change (dB) | SSIM ↑ | LPIPS ↓ | Gaussians |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `gsplat_output_20261204_021003` | `opacities_lr: 0.005`, `min_opacity: 0.01`, no keep-cap; older code (8.1 h) | 21.89 | −1.61 ± 0.07 (2/108) | 0.7767 | 0.3234 | 30M |
| `gsplat_output_20261207_114041` | `opacities_lr: 0.002`, `min_opacity: 0.01`, no keep-cap | 23.72 | +0.22 ± 0.03 (93/108) | 0.8301 | 0.2274 | 30M |
| `gsplat_output_20261209_111415` | `means_lr: 0.0001`, `scales_lr: 0.002` | 23.29 | −0.21 ± 0.05 (40/108) | 0.8243 | 0.2333 | 30M |
| `gsplat_output_20261210_012641` | `means_lr: 0.0001`, `scales_lr: 0.002`, `opacities_lr: 0.002`, `min_opacity: 0.01` | 23.59 | +0.09 ± 0.05 (61/108) | 0.8323 | 0.2206 | 30M |
| `gsplat_output_20261210_020531` | Scheduled MCMC pruning every 5,000 iterations to 50,000, keep-cap | 23.50 | +0.00 ± 0.03 (50/108) | 0.8220 | 0.2429 | 30M |
| `gsplat_output_20261210_020607` | Scheduled MCMC pruning every 10,000 iterations to 50,000, no keep-cap | 23.40 | −0.11 ± 0.04 (36/108) | 0.8175 | 0.2529 | 17.7M |

- **`min_opacity` 0.01 against 0.005 makes no measurable difference.** `20261207_114041` and `20261210_012641` land within 0.06 dB of the sweep runs with the same learning rates.
- **Scheduled pruning with keep-cap gains nothing**, as on `wuxi_chongansi_low` ([MCMC Significance Pruning](Benchmark---MCMC-Significance-Pruning)). Without keep-cap it ends at 17.7M Gaussians (0.99 GB PLY) and ties sh 0 at 15M in PSNR (+0.04 ± 0.06 dB) with slightly better LPIPS (0.253 against 0.259).
- **`opacities_lr: 0.005` cost 1.6 dB**, but on older code, so it does not settle whether 0.002 is the optimum. The [Opacity Grid Sweep](Benchmark---Opacity-Grid-Sweep) found 0.005 best on `wuxi_chongansi_low` at 50,000 iterations and 10M Gaussians.
- Three more workspaces stopped early without an error and have no checkpoint: `gsplat_output_20261204_004635` (config only), `20261207_010409` (step 14,068) and `20261209_104319` (step 1,786).

## Next tests

1. Extend grid 1 past its corner: `scales_lr` 0.008 and 0.01, `opacities_lr` 0.003 and 0.005, `means_lr` 0.00006, at sh 0 and 30M.
2. Train the best learning rates at sh 1 and sh 2, 30M. The two grids improve different metrics, so the combination likely beats sh 2 at 50M at 60% of its size; check that the learning rates still hold at the higher SH degree.
3. Repeat the best cell and the large config with two more seeds each, to tighten the noise estimate beyond the one duplicate pair.
4. For exports under 1 GB, compare scheduled pruning without keep-cap from the best learning rates against training directly at 15M.
