# Benchmark - Block Training Initialization

Four block-training runs on `wuxi_chongansi_complete` with the same [tree partition](Development---Block-Partition) (4 blocks), compared on the scene's held-out views. The first three share each block's training images (3,019–3,840) and differ in how each block is seeded and in what surrounds it during training. The fourth, `010726`, repeats `075805` with expanded training images (3,488–5,327) and depth weight 0.003.

![Tree partition of wuxi_chongansi_complete: SfM points by owning block, and cameras by the region they stand in](images/block-initialization-partition.png)

*Left: the scene's SfM points coloured by owning block, with every camera position in black. Right: the camera area, each camera coloured by the region it stands in. About half of each block's training images come from cameras in other regions.*

**Result:** expanding the training images (`010726`) gives the best merged model: +0.51 ± 0.05 dB over `075805` and +0.45 ± 0.08 dB over master on the 1,007 every-8th views, with 13.8M Gaussians. It still scores 0.77 ± 0.09 dB below master's 8M-Gaussian coarse model. Without expansion, no merged model beats master in PSNR (+0.17 ± 0.19 dB and −0.12 ± 0.27 dB), though both have clearly better SSIM and LPIPS. Seeding each block from its own depths (`075805`) gives the best blocks, up to +2.3 dB on their own views, but the merge loses 1.1–3.0 dB of it. The merge, not the block training, now limits quality.

## Runs

Results are under `/mnt/ml-experiment-data/yeliu/gaussian_splatting/wuxi_chongansi_complete/`.

| | `block_training_20261129_083859` (master) | `block_training_20261130_034331` | `block_training_20261130_075805` | `block_training_20261201_010726` |
| --- | --- | --- | --- | --- |
| Coarse model | 8M Gaussians, 50k steps on all images | None | None | None |
| Block seed | SfM and scene depth points in the expanded region | The same points, without a coarse model ([independent training](Development---Independent-Block-Training)) | SfM points and depths of the block's own images | As `075805` |
| Block seed, block_00 | 110,601 SfM + 8,756,069 depth | 110,601 SfM + 7,889,399 depth | 138,419 SfM + 7,861,581 of 54.9M depth | As `075805`, from its larger image set |
| Outside the block | Coarse Gaussians as frozen context (3.9–6.3M) | Nothing | Nothing | Nothing |
| Frame | Scene's | Scene's | Each block's own workspace and frame | As `075805` |
| Training images | Partition's `training_images` | The same | The same; no extra image expansion | Expanded: 5,327 / 4,504 / 3,511 / 3,488 (duplication 2.09, against 1.71) |
| Block Gaussians | 15M (`cap_max`, no pruning) | 8.1M (`cap_max` 10M, pruned to 90% at 15k and 25k) | 8.1M (as `034331`) | 8.1M (as `034331`) |
| Depth loss weight | 0.003 | 0.003 | 0.01 (`depth_lambda_begin` unset) | 0.003 |
| Kept at merge | 47.7M of 60M (79%) | 25.0M of 32.4M (77%) | 15.3M of 32.4M (47%) | 13.8M of 32.4M (42%) |
| Training time, blocks | 15,413 s, plus 3,680 s coarse | 13,332 s | 18,015 s | 16,211 s |

All runs use 50k steps, full-scale 1920 × 1920 images, SH degree 0, MCMC, a white background and no masks. Every 64th image (126 views) is held out of every block. Blocks trained one after another on a shared server, so the times are rough.

The weight difference matters little: on this scene 0.01 and 0.003 are within 0.06 dB ([depth weight sweep](Benchmark---Depth-Weight-Sweep)), so `010726`'s change from `075805` is attributed to the image expansion.

## Merged models

"Change" is the mean per-view PSNR difference from master's merged model, with its standard error; "better views" counts the views where the run beats it. Bold marks the best merged model in each column; the coarse model is a reference.

