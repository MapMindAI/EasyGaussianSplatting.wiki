# Research - Paper Directions and Local GPU Experiments

Status: research proposals and experiment plan, recorded 2026-11-14. No proposed quality or compression target below is an achieved result.

## Current decision

Prioritize two linked objectives: train Gaussian splats on this PC's GPU, and reduce the final model size while preserving appearance. First test LightGaussian on an existing reconstruction. Consider a different representation if controlled experiments show an inadequate quality/resource trade-off.

Local hardware: NVIDIA GeForce GTX 1650 Ti, 4,096 MiB VRAM. Verify actual peak memory and runtime on this GPU; fitting a model on a larger GPU under an artificial allocation limit does not establish usable laptop performance.

First results: [LightGaussian on GTX 1650 Ti](Benchmark---LightGaussian-on-GTX-1650-Ti). Pruning/recovery completed locally; the 306k and 180k variants are approximately 2.94x and 5x smaller than the source PLY. SH degree 2 appearance distillation gives a 46.51 MB ordinary PLY, approximately 4.57x smaller, with reference SSIM 0.99080 on the evaluated views.

## Existing foundation

The repository provides consumer 360-degree video capture, cube-map rig reconstruction, learned matching, global SfM, gravity/GPS alignment, segmentation, optional DA3 depth supervision, block training, Gaussian export, and TSDF meshing.

The [coarse-model block-training experiments](Development---Block-Training-from-a-Coarse-Model) report:

| Configuration | Merged Gaussians | PSNR / SSIM / LPIPS | Peak GPU memory | Training time |
| --- | ---: | --- | ---: | ---: |
| Single model | 16.0M | 24.68 / 0.835 / 0.251 | 19.8 GB | 1.2 h |
| Evaluated block run, 20261111_030442 | 18.5M | 24.19 / 0.848 / 0.223 | 14.9 GB | 2.9 h |
| Selected block run, 20261111_092451 | 24.6M | Not evaluated | 17.7 GB | 5.4 h |

These configurations differ; the table is an observation, not a controlled comparison. Per-block metrics use different image subsets and cannot replace merged evaluation. Between 13% and 32% of each block's trained primitives are removed during merging; some overlapping support may be necessary, so removal alone does not establish wasted computation.

## Directions considered

### 1. Training within a small GPU-memory budget — priority

Question: how should geometry, appearance, and scene context share a fixed training-memory budget?

Current limitations: the full-scene coarse stage, GPU-resident frozen context, concatenation allocations, optimizer states, and rasterization buffers. A Gaussian-count cap is not a bound on peak GPU memory. Compression and merged evaluation must also fit if the claim covers the complete GS workflow.

Candidate changes: a small global scaffold; view-dependent context loading; local detail training; growth constrained by measured memory headroom; bounded-memory evaluation/export. Track CPU memory, transfer overhead, and total runtime rather than shifting the cost invisibly off the GPU.

### 2. Smaller final models with preserved appearance — priority

Question: how much representation can be removed or encoded more compactly before novel-view quality degrades?

Start with LightGaussian's significance-based pruning and recovery, then test SH distillation and VecTree quantization separately. Compare with gsplat's existing PNG compression. Distinguish fewer primitives from fewer bytes per primitive; splitting a PLY into files is not compression.

Measure actual artifact bytes, Gaussian count, SH degree, decoded viewer memory, and rendering quality. Ordinary PLY compatibility and custom compressed formats are separate deployment choices. Reduced file size does not necessarily reduce decoded GPU memory.

### 3. Joint allocation for training and deployment

Possible paper question: can detail allocation improve rendering quality under both a peak-training-memory constraint and a final-storage constraint?

Candidate decisions include retaining/pruning primitives, adding geometry, and assigning view-dependent appearance capacity according to rendering benefit and resource cost. Training compactly from the beginning may avoid the peak memory of a large teacher, but must be compared against train-then-compress baselines. This is a hypothesis, not a novelty claim: ContraGS already trains compressed representations.

### 4. Optimization that accounts for the final block merge

Current blocks optimize against frozen coarse context, then the merge crops them by ownership. Test whether refreshing context from refined neighbours improves the assembled scene. Later investigate separate budgets for owned detail and supporting overlap, and allocation based on post-merge error reduction.

Compare final whole-scene and boundary quality at matched compute and model size. Include a baseline that simply trains longer. Context refresh, consensus, streaming, and overlap refinement have close prior art.

### 5. Reliable panoramic depth and surface geometry

DA3 groups receive independently fitted scales; current edge filtering excludes both colour and depth discontinuities. Investigate joint scale alignment, visibility-aware cross-view confidence, preservation of reliable thin structures, and confidence-aware surface fusion.

Adjacent 90-degree cube faces do not provide overlapping image regions by themselves. Cross-face constraints require temporal correspondences or overlapping crops. Convert camera-axis depth and radial distance consistently. Use independent geometry to evaluate depth and mesh accuracy, completeness, and thin structures; photometric metrics alone cannot establish surface quality.

