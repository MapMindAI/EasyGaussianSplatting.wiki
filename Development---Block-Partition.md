# Development - Block Partition

Stage 2a of [block training](https://github.com/MapMindAI/EasyGaussianSplatting/blob/block-training-design/doc/block_training.md) ([PR #53](https://github.com/MapMindAI/EasyGaussianSplatting/pull/53)): split a scene into blocks that train one at a time, so peak GPU memory is one block's. Background: [Large-Scale 3D Gaussian Splatting](Paper-Survey---Large-Scale-3D-Gaussian-Splatting).

## Method

`mapping/block_partition.py` works on the sparse COLMAP model, so it runs before any coarse Gaussian model exists. SfM points stand in for the coarse Gaussians, and rig frames (the six cube faces of one panorama) are the unit of camera assignment.

Every method gives each point an owning block:

| Method | Splits | Source |
| --- | --- | --- |
| grid | X into column slabs at point-count quantiles, then each slab's Y into rows. | CityGaussian, VastGaussian |
| tree | Recursive median split along the wider horizontal axis, one layer of leaves. | Hierarchical 3DGS |
| graph | Recursive spectral (Shi-Malik) bisection of the frame covisibility graph, edges weighted by shared points. A point goes to the block most of its observing frames belong to. | — |

A frame trains every block owning at least 25% (`--coverage`) of the points it observes, and always the block owning most of them.

Metrics:

* **Cut:** share of covisibility between frames whose main blocks differ.
* **Duplication:** blocks trained per frame, on average; the extra training cost.
* **Largest / mean:** training frames of the largest block over the mean; the slowest block.

```bash
docker run --rm -v "$PWD":/workspace -w /workspace ghcr.io/mapmindai/gaussiansplatting:latest \
  bash -lc 'python3 -m mapping.block_partition <workspace>/sparse/0 <workspace>/block_partition --blocks 8'
```

## Dataset: `data/wuxi_chongansi_complete`

Seven DJI drone flights: 1,342 frames (8,052 images) and 259,458 SfM points with a mean track length of 10.6. The flights orbit the temple at several radii and heights.

815,607 of the 899,811 frame pairs share at least one point, since every orbit sees the site center. The matrix shows one block per flight; the last flight (frames 1100–1342, the small loop in the south-east) sees the whole site weakly.

![Frame covisibility: map of frame pairs sharing at least 500 points, and the full matrix by frame id](images/wuxi-chongansi-covisibility.png)

## Results

| Blocks | Method | Cut | Duplication | Largest / mean |
| ---: | --- | ---: | ---: | ---: |
| 4 | grid | 0.273 | 1.30 | 1.28 |
| 4 | tree | 0.273 | 1.30 | 1.28 |
| 4 | graph | 0.328 | 1.16 | 1.15 |
| 8 | grid | 0.498 | 1.38 | 1.31 |
| 8 | tree | 0.489 | 1.47 | 1.39 |
| 8 | graph | 0.494 | 1.21 | 1.11 |

At 4 blocks, grid (2 × 2) and tree make the same splits.

Each row below is one method. Columns: points coloured by owning block; frames coloured by main block; frames coloured by the number of blocks they train.

### 8 blocks

![Grid, tree, and graph partitions with 8 blocks](images/wuxi-chongansi-partition-8-blocks.png)

* **grid** is 2 rows × 4 columns, following the scene's aspect. The column lines cut the dense center, so the inner orbits cross many blocks and about a third of the frames train two.
* **tree** places each split where the points are, giving squarer cells. It has the highest duplication; a few frames train three blocks.
* **graph** gives each block a coherent run of frames: whole orbit arcs, the east–west passes, the south loop. It has the lowest duplication and best balance, but its point ownership interleaves in the center, which every orbit sees.

### 4 blocks

![Grid, tree, and graph partitions with 4 blocks](images/wuxi-chongansi-partition-4-blocks.png)

## Findings

* Covisibility groups frames by viewpoint, such as an orbit arc, not by place. On orbit captures this makes the graph split cheapest to train but leaves its owned regions spatially interleaved.
* The planned merge crops each block to what it owns and concatenates, which needs compact ownership. Grid and tree provide it directly; graph blocks need a spatial ownership rule first, such as a nearest-neighbour vote over point positions.