| Model | Gaussians | PSNR, held out ↑ | Change (dB) | Better views | SSIM ↑ | LPIPS ↓ | PSNR, every 8th ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Coarse (master) | 8.0M | 23.601 | +1.215 ± 0.183 | 88 / 126 | 0.8181 | 0.2638 | 23.791 |
| Merged, master | 47.7M | 22.385 | — | — | 0.8190 | 0.2653 | 22.571 |
| Merged, `034331` | 25.0M | 22.551 | +0.166 ± 0.194 | 56 / 126 | **0.8424** | **0.2054** | 22.662 |
| Merged, `075805` | 15.3M | 22.262 | −0.123 ± 0.265 | 62 / 126 | 0.8318 | 0.2277 | 22.509 |
| Merged, `010726` | 13.8M | **22.770** | **+0.385 ± 0.244** | **74 / 126** | 0.8310 | 0.2309 | **23.019** |

The every-8th column covers 1,007 views, 881 of them trained on. It ranks the models in the same order. On it, `010726` is +0.45 ± 0.08 dB over master (586 / 1,007 views better), +0.51 ± 0.05 dB over `075805` (653 / 1,007) and −0.77 ± 0.09 dB below the coarse model.

![PSNR change from merged master, SSIM and LPIPS of each model](images/block-initialization-merged.png)

The averages hide opposite changes by region. Grouping the held-out views by the block whose main images they are:

| Region | Views | Master merged − coarse (dB) | `034331` − master (dB) | `075805` − master (dB) | `010726` − master (dB) | `010726` − `075805` (dB) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| block_00 | 37 | −0.29 ± 0.27 | −0.50 ± 0.30 | −0.55 ± 0.27 | −0.10 ± 0.25 | +0.45 ± 0.17 |
| block_01 | 32 | −0.47 ± 0.39 | −0.31 ± 0.27 | −0.62 ± 0.21 | −0.14 ± 0.27 | +0.48 ± 0.22 |
| block_02 | 28 | −2.49 ± 0.34 | +0.83 ± 0.47 | +1.27 ± 0.46 | +1.78 ± 0.39 | +0.51 ± 0.25 |
| block_03 | 29 | −1.98 ± 0.31 | +0.91 ± 0.48 | −0.38 ± 0.95 | +0.24 ± 0.86 | +0.61 ± 0.53 |

Master's merged model loses most to the coarse model in blocks 2 and 3, and that is where the new runs gain; `034331` and `075805` lose about 0.5 dB in blocks 0 and 1, where master's blocks had the most coarse context. Image expansion lifts `075805` by about 0.5 dB in every region, which brings blocks 0 and 1 level with master.

![Held-out PSNR change from merged master by block region](images/block-initialization-by-region.png)

## Blocks

Each block's score on its own test views. Master's blocks render with the frozen coarse context; the new runs' blocks render alone.

| Block | Master, held out | `034331`, held out | Change from master (dB) | `075805`, own split | Master, every 8th | `075805`, every 8th | Change from master (dB) |
| --- | --- | --- | ---: | --- | ---: | ---: | ---: |
| block_00 | 23.49 / 0.822 / 0.221 | 22.43 / 0.787 / 0.306 | −1.07 ± 0.22 | 23.64 / 0.820 / 0.225 | 23.87 | 23.91 | +0.04 ± 0.05 |
| block_01 | 24.40 / 0.850 / 0.188 | 22.36 / 0.798 / 0.299 | −2.04 ± 0.35 | 23.85 / 0.833 / 0.209 | 24.47 | 24.48 | +0.01 ± 0.04 |
| block_02 | 22.57 / 0.787 / 0.320 | 22.01 / 0.765 / 0.369 | −0.56 ± 0.43 | 24.90 / 0.833 / 0.250 | 23.08 | 25.09 | **+2.01 ± 0.05** |
| block_03 | 22.29 / 0.787 / 0.337 | 23.12 / 0.795 / 0.326 | +0.82 ± 0.35 | 24.07 / 0.840 / 0.223 | 22.34 | 24.67 | **+2.33 ± 0.07** |

Scores are PSNR / SSIM / LPIPS. Master and `034331` hold out the same 50–61 scene views per block. `075805`'s block workspaces exclude those views and hold out every 64th of the remaining images (47–60 views, which master trained on). The every-8th columns compare master and `075805` on the same 372–473 views of each block's images, almost all trained in both.

