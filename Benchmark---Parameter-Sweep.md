# Benchmark - Parameter Sweep

Historical results from [PR #21](https://github.com/MapMindAI/EasyGaussianSplatting/pull/21): 13 configurations trained on the same scene. The point clouds and logs were local artifacts under `data/panorama/sweep_windows/`.

## Test scene

Source: `data/VID_20260904_155849_009`. The Insta360 capture was reconstructed into 340 panorama frames, each with six cube faces. COLMAP registered 2,040 images and 43,278 sparse 3D points.

![Gaussian splat viewer showing the test scene and COLMAP cameras](https://raw.githubusercontent.com/MapMindAI/EasyGaussianSplatting/master/assets/reconstruction_gs_viewer.png)

*Reconstructed scene in the Gaussian Splat Viewer, with COLMAP camera poses overlaid.*

## Results

Reconstruction quality on held-out views and geometry in the saved point clouds. Best value per column is bold.

### Image quality

| Run | Gaussians | PSNR | SSIM | LPIPS | Train time |
| --- | --- | --- | --- | --- | --- |
| `00_baseline` | 658,320 | 20.84 | 0.7181 | 0.4790 | 12 min |
| `01_no_floater_reg` | 3,826 | 14.27 | 0.5761 | 0.7450 | 7 min |
| `02_grow_grad2d_0003` | 2,185 | 13.24 | 0.5286 | 0.7640 | 8 min |
| `03_grow_grad2d_0002` | 6,811 | 13.83 | 0.5611 | 0.7560 | 8 min |
| `04_refine_longer` | 810,720 | 15.04 | 0.5967 | 0.7160 | 10 min |
| `05_ssim_050` | 8,013 | 14.08 | 0.5758 | 0.7470 | 8 min |
| `06_no_pose_opt` | 769 | 13.10 | 0.5165 | 0.7690 | 7 min |
| `07_sh_degree_2` | 2,613 | 13.29 | 0.5172 | 0.7650 | 8 min |
| `08_mcmc_cap_500k` | 500,000 | 22.35 | 0.7581 | 0.4050 | 12 min |
| `09_mcmc_cap_900k` | 900,000 | 22.30 | 0.7608 | 0.3960 | 16 min |
| `10_mcmc_cap_1500k` | 1,500,000 | 22.33 | 0.7623 | 0.3910 | 20 min |
| `11_mcmc_cap_900k_ssim050` | 900,000 | **22.45** | **0.7657** | **0.3840** | 15 min |
| `12_mcmc_cap_2000k_sh2` | **2,000,000** | 22.12 | 0.7587 | 0.3950 | 20 min |

### Point-cloud geometry

| Run | Median opacity | Faint under 0.1 | Median radius | Radius / spacing |
| --- | --- | --- | --- | --- |
| `00_baseline` | 0.008 | 76% | 0.0061 | 0.71 |
| `01_no_floater_reg` | **1.000** | 45% | 0.0014 | 0.05 |
| `02_grow_grad2d_0003` | **1.000** | **9%** | 0.0005 | 0.04 |
| `03_grow_grad2d_0002` | **1.000** | 16% | 0.0005 | 0.08 |
| `04_refine_longer` | **1.000** | 43% | **0.0068** | 0.58 |
| `05_ssim_050` | **1.000** | 36% | 0.0004 | 0.04 |
| `06_no_pose_opt` | **1.000** | 21% | 0.0001 | 0.00 |
| `07_sh_degree_2` | **1.000** | 10% | 0.0004 | 0.14 |
| `08_mcmc_cap_500k` | 0.064 | 59% | 0.0061 | 0.79 |
| `09_mcmc_cap_900k` | 0.035 | 69% | 0.0052 | **0.81** |
| `10_mcmc_cap_1500k` | 0.015 | 77% | 0.0046 | 0.79 |
| `11_mcmc_cap_900k_ssim050` | 0.068 | 58% | 0.0050 | 0.79 |
| `12_mcmc_cap_2000k_sh2` | 0.004 | 82% | 0.0043 | 0.78 |

- **Median opacity:** Median of sigmoid(opacity); near zero means Gaussians contribute little.
- **Faint under 0.1:** Fraction of Gaussians with opacity below 0.1.
- **Median radius:** Median of mean(exp(scale)) in world units.
- **Radius / spacing:** Median radius divided by estimated median nearest-neighbour distance. Values well below 1 indicate gaps between Gaussians.

## Configuration changes

These are the settings used for the historical sweep. Each row lists changes from its strategy's baseline; all other settings in that group stayed at the baseline values. The current shipped defaults have since changed, so these rows are a record of the experiment rather than ready-to-run parameter files.

**DefaultStrategy baseline (`00_baseline`):** `strategy: STRATEGY_DEFAULT`, `ssim_lambda: 0.2`, `packed: false`, `floater_reg_weight: 0.01`, `grow_grad2d: 0.0006`, `prune_opa: 0.005`, `refine_stop_iter: 20000`, `reset_every: 3000`, `sh_degree: 3`, `pose_opt: true`.

| Run | Changes from `00_baseline` |
| --- | --- |
| `01_no_floater_reg` | `floater_reg_weight: 0`, `prune_opa: 0.002` |
| `02_grow_grad2d_0003` | `floater_reg_weight: 0`, `prune_opa: 0.002`, `grow_grad2d: 0.0003` |
| `03_grow_grad2d_0002` | `floater_reg_weight: 0`, `prune_opa: 0.002`, `grow_grad2d: 0.0002`, `packed: true` |
| `04_refine_longer` | `floater_reg_weight: 0`, `prune_opa: 0.002`, `grow_grad2d: 0.0003`, `packed: true`, `refine_stop_iter: 25000`, `reset_every: 5000` |
| `05_ssim_050` | `floater_reg_weight: 0`, `prune_opa: 0.002`, `grow_grad2d: 0.0003`, `ssim_lambda: 0.5` |
| `06_no_pose_opt` | `floater_reg_weight: 0`, `prune_opa: 0.002`, `grow_grad2d: 0.0003`, `pose_opt: false` |
| `07_sh_degree_2` | `floater_reg_weight: 0`, `prune_opa: 0.002`, `grow_grad2d: 0.0002`, `packed: true`, `sh_degree: 2` |

**MCMC baseline (`11_mcmc_cap_900k_ssim050`):** `strategy: STRATEGY_MCMC`, `cap_max: 900000`, `ssim_lambda: 0.5`, `packed: true`. The other listed settings matched the sweep's shipped defaults.

| Run | Changes from `11_mcmc_cap_900k_ssim050` |
| --- | --- |
| `08_mcmc_cap_500k` | `cap_max: 500000`, `ssim_lambda: 0.2`, `packed: false` |
| `09_mcmc_cap_900k` | `ssim_lambda: 0.2` |
| `10_mcmc_cap_1500k` | `cap_max: 1500000`, `ssim_lambda: 0.2` |
| `12_mcmc_cap_2000k_sh2` | `cap_max: 2000000`, `ssim_lambda: 0.2`, `sh_degree: 2` |

To run a new sweep, create a directory of `.proto.txt` parameter files and pass it to the [local or server sweep command](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/doc/tools.md#comparing-parameter-configurations).
