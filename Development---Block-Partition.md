# Development - Block Partition

Stage 2a of [block training](https://github.com/MapMindAI/EasyGaussianSplatting/blob/block-training-design/doc/block_training.md) ([PR #53](https://github.com/MapMindAI/EasyGaussianSplatting/pull/53)): split a scene into blocks that train one at a time, each with a fixed Gaussian budget (6M). A smaller block gets more detail per area, so the number of training images per block, not memory, decides the block size. Background: [Large-Scale 3D Gaussian Splatting](Paper-Survey---Large-Scale-3D-Gaussian-Splatting).

## Method

`mapping/block_partition.py` works on the sparse COLMAP model, so it runs before any coarse Gaussian model exists. SfM points stand in for the coarse Gaussians, and cube-face images are the unit of camera assignment.

Every method gives each point an owning block:

| Method | Splits | Source |
| --- | --- | --- |
| grid | X into column slabs at point-count quantiles, then each slab's Y into rows. | CityGaussian, VastGaussian |
| tree | Recursive median split along the wider horizontal axis, one layer of leaves. With `--max-images`, keeps splitting the leaf training the most images until all are under the limit. | Hierarchical 3DGS |
| graph | Recursive spectral (Shi-Malik) bisection of the rig-frame covisibility graph, edges weighted by shared points. A point goes to the block most of its observing frames belong to. | — |

**Image assignment.** An image trains every block whose points cover at least 10% (`--visibility`) of it, and the block covering most of it. Coverage is geometric: a 20k-point sample is projected into every image and binned on a 32 × 32 grid, ignoring occlusion.

Two simpler rules failed on this capture:

* **SfM tracks.** A drone image shares tracks with only its ~10 nearest frames, so a distant orbit that clearly sees a block barely registers. Small blocks at the temple kept only their nearest arc.
* **Whole panoramas.** From 20–40 m above a 200 m site, the scene fills 44–68% of every panorama and every block a few percent of it; at 16 blocks each frame trained 13.

Metrics:

* **Cut:** share of covisibility between frames whose main blocks differ.
* **Duplication:** blocks trained per image, on average; the extra training cost.
* **Largest / mean:** training images of the largest block over the mean; the slowest block.

```bash
docker run --rm -v "$PWD":/workspace -w /workspace ghcr.io/mapmindai/gaussiansplatting:latest \
  bash -lc 'python3 -m mapping.block_partition <workspace>/sparse/0 <workspace>/block_partition \
    --method tree --max-images 4000'
```

## Dataset: `data/wuxi_chongansi_complete`

Seven DJI drone flights: 1,342 frames (8,052 images) and 259,458 SfM points with a mean track length of 10.6. The flights orbit the temple at several radii and heights.

815,607 of the 899,811 frame pairs share at least one point, since every orbit sees the site center. The matrix shows one block per flight; the last flight (frames 1100–1342, the small loop in the south-east) sees the whole site weakly.

![Frame covisibility: map of frame pairs sharing at least 500 points, and the full matrix by frame id](images/wuxi-chongansi-covisibility.png)

## Comparing methods

| Blocks | Method | Cut | Training images (max / min) | Duplication | Largest / mean |
| ---: | --- | ---: | --- | ---: | ---: |
| 4 | grid | 0.274 | 3,840 / 3,019 | 1.71 | 1.11 |
| 4 | tree | 0.274 | 3,840 / 3,019 | 1.71 | 1.11 |
| 4 | graph | 0.284 | 5,969 / 3,655 | 2.47 | 1.20 |
| 8 | grid | 0.489 | 2,904 / 1,589 | 2.27 | 1.27 |
| 8 | tree | 0.490 | 2,799 / 1,548 | 2.22 | 1.25 |
| 8 | graph | 0.502 | 4,705 / 1,845 | 3.46 | 1.35 |

At 4 blocks, grid (2 × 2) and tree make the same splits.

Each row below is one method. Columns: points coloured by owning block; frames coloured by main block; frames coloured by how many blocks any of their faces trains.

### 8 blocks

![Grid, tree, and graph partitions with 8 blocks](images/wuxi-chongansi-partition-8-blocks.png)

* **grid** is 2 rows × 4 columns, following the scene's aspect; its column lines cut the dense center.
* **tree** places each split where the points are, giving squarer cells, and trains the fewest images.
* **graph** gives each block a coherent run of frames (orbit arcs, the east–west passes, the south loop), but its points interleave in the center. Every image then sees several graph blocks, so it trains the most images.

### 4 blocks

![Grid, tree, and graph partitions with 4 blocks](images/wuxi-chongansi-partition-4-blocks.png)

## Block count by images per block (tree)

| `--max-images` | Blocks | Training images (max / mean / min) | Duplication |
| ---: | ---: | --- | ---: |
| 4,000 | 4 | 3,840 / 3,449 / 3,019 | 1.71 |
| 3,000 | 7 | 3,061 / 2,444 / 1,566 | 2.12 |
| 2,000 | 14 | 1,871 / 1,503 / 1,166 | 2.61 |
| 1,500 | 18 | 1,792 / 1,133 / 289 | 2.53 |
| 1,000 | 31 | 1,104 / 596 / 38 | 2.29 |
| 750 | 36 | 953 / 466 / 74 | 2.08 |
| 500 | 49 | 718 / 286 / 59 | 1.74 |

![Tree partition with at most 4,000 images per block: 4 blocks (chosen)](images/wuxi-chongansi-tree-max-4000-images.png)

![Tree partition with at most 2,000 images per block: 14 blocks](images/wuxi-chongansi-tree-max-2000-images.png)

At 2,000 the temple-center blocks (block_05, block_12) train from every orbit, which is what the geometric coverage is for. Below 2,000 the limit is no longer met: the center blocks hit the 2,000-point floor on leaf size while every orbit still sees them, and edge blocks shrink to a few dozen images.

## Findings

* Covisibility groups frames by viewpoint, not by place, so graph blocks interleave spatially and cost the most images. Tree is the working choice.
* Images, not frames, are the assignment unit for 360° captures, and coverage must be geometric.
* On this capture, blocks bottom out at about 1,000–2,000 training images; a smaller limit only splits the densely viewed center into slivers.
* **Chosen for now:** `--max-images 4000`, 4 blocks of 3,019–3,840 training images, each trained with 6M Gaussians.

Training runs on this partition: [Block Training from a Coarse Model](Development---Block-Training-from-a-Coarse-Model) and [Independent Block Training](Development---Independent-Block-Training).