`034331`'s block every-8th evaluation was run on `075805`'s block workspaces, whose normalized frame differs (scene scale 2.56 instead of 2.19 for block_00), and scored about 12 dB. It is left out.

### Cameras inside and outside the block region

Each camera is placed in the region of the block owning the SfM point nearest it in XY, the rule the merge uses for Gaussians. A block's training images include cameras outside its region, which look into it from its neighbours: 45–52% of them.

| Block | Cameras | Held-out views | Master | `034331` | Change (dB) | Every-8th views | Master | `075805` | Change (dB) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| block_00 | inside | 32 | 23.96 | 23.48 | −0.47 ± 0.22 | 251 | 24.50 | 24.45 | −0.05 ± 0.07 |
| block_00 | outside | 29 | 22.97 | 21.26 | **−1.72 ± 0.35** | 222 | 23.15 | 23.30 | +0.15 ± 0.07 |
| block_01 | inside | 24 | 25.11 | 24.50 | −0.61 ± 0.26 | 221 | 25.32 | 25.06 | −0.27 ± 0.06 |
| block_01 | outside | 32 | 23.87 | 20.76 | **−3.11 ± 0.51** | 223 | 23.61 | 23.90 | +0.28 ± 0.06 |
| block_02 | inside | 24 | 23.35 | 24.91 | +1.56 ± 0.41 | 206 | 23.53 | 25.60 | **+2.07 ± 0.07** |
| block_02 | outside | 27 | 21.87 | 19.43 | **−2.45 ± 0.51** | 204 | 22.63 | 24.58 | **+1.95 ± 0.08** |
| block_03 | inside | 29 | 21.93 | 23.86 | +1.93 ± 0.41 | 181 | 21.94 | 24.76 | **+2.82 ± 0.09** |
| block_03 | outside | 21 | 22.80 | 22.08 | −0.72 ± 0.42 | 191 | 22.72 | 24.59 | **+1.87 ± 0.09** |

PSNR in dB. `034331`'s every-8th evaluation is invalid and `075805`'s held-out views differ from master's, hence the two view sets.

![Block PSNR change from master for cameras inside and outside the block region](images/block-initialization-inside-outside.png)

* **`034331` fails from outside.** Inside its region it is within 0.6 dB of master in blocks 0–1 and 1.6–1.9 dB better in blocks 2–3; from outside it is 0.7–3.1 dB worse. Its seed is cropped to the region, so whatever an outside camera sees beyond the block is missing.
* **`075805` does not.** Seeded from the depths of all its images, it is level with master from both sides in blocks 0–1 and about 2 dB better from both sides in blocks 2–3.
* **Master's blocks 2 and 3 are weak inside their own regions,** 21.9–23.5 dB, below their outside views in block 3. The cause is not known yet; this is also where master's merged model loses most to its coarse model.

### What the merge loses

On the scene's every-8th views that are also in a block's every-8th set (28–69 per block), the merged model scores below that block alone:

| Block | Master: block → merged (dB) | `075805`: block → merged (dB) | `010726`: block → merged (dB) |
| --- | ---: | ---: | ---: |
| block_00 | 23.53 → 22.80 (−0.73 ± 0.22) | 24.09 → 22.77 (−1.32 ± 0.21) | 23.72 → 22.40 (−1.31 ± 0.30) |
| block_01 | 24.84 → 22.22 (−2.62 ± 0.44) | 25.09 → 22.83 (−2.26 ± 0.47) | 23.83 → 22.73 (−1.10 ± 0.29) |
| block_02 | 22.73 → 22.14 (−0.59 ± 0.25) | 25.03 → 23.93 (−1.09 ± 0.14) | 25.22 → 23.62 (−1.60 ± 0.25) |
| block_03 | 23.35 → 22.54 (−0.81 ± 0.27) | 25.58 → 22.59 (−2.99 ± 0.57) | 24.59 → 22.53 (−2.07 ± 0.41) |

Each run's view set differs, since each block workspace picks its own every-8th images.

