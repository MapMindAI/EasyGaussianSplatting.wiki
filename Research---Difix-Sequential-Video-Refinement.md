# Research - Difix Sequential Video Refinement

Restoring a video rendered from a 3DGS splat with NVIDIA [Difix](https://github.com/nv-tlabs/Difix3D) (`nvidia/difix_ref`), one frame at a time. Each frame is guided by an earlier *enhanced* frame used as the reference ([PR #92](https://github.com/MapMindAI/EasyGaussianSplatting/pull/92), [`video_refinement/difix_sequential.py`](https://github.com/MapMindAI/EasyGaussianSplatting/blob/difix-sequential-video/video_refinement/difix_sequential.py)).

**Result: feeding enhanced frames back as the reference makes Difix invent detail that builds up over time; it does not stabilize the video.** On a slow 60 Hz clip, Difix changes frame 0 by 8.8 levels (mean absolute difference, 8-bit). By frame 10 the change is 18.6, and it stays around 20 for the next 140 frames. The output is 1.8× as sharp as the render, with tiled pavement, leaf patterns, wavy sky streaks and new figures that the render does not contain. Flicker is 2.5× the render's. On the 10 Hz clip, the camera moves about 6% of the frame width per frame, so the reference keeps changing and the build-up is milder (7.6 levels on average, 1.2× sharpness, flicker 1.3× the render's). It still peaks at 19 levels where the render is blurry: a glass façade gets invented window grids.

**Optical-flow keyframes change little at 10 Hz.** The camera moves past the 5%-of-width threshold almost every frame, so the keyframe is replaced every 2 frames (median). The two runs differ by only 2.5 levels on average. The one long hold (frames 42–62) slows the build-up, but at the end it carries building texture into the white fade-out, which the sequential run keeps clean.

## Setup

