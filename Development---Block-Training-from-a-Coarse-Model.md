# Development - Block Training from a Coarse Model

The first block-training method, CityGaussian-style: blocks are fine-tuned from a coarse model of the whole scene. It is replaced by [independent block training](Development---Independent-Block-Training), which drops the coarse model.

Runs of `scripts/gsplat_train_blocks.sh` ([design](https://github.com/MapMindAI/EasyGaussianSplatting/blob/block-training-design/doc/block_training.md), [PR #53](https://github.com/MapMindAI/EasyGaussianSplatting/pull/53)) on `wuxi_chongansi_complete`, using the [block partition](Development---Block-Partition) chosen there: tree, `--max-images 4000`, 4 blocks of 3,019–3,840 training images. All runs share the same partition, and held-out images are every 64th (126 images).

Pipeline: partition the sparse model, train a coarse model of the whole scene, fine-tune each block from it (its expanded region trainable, the other coarse Gaussians frozen as context), then concatenate the Gaussians each block owns.

![Tree partition with at most 4,000 images per block](images/wuxi-chongansi-tree-max-4000-images.png)

## Runs

Results are under `/mnt/ml-experiment-data/yeliu/gaussian_splatting/wuxi_chongansi_complete/`. All use MCMC; peak memory is the largest stage's, and time sums the stages' training time.

| Run | Coarse: steps, image scale, Gaussians | Blocks: steps, Gaussians | Merged Gaussians | Merged PSNR / SSIM / LPIPS | Peak memory | Training time |
| --- | --- | --- | ---: | --- | ---: | ---: |
| `block_training` (trial) | 30k, 1/4, 1M | 50k, 6M | 18.0M | — | 9.5 GB | 3.0 h |
| `block_training_20261109_083930` | 30k, 1/4, 6M | 30k, 6M | — | — | 12.5 GB | 2.2 h |
| `block_training_20261110_072845` | 30k, 1/4, 6M | 30k, 6M | 18.1M | 24.04 / 0.844 / 0.228 | 12.6 GB | 2.3 h |
| `block_training_20261111_030442` | 30k, 1, 10M | 30k, 6M | 18.5M | 24.19 / 0.848 / 0.223 | 14.9 GB | 2.9 h |
| **`block_training_20261111_092451`** | 50k, 1, 10M | 50k, 8M | 24.6M | not run | 17.7 GB | 5.4 h |
| `block_training_20261127_104813` (depth seed) | 50k, 1, 8M | 50k, 10M | 32.0M | 22.45 / 0.825 / 0.242 | 6.3 GB | 6.5 h |
| `block_training_20261129_083859` (depth seed) | 50k, 1, 8M | 50k, 15M | 47.7M | 22.39 / 0.819 / 0.265 | 8.1 GB | 5.3 h |
| `gsplat_output` (one model, baseline) | — | — | 16.0M (50k steps) | 24.68 / 0.835 / 0.251 | 19.8 GB | 1.2 h |

Per-block test scores, each on the held-out images in the block's own list (rendered with the context, so they are not comparable with the whole-scene scores above):

| Run | block_00 | block_01 | block_02 | block_03 | Coarse (whole scene) |
| --- | --- | --- | --- | --- | --- |
| trial | 23.79 / 0.809 / 0.260 | 24.33 / 0.830 / 0.231 | 23.85 / 0.795 / 0.298 | 24.50 / 0.819 / 0.269 | 22.96 / 0.772 / 0.263 (1/4) |
| 20261109_083930 | 23.53 / 0.802 / 0.265 | 24.21 / 0.827 / 0.225 | 23.74 / 0.796 / 0.298 | 24.19 / 0.815 / 0.275 | 24.13 / 0.823 / 0.201 (1/4) |
| 20261110_072845 | 23.50 / 0.803 / 0.266 | 24.20 / 0.827 / 0.226 | 23.81 / 0.797 / 0.297 | 24.27 / 0.816 / 0.275 | 24.20 / 0.823 / 0.202 (1/4) |
| 20261111_030442 | 23.84 / 0.816 / 0.253 | 24.65 / 0.845 / 0.210 | 24.26 / 0.821 / 0.267 | 24.67 / 0.836 / 0.257 | 23.70 / 0.811 / 0.298 |
| **20261111_092451** | 24.50 / 0.832 / 0.228 | 25.33 / 0.860 / 0.188 | 24.74 / 0.832 / 0.244 | 25.27 / 0.847 / 0.232 | 24.43 / 0.826 / 0.271 |
| 20261127_104813 | 23.52 / 0.817 / 0.228 | 24.34 / 0.845 / 0.193 | 23.14 / 0.798 / 0.285 | 23.03 / 0.805 / 0.298 | 23.74 / 0.819 / 0.263 |
| 20261129_083859 | 23.49 / 0.822 / 0.221 | 24.40 / 0.850 / 0.188 | 22.57 / 0.787 / 0.320 | 22.29 / 0.787 / 0.337 | 23.60 / 0.818 / 0.264 |

Coarse scores at 1/4 scale are measured on 1/4-scale images and don't compare with full-scale ones.

### Depth-seeded runs

The two late runs use [PR #70](https://github.com/MapMindAI/EasyGaussianSplatting/pull/70): with `run_depth`, each block seeds its trainable Gaussians from the SfM and depth points in its expanded region instead of copying the coarse ones, and keeps the coarse Gaussians outside it as frozen context. Both use SH degree 0, depth supervision, and MCMC significance pruning, so their peak memory (the trainer's own, per stage) is far below the earlier runs'. Their merged models score 1.3 dB below their own coarse model, and PR #70 was dropped in favour of independent training.

## Chosen run: `block_training_20261111_092451`

Coarse model: 10M Gaussians, 50k steps on full-scale images. Blocks: 8M trainable Gaussians each, 50k steps.

| Block | Training images | Kept at merge (owned) | Coarse Gaussians it owns | PSNR / SSIM / LPIPS | Peak memory | Training time |
| --- | ---: | ---: | ---: | --- | ---: | ---: |
| coarse | 8,052 | — | 10,000,000 | 24.43 / 0.826 / 0.271 | 12.3 GB | 51 min |
| block_00 | 3,840 | 5,466,718 (68%) | 3,494,449 | 24.50 / 0.832 / 0.228 | 15.2 GB | 62 min |
| block_01 | 3,608 | 5,880,233 (74%) | 2,761,889 | 25.33 / 0.860 / 0.188 | 16.1 GB | 64 min |
| block_02 | 3,330 | 6,982,752 (87%) | 2,116,036 | 24.74 / 0.832 / 0.244 | 17.7 GB | 72 min |
| block_03 | 3,019 | 6,304,493 (79%) | 1,627,626 | 25.27 / 0.847 / 0.232 | 17.6 GB | 73 min |

The merge keeps 24.6M of the 32M block Gaussians (77%); the rest sit in the margins or drifted outside. The merged checkpoint and the per-block PLYs were written; the merged PLY (about 5.8 GB) and the merged evaluation and trajectory were not.

## Checks (trial run)

The trial run was checked for correct block training and merge ([block check](https://github.com/MapMindAI/EasyGaussianSplatting/pull/53#issuecomment-6734520579), [merge check](https://github.com/MapMindAI/EasyGaussianSplatting/pull/53#issuecomment-6734719760)).

**Each block trained the right Gaussians.** Each block's starting set, recomputed from the coarse checkpoint, matches the training logs (452,701 / 434,126 / 235,273 / 268,282). Every block finished at its 6M trainable cap, so the frozen context neither counted against it nor was optimized, and all four blocks shared one world transform.

| Block | Owned | Margin only | Outside |
| --- | ---: | ---: | ---: |
| block_00 | 68.2% | 29.9% | 1.96% |
| block_01 | 72.5% | 26.1% | 1.46% |
| block_02 | 85.1% | 10.6% | 4.25% |
| block_03 | 74.3% | 20.9% | 4.84% |

![Top: each block's trained Gaussians. Bottom: the coarse Gaussians it started from. Red: the area it owns.](images/wuxi-chongansi-block-training-check.png)

**The merge is correct.** 18,003,809 Gaussians, exactly the sum of the blocks' owned ones, each owned by its source block, with no NaN values. The PLY matches the checkpoint to 0.4 mm. Density at each block boundary matches the coarse model's (merged / coarse ratio at the line against 3–15 m away: 17.4 / 17.3, 14.2 / 13.7, 23.1 / 23.8), so there are no gaps or doubled Gaussians.

![Top view: merged, coarse, and merged coloured by source block](images/wuxi-chongansi-merged-check.png)

![Density across each block boundary, merged against coarse](images/wuxi-chongansi-merged-seams.png)

## Findings

* **Block training works as designed:** only the expanded region trains, and the merge keeps exactly what each block owns with seamless density at the boundaries.
* **More budget per block helps each block:** 8M at 50k steps beats 6M at 30k by 0.5–0.7 dB on every block's own test images.
* **The merged model is not yet better than one model.** `20261111_030442` (18.5M) scores 24.19 / 0.848 / 0.223 against 24.68 / 0.835 / 0.251 for the 16M single model: better SSIM and LPIPS, 0.5 dB lower PSNR. The chosen run's merged model is not evaluated yet.
* **It costs time, not memory.** Peak memory stays below the single model's (17.7 against 19.8 GB with 24.6M against 16M Gaussians), but each image trains 1.71 blocks on average, so training takes 1.8–4.5 times longer.
* **13–32% of each block's budget doesn't survive the merge:** mostly the margin, plus 1.5–4.8% that drift outside the block (trial run).
* **Far outliers.** Outer blocks are unbounded, so sky and far-background Gaussians reach hundreds of kilometres out (up to 396 km in block_02 of the chosen run). They inflate the scene's bounds in viewers.

## Not done yet

* Merged PSNR, SSIM, LPIPS and trajectory video for the chosen run.
* Appearance at the block boundaries: renders of test views that cross one.
