# Benchmark - Wuxi Chongansi Complete Grid Sweep

Two grids trained on the full `wuxi_chongansi_complete` drone scene with [`mapping/benchmark/grid_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/mapping/benchmark/grid_sweep.sh), starting from [`gsplat_train_large.proto.txt`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/gsplat_server/config/gsplat_train_large.proto.txt): `means_lr × scales_lr × opacities_lr` at sh 0 and 30M Gaussians, and `sh_degree × cap_max` at the large config's learning rates. All 17 runs finished. Six earlier one-off runs on the same scene and split are listed under [Earlier runs](#earlier-runs).

**Result:** the large config's learning rates are not the best. `means_lr: 0.0001`, `scales_lr: 0.005`, `opacities_lr: 0.002` gives **24.21 dB PSNR, SSIM 0.844, LPIPS 0.213**, against 23.81 / 0.831 / 0.241 for the large config (+0.39 dB, at least as good on 763 of 874 views), at the same size and cost. Its LPIPS is the best of every run, including sh 2 at 50M, which leads PSNR (24.33 dB) but needs a 7.6 GB PLY and 40 GB of GPU memory. Use `means_lr: 0.0001` and `opacities_lr: 0.002` in the large config. The best cell sits at a corner of the grid, so the next sweep should go further (see [Next tests](#next-tests)).

## Map and views

| | |
| --- | --- |
| Capture | 7 DJI panorama videos on 2026-10-26, 670 s in all, sampled at 2 fps: 1,342 panoramas, 2.9 km of flight |
| Cameras | One rig of 6 cube faces (front, back, left, right, up, down), 1920 × 1920 pinhole each |
| Registration | All 8,052 images registered; 2.74M observations, 340 per image on average |
| SfM points | 260,386; track length 10.5 on average (median 6); reprojection error 1.04 px |
| Extent | Cameras span 286 × 302 m horizontally and 80 m in height; SfM points cover about 600 × 620 m |
| World frame | `local_to_world.json`: UTM 51N, scale 1, aligned on 1,342 GPS fixes with 3.3 m horizontal RMS |
| Depth points | 72,144,325 in `depth_points.ply` |

![Top view of the seven camera paths over the SfM points, coloured by flight height](images/wuxi-chongansi-complete-views.png)

*Each line is one video's front-camera path; the dot marks its start. Heights are the DJI `rel_alt` above take-off.*

The high orbits (0017, 0019) and mid loops (0007, 0008) circle the square compound at the centre. The low flights stay south of it (0013, 0016) or circle a spot 100 m east (0024).

| Video | Height (m) | Panoramas | Images | Trained | Held out | Excluded | Test-every-8 views |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0007 | 20–36 | 219 | 1,314 | 1,230 | 22 | 62 | 158 |
| 0008 | 40 | 298 | 1,788 | 1,601 | 25 | 162 | 202 |
| 0013 | 12–20 | 94 | 564 | 501 | 7 | 56 | 63 |
| 0016 | 8–18 | 114 | 684 | 646 | 12 | 26 | 83 |
| 0017 | 86–89 | 184 | 1,104 | 850 | 15 | 239 | 109 |
| 0019 | 75–77 | 191 | 1,146 | 905 | 15 | 226 | 115 |
| 0024 | 6–13 | 242 | 1,452 | 1,134 | 12 | 306 | 144 |
| **All** | | **1,342** | **8,052** | **6,867** | **108** | **1,077** | **874** |

*Held out: the `test_every: 64` validation images training never saw. Test-every-8 views: the 874 views every metric on this page is scored on.*

- **The 874 scored views follow the capture:** low, mid and high flights give 33%, 41% and 26% of them, against 34%, 39% and 28% of the images.
- **Most exclusions are sky:** 592 of the 1,077 excluded images are `up` faces, 97 for each other face. The high orbits and 0024 lose the most, about 20% of their images each.

## Setup

| | |
| --- | --- |
| Scene | `wuxi_chongansi_complete`: 7 DJI videos, 1,342 frames × 6 cube faces = 8,052 images, 1920 × 1920, `data_factor: 1` (see [Map and views](#map-and-views)) |
| Training split | `test_every: 64` puts 126 images in validation and 7,926 in training; the 1,077 in `excluded_images.txt` (sparse coverage and repeated views) leave 6,867 trained and 108 held out |
| Initialization | 260,386 SfM points plus depth points, together 0.8 × `cap_max` (23,739,614 of 72,144,325 depth points at 30M) |
| Strategy | MCMC, `opacity_reg_weight: 0.01`, `scale_reg_weight: 0.01`, `min_opacity: 0.005`, no significance pruning (`mcmc_prune_every: 0`) |
| Schedule | 80,000 iterations, `refine_stop_iter: 70000`, `ssim_lambda: 0.5`, `run_depth: true`, `depth_lambda_begin: 0.003`, `pose_opt: false` |
| Masks | None |
| Swept | Grid 1 (sh 0, cap 30M): `means_lr` 0.0001, 0.00016 · `scales_lr` 0.002, 0.005 · `opacities_lr` 0.001, 0.002. Grid 2 (large config's learning rates): `sh_degree` 0, 1, 2 · `cap_max` 15M, 30M, 50M |
| Runs | `/mnt/ml-experiment-data/yeliu/gaussian_splatting/wuxi_chongansi_complete/grid_sweep/` |

### Evaluation

Every metric on this page comes from [`evaluate_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/mapping/benchmark/evaluate_sweep.sh) `8`, which re-rendered each run's final checkpoint on every 8th image into `<run>/renders_test_every_8/` (`stats/val_step79999.json` and `val_step79999_per_image.csv`): the same 874 views for every run. "Change" is the mean per-view PSNR difference from `sh_degree_0__cap_max_30000000` (the large config), with the number of views on which the run is at least as good.

