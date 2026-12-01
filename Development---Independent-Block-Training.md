# Development - Independent Block Training

The current block-training method ([design](https://github.com/MapMindAI/EasyGaussianSplatting/blob/feature/independent-block-training/doc/block_training.md), [PR #71](https://github.com/MapMindAI/EasyGaussianSplatting/pull/71)). Each block trains on its own from the SfM and depth points of its region, with no coarse model. It replaces [block training from a coarse model](Development---Block-Training-from-a-Coarse-Model).

Runs on `wuxi_chongansi_complete` use the same [block partition](Development---Block-Partition) as the coarse-model runs: tree, `--max-images 4000`, 4 blocks of 3,019–3,840 training images, every 64th image held out (126 images).

![Tree partition with at most 4,000 images per block](images/wuxi-chongansi-tree-max-4000-images.png)

## Method

```bash
scripts/gsplat_train_blocks.sh <workspace> [max_images] [block.proto.txt] [output_dir] [test_every]
```

1. **Masks and depth.** Person and sky masks, then VGGT-Omega depths and `depth_points.ply` when the block parameters set `run_depth`.
2. **Partition** (`mapping/block_partition.py`). Each SfM point gets an owning block; each image trains every block covering at least 10% of it.
3. **Blocks.** One process per block (`train_gsplat_with_masks.py --block <manifest>:<block>`):
   * It trains only on the block's `training_images`; held-out images stay held out of every block.
   * It is seeded from the SfM and depth points within 10% of its extent of its own points. Every SfM point is kept; depth points are randomly thinned so the seed stays within 0.8 × `cap_max`.
   * MCMC, so `cap_max` bounds each block's memory.
   * The parser reads the full sparse model, so every block shares one normalized world frame. Each run saves its COLMAP-to-normalized similarity as `scene_transform.npy`.
4. **Merge** (`mapping/block_gaussians.py`). Each block keeps the Gaussians it owns: those whose nearest SfM point in XY is its own. The owned Gaussians are concatenated into `merged/ckpts/ckpt_<step>_rank0.pt` and `merged/ply/point_cloud_merged.ply`. `OverlapStitching` (`mapping/block_stitching.py`) runs on the result; until it is implemented it logs a warning and passes the concatenation through.
5. **Evaluation.** The merged checkpoint is rendered on the test split with a trajectory video. Then `mapping/benchmark/evaluate_sweep.sh` evaluates every block and the merged model on the whole scene's test views, with per-view metrics.

### Differences from the coarse-model method

| | From a coarse model | Independent |
| --- | --- | --- |
| Coarse model | Trained on all images first | None |
| Block seed | Coarse Gaussians in the expanded region (or SfM + depth points, [PR #70](https://github.com/MapMindAI/EasyGaussianSplatting/pull/70)) | SfM + depth points in the expanded region |
| Outside the block | Coarse Gaussians, rendered as frozen context | Nothing |
| Block test scores | Own test views, rendered with context | Own test views, block alone |

Without context, a block's test views show empty background wherever they look past its region. Its own test score therefore cannot be compared with the coarse-model blocks'. The merged score and the whole-scene evaluation can be.

## Runs

Results are under `/mnt/ml-experiment-data/yeliu/gaussian_splatting/wuxi_chongansi_complete/`.

### `block_training_20261130_034331`

This run uses `gsplat_train_block.proto.txt`: 50k steps, full-scale images, SH degree 0, depth supervision, and `cap_max` 10M. MCMC significance pruning runs at steps 15k and 25k, keeping 90% each time, so each block ends at 8.1M Gaussians. Peak memory is the trainer's own.

| Block | Training images | Seed: SfM + depth points | PSNR / SSIM / LPIPS (own test views, block alone) | Peak memory | Training time |
| --- | ---: | --- | --- | ---: | ---: |
| block_00 | 3,840 | 110,601 + 7,889,399 | 22.43 / 0.787 / 0.306 | 4.0 GB | 38 min |
| block_01 | 3,608 | 96,642 + 7,903,358 | 22.36 / 0.798 / 0.299 | 3.9 GB | 41 min |
| block_02 | 3,330 | 71,010 + 7,928,990 | 22.01 / 0.765 / 0.369 | 4.0 GB | 50 min |
| block_03 | 3,019 | 83,610 + 7,916,390 | 23.12 / 0.795 / 0.326 | 4.3 GB | 93 min |

The depth cloud has 83.7M points, so each block's seed keeps under 10% of them.

The merge keeps 25.0M of the 32.4M block Gaussians (77%). The merged model scores 22.55 / 0.842 / 0.205 on the 126 test views: level with master's merged model in PSNR, better in SSIM and LPIPS, and 1.05 dB below master's coarse model. [Block Training Initialization](Benchmark---Block-Training-Initialization) compares it with master and with blocks seeded from their own depths.

## Not done yet

* Seams at block boundaries: the ownership crop leaves them unstitched until `OverlapStitching` lands.
