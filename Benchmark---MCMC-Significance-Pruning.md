# Benchmark - MCMC Significance Pruning

Scheduled significance pruning during MCMC training ([PR #54](https://github.com/MapMindAI/EasyGaussianSplatting/pull/54)), swept on `wuxi_chongansi_low` with [`mapping/benchmark/grid_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/mapping/benchmark/grid_sweep.sh). Each pruned run fills 10M Gaussians. At every scheduled step, it keeps the top `mcmc_prune_keep_fraction` of Gaussians by LightGaussian's score, `accepted_pixel_hits × opacity × volume^0.1` (see [LightGaussian on GTX 1650 Ti](Benchmark---LightGaussian-on-GTX-1650-Ti)), and lowers `cap_max` to the number of survivors. Each pruned run is compared with a run trained directly at `cap_max` equal to its final count.

**Result: at the same final count, pruning from 10M generalizes better than training directly at that count.** On the 20 never-trained views, the pruned run is ahead in PSNR (+0.06 to +0.27 dB, mean **+0.18 dB**) and in SSIM in all six pairs; LPIPS is about equal. On the training views, the two approaches tie (−0.04 dB). The cost is peak training memory: pruned runs reach 3.8–3.9 GB at 10M Gaussians, while direct runs peak at 1.4–3.2 GB. Both approaches lose quality as the count falls. Two prunes at keep 0.9 (10M → 8.1M) match the 10M run in PSNR (−0.01 ± 0.04 dB), while training directly at 8.1M loses 0.28 dB.

**Keeping `cap_max` gains nothing.** With `mcmc_prune_keep_cap_max: true`, MCMC regrows to `cap_max` after each prune. That ties the unpruned run on `wuxi_chongansi_low` (+0.03 to +0.07 dB on never-trained views) and costs about 0.2 dB on `insta360_test`. Pruning every 2,500 iterations costs 2.4 and 0.8 dB. See [Keeping `cap_max`](#keeping-cap_max).

## Setup

| | |
| --- | --- |
| Scene | `wuxi_chongansi_low`: 208 frames × 6 cube faces = 1,248 images, 1920 × 1920, `data_factor: 1` (as in the [Opacity Grid Sweep](Benchmark---Opacity-Grid-Sweep)) |
| Training | MCMC, `sh_degree: 0`, `opacities_lr: 0.005`, `min_opacity: 0.01`, `opacity_reg_weight: 0.01`, `scale_reg_weight: 0.01`, `run_depth: true`, `depth_lambda_begin: 0.003` (the Opacity Grid Sweep's best cell); 50,000 iterations, `refine_stop_iter: 40000`, `test_every: 64` |
| Reference | `cap_max: 10000000`, no pruning (`gsplat_output_20261127_073744`) |
| Pruned | `cap_max: 10000000`; scoring on 32 evenly sampled training views at 256 px; `mcmc_prune_steps` 10000+20000+30000 and 15000+25000 × `mcmc_prune_keep_fraction` 0.9, 0.8, 0.64 |
| Direct | Same settings, `cap_max` set to each pruned run's final count (2,621,440 to 8,100,000), no pruning |
| Initialization | 44,896 SfM points plus depth points thinned to 0.8 × `cap_max` (8M for the reference and the pruned runs; 2.1–6.5M for the direct runs) |
| Evaluation | The final checkpoint re-rendered with `evaluate_sweep.sh … 8`: 156 views, of which 20 are the views `test_every: 64` held out of training, and 136 were trained on |
| GPU | 80 GB, shared; 38–133 min per run |

Every prune lands before `refine_stop_iter`, so MCMC keeps relocating the survivors but cannot regrow past the lowered cap.

### Never-trained views

gsplat splits the sorted images itself ([`colmap.py`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/third_party/gsplat/examples/datasets/colmap.py)): every `test_every`-th image goes to validation, and the rest are trained on. With `test_every: 64`, images 0, 64, 128, … never enter the training loss. These are the 20 views in each run's `stats/val_step49999_per_image.csv`, the same 20 in every run.

The `test_every: 8` re-render scores the final checkpoint again without retraining. Every multiple of 64 is also a multiple of 8, so its 156 views are the same 20 plus 136 views the model was trained on. The two groups are matched by image name and reported separately. On the re-render, the 10M run scores 26.817 dB on the 20 views, against 26.814 in its original evaluation.

"Never-trained" means only that a view was never part of the photometric loss. The depth stage ignores `test_every`, so these views' depth maps are in `depth_points.ply`, the initial cloud for every run. Like all images, they also took part in the COLMAP poses and SfM points. This applies equally to all runs, so the pruned and unpruned runs remain comparable, and pruning scores come only from training views. The absolute numbers are still somewhat optimistic compared with a truly unseen test set.

## Results

![PSNR, SSIM and LPIPS against final Gaussian count, with and without pruning, on the 20 never-trained views](images/wuxi-chongansi-low-with-without-pruning.png)

*Mean over the 20 never-trained views. At every count, the run pruned from 10M (blue) scores higher in PSNR and SSIM than the run trained without pruning (orange). LPIPS is the same for both.*

![PSNR and LPIPS change against final Gaussian count, pruned against trained directly, on never-trained and training views](images/wuxi-chongansi-low-pruning-vs-fixed-budget.png)

*Each point is one run. Changes are from the 10M run, per view; bars show ± one standard error. On never-trained views, the pruned runs (blue) sit above the direct runs (orange) in PSNR at every count. On training views, the two curves coincide.*

### Pruned against direct at the same count

Metrics on the 20 never-trained views. "Pruned − direct" is the mean per-view difference, ± one standard error, with the number of views on which the pruned run is at least as good.

| Final Gaussians | Pruning schedule | PSNR direct | PSNR pruned | Pruned − direct (dB) | SSIM direct → pruned | LPIPS direct → pruned | Pruned − direct, training views (dB) | Peak memory direct → pruned (GB) |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 10,000,000 | — (reference) | 26.81 | — | — | 0.8840 | 0.156 | — | 3.82 |
| 8,100,000 | 15000+25000 @ 0.9 | 26.53 | 26.80 | **+0.27 ± 0.11** (16/20) | 0.8805 → 0.8820 | 0.161 → 0.162 | −0.06 ± 0.06 | 3.18 → 3.94 |
| 7,290,000 | 10000+20000+30000 @ 0.9 | 26.51 | 26.67 | +0.16 ± 0.09 (15/20) | 0.8767 → 0.8807 | 0.166 → 0.164 | −0.10 ± 0.06 | 2.91 → 3.87 |
| 6,400,000 | 15000+25000 @ 0.8 | 26.37 | 26.55 | +0.18 ± 0.16 (13/20) | 0.8760 → 0.8784 | 0.169 → 0.168 | +0.02 ± 0.04 | 2.59 → 3.76 |
| 5,120,000 | 10000+20000+30000 @ 0.8 | 26.42 | 26.57 | +0.15 ± 0.13 (12/20) | 0.8732 → 0.8762 | 0.176 → 0.175 | −0.07 ± 0.06 | 2.16 → 3.76 |
| 4,096,000 | 15000+25000 @ 0.64 | 26.29 | 26.35 | +0.06 ± 0.14 (10/20) | 0.8703 → 0.8725 | 0.182 → 0.182 | −0.08 ± 0.05 | 1.83 → 3.76 |
| 2,621,440 | 10000+20000+30000 @ 0.64 | 25.94 | 26.18 | **+0.24 ± 0.13** (13/20) | 0.8632 → 0.8669 | 0.199 → 0.196 | +0.03 ± 0.05 | 1.40 → 3.76 |

The PLY size depends only on the count: 147 MB at 2.6M, 454 MB at 8.1M, and 560 MB at 10M.

- **Pruning helps on unseen views, not on training views.** Individual pairs are within one or two standard errors, but the pruned run leads in PSNR and SSIM in all six pairs on never-trained views. On training views it is ahead in 2 of 6, with a mean of −0.04 dB. Starting from 10M Gaussians and 8M depth points, then keeping the best, gives geometry that holds up better away from the training cameras. It does not fit the training images more closely.
- **The direct runs also start from fewer depth points** (0.8 × `cap_max`), so part of the gap may come from the initialization rather than from pruning itself. Seeding a direct run from the full 8M depth points would separate the two causes.
- **LPIPS follows the count, not the method:** pruned and direct LPIPS differ by at most 0.003 at any count.
- **Pruning does not lower peak training memory.** Peak memory is set by the 10M Gaussians reached before the first prune. Training directly at the target count needs 19–63% less.
- **Scoring is cheap:** all prunes in a run took 30–67 s in total.

### Pruned runs against the 10M reference

Mean per-view change from the 10M run, ± one standard error, on the 20 never-trained views.

| Schedule | Keep | Final Gaussians | PSNR change (dB) | SSIM change | LPIPS change |
| --- | ---: | ---: | ---: | ---: | ---: |
| 15000+25000 | 0.9 | 8,100,000 | −0.01 ± 0.04 | −0.0021 | +0.006 ± 0.001 |
| 10000+20000+30000 | 0.9 | 7,290,000 | −0.15 ± 0.04 | −0.0034 | +0.007 ± 0.001 |
| 15000+25000 | 0.8 | 6,400,000 | −0.26 ± 0.08 | −0.0056 | +0.012 ± 0.002 |
| 10000+20000+30000 | 0.8 | 5,120,000 | −0.25 ± 0.07 | −0.0078 | +0.018 ± 0.003 |
| 15000+25000 | 0.64 | 4,096,000 | −0.46 ± 0.13 | −0.0115 | +0.026 ± 0.003 |
| 10000+20000+30000 | 0.64 | 2,621,440 | −0.64 ± 0.10 | −0.0172 | +0.040 ± 0.005 |

- **Quality follows the final count more than the schedule.** At keep 0.8, three prunes to 5.12M score the same as two prunes to 6.4M (−0.25 against −0.26 dB).
- **The largest losses are on thin structure.** At 2.6M, the worst views are `front/000613.jpg` (−1.58 dB) and `up/000629.jpg` (−1.53 dB). These are the same building-edge views where the Opacity Grid Sweep saw its largest regularization gains.

## Keeping `cap_max`

[PR #80](https://github.com/MapMindAI/EasyGaussianSplatting/pull/80) added `mcmc_prune_keep_cap_max`. With it set, each prune drops the least significant 10% of the Gaussians (keep 0.9) and leaves `cap_max` alone, so MCMC regrows to it before the next prune. [PR #83](https://github.com/MapMindAI/EasyGaussianSplatting/pull/83) replaced `mcmc_prune_steps` with `mcmc_prune_start_iter`, `mcmc_prune_stop_iter` (inclusive) and `mcmc_prune_every`. Runs from before PR #83 below use the equivalent step list. Each run is compared with a run of the same sweep without pruning.

| | `wuxi_chongansi_low` | `insta360_test` |
| --- | --- | --- |
| Scene | As in [Setup](#setup) | 279 frames × 6 cube faces = 1,674 images, 1720 × 1720 |
| Training | As in [Setup](#setup), 50,000 iterations, `cap_max: 10000000`, `refine_stop_iter: 40000` | [`gsplat_train_atlas.proto.txt`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/gsplat_server/config/gsplat_train_atlas.proto.txt): MCMC, 30,000 iterations, `cap_max: 2000000`, `refine_stop_iter: 20000`, `packed: true`, `mask_people: true` |
| Never-trained views | 20 (`test_every: 64`) | 27 (`test_every: 64`) |
| Training views | 136 from the `test_every: 8` re-render | 183 from the `test_every: 8` re-render |

The unpruned wuxi run has the same settings as the 10M reference above and scores 26.779 dB on the 20 never-trained views, against 26.814. That 0.035 dB gap is run-to-run noise.

![PSNR change from no pruning for each schedule with cap_max kept, on both scenes](images/mcmc-pruning-keep-cap-max.png)

*Every-5,000 schedules sit near zero on wuxi and about 0.2 dB below it on insta360. Every-2,500 schedules lose far more, on training views as well as never-trained ones.*

Mean per-view change from the unpruned run, ± one standard error. PSNR, SSIM and LPIPS are on the never-trained views. The count in brackets is the number of views on which the pruned run is at least as good.

**`wuxi_chongansi_low`** (unpruned: 26.78 dB, SSIM 0.8840, LPIPS 0.155)

| Prune at | Prunes | Final Gaussians | PSNR change (dB) | SSIM change | LPIPS change | PSNR change, training views (dB) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 15000, 25000 | 2 | 10,000,000 | +0.03 ± 0.06 (12/20) | +0.0002 | −0.000 | +0.02 ± 0.03 |
| 5000 to 30000, every 5000 | 6 | 10,000,000 | +0.07 ± 0.09 (11/20) | +0.0016 | −0.001 | −0.06 ± 0.03 |
| 5000 to 35000, every 5000 | 7 | 10,000,000 | +0.03 ± 0.06 (11/20) | +0.0017 | −0.001 | −0.11 ± 0.03 |
| 5000 to 45000, every 5000 | 9 | 8,100,000 | −0.09 ± 0.06 (8/20) | −0.0004 | +0.003 | −0.13 ± 0.03 |
| 5000 to 35000, every 2500 | 13 | 10,000,000 | **−2.37 ± 0.25** (0/20) | −0.0412 | +0.075 | **−2.78 ± 0.08** |

**`insta360_test`** (unpruned: 25.95 dB, SSIM 0.8391, LPIPS 0.354)

| Prune at | Prunes | Final Gaussians | PSNR change (dB) | SSIM change | LPIPS change | PSNR change, training views (dB) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 5000, 10000, 15000 (step list) | 3 | 2,000,000 | −0.21 ± 0.08 (7/27) | −0.0014 | +0.006 | −0.15 ± 0.03 |
| 5000 to 15000, every 5000 | 3 | 2,000,000 | −0.20 ± 0.09 (7/27) | −0.0013 | +0.005 | −0.18 ± 0.03 |
| 5000 to 25000, every 5000 | 5 | 1,620,000 | −0.30 ± 0.08 (3/27) | −0.0022 | +0.009 | −0.24 ± 0.03 |
| 5000 to 17500, every 2500 | 6 | 2,000,000 | **−0.79 ± 0.08** (0/27) | −0.0076 | +0.023 | **−1.00 ± 0.05** |

- **No schedule beats the unpruned run.** On wuxi, the every-5,000 schedules tie on never-trained views and lose up to 0.11 dB on training views. On insta360, they lose about 0.2 dB on both. The gain at the same final count (see [Pruned against direct](#pruned-against-direct-at-the-same-count)) does not carry over to pruning at a fixed count.
- **Pruning every 2,500 iterations breaks training.** MCMC refills the dropped 10% within a few hundred steps (the log shows wuxi back at 10M after each prune), so the loss is not from a smaller model. The cause is not yet known.
- **A prune after `refine_stop_iter` is never refilled.** The 45000 prune on wuxi and the 25000 prune on insta360 leave 81% of `cap_max`, and each is the worst of its scene's every-5,000 schedules. Keep `mcmc_prune_stop_iter` at or below `refine_stop_iter`.
- **The PR #83 schedule matches the step list.** On insta360, 5000 to 15000 every 5000 and the list 5000, 10000, 15000 prune at the same steps and land 0.01 dB apart on never-trained views.
- **Pruning raises peak memory by 0.5–0.8 GB** (wuxi: 3.82 → 4.33–4.58 GB; insta360: 1.15 → 1.21–1.22 GB), for scoring. Scoring took 38 s to 7.5 min per run in total. Wall times are not compared, because the GPU was shared.

## Next tests

1. **Direct runs seeded from the full depth cloud.** Train at `cap_max` 2,621,440 and 8,100,000 starting from the same 8M points as the pruned runs. This separates the effect of pruning from that of initialization.
2. **More never-trained views.** Re-evaluating at `test_every: 8` adds only training views. Retraining at `test_every: 8` would hold out 156 views and tighten the error bars on the per-pair differences. Excluding those views from the depth cloud would also need a change to the depth stage.
3. **Other schedules.** Try keep fractions between 0.9 and 0.8, and a final prune after `refine_stop_iter` followed by fine-tuning.
4. **Why every-2,500 pruning fails.** Compare its training loss with the every-5,000 run in tensorboard, and try every 2,500 with keep 0.95.
