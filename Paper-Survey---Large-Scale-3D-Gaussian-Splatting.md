# Paper Survey - Large-Scale 3D Gaussian Splatting

Survey behind the block-training design in [doc/block_training.md](https://github.com/MapMindAI/EasyGaussianSplatting/blob/master/doc/block_training.md).

The city-generation papers below synthesize large 3D scenes. The following seven papers reconstruct large scenes with 3D Gaussian Splatting (3DGS).

## Related city generation

* 👍 [InfiniCity: Infinite-Scale City Synthesis (2023)](https://hubert0527.github.io/infinicity/). Generates arbitrary-scale city maps from a bird’s-eye view.
  * Lifts the 2D map into 3D octrees through voxel completion, then uses neural rendering to texture the voxels and render images.

* 👍 [CityDreamer: Compositional Generative Model of Unbounded 3D Cities (2023)](https://infinitescript.com/project/city-dreamer). Generates varied buildings in unbounded 3D city scenes.

## 3D Gaussian Splatting papers

The seven methods differ in block training, information sharing, and final fusion. Structure-from-Motion (SfM) points initialize or guide several methods; level of detail (LoD) controls rendering cost.

* [VastGaussian: Vast 3D Gaussians for Large Scene Reconstruction (CVPR 2024)](https://openaccess.thecvf.com/content/CVPR2024/html/Lin_VastGaussian_Vast_3D_Gaussians_for_Large_Scene_Reconstruction_CVPR_2024_paper.html), [project](https://vastgaussian.github.io/). Partitions a large scene into cells using camera visibility and trains each cell independently.
  * Training cameras and SfM points can overlap across cells; the optimized Gaussian parameters do not.
  * Crops Gaussians to their owning cells before concatenation and models appearance variation separately.

* [A Hierarchical 3D Gaussian Representation for Real-Time Rendering of Very Large Datasets (SIGGRAPH 2024)](https://repo-sam.inria.fr/fungraph/hierarchical-3d-gaussians/), [code](https://github.com/graphdeco-inria/hierarchical-3d-gaussians). Trains a shared coarse scaffold and skybox, then optimizes detailed scene chunks independently.
  * Builds and optimizes parent nodes for each chunk before consolidating the chunks into a global Gaussian hierarchy for LoD rendering.

* [DOGS: Distributed-Oriented Gaussian Splatting for Large-Scale 3D Reconstruction Via Gaussian Consensus (NeurIPS 2024)](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3d03b03197666b19c6a6e69812dd3e34-Abstract-Conference.html), [code](https://github.com/AIBluefisher/DOGS). Coordinates worker-local and global Gaussian models through alternating direction method of multipliers (ADMM) consensus.
  * Periodically synchronizes corresponding Gaussian parameters during training; the global model is retained for inference and worker models are discarded.

* [CityGaussian: Real-time High-quality Large-Scale Scene Rendering with Gaussians (ECCV 2024)](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/2472_ECCV_2024_paper.php), [project](https://dekuliutesla.github.io/citygs/). Trains a coarse global prior, partitions its Gaussians into blocks, and fine-tunes each block independently.
  * Assigns cameras by in-block position or contribution to the coarse rendering; filters the trained Gaussians by block bounds and concatenates them.
  * Compresses blocks into LoD levels and selects detail by view distance and visibility at render time.

* [CityGaussianV2: Efficient and Geometrically Accurate Reconstruction for Large-Scale Scenes (ICLR 2025)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d218ec74edbfc494fa7d7a253951c603-Abstract-Conference.html). Extends block-based reconstruction with 2D Gaussian surfels, depth supervision, and decomposed-gradient densification.
  * Uses an elongation filter and contribution-based trimming to control unstable densification and Gaussian count.
  * Quantizes the merged scene after block training.

* [BlockGaussian: Efficient Large-Scale Scene Novel View Synthesis via Adaptive Block-Based Gaussian Splatting (2025)](https://arxiv.org/abs/2504.09048), [code](https://github.com/SunshineWYC/BlockGaussian). Balances block complexity using SfM point distribution and computational load.
  * Adds auxiliary Gaussians outside the primary block to match full-image supervision and a pseudo-view depth constraint to suppress floaters.
  * Removes auxiliary Gaussians before integrating the primary block results.

* [StitchGS: Towards Seamless and Lightweight Large-Scale 3D Gaussian Splatting (2026)](https://www.mdpi.com/2072-4292/18/10/1460). Trains expanded blocks independently and treats their overlap as an explicit fusion region.
  * Stochastic Interwoven Stitching (SIS) uses neighboring Gaussian candidates and confidence-based retention in overlap bands.
  * Global Consistency Refinement (GCR) freezes geometry while jointly refining appearance; spherical-harmonic pruning and quantization reduce storage.

## Cross-block consistency mechanisms

The methods are best classified by **where they address cross-block consistency**. Overlapping cameras or point clouds do not necessarily mean that Gaussian parameters are shared: these are different mechanisms.

| Method family                                                         | Papers                                                    | What is shared or coordinated?                                                                                                                                                                                                                  | How the final scene is formed                                                                                    |
|:----------------------------------------------------------------------|:----------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------|
| Independent block training with improved supervision / initialization | VastGaussian, CityGaussian, CityGaussianV2, BlockGaussian | Training cameras and/or point-cloud context may overlap; CityGaussian uses a global coarse prior; BlockGaussian uses auxiliary context and pseudo-view supervision. Fine-detail block models are not jointly optimized with neighboring blocks. | Usually crop/filter to block ownership, then concatenate. CityGaussianV2 adds global quantization after merging. |
| Distributed consensus during training                                 | DOGS / DoGaussian                                         | Corresponding shared Gaussian parameters are coordinated between local workers and a global master through ADMM consensus.                                                                                                                      | The global consensus model is the output; worker-local models are discarded.                                     |
| Hierarchical consolidation and LoD                                    | A Hierarchical 3D Gaussian Representation                 | A global coarse scaffold provides common context; fine chunk models are trained independently. Parent/intermediate hierarchy nodes are subsequently optimized.                                                                                  | Per-chunk hierarchies are consolidated into a global Gaussian hierarchy, not merely concatenated.                |
| Post-training overlap stitching and appearance correction             | StitchGS                                                  | No joint fine-Gaussian optimization between blocks during the main block-training stage. Neighboring trained Gaussians are compared during post-training stitching.                                                                             | SIS resolves overlap competition; GCR jointly refines appearance with geometry frozen; compression follows.      |

### Key distinctions

1.  **Shared observations are not shared Gaussian parameters.** Two blocks can use the same camera image or overlapping SfM points while still optimizing separate Gaussian sets.
2.  **A global prior is not consensus optimization.** CityGaussian and Hierarchical 3DGS use a coarse global representation to guide local training; DOGS synchronizes corresponding Gaussian parameters during optimization.
3.  **Auxiliary Gaussians are not necessarily neighboring blocks’ optimized Gaussians.** BlockGaussian’s auxiliary content helps a local block reproduce the full image supervision; it is removed before final assembly.
4.  **Post-training stitching is different from hard cropping.** StitchGS explicitly compares candidates in overlap bands and then corrects scene-wide appearance.
5.  **LoD is a separate axis.** CityGaussian and Hierarchical 3DGS emphasize multi-scale rendering. StitchGS primarily targets seamless merging and compact deployment.

## CityGaussian and StitchGS

### Architectural comparison

| Aspect                                           | CityGaussian (ECCV 2024)                                                                                                                    | StitchGS (2026)                                                                                        |
|:-------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------|
| Primary objective                                | Scalable large-scene training and real-time rendering across scales                                                                         | Reduce block-boundary artifacts and storage cost after block training                                  |
| Global coarse Gaussian prior                     | Yes; trained on all observations before block fine-tuning                                                                                   | No equivalent global coarse-GS prior is the central mechanism                                          |
| Partitioning                                     | Contract unbounded scene space, then partition Gaussian primitives spatially; assign cameras by in-block position or rendering contribution | Density-adaptive recursive splitting with OBBs; expand each block to create an overlap/training margin |
| Camera selection                                 | In-block camera positions plus a contribution test using the coarse global model                                                            | Visibility/coverage tests based on SfM points in the expanded block; manifold-balanced sampling        |
| Main block training                              | Independent fine-tuning initialized from the global coarse prior                                                                            | Independent training of expanded sub-blocks                                                            |
| Neighbor Gaussian exchange during block training | No fine-detail parameter consensus; global prior guides local training                                                                      | No fine-detail parameter consensus; overlap is handled after training                                  |
| Final boundary treatment                         | Filter each block’s Gaussians to its spatial bounds, then concatenate                                                                       | SIS uses KD-tree neighbor search and confidence-driven stochastic competition in overlap bands         |
| Post-merge optimization                          | No dedicated global seam-refinement stage in the core fusion pipeline; later LoD processing serves rendering efficiency                     | GCR jointly refines appearance across the merged scene while freezing geometry                         |
| Compression                                      | LightGaussian-based compression to produce LoD levels; block-wise LoD selection at render time                                              | Spectral-aware pruning of high-order SH, mixed precision, and quantization-aware fine-tuning           |
| LoD                                              | A central contribution                                                                                                                      | Not the central contribution                                                                           |
| Best suited to                                   | Training and rendering a very large scene at different camera distances                                                                     | Producing a compact merged scene with fewer visible block seams and appearance jumps                   |

### What CityGaussian does particularly well

CityGaussian’s strongest idea is to use a **global coarse Gaussian prior before local training**. The paper explains that independently training blocks from only local SfM points can produce geometrically inaccurate floaters outside a block. These can interfere when blocks are fused. The coarse global model gives local optimization a better geometric starting point and also helps determine which cameras meaningfully contribute to each block.

The merge itself is intentionally simple: retain the fine-tuned Gaussians within each block’s spatial bounds and concatenate them. The paper argues that the global prior makes this direct fusion viable. CityGaussian then focuses on rendering efficiency: it compresses blocks into different detail levels and selects the appropriate block-level representation based on camera distance and visibility.

**Strength:** a coherent training-and-rendering pipeline, especially when multi-scale real-time visualization matters.

**Limitation for seam control:** it does not have StitchGS’s explicit post-training competition between duplicate Gaussians in overlap bands or its dedicated global appearance-refinement stage.

### What StitchGS adds

StitchGS starts from the observation that independently trained blocks can still produce cracks, duplicated primitives, and illumination/color jumps after rigid spatial cropping or concatenation. It therefore makes the overlap region an explicit part of the merge algorithm.

Its key steps are:

1.  **Margin-aware training:** expand each block’s OBB so that local optimization has context near its boundary.
2.  **Stochastic Interwoven Stitching (SIS):** classify Gaussians into core, competitive-overlap, and pruned regions. For competitive Gaussians, use a KD-tree to find neighboring candidates from adjacent blocks, calculate a scale-normalized opacity confidence, and probabilistically decide which primitives to retain.
3.  **Global Consistency Refinement (GCR):** after stitching, freeze position, rotation, and scale, then optimize opacity and spherical-harmonic appearance parameters across the merged scene. This reduces appearance bias without moving the geometry and reopening boundary drift.
4.  **Compression:** prune redundant high-order SH residuals in diffuse regions and use mixed-precision storage plus quantization-aware fine-tuning.

**Strength:** directly addresses post-merge boundary continuity and deployment size.

**Limitation:** it does not replace a strong global geometric prior during training, and its GCR stage still requires a global appearance-refinement pass. The paper also notes limitations with dynamic content, complex non-convex boundaries, sparse SfM, and overlap-region selection.

### Published rendering-quality numbers

The following values are transcribed from StitchGS’s comparison tables. They compare the CityGaussian values reported in that paper with StitchGS’s final compressed model. Higher PSNR/SSIM is better; lower LPIPS is better.

| Dataset / scene          | Method       |    PSNR ↑ |    SSIM ↑ |   LPIPS ↓ |
|:-------------------------|:-------------|----------:|----------:|----------:|
| UrbanScene3D / Residence | CityGaussian |     22.00 | **0.813** | **0.211** |
|                          | StitchGS     | **22.64** |     0.783 |     0.251 |
| UrbanScene3D / Sci-Art   | CityGaussian |     21.39 | **0.837** | **0.230** |
|                          | StitchGS     | **23.91** |     0.827 |     0.236 |
| Mill-19 / Building       | CityGaussian |     21.55 | **0.778** | **0.246** |
|                          | StitchGS     | **22.47** |     0.758 |     0.259 |
| Mill-19 / Rubble         | CityGaussian |     25.77 | **0.813** | **0.228** |
|                          | StitchGS     | **26.21** |     0.796 |     0.245 |
| MatrixCity / Aerial      | CityGaussian |     27.46 |     0.865 |     0.204 |
|                          | StitchGS     | **28.37** | **0.883** | **0.132** |
| MatrixCity / Street      | CityGaussian |         — |         — |         — |
|                          | StitchGS     |     24.14 |     0.753 |     0.324 |

**Interpretation:** StitchGS has higher reported PSNR on all five shared scenes. CityGaussian has higher SSIM and lower LPIPS on four; StitchGS leads on all three metrics for MatrixCity Aerial. The table does not isolate the effect of compression.

**Comparison caveat:** this is not a fully controlled head-to-head reproduction. StitchGS reports its own experiments on an NVIDIA A10 and gives CityGaussian’s published baseline values in its tables; the papers do not establish that every training, implementation, and evaluation detail was identical. Also, StitchGS’s seam-specific ablations compare against BlockGaussian and a BlockGaussian reimplementation, not directly against CityGaussian. Therefore, the table should not be interpreted as proof that StitchGS has better boundary continuity than CityGaussian under a controlled experiment.

### Practical conclusion for a large continuous outdoor scene

The two methods address different stages of the pipeline:

- Use **CityGaussian** as a reference for global-prior-guided partitioning, camera assignment, independent fine-tuning, and LoD rendering.
- Use **StitchGS** as a reference for overlap-aware deduplication, post-merge appearance correction, and compact deployment.
- A reasonable hybrid experiment is to retain CityGaussian’s global coarse prior and local block training, preserve the expanded-region Gaussian candidates instead of hard-cropping them immediately, then apply StitchGS-style overlap stitching and appearance refinement. LoD can be added afterward if multi-scale rendering is required.

For a very small GPU-memory budget, neither paper should be assumed to run unchanged. CityGaussian’s full-scene coarse-prior stage is itself a memory challenge; StitchGS’s published experiments use an NVIDIA A10 and 40,000 iterations per block, followed by global refinement. A possible experiment is to keep local training within the memory budget and test boundary-only or streamed appearance refinement. That boundary-only variant would be a proposed modification, not the original StitchGS method.

## References

1.  Lin et al., **VastGaussian: Vast 3D Gaussians for Large Scene Reconstruction**, CVPR 2024. [CVF paper page](https://openaccess.thecvf.com/content/CVPR2024/html/Lin_VastGaussian_Vast_3D_Gaussians_for_Large_Scene_Reconstruction_CVPR_2024_paper.html)
2.  Kerbl et al., **A Hierarchical 3D Gaussian Representation for Real-Time Rendering of Very Large Datasets**, SIGGRAPH 2024 / ACM TOG. [Project and paper](https://repo-sam.inria.fr/fungraph/hierarchical-3d-gaussians/) · [Code](https://github.com/graphdeco-inria/hierarchical-3d-gaussians)
3.  Chen and Lee, **DOGS: Distributed-Oriented Gaussian Splatting for Large-Scale 3D Reconstruction Via Gaussian Consensus**, NeurIPS 2024. [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3d03b03197666b19c6a6e69812dd3e34-Abstract-Conference.html)
4.  Liu et al., **CityGaussian: Real-time High-quality Large-Scale Scene Rendering with Gaussians**, ECCV 2024. [ECCV paper page](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/2472_ECCV_2024_paper.php) · [PDF](https://arxiv.org/pdf/2404.01133)
5.  Liu et al., **CityGaussianV2: Efficient and Geometrically Accurate Reconstruction for Large-Scale Scenes**, ICLR 2025. [ICLR paper page](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d218ec74edbfc494fa7d7a253951c603-Abstract-Conference.html)
6.  Wu et al., **BlockGaussian: Efficient Large-Scale Scene Novel View Synthesis via Adaptive Block-Based Gaussian Splatting**, 2025. [arXiv](https://arxiv.org/abs/2504.09048)
7.  Su et al., **StitchGS: Towards Seamless and Lightweight Large-Scale 3D Gaussian Splatting**, Remote Sensing 2026, 18(10), 1460. [Publisher page](https://www.mdpi.com/2072-4292/18/10/1460)
