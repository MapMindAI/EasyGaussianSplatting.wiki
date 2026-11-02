# Benchmark - Wixi Chongansi Drone Scene

Summary of the [drone-scene training report (PR #47)](https://github.com/MapMindAI/EasyGaussianSplatting/pull/47) and the [gsplat overflow investigation (PR #45)](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45). Run numbers below refer to PR #47. The earlier sweep discussed in PR #45 used a different scene, `data/panorama`.

## Test scene

The local workspace is `data/wixi_chongansi`. Six DJI panorama videos with matching SRT files produced 1,100 panorama positions and 6,600 cube-face images (1,100 per direction, 1920 × 1920 pixels). Its COLMAP model contains 6 cameras, 6,600 registered images, and 235,566 sparse points.

<img width="1268" height="505" alt="Screenshot Capture - 2026-10-27 - 18-38-47" src="https://github.com/user-attachments/assets/803970f0-8aaa-4ffc-8c2e-49981311184b" />

## All reported Wixi training tests

The table transcribes every test row in [PR #47](https://github.com/MapMindAI/EasyGaussianSplatting/pull/47). A dash means the report gave no metric. The PR labels both final variants “15”; they are distinguished as 15a and 15b here. Higher PSNR and SSIM are better; lower LPIPS is better.

| Run | Configuration or change | PSNR ↑ | SSIM ↑ | LPIPS ↓ | Reported result |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | 3M Gaussians, MCMC | 22.426 | 0.7791 | 0.342 | Good distant buildings; nearby and downward views lacked detail. |
| 1 | 6M or 8M Gaussians, various iteration counts | — | — | — | Unusable cloud; investigated in [PR #45](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45). |
| 2 | `DefaultStrategy`, older GS configuration | — | — | — | Distant buildings unrecognizable and nearby detail poor; about 3M points. |
| 3 | 4M, MCMC, 80k iterations | — | — | — | More nearby detail than run 0. |
| 4 | Run 3 with `floater_reg_weight: 0.001` | — | — | — | Many holes in the map. |
| 5 | Run 3 with `floater_reg_weight: 0.005` | — | — | — | Similar to run 3. |
| 6 | 5M, 40k iterations, refinement to 30k, roughly halved learning rates, `pose_opt: true` | — | — | — | Much more nearby detail than run 0; repeated with similar results. |
| 7 | 5M, 40k/30k iterations, without the lower rates | — | — | — | Unusable cloud; many relocations suspected. |
| 8 | Run 6 with `floater_reg_weight: 0.05` | — | — | — | Less detail than run 6. |
| 9 | 8M, 40k/30k iterations, lower learning rates | — | — | — | Much more nearby detail than run 6. |
| 10 | 8M, 50k/40k iterations, lower learning rates | 23.959 | 0.8218 | 0.245 | Visually similar to run 9. |
| 11 | Run 10 with `min_opacity: 0.01` | 24.155 | 0.8209 | 0.248 | Small visual change; PR favored runs 9 and 10. |
| 12 | Run 10 with `pose_opt: false` | 24.253 | 0.8337 | 0.241 | Slightly better visual detail. |
| 13 | Run 12 with `floater_reg_weight: 0.005` | 24.258 | 0.8364 | 0.236 | Improved all three metrics over run 12. |
| **14** | Run 13 with a 10M Gaussian cap | **24.293** | **0.8394** | **0.230** | Best reported metrics. |
| 15a | Run 14 with `floater_reg_weight: 0.003`, `means_lr: 0.00002`, `opacities_lr: 0.01` | 24.186 | 0.8313 | 0.232 | Some details looked finer; other details and aggregate metrics worsened. |
| 15b | Run 14 with `means_lr: 0.00002`, `opacities_lr: 0.01` | 24.163 | 0.8309 | 0.233 | Below run 14 on all three metrics. |

### Metric comparison

![PSNR, SSIM, and LPIPS for Wixi runs with reported metrics](images/wixi-chongansi-pr47-metrics.png)

*Each dot is a reported run; points are not connected because runs 1–9 have no published metrics. Run 14 leads on all three metrics. Run 11's higher PSNR than run 10 comes with slightly worse SSIM and LPIPS. The 15a and 15b variants do not improve the aggregate metrics over run 14.*

The saved PLY measurements in [PR #47's opacity analysis](https://github.com/MapMindAI/EasyGaussianSplatting/pull/47#issuecomment-6513580030) show that 6.6% of run 10's 8M Gaussians had effective opacity below 0.005, versus 3.5% in run 11. Run 11 changed MCMC `min_opacity`, which **relocates** low-opacity Gaussians; `prune_opa` is a `DefaultStrategy` setting and does not control MCMC relocation. The opacity distribution alone does not establish better render quality.

## Large-cap MCMC issue

In [PR #45](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45), a separate 6M MCMC run on `data/panorama` crashed at step 16,800 because 32-bit tile-intersection offsets overflowed. The gsplat submodule update brought in 64-bit offsets; the follow-up run stopped crashing but exported an incorrect point cloud. The [follow-up analysis](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45#issuecomment-6487136549) identified two possible remaining relocation problems: non-finite values from fast-math on one GPU architecture (not confirmed on the A100 used here), and under-splitting when a source needs more than the 51-copy relocation table supports. Neither was conclusively diagnosed from that run's log.

PR #45 also reports 233 passing tests in the CI container and a successful Docker rebuild. Its 6M rerun was completed after those checks, as recorded in the follow-up comment. The older [parameter sweep](Benchmark---Parameter-Sweep) covers the separate `data/panorama` scene and its 13 configurations.

The [learning-rate analysis](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45#issuecomment-6494246163) explains why lower rates can reduce relocation churn: `opacities_lr` affects how quickly unneeded Gaussians fall below the relocation threshold, while `means_lr` affects positional noise and how quickly copies separate. PR #45 recommended a 0.9–2M cap for its **earlier** scene; PR #47's Wixi scene reached its best reported image metrics at 10M with lower learning rates. The cap recommendation should therefore stay scene-specific.

## Reproducing the selected configuration

The repository's [drone training configuration](https://github.com/MapMindAI/EasyGaussianSplatting/blob/drone_config/gsplat_server/config/gsplat_train_drone.proto.txt) records the selected run-14 direction: MCMC, `cap_max: 10000000`, 50,000 iterations, `refine_stop_iter: 40000`, `floater_reg_weight: 0.005`, `min_opacity: 0.005`, and `pose_opt: false`. Use that file as the full configuration; the table lists only changes called out in the report.

## Further tests

1. Repeat run 14 with at least two more random seeds and report per-view metrics. The present single aggregate result cannot show whether its small lead over run 13 is stable or concentrated in a few views.
2. Test `floater_reg_weight: 0.003` alone on run 14, then lower `means_lr` and `opacities_lr` one at a time. Runs 15a and 15b change multiple values together, so they do not isolate which change helped specific details or hurt the aggregate metrics.
3. Compare run 14 against 8M and 12M caps with the same remaining settings, recording training time, peak memory, relocation counts, and final point-cloud validity. This would show whether 10M is a useful quality/cost point and whether higher caps trigger relocation churn.
4. On the problematic 6M run from PR #45, inspect relocation counts and test `compute_relocation` for non-finite outputs on the server GPU. Compare a rendered checkpoint with the exported PLY to separate training failure from export failure.
