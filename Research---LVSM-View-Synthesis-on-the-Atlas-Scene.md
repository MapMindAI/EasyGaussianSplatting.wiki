# Research - View Synthesis on the Atlas Scene: LVSM, SEVA, Difix and GEN3C

None of the tested models fills the gaps between the 14 Atlas views better than the Atlas splat itself. GEN3C comes closest: its in-between frames look photographic and hold the requested camera, but it fails once the camera leaves its input views. Stable Virtual Camera (SEVA) gives sharp, consistent frames but drifts off the requested camera; LVSM gives blurred, ghosted frames; Difix only lightly cleans the splat renders. The Atlas views are 15–121° apart, far wider than the small-baseline pairs these models are trained on.

The scene is the World Labs Atlas export analysed in [World Labs Atlas Splat Analysis](Research---World-Labs-Atlas-Splat-Analysis).

## Setup

Every method got the same 52 poses: 4 views between each pair of consecutive frames, with translation interpolated linearly, rotation slerped, and intrinsics interpolated linearly.

| Method | Role | Required inputs | Output | Settings |
| --- | --- | --- | --- | --- |
| Atlas splat, gsplat 1.6.0 | Renderer | Exported `01-splats-1.spz`; target camera poses and intrinsics | 960 × 720 | 2,000,000 Gaussians; `classic` rasterization, near plane 0.05 |
| SEVA v1.1 (`stabilityai/stable-virtual-camera`) | Generative synthesizer | Two bracketing RGB views per gap; input and target camera poses and intrinsics | 576 × 576 crop | Command-line defaults: 50 steps, guidance 2.0, 21-frame padded trajectory, camera scale 2.0 |
| LVSM decoder-only (`coast01/LVSM`) | Regression synthesizer | Two bracketing RGB views per gap; input and target camera poses and intrinsics | 256 × 256 crop | bf16 |
| Difix (`nvidia/difix_ref`) | Post-processor on the splat renders | Splat RGB render at the target pose; nearer bracketing RGB view as reference; artifact-removal text prompt | 960 × 720 | SD-Turbo based, one step, timestep 199 |
| GEN3C (`nvidia/GEN3C-Cosmos-7B`) | Generative synthesizer guided by a 3D cache | Two bracketing RGB views and their depth maps; input and target camera poses and intrinsics, with depth and translation at the same scale | 1280 × 704 crop | Multiview inference, 121 frames per run, 35 steps, guidance 1, seed 0, text prompt off |

