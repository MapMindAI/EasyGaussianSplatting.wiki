# Benchmark - Anisotropy Weight Sweep

[PhysGaussian](https://arxiv.org/abs/2311.12198)'s anisotropy penalty, `anisotropy_reg_weight · mean(max(s_max / s_min − max_scale_ratio, 0))` applied every 10 steps, was swept on two scenes with [`mapping/benchmark/anisotropy_sweep.sh`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/anisotropy-regularization/mapping/benchmark/anisotropy_sweep.sh) from [PR #66](https://github.com/MapMindAI/EasyGaussianSplatting/pull/66). Only `anisotropy_reg_weight` differs between runs of a scene; `max_scale_ratio` is 5.

**Result:** the penalty does what it claims: Gaussians stretched past 10:1 fall from about 63% to 3% at weight 0.01 and to 0.01% at weight 1. But every weight costs 0.11 to 0.31 dB of PSNR, and LPIPS gets worse with every step up in weight. Weight 0 wins on most views in every run. Keep the default at 0; use the penalty only where the shape of the Gaussians matters more than the renders (physics or meshing), where 0.01 to 0.03 costs least.

## Setup

| | `VID_20260902_113042_00_006` | `wuxi_chongansi_complete` |
| --- | --- | --- |
| Scene | Indoor office, 618 cube-face images, `data_factor: 1` | Drone, 8,052 cube-face images, 1920 × 1920, `data_factor: 1` |
| Validation | Every 8th image: 78 views | Every 64th image: 126 views |
| Strategy | MCMC, `cap_max: 2000000`, `min_opacity: 0.005`, `sh_degree: 0` | MCMC, `cap_max: 20000000`, `min_opacity: 0.05`, `sh_degree: 0` |
| Schedule | 30,000 iterations, `refine_stop_iter: 20000` | 50,000 iterations, `refine_stop_iter: 40000` |
| Initialization | 18,574 SfM and 1,581,426 depth points | 259,458 SfM and 15,740,542 depth points |
| Depth loss | `depth_lambda_begin: 0.003` | `depth_lambda_begin: 0.003` |
| Masks | People (6.8% of validation pixels) | Sky (32% of validation pixels) |
| Regularization | `opacity_reg_weight: 0.001`, `scale_reg_weight: 0.01` | `opacity_reg_weight: 0.001`, `scale_reg_weight: 0.01` |

## Rendering quality

PSNR is rescored from the saved validation renders over the pixels the training masks keep, as on the [depth weight sweep](Benchmark---Depth-Weight-Sweep). The whole-image PSNR recomputed the same way matches gsplat's (22.731 vs 22.735 and 9.782 vs 9.785 at weight 0), so the views and masks line up. "Change" is the mean per-view difference from weight 0, with its standard error; "better views" counts the views where the run beats weight 0. gsplat's SSIM and LPIPS score the whole image.

**`VID_20260902_113042_00_006`**

| Weight | PSNR, masked ↑ | Change (dB) | Better views | gsplat PSNR ↑ | gsplat SSIM ↑ | gsplat LPIPS ↓ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **0** | **24.723** | — | — | **22.735** | **0.7621** | **0.3624** |
| 0.01 | 24.468 | −0.255 ± 0.048 | 16 / 78 | 22.513 | 0.7605 | 0.3693 |
| 0.03 | 24.502 | −0.221 ± 0.086 | 21 / 78 | 22.535 | 0.7597 | 0.3706 |
| 0.1 | 24.510 | −0.213 ± 0.037 | 16 / 78 | 22.586 | 0.7598 | 0.3720 |
| 0.3 | 24.432 | −0.291 ± 0.040 | 14 / 78 | 22.514 | 0.7588 | 0.3732 |
| 1 | 24.450 | −0.273 ± 0.031 | 10 / 78 | 22.545 | 0.7586 | 0.3749 |

**`wuxi_chongansi_complete`**

| Weight | PSNR, masked ↑ | Change (dB) | Better views | gsplat PSNR ↑ | gsplat SSIM ↑ | gsplat LPIPS ↓ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **0** | **22.753** | — | — | 9.785 | **0.5172** | **0.4223** |
| 0.01 | 22.612 | −0.141 ± 0.037 | 44 / 126 | 9.759 | 0.5146 | 0.4264 |
| 0.03 | 22.639 | −0.114 ± 0.033 | 38 / 126 | **9.788** | 0.5139 | 0.4293 |
| 0.1 | 22.543 | −0.209 ± 0.033 | 27 / 126 | 9.750 | 0.5126 | 0.4322 |
| 0.3 | 22.490 | −0.263 ± 0.031 | 22 / 126 | 9.760 | 0.5117 | 0.4350 |
| 1 | 22.442 | −0.311 ± 0.040 | 24 / 126 | 9.717 | 0.5107 | 0.4381 |

![PSNR change from weight 0 per anisotropy weight, both scenes](images/anisotropy-sweep-psnr.png)

*Error bars are one standard error over the validation views.*

## Gaussian shapes

Ratios are the largest over the smallest scale of each Gaussian in the exported PLY. Every run of a scene has the same number of Gaussians (MCMC fills `cap_max`).

| Scene | Weight | Median ratio | 99th percentile | > 5 | > 10 | > 100 | Median opacity |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| VID | 0 | 19.4 | 43,459 | 81.3% | 64.9% | 23.6% | 0.274 |
| VID | 0.01 | 4.83 | 17.0 | 26.6% | 3.5% | 0.008% | 0.266 |
| VID | 0.1 | 4.60 | 5.7 | 6.5% | 0.22% | 0.0002% | 0.298 |
| VID | 1 | 4.23 | 5.0 | 1.0% | 0.01% | 0 | 0.322 |
| Wuxi | 0 | 16.5 | 7,352 | 78.3% | 61.3% | 21.2% | 0.173 |
| Wuxi | 0.01 | 4.72 | 16.9 | 25.2% | 3.3% | 0.006% | 0.177 |
| Wuxi | 0.1 | 4.49 | 6.2 | 5.8% | 0.30% | 0.0003% | 0.189 |
| Wuxi | 1 | 4.16 | 5.0 | 1.0% | 0.01% | 0.00002% | 0.200 |

![Fraction of Gaussians above each scale ratio, per weight](images/anisotropy-sweep-scale-ratio.png)

Without the penalty, a fifth of the Gaussians are needles longer than 100:1. Weight 0.01 already removes nearly all of them; larger weights only tighten the last few percent towards the bound of 5. The penalty makes Gaussians rounder and slightly more opaque, but the per-view losses show the needles were doing useful work.

## Where the PSNR goes

The view each scene loses most at weight 1, cropped to the window that worsens most. These are worst cases: the mean loss is 0.27 to 0.31 dB.

![Wuxi Chongansi view 65: ground truth, weight 0, 0.1 and 1](images/wuxi-chongansi-anisotropy-crop.jpg)

*`wuxi_chongansi_complete`, view 65 (−1.98 dB at weight 1): the reflections in the glass facade smear and fade as the weight rises.*

![VID view 6: ground truth, weight 0, 0.1 and 1](images/vid-anisotropy-crop.jpg)

*`VID_20260902_113042_00_006`, view 6 (−1.02 dB at weight 1): the yellow wall seen through the glass fades and the glass edge blurs.*

With `sh_degree: 0` there is no view-dependent colour, so thin, elongated Gaussians are what draw reflections, glass and thin edges. Capping their elongation removes exactly that detail.

## Findings

1. **The penalty works on shapes.** Gaussians over 10:1 drop from 61–65% to about 3% at weight 0.01, and the median ratio drops from 16–19 to just under 5.
2. **It costs rendering quality at every weight.** −0.11 to −0.31 dB on the masked PSNR, with most views worse in every run. On Wuxi the loss grows steadily with the weight; on VID it is about −0.25 dB from 0.01 on, all within noise of each other.
3. **LPIPS worsens monotonically** on both scenes, and SSIM nearly so, which the PSNR noise on VID hides.
4. **There is no setting that is free.** 0.01–0.03 cost least on Wuxi and already cut the Gaussians over 10:1 by 95–98%, so they are the setting to use when shapes matter.

Training wall time on Wuxi was 4,161–4,312 s with no trend. On VID the runs at 0.1, 0.3 and 1 took 852–1,142 s against 525–563 s for the rest; the penalty's cost does not depend on its weight, so that gap is most likely from something else sharing the GPU.

## Next tests

1. Repeat with `sh_degree: 3`, where view-dependent colour may draw reflections instead of needles and the penalty could cost less.
2. Raise `max_scale_ratio` (10 or 20) at weight 0.01, to keep moderately thin Gaussians and still cut the 100:1 needles.
3. Check whether the penalty reduces needle artifacts in views far from the training cameras, which these validation views, taken from the same trajectory, do not measure.
