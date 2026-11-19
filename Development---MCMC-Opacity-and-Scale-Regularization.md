# Development - MCMC Opacity and Scale Regularization on the Office Capture

The [Atlas analysis](Research---World-Labs-Atlas-Splat-Analysis) found that our 360 splat of the office uses wide, mostly transparent Gaussians, while Atlas uses small, opaque ones. The suspected cause was gsplat's opacity regularizer, so [PR #55](https://github.com/MapMindAI/EasyGaussianSplatting/pull/55) split `floater_reg_weight` into `opacity_reg_weight` and `scale_reg_weight`, and added `stop_regularization_after_refinement`. This page tests both changes.

## Setup

- **Capture:** `VID_20260902_113042_00_006`, the office 360 capture.
- **Training:**
  - MCMC with `cap_max` 2M.
  - SH degree 0, 30,000 steps, `refine_stop_iter` 20,000.
  - Every eighth image held out (78 views).
- **What varies:** only the regularization fields. Each setting was trained once.
- **Regularization terms:**
  - The opacity term is the weight times the mean sigmoid opacity.
  - The scale term is the weight times the mean of exp(log scale).
- **Gain:** the change in PSNR on each held-out view against the 0.01 / 0.01 run, which matches the old `floater_reg_weight: 0.01` default. It is given ± one standard error over the 78 views.
- **Sizes:** in room heights, where the floor-to-ceiling distance is 1.

## Results

| Run | PSNR | Gain | SSIM | LPIPS | Median opacity | Opacity < 0.05 | Median size, opacity > 0.5 |
| --- | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| opacity 0.01, scale 0.01 | 20.66 | — | 0.726 | 0.479 | 0.004 | 79% | 0.025 |
| same, stop regularization at 20k | 21.11 | +0.46 ± 0.10 (58/78 views better) | 0.729 | 0.480 | 0.0001 | 87% | 0.032 |
| opacity 0.003, scale 0.01 | 21.95 | +1.30 ± 0.16 (75/78) | 0.747 | 0.434 | 0.008 | 66% | 0.021 |
| opacity 0.001, scale 0.03 | 22.32 | +1.66 ± 0.17 (78/78) | **0.755** | 0.417 | 0.049 | 50% | 0.016 |
| **opacity 0, scale 0.01** | **22.35** | **+1.69 ± 0.21** (77/78) | 0.752 | **0.410** | **0.96** | **3%** | **0.006** |
| Atlas, for reference | — | — | — | — | 0.86 | 0% | 0.004 |

![PSNR gain, opacity distribution and Gaussian size for the five regularization runs, with Atlas dashed](images/office-opacity-scale-regularization.png)

*Left: PSNR gain over the 0.01 / 0.01 run, with ±2 standard errors. Middle: cumulative opacity. Right: largest-axis size of Gaussians with opacity above 0.5. Atlas is dashed.*

## Findings

- **The opacity weight decides the result.**
  - At 0.01, 79% of the 2M Gaussians end below 0.05 opacity, so only about 400k contribute visibly.
  - PSNR rises with every step down in weight: 0.01, 0.003, 0.001, 0.
  - At the end of refinement, train L1 is 0.14 at weight 0.01 and 0.03 at weight 0.
- **Without the opacity term the splat looks like Atlas.**
  - Median opacity rises to 0.96.
  - Opaque Gaussians shrink about 4×, to 0.006 room heights against Atlas's 0.004.
  - The size gap therefore came mostly from wasted budget, not from the scene.
- **Raising the scale weight does not replace dropping the opacity term.**
  - Opacity 0.001 with scale 0.03 ties opacity 0 on PSNR and has the best SSIM.
  - Half its Gaussians are still nearly transparent, and its opaque Gaussians are 2.7× larger than at opacity 0.
- **Stopping regularization after refinement is a minor effect.**
  - The +0.46 dB is within what a second run of the same setting might differ by; this was not measured.
  - With the term off, the dead Gaussians keep sinking (median logit from −8.4 to −15.6). They are invisible, so this is harmless.
- **The 0.01 / 0.01 run does not match the older export.** The earlier office export with the same nominal default (`point_cloud_29999.ply`, used on the Atlas page) has median opacity 0.05, against 0.004 here. Either another setting differs, or runs vary more than the table can show.

## Recommendation

For indoor 360 captures, set `opacity_reg_weight: 0` and keep `scale_reg_weight: 0.01`. Leave `stop_regularization_after_refinement` off, since it adds little once the opacity term is gone.

## Next steps

- Repeat the 0.01 / 0.01 and opacity-0 runs with another seed to measure run-to-run spread.
- Check opacity 0 on the drone and block configs, where floaters in the sky may need the term.
- Raise `cap_max` with opacity 0 to see whether the remaining size gap to Atlas closes.