Inputs describe the in-between tests. SEVA and LVSM need no depth or splat; Difix takes images rather than camera parameters. See the input interfaces for [SEVA](https://github.com/Stability-AI/stable-virtual-camera/blob/main/docs/CLI_USAGE.md#format-of-data_path), [LVSM](https://github.com/Haian-Jin/LVSM/blob/main/process_data.py), [Difix](https://github.com/nv-tlabs/Difix3D#quickstart-diffusers) and [GEN3C](https://github.com/nv-tlabs/GEN3C#example-3-video-generation-from-multiview-images).

- **SEVA and LVSM crop the 4:3 frame to a square**, so they cover only the central 51° × 51°. GEN3C crops it to 16:9, dropping the top and bottom 13%. The splat and Difix cover the full frame.
- **GEN3C samples the 52 poses from one 121-frame run per pair**, at frames 24, 48, 72 and 96.
- **Difix cannot create a view**, only clean one, so it is scored as a change to the splat.
- **The SEVA VAE was moved.** `stabilityai/stable-diffusion-2-1-base` is gone from Hugging Face, so the loader uses the `SfinOe/stable-diffusion-v2-1` mirror.
- **The splat file needed its own reader.** No PyPI reader opened the `.spz`. Re-rendering the 14 views through the custom decoder gives 19.8 dB full-frame and matches visually.
- **Camera convention**: `rub` camera-to-world rotation (x right, y up, z back) and `xyzw` quaternions. Reprojection between views 12 and 13 using depth gives a mean absolute RGB error of 14.9 under this convention and 68–87 under every alternative.

## Image quality at a glance

![PSNR comparison of Atlas splat, Difix, LVSM, SEVA and GEN3C, grouped by evaluation](images/atlas-image-quality-comparison.png)

*Higher PSNR means closer agreement with the reference, not necessarily sharper images. Panels use different inputs, references and crops; the splat is scored on fitted views, while GEN3C's two-photo test is harder than leave-one-out. See [Quality](#quality) and [Difix](#difix-on-the-splat-renders) for the scores and limitations.*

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

Leave-one-out PSNR: each view is rendered from its two nearest neighbours and compared with the view itself. The gain/offset column first fits a per-channel gain and offset, which removes global colour shifts.

| Method | Crop | PSNR | After gain/offset fit |
| --- | --- | ---: | ---: |
| Atlas splat, on views it was fitted to | 256 × 256 | 19.70 dB | — |
| LVSM | 256 × 256 | 14.97 dB | 15.63 dB |
| SEVA | 576 × 576 | 12.92 dB | 14.60 dB |
| GEN3C, from photos 01 and 02 only | 1280 × 704 | 10.04 dB | — |

| Method | Crop | Agreement with the splat at the 52 in-between poses |
| --- | --- | ---: |
| GEN3C | 1280 × 704 | 16.47 dB (16.13 dB without the duplicate pose 05→06) |
| SEVA | 576 × 576 | 14.6 dB |

- **The splat score is an upper bound.** It is scored on views it was fitted to, the synthesizers on views they never saw, so its true held-out lead is smaller.
- **The ground truth is mostly generated.** Only views 01 and 02 are real photos; Atlas generated views 03–14. PSNR here measures agreement with Atlas's own images, not with the office.
- **Both synthesizers work only on the duplicate pose.** SEVA ranges from 9.5 to 24.6 dB per view and LVSM from 10.7 to 27.5 dB; only views 5 and 6, whose nearest neighbour is the same pose, pass 20 dB.
- **PSNR hides the visual difference.** SEVA's frames are sharp and consistent from frame to frame, and it invents detail; LVSM's are smeared, because it averages the possible answers.
- **GEN3C was not run leave-one-out.** Its row generates views 03–14 from photos 01 and 02 alone, a harder task than two nearest neighbours; most of those views share no content with the inputs.
- **GEN3C holds the requested camera; SEVA does not.** The second table scores the in-between frames against the splat at the same poses, since no ground truth exists there.
- **SEVA misses the requested camera.** Its frames match the splat at the same poses at only 14.6 dB: it drifts a few degrees and changes the framing. The splat is the only method that renders the poses exactly.

![Atlas splat (top), SEVA (middle) and LVSM (bottom) at the same four interpolated poses](images/atlas-splat-vs-seva-vs-lvsm.jpg)

*Views between frames 02–03, 07–08, 11–12 and 13–14. Top: Atlas splat. Middle: SEVA. Bottom: LVSM.*

## Difix on the splat renders

| Input | Before | After Difix |
| --- | ---: | ---: |
| Splat renders at the 14 views, full frame | 19.80 dB | 20.03 dB |
| LVSM leave-one-out frames | 14.97 dB | 14.20 dB |

- **Small gain on the splat.** 11 of the 14 views improve and 3 get worse (views 1, 8 and 14); these renders have few artifacts to remove.
- **No added detail on the novel views.** Across the 52 interpolated views it changes pixels by 8/255 on average and leaves gradient energy unchanged (ratio 1.005): it smooths and corrects colour.
- **It hurts LVSM.** Difix expects a geometrically correct render with local artifacts; LVSM's blur is missing information. Its reference view then pulls content toward the neighbouring frame. Run it on a reconstruction you trust, not on a synthesis.

![Atlas splat renders (top) and the same renders after Difix (bottom)](images/atlas-splat-vs-difix.jpg)

*Views between frames 02–03, 07–08, 10–11 and 13–14. Top: Atlas splat render. Bottom: after Difix.*

## GEN3C

GEN3C (`nvidia/GEN3C-Cosmos-7B`, multiview inference) builds a 3D cache from the key images and their depths, renders it at each target pose, and lets a video diffusion model fill the gaps. Each run generates 121 frames at 1280 × 704 with 35 steps, guidance 1 and seed 0.

- **Crop**: the 4:3 views are centre-cropped to 16:9 (960 × 528, then resized), so the top and bottom 13% are not compared.
- **Depth**: the EXR depths of photos 01 and 02 are about 2.3× the pose scale, so each is rescaled by its median ratio to the splat depth; views 03–14 already match.
- **Text prompt off**: the T5 prompt encoder was skipped to avoid its 40 GB checkpoint, so the model gets an empty prompt; camera and 3D-cache conditioning are unchanged.
- **transformer_engine** could not be built, so its normalization, attention and rotary embedding run as equivalent PyTorch ops.

| Test | Inputs | Scored frames | 3D-cache coverage | PSNR | SSIM | LPIPS |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Views 03–14 from photos 01 and 02 | 01 and 02 only, one 121-frame path through all 12 views | 12, against Atlas's views | 10% | 10.0 dB | 0.32 | 0.81 |
| In-betweens of each consecutive pair | The pair's two views, one run per pair | 52 (4 per pair, the same poses as above), against the splat render | 71% | 16.5 dB (16.1 without the duplicate pose 05→06) | 0.56 | 0.38 |

- **The in-betweens are the best synthesized frames so far.** They look like photographs, keep the room's geometry and follow the requested camera; blinds and chair mesh are sometimes sharper than the splat. Remaining errors are hallucinated small objects, texture drift and a different tone. Against the splat at the same poses, GEN3C scores 16.5 dB without any colour fit; SEVA scored 14.6 dB on a square crop.
- **Coverage decides quality.** Across all 64 frames PSNR follows the share of the frame the 3D cache covers (r = 0.84) and falls with rotation per frame (r = −0.58). Pairs range from 13.2 dB (01→02, 121°) to 20.6 dB (11→12, 38° pure rotation).
- **New views from two photos fail.** The one path turns 877° over 121 frames (up to 19.5° per frame), against about 0.3 m over 121 frames in GEN3C's examples. Seven of the 12 target views get no cache coverage, and the frames are smeared and blocky. A separate run per target view would be a fairer test.
- **The in-between scores are agreement with the splat**, not with the real office: no ground truth exists at those poses.

![Atlas splat (left) and GEN3C (right) at four poses between views 09 and 10](images/atlas-splat-vs-gen3c-in-betweens.jpg)

*Views between frames 09 and 10, at 20, 40, 60 and 80% of the way. Left: Atlas splat. Right: GEN3C.*

![PSNR against the splat render rises with the share of the frame the 3D cache covers](images/atlas-gen3c-coverage-vs-psnr.png)

![View 07: Atlas's view, the splat render, and GEN3C from photos 01 and 02 only](images/atlas-gen3c-two-photo-view.jpg)

*View 07 from photos 01 and 02 only. Left: Atlas's view. Middle: splat render. Right: GEN3C.*

## Cost on an A100

| Method | Time |
| --- | --- |
| Atlas splat | Real time |
| LVSM | About 10 s per pair |
| SEVA | About 45 s per pair at 50 steps, plus about 4 min to load the model |
| Difix | About 1.5 s per 576 × 768 image |
| GEN3C | About 23 min per 121-frame run (16–30 min) on an A100 80 GB |

## Why LVSM and SEVA fall short here

- **Baseline**: both learn from video frames a few degrees apart. Most pairs here rotate 37–121°, so the two inputs often barely overlap.
- **Field of view**: both output a square crop of the central 51° of the 64.8° × 50.9° frames.
- **No shared 3D state**: LVSM predicts each view from two images with no common geometry. SEVA generates a consistent clip, but it is not tied to the requested poses.
- **Regression against generation**: LVSM averages the possible views and blurs. SEVA samples one, which stays sharp but can differ from the truth.

## Other wide-baseline methods

The alternatives considered before these tests. Where inputs share no content, any output is a plausible guess, not the real room, and differs between seeds; score such views on consistency across frames and on held-out real photos where views overlap, not on PSNR alone.

| Method | Approach | Status |
| --- | --- | --- |
| Stable Virtual Camera (SEVA), Stability AI, 2025 | Multi-view diffusion from posed inputs to target poses | Tested above; open weights, non-commercial license |
| Difix3D+, NVIDIA, 2025 | One-step diffusion that removes artifacts from 3DGS or NeRF renders | Tested above as a post-processor |
| GEN3C, NVIDIA, 2025 | Renders a 3D cache built from depth, then video diffusion fills the gaps | Tested above; holds the requested camera where views overlap |
| ViewCrafter, 2024 | Video diffusion guided by point-cloud renders | Not tested; same idea as GEN3C |
| CAT3D, Google, 2024 | Multi-view diffusion, then 3D reconstruction | Not released |

Feed-forward splatting models (NoPoSplat, AnySplat, DA3) need overlapping views and fail like LVSM without overlap. Atlas is itself a generative world model, and its splat remains the best result between far views here.

## Next steps

- Rerun GEN3C's two-photo test with one run per target view, and with the text prompt enabled.
- Add GEN3C in-betweens as training views for the splat, with Difix cleaning them first if needed.
- Use Difix in the training loop (Difix3D+ style): fix renders at new poses and add them as training views, rather than only cleaning final renders.
- Score all methods against held-out real photos, not Atlas's generated views: for example, photograph the office from new poses and register them to the splat.
- Try LVSM and SEVA on consecutive cube-face frames from `VID_20260902_113042_00_006`, where baselines are small, to separate the models' limits from this scene's sparse views.