| | |
| --- | --- |
| Source | `raw_360.mp4`, a 7680×3840 equirectangular render at 60 Hz, cut to front pinhole views with FFmpeg `v360` (commands in [doc/video_refinement.md](https://github.com/MapMindAI/EasyGaussianSplatting/blob/difix-sequential-video/doc/video_refinement.md#test-videos)) |
| 1080p clip | 1920×1080, 90° horizontal FOV, 60 Hz; frames 300–599 (5–10 s) of the full video; 300 frames |
| 10 Hz clip | 2048×2048, 90°×90° FOV, first 30 s at 10 Hz; 300 frames, starting and ending in a white fade (frames 0–10 and 272–299) |
| Model | `nvidia/difix` for frame 0, `nvidia/difix_ref` for every later frame; prompt `remove degradation`, one step at timestep 199, guidance 0, float32, seed 42 reseeded every frame |
| Processing size | 1024×576 for the 1080p clip, 768×768 for the 10 Hz clip; Lanczos resize in and back out, as in `Difix.sample` |
| GPU | NVIDIA A100 80GB PCIe, torch 2.9.1 + CUDA 12.8, diffusers 0.25.1, Difix3D `c76edc5` |

| Run | Clip | Reference |
| --- | --- | --- |
| `difix_sequential_1080p_5s` | 1080p | Previous enhanced frame: `O_t = Difix_ref(I_t, O_{t-1})` |
| `difix_sequential_10hz_30s` | 10 Hz | Previous enhanced frame |
| `difix_sequential_keyframes_10hz_30s` | 10 Hz | Last enhanced keyframe. A new keyframe starts once the mean DIS optical flow from the keyframe's original to `I_t` reaches 5% of the width; that frame uses the previous enhanced frame. 135 keyframes in 300 frames |

`I_t`, the original render frame, is always the main input. No independent-frame run (`O_t = Difix(I_t)` without a reference) was made, so these runs show how much the output drifts, not whether the reference beats no reference.

### Metrics

All metrics are computed per frame, on frames downscaled to 960×540 (1080p) or 512×512 (10 Hz):

- **Change**: mean |enhanced − original| in 8-bit levels. This measures how far Difix moves away from the render.
- **Sharpness ratio**: variance of the Laplacian, enhanced over original. Above 1 means added high-frequency detail.
- **Flicker**: frame `t−1` warped onto frame `t` with DIS optical flow computed on the *originals*, then the mean |frame `t` − warped frame `t−1`|. Computed for the original and for each enhanced run, so the render's own flow error is the baseline.

For the 1080p run, the originals are the left half of `side_by_side.mp4` (CRF 12). For the 10 Hz runs, they are decoded from the input video.

## 1080p, 60 Hz: detail builds up

![Change, sharpness ratio and flicker per frame for the 1080p run](images/difix-1080p-per-frame.png)

*Change rises from 8.8 to about 20 levels within 10 frames and stays there while the camera barely moves (0.5 px/frame until frame 140). Sharpness reaches 1.8–2.3× the original. After a fast turn at frame 150, the change slowly falls, and by frame 260 the output is back near the render (5–6 levels, sharpness 1.0).*

![The same 480 px window at frames 0, 10, 75 and 140, original and enhanced](images/difix-1080p-accumulation.jpg)

*At frame 0 (Difix without a reference), the output is a mild sharpening of the render. From frame 10 on, each enhanced frame is the next frame's reference, and Difix copies and amplifies its own detail. The tree turns into a leaf pattern, the pavement turns into blue-grey tiles, the roof gains dark grooves, and the figure under the pavilion is redrawn differently in every crop.*

![Frames 75 and 299, original and enhanced](images/difix-1080p-full-frames.jpg)

*Frame 75: the whole frame is restyled, with oversaturated colour, tiled pavement, star-burst highlights and streaks in the sky. Frame 299: after the camera has moved to a new view, the output is close to the render again.*

![Frames 143 and 144, original and enhanced](images/difix-1080p-flicker.jpg)

*The frames with the most flicker relative to the render: during the turn at frame 143–150, shop signs and text are redrawn differently from one frame to the next.*

| 1080p run | Original | Enhanced |
| --- | ---: | ---: |
| Change (mean, levels) | — | 16.8 (frame 0: 8.8) |
| Sharpness ratio (mean) | 1 | 1.82 |
| Flicker (mean, levels) | 1.8 | 4.4 (2.5×) |
| Mean colour shift, frames 10–100 (R, G, B) | — | (−0.5, +1.3, +4.8) |

## 10 Hz: sequential and keyframe references

![Change, sharpness ratio and flicker per frame for the two 10 Hz runs](images/difix-10hz-per-frame.png)

*Frames 13–270, without the white fades. The two runs match except at frames 60–100 and 230–270. Change peaks where the render is blurry and the camera is close to a surface (frames 60–100: roof; 230–270: glass tower). Flicker is close to the render's, except on those same stretches.*

| 10 Hz, frames 13–270 | Original | Sequential | Keyframe |
| --- | ---: | ---: | ---: |
| Change (mean / max, levels) | — | 7.6 / 19.3 | 7.3 / 18.9 |
| Sharpness ratio (mean) | 1 | 1.23 | 1.21 |
| Flicker (mean, levels) | 4.9 | 6.4 (1.3×) | 6.4 (1.3×) |
| Keyframes | — | every frame | 110 in 258 frames; median hold 2 frames, longest 20 (frames 42–62) |

The two runs differ most on frames 72–87, by up to 12.5 levels. The sequential run reaches higher change and sharpness there (up to 16 levels and 2.2×). The keyframe run reaches it about 10 frames later, once its keyframe is replaced.

![Frame 86: original, sequential and keyframe crops of the roof](images/difix-10hz-frame-86.jpg)

*Frame 86, where the runs differ most. The render is motion-blurred. Both runs reconstruct roof tiles, but different ones: the sequential run adds bright speckles, and the keyframe run gives smoother, rounder tiles. Neither matches the render's structure exactly.*

![Frame 275: original, sequential and keyframe crops of a glass tower](images/difix-10hz-frame-275.jpg)

*Frame 275, which has the largest change in both runs. The render shows a blurry glass façade with vertical mullions. Both runs invent a dense window grid with dark panes.*

![Frame 299, levels 200–255 stretched: original, sequential and keyframe](images/difix-10hz-frame-299-stretched.jpg)

*Last frame, a white fade. The sequential run stays white: it changes the fade frames 290–299 by 2.0 levels on average. In the keyframe run, a uniform current frame does not trigger a new keyframe: only a uniform keyframe does, and DIS reports little motion towards a blank frame. So the last keyframe, with building texture, is kept, and its pattern shows through (5.1 levels).*

## Performance

| Run | Processing size | Time per frame | FPS | Peak memory allocated / reserved |
| --- | --- | ---: | ---: | ---: |
| 1080p | 1024×576 | 1.59 s | 0.63 | 11.6 / 15.4 GB |
| 10 Hz sequential | 768×768 | 1.85 s | 0.54 | 11.6 / 15.4 GB |
| 10 Hz keyframe | 768×768 | 1.83 s | 0.55 | 11.6 / 15.4 GB |

Times are for one A100 in float32, batch 1, and exclude model loading. At this speed, the full 3,614-frame 60 Hz video would take about 1.6 h.

## Remaining problems and next steps

- **Build-up through the reference.** Difix treats the reference as ground truth, so detail it invented in one frame is copied and amplified in the next. This is strongest when consecutive frames are nearly identical. A reference that never passes back through Difix would break the loop, for example the original render or a fixed set of sharp real photos.
- **No independent baseline yet.** A run with `O_t = Difix(I_t)` and no reference on the same clips is needed to say whether the reference helps flicker at all.
- **Keyframes at 60 Hz untested.** At 10 Hz the threshold is crossed almost every frame. The 1080p clip, at 0.5 px/frame, is where held keyframes would differ most from the sequential reference, and where the build-up is worst.
- **Keyframe rule on fades.** A uniform *current* frame should also start a new keyframe, so that texture from an old keyframe does not leak into blank frames.
- **Invented content.** Text, figures, window grids and pavement patterns are not in the render. As a post-process for a splat render, Difix needs a reference whose content is trustworthy.
