# Benchmark - Wixi Chongansi Drone Scene

Summary of the [drone-scene training report (PR #47)](https://github.com/MapMindAI/EasyGaussianSplatting/pull/47) and the [gsplat overflow investigation (PR #45)](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45). Run numbers below refer to PR #47. The earlier sweep discussed in PR #45 used a different scene, `data/panorama`.

## Test scene

The local workspace is `data/wixi_chongansi`. Six DJI panorama videos with matching SRT files produced 1,100 panorama positions and 6,600 cube-face images (1,100 per direction, 1920 × 1920 pixels). Its COLMAP model contains 6 cameras, 6,600 registered images, and 235,566 sparse points.

![Front cube face from panorama position 000550](images/wixi-chongansi-front-000550.jpg)

*Source image: `data/wixi_chongansi/images/front/000550.jpg`.*

## Training results

Higher PSNR and SSIM are better; lower LPIPS is better. These are the values reported in PR #47, with no uncertainty estimates or per-view breakdown.

| Run | Change or configuration | PSNR ↑ | SSIM ↑ | LPIPS ↓ | Observation |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | 3M Gaussians, MCMC | 22.426 | 0.7791 | 0.342 | Distant buildings looked good; nearby and downward views lacked detail. |
| 10 | 8M, 50k iterations, refinement to 40k, reduced learning rates | 23.959 | 0.8218 | 0.245 | Similar visually to run 9. |
| 11 | Run 10 with `min_opacity: 0.01` | 24.155 | 0.8209 | 0.248 | Higher PSNR, but lower SSIM and worse LPIPS than run 10. |
| 12 | Run 10 with `pose_opt: false` | 24.253 | 0.8337 | 0.241 | Slightly better visual detail. |
| 13 | Run 12 with `floater_reg_weight: 0.005` | 24.258 | 0.8364 | 0.236 | Improved all three metrics over run 12. |
| **14** | Run 13 with a 10M Gaussian cap | **24.293** | **0.8394** | **0.230** | Best reported metrics. |
| 15 | Run 14 with `floater_reg_weight: 0.003`, `means_lr: 0.00002`, `opacities_lr: 0.01` | 24.186 | 0.8313 | 0.232 | Some details looked finer, but aggregate metrics fell. |
| 15 variant | Run 14 with `means_lr: 0.00002`, `opacities_lr: 0.01` | 24.163 | 0.8309 | 0.233 | Also below run 14 on all three metrics. |

Other qualitative observations from [PR #47](https://github.com/MapMindAI/EasyGaussianSplatting/pull/47):

- A 5M MCMC run with roughly halved learning rates and pose optimization improved nearby detail over run 0; the reported result was reproduced in a second run. An otherwise similar 5M run without the lower rates produced a poor cloud with substantial relocation.
- The 8M reduced-rate run improved nearby detail further. Raising `floater_reg_weight` to 0.05 lost detail; 0.001 produced many holes; 0.005 was effective in run 13.
- `DefaultStrategy` performed poorly on this scene, especially on distant buildings. The MCMC results are therefore the useful comparison group here.

The saved PLY measurements in [PR #47's opacity analysis](https://github.com/MapMindAI/EasyGaussianSplatting/pull/47#issuecomment-6513580030) show that 6.6% of run 10's 8M Gaussians had effective opacity below 0.005, versus 3.5% in run 11. Run 11 changed MCMC `min_opacity`, which **relocates** low-opacity Gaussians; `prune_opa` is a `DefaultStrategy` setting and does not control MCMC relocation. The opacity distribution alone does not establish better render quality.

## Large-cap MCMC issue

In [PR #45](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45), a separate 6M MCMC run on `data/panorama` crashed at step 16,800 because 32-bit tile-intersection offsets overflowed. The gsplat submodule update brought in 64-bit offsets; the follow-up run stopped crashing but exported an incorrect point cloud. The [follow-up analysis](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45#issuecomment-6487136549) identified two possible remaining relocation problems: non-finite values from fast-math on one GPU architecture (not confirmed on the A100 used here), and under-splitting when a source needs more than the 51-copy relocation table supports. Neither was conclusively diagnosed from that run's log.

The [learning-rate analysis](https://github.com/MapMindAI/EasyGaussianSplatting/pull/45#issuecomment-6494246163) explains why lower rates can reduce relocation churn: `opacities_lr` affects how quickly unneeded Gaussians fall below the relocation threshold, while `means_lr` affects positional noise and how quickly copies separate. PR #45 recommended a 0.9–2M cap for its **earlier** scene; PR #47's Wixi scene reached its best reported image metrics at 10M with lower learning rates. The cap recommendation should therefore stay scene-specific.

## Reproducing the selected configuration

The repository's [drone training configuration](https://github.com/MapMindAI/EasyGaussianSplatting/blob/drone_config/gsplat_server/config/gsplat_train_drone.proto.txt) records the selected run-14 direction: MCMC, `cap_max: 10000000`, 50,000 iterations, `refine_stop_iter: 40000`, `floater_reg_weight: 0.005`, `min_opacity: 0.005`, and `pose_opt: false`. Use that file as the full configuration; the table lists only changes called out in the report.
