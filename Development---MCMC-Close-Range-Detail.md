# Development - Close-Range Detail in MCMC: Three Approaches Compared

At a fixed Gaussian budget, MCMC leaves close-range surfaces such as paving, roof seams and lattices blurry. Three experiments tried to move that budget toward close-range detail. Each was compared view by view with plain MCMC on the Wuxi Chongansi capture.

| PR | Approach | What it changes |
| --- | --- | --- |
| [#93](https://github.com/MapMindAI/EasyGaussianSplatting/pull/93) | Error-aware MCMC | Draws relocation and addition parents partly by each Gaussian's rendering error, accumulated from every training step. |
| [#94](https://github.com/MapMindAI/EasyGaussianSplatting/pull/94) | Closest-observation scale | Draws relocation parents by opacity × (1 + strength × close score), where the close score comes from the nearest camera's `sqrt(fx·fy)/z`. With refresh, scores are recomputed every epoch from the views each Gaussian contributed to. |
| [#95](https://github.com/MapMindAI/EasyGaussianSplatting/pull/95) | Detail-aware splitting | Sends half of each refinement's dead rows to splits along the long axis of the top-scoring Gaussians. The score is gradient × radius × closeness, with the radius capped at `R_max`. |

The first two change which parents MCMC draws. The third changes what happens to them: a parent is split in two instead of copied.

## Setup

- **Scene:** `wuxi_chongansi_complete`, drone and panorama cube faces.
- **Training:**
  - MCMC with `cap_max` 10M, SH degree 0, 80,000 iterations.
  - The grid sweep's best learning rates: means 1e-4, scales 5e-3, opacities 2e-3.
- **Baseline:** plain MCMC with the same settings, trained once per seed; all three sweeps link the same baseline runs.
- **Best run of each PR:**
  - **#93** `E4_both_mix_0.5`: error mix 0.5 for relocation and addition. It was the only error-aware setting run at 10M.
  - **#94** `D6_strength_4.0_refresh`: strength 4 with refresh. It ties `D5_strength_4.0` and loses less far away.
  - **#95** `S6_max_radius_8`: split fraction 0.5 with the radius capped at 8 px.
- **Views:**
  - **Held-out:** 108 views every 64th image, never trained on.
  - **Every 8th:** 874 views, mostly trained on.
- **Distance:** terciles of each view's median SfM depth. On the held-out views, close is up to 38, medium 38–75 and far beyond 75, in SfM units.
- **Seed noise:** the held-out PSNR of the baseline varies by 0.032 dB (standard deviation) across seeds 42, 43 and 44.

## Results

Seed 42, change from the baseline (PSNR 23.51, SSIM 0.820, LPIPS 0.2455 held-out):

| Run | Held-out PSNR | SSIM | LPIPS | Views better | Every-8th PSNR | Every-8th LPIPS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| #93 E4, error-aware | +0.07 | +0.0004 | −0.0001 | 62/108 | +0.05 | −0.0000 |
| #94 D6, observation scale | +0.04 | +0.0010 | −0.0034 | 63/108 | +0.05 | −0.0043 |
| **#95 S6, detail split** | +0.01 | **+0.0086** | **−0.0234** | 54/108 | +0.06 | **−0.0270** |

By distance, held-out views:

| Run | PSNR close | medium | far | LPIPS close | medium | far |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| #93 E4 | +0.04 | +0.12 | +0.05 | +0.0015 | −0.0009 | −0.0009 |
| #94 D6 | +0.10 | +0.06 | −0.06 | −0.0120 | −0.0019 | +0.0037 |
| **#95 S6** | **+0.22** | −0.06 | −0.14 | **−0.0485** | **−0.0136** | **−0.0081** |

Averaged over seeds 42, 43 and 44, held-out:

| Run | PSNR | LPIPS | PSNR per seed |
| --- | ---: | ---: | --- |
| #93 E4 | +0.022 | −0.0002 | +0.07, −0.02, +0.01 |
| #94 D6 | −0.002 | −0.0033 | +0.04, −0.05, +0.01 |
| #95 S2, uncapped | −0.296 | −0.0143 | −0.26, −0.31, −0.31 |

S6 has been trained on seed 42 only. Its uncapped predecessor, S2, lost far-view PSNR on all three seeds within 0.05 dB of each other. That makes a single seed of this method more reliable than one of #93's, but S6 still needs seeds 43 and 44.

## Findings

- **Only detail splitting changes perceived quality.**
  - S6's LPIPS gain is about 7× #94's; #93's is zero.
  - It also improves LPIPS at every distance, far views included.
  - #93's error scores were too uniform to steer the draw: relocation lift was 1.03 at 30M (#93's V2 notes).
  - #94's prior raises parents' close score 1.2–1.3×, but a copied parent adds no new detail.
- **S6's far PSNR loss is sky tint, not lost structure.**
  - Far LPIPS improves while far PSNR drops by 0.14 dB.
  - Its largest losses on far and medium views are flat blue sky crops, rendered slightly darker or lighter than the photo; see the losses below.
  - #94's largest far loss is the same kind of crop.
- **The radius cap is what made splitting work.**
  - Uncapped, the score chose parents averaging 114 px in radius, large splats much of them in sky and haze. Splitting those cost 0.3 dB.
  - Capped at 8 px, the parents average 42 px, and the far loss shrinks from −0.45 to −0.14 dB.
- **#93 and #94 are within noise on PSNR.**
  - Their seed means are +0.02 and −0.00 dB, against 0.03 dB of baseline seed noise.
  - Their gains on the sheets below are tone and shadow differences, not added texture.
- **Cost:** none of the three changes `cap_max`.
  - #93 adds a third to training time (2.64 h against 1.98 h) for the per-step error attribution.
  - #94's prior takes about 54 s to compute.
  - #95 spends 0.025 s per refinement on splits.
  - Wall times across the sweeps are not comparable: the later #94 runs and all #95 runs appear to have trained on a faster machine (about 1 h against 2 h, render 11 ms against 26 ms per view).

## Side by side

Each sheet shows, left to right: the ground truth, the baseline, S6 (#95), E4 (#93) and D6 (#94), with each render's PSNR. Below, it zooms on the red window, where the run the view was chosen for changed its error most.

The views were chosen fairly. For each run and distance tercile there are three: the view it improves most over the baseline, the one it worsens most, and one with its median change. That makes 27 views in all, every one rendered for all three runs.

The full set is in `wuxi_chongansi_complete/experiment_comparison/`, made by `mapping/benchmark/detail_split_comparison.sh` (#95).

### Gains

![Close view down/000706, chosen as D6's largest close gain](images/mcmc-detail-close-gain-observation-scale.jpg)

*Close, D6's largest gain (+0.86 dB). The paving is equally blurred in every run; D6 wins on the tone of the stone.*

![Close view down/001282, chosen as S6's largest close gain](images/mcmc-detail-close-gain-detail-split.jpg)

*Close, S6's largest gain (+1.03 dB). Only S6 resolves the paving squares and the grooves of the drain channel.*

![Close view down/000258, chosen as E4's largest close gain](images/mcmc-detail-close-gain-error-aware.jpg)

*Close, E4's largest gain (+0.69 dB). E4 and D6 win on the depth of the building's shadow. S6 keeps the baseline's lighter shadow.*

![Medium view left/000134, chosen as S6's largest medium gain](images/mcmc-detail-medium-gain-detail-split.jpg)

*Medium, S6's largest gain (+1.10 dB). The road markings and the white planter edge are sharper.*

![Far view front/000836, chosen as S6's largest far gain](images/mcmc-detail-far-gain-detail-split.jpg)

*Far, S6's largest gain (+0.69 dB). S6 recovers the window grid of the distant tower block, which the other runs cover with streaks.*

### Losses

![Close view down/000450, chosen as S6's largest close loss](images/mcmc-detail-close-loss-detail-split.jpg)

*Close, S6's largest loss (−0.99 dB). The dry tree and the grass are rendered less faithfully than in the other runs; the cause is unclear.*

![Far view right/000456, chosen as S6's largest far loss](images/mcmc-detail-far-loss-detail-split.jpg)

*Far, S6's largest loss (−1.27 dB). The difference is clear sky: S6's is paler.*

![Far view up/000714, chosen as D6's largest far loss](images/mcmc-detail-far-loss-observation-scale.jpg)

*Far, D6's largest loss (−1.20 dB). This too is sky tint, with S6 also darker. All the runs vary the colour of featureless sky.*

## Next

- Train S6 at seeds 43 and 44.
- Try `R_max` between 8 and 32, and below 8.
- Measure the sky tint separately, for example with a sky mask or colour-corrected PSNR, to confirm that the far loss is tint rather than structure.
- Combine S6 with #94's close prior for the relocated rows, since one splits and the other draws.