### 6. Consumer 360-degree reconstruction benchmark

Possible data/system contribution: matched handheld and aerial captures, multiple devices and stitching settings, capture-density/blur variation, independent geometry, and fixed compute budgets. Release raw capture metadata, explicit splits, executable evaluation, and failure rates.

Pano360 already covers large outdoor panoramas; another panoramic dataset needs a distinct measurement question rather than a first-dataset claim.

### 7. Alternative representations — conditional

If Gaussian experiments fail the required trade-off, compare a different representation on the same scenes, views, output resolution, and device. Candidate families include structured/anchor-based Gaussians, surface-aligned Gaussians, textured meshes, and hybrid mesh/Gaussian models. Choose a family according to the observed failure: redundant attributes, excessive primitive count, surface structure, or fine non-surface detail.

A failed LightGaussian run establishes a limit of that implementation, settings, initialization, or resource budget. It does not prove a general limit of Gaussian representations. Separate installation/OOM failures from a measured rate-distortion limit.

## First local experiment

1. Use the existing small Insta360 reconstruction and its original images/cameras; keep source artifacts unchanged and write to a separate experiment directory.
2. Record source hashes, code revisions, configuration, GPU/driver, image resolution, scene coordinates, masks, and exact evaluation views.
3. Render the unmodified model as the reference. Verify that loading an exported gsplat PLY preserves its appearance before attributing differences to compression.
4. Try LightGaussian pruning without recovery at several retained counts, then recovery at selected budgets. Test SH reduction and quantization separately after the pruning baseline works.
5. Report PSNR/SSIM/LPIPS against held-out RGB and image differences against the uncompressed render. Save matched close-ups and views crossing block boundaries where applicable.
6. Record pruning/recovery/encoding peak VRAM, CPU RAM, runtime, actual file bytes, decoded representation size, and failures. Report any reduced training/evaluation resolution explicitly.
7. Compare direct training at the final Gaussian budget against train-then-compress. Keep any high-memory teacher preparation outside the low-memory-training claim.

Use panorama-level held-out splits for new research experiments; all faces of a panorama stay together. Historical image-index splits can be reproduced for comparisons but must be labelled. Do not generate training depth priors using held-out RGB. State whether camera poses came from SfM over the complete capture.

No quality-loss threshold or output-size requirement has been fixed yet. Earlier examples (8 GB training, 5x smaller output, under 0.2 dB PSNR loss) were illustrative; the immediate hardware target is this PC's 4 GB GPU.

## Related work

- [PanoLOG / G2PS (2026)](https://arxiv.org/abs/2607.08769): large outdoor panoramas, geometric/gradient partitioning, depth and sky modelling; a close baseline for panoramic block training.
- [CityGaussian (2024)](https://arxiv.org/abs/2404.01133), [CityGaussianV2 (2025)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d218ec74edbfc494fa7d7a253951c603-Abstract-Conference.html), [BlockGaussian (2025)](https://arxiv.org/abs/2504.09048): scalable block reconstruction and geometric/context mechanisms.
- [DOGS (2024)](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3d03b03197666b19c6a6e69812dd3e34-Abstract-Conference.html), [StitchGS (2026)](https://www.mdpi.com/2072-4292/18/10/1460): Gaussian consensus and post-training overlap/appearance refinement.
- [Gaussians on a Diet (2026)](https://arxiv.org/abs/2604.20046), [A LoD of Gaussians (2026 version)](https://arxiv.org/abs/2507.01110), [TideGS (2026)](https://arxiv.org/abs/2605.20150): memory-bounded and external-memory training.
- [LightGaussian (NeurIPS 2024)](https://arxiv.org/abs/2311.17245), [code](https://github.com/VITA-Group/LightGaussian): significance pruning/recovery, SH distillation, and vector quantization.
- [Reduced 3DGS (2024)](https://repo-sam.inria.fr/fungraph/reduced_3dgs/), [CompGS (2024)](https://ucdvision.github.io/compact3d/): primitive/appearance reduction and compact attribute representations.
- [ContraGS (ICCV 2025)](https://arxiv.org/abs/2509.03775): direct training of codebook-compressed Gaussians.
- [DN-Splatter (2025)](https://maturk.github.io/dn-splatter/), [PFGS360 (2026)](https://arxiv.org/abs/2603.23324): geometry priors, meshing, and consistent panoramic depth.
- [Seam360GS (ICCV 2025)](https://arxiv.org/abs/2508.20080), [Splatter-360 (CVPR 2025)](https://arxiv.org/abs/2412.06250), [PanSplat (CVPR 2025)](https://github.com/chengzhag/PanSplat): real-camera panoramic calibration and feed-forward panoramic representations.

The [existing large-scale survey](Paper-Survey---Large-Scale-3D-Gaussian-Splatting) gives more detail on block-training mechanisms. These references identify close precedents; they do not establish novelty for the proposals above.