Training used `test_every: 64`, so 108 of the 874 views never entered the photometric loss and 766 were trained on. Scored on the 108 alone, every run comes out 0.33–0.42 dB lower and the ranking is the same. All 874 views, the 108 included, also contributed to the COLMAP poses, SfM points and `depth_points.ply`.

### Run-to-run noise

`means_lr_0.00016__scales_lr_0.005__opacities_lr_0.001` and `sh_degree_0__cap_max_30000000` have identical configs. They differ by +0.04 dB PSNR, 0.0001 SSIM and 0.0002 LPIPS. Neighbouring frames are nearly the same image, so a per-view standard error over 874 views would call that gap significant; treat differences under about 0.05 dB as noise instead.

## Grid 1: learning rates

![PSNR change from the large config for each learning-rate combination](images/wuxi-chongansi-complete-lr-grid.png)

*Mean per-view change on the 874 views from `sh_degree_0__cap_max_30000000`. The gray point is the second run of the same config.*

| `means_lr` | `scales_lr` | `opacities_lr` | PSNR ↑ | Change (dB) | SSIM ↑ | LPIPS ↓ | Hours |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **0.0001** | **0.005** | **0.002** | **24.21** | **+0.39** (763/874) | **0.8441** | **0.2132** | 3.7 |
| 0.0001 | 0.005 | 0.001 | 24.06 | +0.25 (671/874) | 0.8393 | 0.2228 | 3.5 |
| 0.00016 | 0.005 | 0.002 | 24.01 | +0.20 (715/874) | 0.8364 | 0.2287 | 3.9 |
| 0.0001 | 0.002 | 0.002 | 23.89 | +0.08 (508/874) | 0.8404 | 0.2205 | 3.0 |
| 0.00016 | 0.005 | 0.001 *(large config)* | 23.86 | +0.04 (508/874) | 0.8309 | 0.2406 | 3.7 |
| 0.00016 | 0.002 | 0.002 | 23.80 | −0.01 (458/874) | 0.8334 | 0.2355 | 3.2 |
| 0.0001 | 0.002 | 0.001 | 23.66 | −0.16 (349/874) | 0.8338 | 0.2317 | 3.2 |
| 0.00016 | 0.002 | 0.001 | 23.52 | −0.29 (203/874) | 0.8260 | 0.2487 | 3.1 |

