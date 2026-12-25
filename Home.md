Experiments and design notes for [EasyGaussianSplatting](https://github.com/MapMindAI/EasyGaussianSplatting): COLMAP mapping to gsplat training, for 360° and drone captures.

## Block Partition

Training large scenes as blocks, each with a fixed Gaussian budget, then merging them.

| Page | What it covers |
| --- | --- |
| [Large-Scale 3D Gaussian Splatting](Paper-Survey---Large-Scale-3D-Gaussian-Splatting) | Survey behind the block-training design. |
| [Block Partition](Development---Block-Partition) | Grid, tree and covisibility-graph partitions, and how images are assigned to blocks. |
| [Block Training from a Coarse Model](Development---Block-Training-from-a-Coarse-Model) | First method: blocks fine-tuned from a coarse model of the whole scene. Replaced. |
| [Independent Block Training](Development---Independent-Block-Training) | Current method: each block trains alone from its region's SfM and depth points. |
| 2026-12-02 · [Benchmark - Block Training Initialization](Benchmark---Block-Training-Initialization) | Four runs on `wuxi_chongansi_complete`: block seeds, image expansion, and what the merge loses. |

## Benchmark

Training-parameter sweeps; each page leads with its result.

| Page | What it covers |
| --- | --- |
| 2026-12-14 · [Wuxi Chongansi Complete Grid Sweep](Benchmark---Wuxi-Chongansi-Complete-Grid-Sweep) | Learning rates, SH degree and `cap_max` on the full drone scene; `means_lr 0.0001`, `opacities_lr 0.002` beat the large config. |
| 2026-12-03 · [MCMC Significance Pruning](Benchmark---MCMC-Significance-Pruning) | Pruning during MCMC; at the same final count it generalizes better. Keeping `cap_max` gains nothing. |
| 2026-12-01 · [Depth Weight Sweep](Benchmark---Depth-Weight-Sweep) | Depth loss weight; up to 0.01 is within noise of none. |
| 2026-11-29 · [LightGaussian on GTX 1650 Ti](Benchmark---LightGaussian-on-GTX-1650-Ti) | Local pruning and recovery pilot. |
| 2026-11-27 · [Opacity Grid Sweep](Benchmark---Opacity-Grid-Sweep) | MCMC opacity settings; `opacity_reg_weight` matters most. |
| 2026-11-25 · [Anisotropy Weight Sweep](Benchmark---Anisotropy-Weight-Sweep) | PhysGaussian's anisotropy penalty; every weight costs PSNR. |
| 2026-11-02 · [Wuxi Chongansi Drone Scene](Benchmark---Wixi-Chongansi-Drone-Scene) | Drone-scene training report and the gsplat overflow investigation. |
| 2026-10-30 · [Parameter Sweep](Benchmark---Parameter-Sweep) | 13 early configurations on one scene (PR #21). |

## Development

| Page | What it covers |
| --- | --- |
| 2026-12-25 · [FlexGlue Matching](Development---FlexGlue-Matching) | FlexGlue against LightGlue: same maps on ordinary captures, but it links ground-level and aerial videos (PRs #104, #105). |
| [MCMC Opacity and Scale Regularization](Development---MCMC-Opacity-and-Scale-Regularization) | Splitting gsplat's opacity and scale regularizers (PR #55). |

## Research

| Page | What it covers |
| --- | --- |
| [Paper Directions and Local GPU Experiments](Research---Paper-Directions-and-Local-GPU-Experiments) | Research proposals and an experiment plan. |
| [World Labs Atlas Splat Analysis](Research---World-Labs-Atlas-Splat-Analysis) | What Atlas's 2-photo office splat is, and is not. |
| [View Synthesis on the Atlas Scene](Research---LVSM-View-Synthesis-on-the-Atlas-Scene) | LVSM, SEVA, Difix and GEN3C filling gaps between Atlas views. |
| [Difix Sequential Video Refinement](Research---Difix-Sequential-Video-Refinement) | Difix on a rendered video with the previous enhanced frame or an optical-flow keyframe as reference; invented detail builds up. |