![Each block alone against the merged model on the same views](images/block-initialization-merge-loss.png)

## Image expansion

`010726` assigns each block every image whose view its expanded points cover enough of ([partition](Development---Block-Partition)), the assignment `075805` turned off. Its blocks train on 2–39% more images with the same 8.1M Gaussians.

| Block | Training images, `075805` → `010726` | `010726`, own split | Every-8th views in both | `075805` → `010726`, every 8th (dB) |
| --- | --- | --- | ---: | ---: |
| block_00 | 3,840 → 5,327 | 23.21 / 0.819 / 0.238 | 81 | 25.42 → 24.82 (−0.60 ± 0.10) |
| block_01 | 3,608 → 4,504 | 23.97 / 0.836 / 0.209 | 121 | 23.44 → 23.24 (−0.20 ± 0.07) |
| block_02 | 3,330 → 3,511 | 24.57 / 0.831 / 0.234 | 48 | 23.40 → 23.29 (−0.11 ± 0.12) |
| block_03 | 3,019 → 3,488 | 24.00 / 0.838 / 0.226 | 87 | 25.73 → 25.53 (−0.20 ± 0.10) |

Own-split scores are PSNR / SSIM / LPIPS on each block's every-64th image (54–82 views), a different set from `075805`'s. The every-8th columns use the views both runs' block workspaces evaluate (48–121; the expanded workspaces re-index the images). [What the merge loses](#what-the-merge-loses) has its block → merged scores.

* **Each block alone gets slightly worse,** by 0.1–0.6 dB on the same views, most in block_00, which gained the most images (+39%). The same Gaussians spread over more of the scene.
* **The merged model gets better anyway,** by about 0.5 dB in every region. Images that look into a block from outside its region now train it, so the Gaussians it owns fit the views its neighbours see. The merge still loses 1.1–2.1 dB against each block alone.
* **It keeps 42% of the Gaussians at the merge,** against 47% for `075805`: more of each block's Gaussians sit outside the region it owns.

## Findings

1. **The merge is the bottleneck.** Every block scores above the merged model on its own views, by 0.6–3.0 dB. `075805`'s +2 dB block gains in blocks 2 and 3 become +1.3 and −0.4 dB on the merged held-out views, and its merged PSNR ends level with master's.
2. **Per-block depths make the best blocks.** With the same training images and Gaussian count, `075805` matches master's blocks, which have coarse context, in blocks 0 and 1 and beats them by 2 dB in blocks 2 and 3. Its depths come from the block's own images (28–57M points per block, against 7.9M cropped from the scene cloud) and its frame is fitted to the block.
3. **Cropping the scene depth cloud is not enough.** Without a coarse context, `034331`'s blocks score 0.6–2.0 dB below master's in blocks 0–2, though its merged model is level with master's. The loss is from cameras outside the region (−0.7 to −3.1 dB); inside it, the blocks are level with master's or better.
4. **`075805` keeps only 47% of its Gaussians at the merge,** against 77–79% for the other runs. Seeded from depths of everything its images see, a block puts more Gaussians outside the region it owns; the ownership crop drops them, likely leaving gaps where a neighbour has few Gaussians.
5. **The new runs look better.** SSIM rises from 0.819 to 0.832–0.842 and LPIPS falls from 0.265 to 0.205–0.228, with half to a third of master's Gaussians.
6. **A single 8M-Gaussian model still wins in PSNR,** by 0.77 dB over `010726` and 1.0–1.3 dB over the others, though its SSIM and LPIPS are worse than the new runs'. Blocks do not yet pay off at this scene's size.
7. **Image expansion helps the merge, not the blocks.** `010726` is the best merged model, +0.5 dB over `075805` in every region, while each of its blocks scores 0.1–0.6 dB lower on its own views.

## Next tests

1. Stitch overlaps instead of cropping by ownership: the merge drops the gains the blocks make.
2. Keep `010726`'s per-block depths, frames and expanded images, and score the merge as each block's region is replaced in turn, to locate the holes.
3. Scale each block's `cap_max` with its training images, to recover the per-block loss from expansion; block_00 grew most (+39%).