Hours are wall time from `sweep_status.txt`. Every run fills 30M Gaussians: 1.68 GB PLY, 10.8 GB peak memory.

- **Every step toward the best corner helps, on all three metrics.** Averaged over the other two settings, `scales_lr` 0.002 → 0.005 gives +0.32 dB, `opacities_lr` 0.001 → 0.002 gives +0.20 dB, and `means_lr` 0.00016 → 0.0001 gives +0.15 dB.
- **The effects add up.** From the large config, lowering `means_lr` gives +0.20 dB and raising `opacities_lr` +0.15 dB (against its repeat run); both together give +0.35 dB.
- **`scales_lr` moves PSNR most; `means_lr` and `opacities_lr` move LPIPS and SSIM most.** Averaged the same way, LPIPS falls by 0.016 for the lower `means_lr` and 0.012 for the higher `opacities_lr`, against 0.008 for the higher `scales_lr`.

## Grid 2: SH degree and Gaussian count

![PSNR and LPIPS against cap_max for each SH degree, with the best learning-rate run](images/wuxi-chongansi-complete-sh-cap.png)

*Each point is one run at the large config's learning rates. The star is the best learning-rate run (sh 0, 30M): it has the lowest LPIPS of any run.*

| `sh_degree` | `cap_max` | PSNR ↑ | Change (dB) | SSIM ↑ | LPIPS ↓ | PLY | Peak memory | Hours |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 15M | 23.65 | −0.16 (336/874) | 0.8211 | 0.2588 | 0.84 GB | 5.6 GB | 2.4 |
| 0 | 30M *(large config)* | 23.81 | — | 0.8308 | 0.2408 | 1.68 GB | 10.8 GB | 3.4 |
| 0 | 50M | 23.94 | +0.12 (519/874) | 0.8377 | 0.2285 | 2.80 GB | 17.9 GB | 4.8 |
| 1 | 15M | 23.87 | +0.05 (466/874) | 0.8239 | 0.2544 | 1.38 GB | 8.1 GB | 2.7 |
| 1 | 30M | 24.02 | +0.21 (676/874) | 0.8333 | 0.2370 | 2.76 GB | 15.8 GB | 4.2 |
| 1 | 50M | 24.07 | +0.26 (581/874) | 0.8399 | 0.2252 | 4.60 GB | 26.2 GB | 6.1 |
| 2 | 15M | 24.10 | +0.28 (580/874) | 0.8286 | 0.2500 | 2.28 GB | 12.3 GB | 1.7 |
| 2 | 30M | 24.28 | +0.47 (829/874) | 0.8380 | 0.2320 | 4.56 GB | 24.2 GB | 4.9 |
| **2** | **50M** | **24.33** | **+0.51** (679/874) | **0.8444** | **0.2205** | 7.60 GB | 40.1 GB | 4.2 |

- **SH degree raises PSNR; Gaussian count lowers LPIPS.** sh 0 → 2 adds 0.4–0.5 dB at every cap but moves LPIPS by only 0.008–0.009. 15M → 50M cuts LPIPS by about 0.03 and adds 0.2–0.3 dB.
- **The cost grows faster than the gain.** sh 2 at 50M is 4.5× the large config's PLY and 3.7× its memory for +0.51 dB, and it is at least as good on only 679 of 874 views; sh 2 at 30M is better on more views (829).
- **The best learning rates beat a larger model.** Against sh 2 at 50M, the best learning-rate run is 0.12 dB lower in PSNR and level in SSIM (−0.0003), but 0.007 better in LPIPS. Against sh 2 at 30M it is 0.08 dB lower in PSNR but better in SSIM (+0.006) and LPIPS (−0.019). Against sh 0 at 50M it is better on all three (+0.27 dB, +0.006, −0.015) at 60% of the size.
- **Wall times are not comparable.** sh 2 at 15M took 1.7 h and sh 2 at 50M took less than sh 2 at 30M; the runs shared GPUs.

## Per-face quality

Mean PSNR of the best learning-rate run per cube face:

