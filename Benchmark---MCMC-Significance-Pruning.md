# Benchmark - MCMC Significance Pruning

Scheduled significance pruning during MCMC training ([PR #54](https://github.com/MapMindAI/EasyGaussianSplatting/pull/54)), swept on `wuxi_chongansi_low` with [`mapping/benchmark/grid_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/mapping/benchmark/grid_sweep.sh). Each run fills 10M Gaussians, then at every scheduled step keeps the top `mcmc_prune_keep_fraction` by LightGaussian's score (`accepted_pixel_hits × opacity × volume^0.1`, see [LightGaussian on GTX 1650 Ti](Benchmark---LightGaussian-on-GTX-1650-Ti)) and lowers `cap_max` to the survivors.

**Result:** pruning costs quality roughly in proportion to how much it removes. Two prunes at keep 0.9 (15000, 25000; 10M → 8.1M, −19%) match the unpruned run in PSNR (**−0.01 ± 0.04 dB**), but LPIPS still worsens by 0.006. Going to 5–6.4M costs about 0.25 dB; going to 2.6–4.1M costs 0.46–0.64 dB. These runs do not yet show whether pruning beats training directly at the smaller `cap_max` (see [Next tests](#next-tests)).

## Setup

| | |
| --- | --- |
| Scene | `wuxi_chongansi_low`: 208 frames × 6 cube faces = 1,248 images, 1920 × 1920, `data_factor: 1` (as in the [Opacity Grid Sweep](Benchmark---Opacity-Grid-Sweep)) |
| Initialization | 44,896 SfM points and 7,955,104 depth points |
| Training | MCMC, `cap_max: 10000000`, `sh_degree: 0`, `opacities_lr: 0.005`, `min_opacity: 0.01`, `opacity_reg_weight: 0.01`, `scale_reg_weight: 0.01`, `run_depth: true`, `depth_lambda_begin: 0.003` (the Opacity Grid Sweep's best cell) |
| Schedule | 50,000 iterations, `refine_stop_iter: 40000` |
| Pruning | 32 evenly sampled training views at 256 px; swept `mcmc_prune_steps` 10000+20000+30000 and 15000+25000 · `mcmc_prune_keep_fraction` 0.9, 0.8, 0.64 |
| Baseline | Same settings without `mcmc_prune_steps` (`gsplat_output_20261127_073744`) |
| Evaluation | `test_every: 64`: the 20 never-trained views |
| GPU | 80 GB; 37–80 min of training per run |

Every prune lands before `refine_stop_iter`, so MCMC keeps relocating the survivors but cannot regrow past the lowered cap.

## Results

![PSNR and LPIPS change against final Gaussian count, per pruning schedule](images/wuxi-chongansi-low-pruning-quality-vs-count.png)

*Each point is one run, labelled with its keep fraction; bars are ± one standard error over the 20 held-out views. Both schedules trace the same curve: quality follows the final count, not when the prunes happen.*

PSNR and LPIPS change are mean per-view differences from the baseline on the 20 held-out views, ± one standard error.

| Schedule | Keep | Final Gaussians | PLY MB | PSNR ↑ | Change (dB) | Views ≥ baseline | SSIM ↑ | LPIPS ↓ | LPIPS change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **None (baseline)** | — | **10,000,000** | **534** | **26.81** | — | — | **0.8840** | **0.156** | — |
| 15000+25000 | 0.9 | 8,100,000 | 433 | 26.80 | −0.01 ± 0.04 | 9/20 | 0.8820 | 0.162 | +0.006 ± 0.001 |
| 10000+20000+30000 | 0.9 | 7,290,000 | 389 | 26.67 | −0.15 ± 0.04 | 5/20 | 0.8807 | 0.164 | +0.007 ± 0.001 |
| 15000+25000 | 0.8 | 6,400,000 | 342 | 26.55 | −0.26 ± 0.08 | 1/20 | 0.8784 | 0.168 | +0.012 ± 0.002 |
| 10000+20000+30000 | 0.8 | 5,120,000 | 273 | 26.57 | −0.25 ± 0.07 | 4/20 | 0.8762 | 0.175 | +0.018 ± 0.002 |
| 15000+25000 | 0.64 | 4,096,000 | 219 | 26.35 | −0.46 ± 0.13 | 2/20 | 0.8725 | 0.182 | +0.026 ± 0.003 |
| 10000+20000+30000 | 0.64 | 2,621,440 | 140 | 26.18 | −0.64 ± 0.10 | 0/20 | 0.8669 | 0.196 | +0.040 ± 0.004 |

- **Count drives the loss more than the schedule does.** At keep 0.8, three prunes to 5.12M score the same as two prunes to 6.4M (−0.25 against −0.26 dB). Pruning earlier and more often gave a smaller model for the same PSNR.
- **LPIPS is the more sensitive metric.** It worsens in every pruned run, including the 8.1M run whose PSNR is unchanged.
- **The largest losses are on thin structure.** At 2.6M, the worst views are `front/000613.jpg` (−1.58 dB) and `up/000629.jpg` (−1.53 dB), the same building-edge views where the Opacity Grid Sweep saw the largest regularization gains.
- **Scoring is cheap.** All prunes in a run took 30–67 s in total; a single event took 3–40 s at 2.6–10M Gaussians.
- **Peak training memory does not drop:** every run peaks at 3.8–3.9 GB allocated, because the peak is reached at 10M, before the first prune. Pruning shrinks the final model, not the training footprint.
- Training wall time (37–80 min) and render time (8–24 ms per view) vary with no relation to Gaussian count on the shared cloud GPU, so they are not compared here.

## Next tests

1. **Fixed-budget baselines:** train without pruning at `cap_max` 8,100,000, 5,120,000, 4,096,000 and 2,621,440. Only these show whether pruning a larger model beats MCMC trained directly at the final budget.
2. Re-evaluate every run at `test_every: 8` with `evaluate_sweep.sh` for 156 views instead of 20.
3. Try keep fractions between 0.9 and 0.8, and a final prune after `refine_stop_iter` followed by fine-tuning.
