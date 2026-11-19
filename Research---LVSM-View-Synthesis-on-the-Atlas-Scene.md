# Research - LVSM View Synthesis on the Atlas Scene

LVSM cannot fill the gaps between the 14 Atlas views. Its renders score 13.6–15.0 dB PSNR with visible ghosting, against 19.7 dB for the Atlas splat. The Atlas views are 15–121° apart, far wider than the small-baseline video pairs LVSM was trained on.

The scene is the World Labs Atlas export analysed in [World Labs Atlas Splat Analysis](Research---World-Labs-Atlas-Splat-Analysis).

## Setup

Both renderers got the same 52 poses: 4 views between each pair of consecutive frames, with translation interpolated linearly, rotation slerped, and intrinsics interpolated linearly.

| Renderer | Output | Inputs |
| --- | --- | --- |
| Atlas splat, gsplat 1.6.0 (`classic` rasterization, near plane 0.05) | 960 × 720 | `01-splats-1.spz`, 2,000,000 Gaussians |
| LVSM, official decoder-only checkpoint (`coast01/LVSM`), bf16 | 256 × 256 crop of the central 51° | The two bracketing views per gap |

No PyPI reader opened the `.spz`, so a custom decoder read it. Re-rendering the 14 views through it gives 19.8 dB full-frame and matches visually.

Camera convention: `rub` camera-to-world rotation with x right, y up, z back, and `xyzw` quaternions. Reprojection between views 12 and 13 using depth gives a mean absolute RGB error of 14.9 under this convention and 68–87 under every alternative.

## Baselines between views

The 14 views are a set of separate shots, not a video sweep. Half the pairs are pure rotations, and views 5 and 6 share a pose.

| Pair | Rotation | Translation | Pair | Rotation | Translation |
| --- | ---: | ---: | --- | ---: | ---: |
| 01→02 | 120.7° | 0.73 | 08→09 | 115.6° | 0 |
| 02→03 | 48.1° | 1.64 | 09→10 | 60.5° | 0.56 |
| 03→04 | 62.9° | 1.64 | 10→11 | 62.2° | 0 |
| 04→05 | 77.4° | 0 | 11→12 | 38.3° | 0 |
| 05→06 | 0.1° | 0 | 12→13 | 14.9° | 0.61 |
| 06→07 | 36.8° | 0.31 | 13→14 | 44.4° | 0 |
| 07→08 | 48.4° | 0.07 | | | |

Translations are in Atlas units, about one third of metric (see [Scale](Research---World-Labs-Atlas-Splat-Analysis#scale-about-one-third-of-metric)), so real translations are about 3× larger.

## Quality

Leave-one-out PSNR on the central 256 × 256 crop:

| Renderer | Mean PSNR |
| --- | ---: |
| Atlas splat, on views it was fitted to | 19.70 dB |
| LVSM, from the 2 nearest views | 14.96 dB |
| LVSM, from all 13 other views | 13.61 dB |

- **LVSM works only on the duplicate pose.** Per view it ranges from 10.7 to 27.5 dB. Only views 5 and 6, whose nearest neighbour is the same pose, reach 27 dB; the rest sit at 11–15 dB with ghosting.
- **More context does not help.** LVSM is a two-view model, so passing all 13 other views scores lower than the 2 nearest.
- **The splat holds up between views.** Surfaces thin out or smear only where no view covers them.
- **The 4.7 dB gap is an upper bound.** The splat is scored on views it was fitted to and LVSM on views it never saw. A held-out splat score would be lower, so the true gap is smaller.
- **The ground truth is mostly generated.** Only views 01 and 02 are real photos; Atlas generated views 03–14. The PSNR measures agreement with Atlas's own images, not with the office.

![Atlas splat renders (top) and LVSM renders (bottom) at the same five interpolated poses](images/lvsm-vs-atlas-splat.jpg)

*Views 40% of the way between frames 01–02, 03–04, 06–07, 09–10 and 12–13. Top: the Atlas splat at 960 × 720, downscaled. Bottom: LVSM's 256 × 256 crop.*

## Why LVSM fails here

- **Baseline**: LVSM is trained on RealEstate10K video frames a few degrees apart. Here most pairs rotate 37–121°, so the two inputs often barely overlap.
- **Field of view**: it outputs a 256 × 256 crop of the central 51° of the 64.8° × 50.9° frames, so it cannot render the full view.
- **No 3D state**: it predicts each view from two images, with no shared geometry, so far-apart views cannot be made consistent.

## Alternatives for wide baselines

LVSM regresses pixels, so where two inputs barely overlap it averages the possible answers and ghosts. Wide angle changes, or views with no shared content, need a generative model that samples a plausible view instead.

| Method | Approach | Fit for this scene | Code |
| --- | --- | --- | --- |
| Stable Virtual Camera (SEVA), Stability AI, 2025 | Multi-view diffusion from any number of posed inputs to target poses | Built for large viewpoint changes; can take all 14 views as context | Open weights, non-commercial license |
| GEN3C, NVIDIA, 2025 | Renders a 3D cache built from depth, then video diffusion fills the gaps | Keeps geometry where views overlap and generates only what is missing | Open source |
| ViewCrafter, 2024 | Video diffusion guided by point-cloud renders | Same idea as GEN3C, from one or two views | Open source |
| Difix3D+, NVIDIA, 2025 | One-step diffusion that removes artifacts from 3DGS or NeRF renders | Applies directly to the Atlas splat renders | Open source |
| CAT3D, Google, 2024 | Multi-view diffusion, then 3D reconstruction | Reference result for sparse-view synthesis | Not released |

Feed-forward splatting models (NoPoSplat, AnySplat, DA3) regress geometry from overlapping views and fail like LVSM without overlap; MVSplat360 partly avoids this by adding video diffusion.

Where inputs share no content, any output is a plausible guess, not the real room, and differs between seeds. Score such views on consistency across frames and on held-out real photos where views do overlap, not on PSNR alone. Atlas is itself a generative world model, so its splat may already be the strongest result between far views; the methods above mostly clean or extend it.

## Next steps

- Score both renderers against held-out real photos, not Atlas's generated views: for example, photograph the office from new poses and register them to the splat.
- Clean the Atlas splat renders at the 52 poses with Difix3D+, the cheapest test.
- Run SEVA with all 14 views as context at the same 52 poses, scored like LVSM; try GEN3C if SEVA's frames are not consistent.
- Try LVSM on consecutive cube-face frames from `VID_20260902_113042_00_006`, where baselines are small, to separate the model's limit from this scene's sparse views.