| Face | `up` | `back` | `left` | `right` | `front` | `down` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| PSNR (dB) | 27.83 | 24.49 | 24.29 | 23.76 | 23.15 | 23.13 |

The large config and sh 2 at 50M rank the faces the same way. `down` (the ground under the drone) and `front` limit the scene most; the gains from the learning rates and from sh 2 at 50M are spread across all faces.

## Earlier runs

One-off runs in the same workspace before the sweep, on the same split. They were not re-rendered with `evaluate_sweep.sh`, so the metrics here are their own training-time evaluation on the 108 views `test_every: 64` held out, compared with the same evaluation of `sh_degree_0__cap_max_30000000` (23.50 / 0.8234 / 0.2409). They are not comparable with the 874-view numbers above.

| Run | Difference from the large config | PSNR, 108 views ↑ | Change (dB) | SSIM ↑ | LPIPS ↓ | Gaussians |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `gsplat_output_20261204_021003` | `opacities_lr: 0.005`, `min_opacity: 0.01`, no keep-cap; older code (8.1 h) | 21.89 | −1.61 (2/108) | 0.7767 | 0.3234 | 30M |
| `gsplat_output_20261207_114041` | `opacities_lr: 0.002`, `min_opacity: 0.01`, no keep-cap | 23.72 | +0.22 (93/108) | 0.8301 | 0.2274 | 30M |
| `gsplat_output_20261209_111415` | `means_lr: 0.0001`, `scales_lr: 0.002` | 23.29 | −0.21 (40/108) | 0.8243 | 0.2333 | 30M |
| `gsplat_output_20261210_012641` | `means_lr: 0.0001`, `scales_lr: 0.002`, `opacities_lr: 0.002`, `min_opacity: 0.01` | 23.59 | +0.09 (61/108) | 0.8323 | 0.2206 | 30M |
| `gsplat_output_20261210_020531` | Scheduled MCMC pruning every 5,000 iterations to 50,000, keep-cap | 23.50 | +0.00 (50/108) | 0.8220 | 0.2429 | 30M |
| `gsplat_output_20261210_020607` | Scheduled MCMC pruning every 10,000 iterations to 50,000, no keep-cap | 23.40 | −0.11 (36/108) | 0.8175 | 0.2529 | 17.7M |

- **`min_opacity` 0.01 against 0.005 makes no measurable difference.** On the same 108 views, `20261207_114041` and `20261210_012641` land within 0.06 dB of the sweep runs with the same learning rates.
- **Scheduled pruning with keep-cap gains nothing**, as on `wuxi_chongansi_low` ([MCMC Significance Pruning](Benchmark---MCMC-Significance-Pruning)). Without keep-cap it ends at 17.7M Gaussians (0.99 GB PLY) and ties sh 0 at 15M on the same 108 views (23.40 against 23.36 dB) with slightly better LPIPS (0.253 against 0.259).
- **`opacities_lr: 0.005` cost 1.6 dB**, but on older code, so it does not settle whether 0.002 is the optimum. The [Opacity Grid Sweep](Benchmark---Opacity-Grid-Sweep) found 0.005 best on `wuxi_chongansi_low` at 50,000 iterations and 10M Gaussians.
- Three more workspaces stopped early without an error and have no checkpoint: `gsplat_output_20261204_004635` (config only), `20261207_010409` (step 14,068) and `20261209_104319` (step 1,786).

## Next tests

1. Extend grid 1 past its corner: `scales_lr` 0.008 and 0.01, `opacities_lr` 0.003 and 0.005, `means_lr` 0.00006, at sh 0 and 30M.
2. Train the best learning rates at sh 1 and sh 2, 30M. The two grids improve different metrics, so the combination likely beats sh 2 at 50M at 60% of its size; check that the learning rates still hold at the higher SH degree.
3. Repeat the best cell and the large config with two more seeds each, to tighten the noise estimate beyond the one duplicate pair.
4. For exports under 1 GB, compare scheduled pruning without keep-cap from the best learning rates against training directly at 15M.
5. Re-render the earlier runs with `evaluate_sweep.sh 8` so they can join the tables above.
