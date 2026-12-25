# Development - FlexGlue Matching

[FlexGlue](https://github.com/cvg/FlexGlue) matches keypoints between two images, like LightGlue. The mapping pipeline can use it instead of LightGlue, after LightGlue, or to add images that a finished map left out ([PR #104](https://github.com/MapMindAI/EasyGaussianSplatting/pull/104), [PR #105](https://github.com/MapMindAI/EasyGaussianSplatting/pull/105)).

**In short:** LightGlue stays the default. On ordinary captures both give the same map, and LightGlue matches about 4 times faster. FlexGlue is for hard links, such as joining ground-level and aerial videos.

| Situation | Use |
| --- | --- |
| Ordinary capture with good overlap | `--matcher lightglue` (default) |
| Some images end up with few points | `--matcher merged`: FlexGlue only on the pairs LightGlue fails |
| Whole videos are missing from the map | `scripts/remap_unregistered.sh` after the mapping |
| Comparing the matchers | `--matcher flexglue` |

## How it differs from LightGlue

| | LightGlue | FlexGlue |
| --- | --- | --- |
| Compares | The keypoints' own descriptors | Dense features of both whole images, read at the keypoints |
| Keypoint detector | The one it was trained for, here SuperPoint | Any; the pipeline keeps SuperPoint |
| Models | One, run per pair | A descriptor with a DINOv3 backbone, run per image, and a matcher, run per pair |

## 1. General performance

Same SuperPoint keypoints (up to 512 per image), same 8,223 image pairs, same Triton server. The capture is a 51 s walk with 618 images.

| | LightGlue | FlexGlue |
| --- | ---: | ---: |
| Pairs passing the geometry check | **6,263** | 5,536 |
| Of those, rejected later for inconsistent rotation | 2,271 (36%) | **752 (14%)** |
| Matches wrong by more than 5° | 7.7% | **2.4%** |
| Pairs per second | **29** | 6.6 |
| Matching time | **about 5 min** | about 21 min |

FlexGlue links fewer pairs, but a larger share of its links are right. It also costs more to run:

- **Two models:** a descriptor, run once per image, and a matcher, run once per pair. Together they are 281 MB.
- **Matcher time per pair:** 1.7 s with TensorRT and 5.3 s with ONNX on a GTX 1650 Ti. LightGlue takes about 0.03 s there.
- **Memory and network:** the pipeline keeps about 1 GB of image features and sends about 8 MB per pair to Triton.

## 2. Mapping results: little difference

**Walk**, 51 s and 618 images:

| | LightGlue | FlexGlue |
| --- | ---: | ---: |
| Registered images | 618 | 618 |
| Camera position difference from LightGlue, median | – | 5.0 mm |
| 3D points | 19,783 | 23,483 |
| Reprojection error | 1.33 px | 1.41 px |
| Matching time | about 5 min | about 21 min |

**Nine drone videos**, 5,976 images:

| | LightGlue | Merged | FlexGlue |
| --- | ---: | ---: | ---: |
| Registered images | 3,132 | 3,132 | 3,132 |
| Camera position difference from LightGlue, median | – | 2.1 mm | 5.2 mm |
| 3D points | 100,197 | 106,018 | 108,187 |
| Points where every view agrees within 4 px | 53,587 | 53,639 | 54,128 |
| Images with under 50 points | 258 | 236 | 207 |
| Reprojection error | 1.55 px | 1.56 px | 1.52 px |
| GPS error, horizontal RMS | 0.68 m | 0.68 m | 0.68 m |
| Matching time, rough | up to 35 min | up to 1 h 26 min | up to 5 h 20 min |

- **Camera poses are the same in practice.** Running LightGlue twice on the walk already moves the cameras by 2.8 mm.
- **The extra points are mostly weak.** On the nine videos, 73% of FlexGlue's extra points are seen from only two panoramas, and it has only 1% more points that every view agrees on.
- **Merged is the cheaper way to help weak images.** It recovers about 40% as many of them as FlexGlue, in about a quarter of the time.
- **Cleaner matches did not give a better map**, because these captures overlap enough for the mapping step to discard LightGlue's wrong pairs.

## 3. Where FlexGlue helps: joining maps far apart

The nine videos show one garden from two heights: four at about 5 m, and five aerial ones at 30–40 m. In the normal mapping, neither matcher registered the aerial videos. That was not the matchers' fault: only 39 of about 22,800 retrieval pairs even linked the two heights, and 38 of those were mostly sky.

`scripts/remap_unregistered.sh` matches every unregistered image against its 3 most similar registered images. We ran both matchers on the same 8,532 pairs:

| | LightGlue | FlexGlue |
| --- | ---: | ---: |
| Pairs passing the geometry check | 314 | 67 |
| Of those, consistent with the joined map (under 12 px) | 21 (7%) | **65 (97%)** |

**A LightGlue link here is usually wrong; a FlexGlue link is almost always right.** The joined map was built from FlexGlue's links, which favours it slightly, but the wrong LightGlue pairs are typically off by 186 px.

Green matches fit the joined map; red ones do not. "Verified" is the number passing the geometry check, where a pair needs 15.

![Lakeside trees: LightGlue fails, FlexGlue links the pair](images/flexglue-lightglue-vs-flexglue-1.jpg)

![Pavilion seen from the water and from above: LightGlue fails](images/flexglue-lightglue-vs-flexglue-4.jpg)

![Pavilion partly hidden by trees: LightGlue fails](images/flexglue-lightglue-vs-flexglue-3.jpg)

![An easier pair: both work, but LightGlue adds many wrong matches](images/flexglue-lightglue-vs-flexglue-2.jpg)

### The joined map

The links alone were not enough. With 67 pairs between two parts of thousands of images, global mapping made the aerial part about 2.7 times too small. So the script goes on to:

1. Take the linking matches whose keypoints both have a 3D point.
2. Find the scale, rotation and position that the largest number of them agree on, at least 15 distinct points. Here 91 of 240 agreed. A part without such agreement is left out.
3. Triangulate the whole map again and run bundle adjustment.

| | Original map | Global mapping only | With the join |
| --- | ---: | ---: | ---: |
| Registered images | 3,132 | 5,976 | **5,976** |
| GPS error, horizontal RMS | 0.68 m | 17.0 m | **0.84 m** |

GPS was not used to join the parts. It only aligns the finished map and checks it.

![Side view before and after the join: 5 m part in blue, aerial part in orange](images/flexglue-before-after-join.jpg)

![The joined map, with the 67 FlexGlue links in pink](images/flexglue-map-with-links.jpg)

![The joined map from above](images/flexglue-map-top-view.jpg)

The join kept the shape of the 5 m part within 2 cm and that of the aerial part within 4 cm. Global mapping and the join took 13 minutes.

### Limits

- **Few pairs link:** 67 of 8,532, mostly around one part of the lake. Only 84 of 259,518 points are seen from both heights.
- **About 2.4 m of disagreement with GPS** remains between the two parts. It could be GPS bias between flights or error in the join.
- **LightGlue might also have worked with the join step.** Its few correct links agree on nearly the same scale (2.62, against 2.68 from FlexGlue and 2.66 from GPS). We have not run a full mapping with its links, which would include hundreds of wrong ones.
- **One scene only**, and no splat has been trained on the joined map yet.
- **Not run in one go:** the matching ran on one machine, and the mapping and join on another with those matches.

## 4. How to run it

Until PR #104 is merged, use the `flexglue-matching` branch. The models are in the EasyTensorRT submodule, in Git LFS:

```bash
git submodule update --init third_party/EasyTensorRT
git -C third_party/EasyTensorRT lfs pull
```

Run the scripts inside the container. `--triton-url` sends the matching to a Triton server; without it, or `TRITON_URL`, the models run in-process. To start a server, see [Serving the models](https://github.com/MapMindAI/EasyGaussianSplatting/blob/flexglue-matching/doc/panorama_mapping.md#serving-the-models).

**Choose the matcher for a new mapping:**

```bash
scripts/run_panorama_mapping.sh <workspace> --matcher merged --triton-url <host>:<port>
```

Pairs already in `database.db` are kept, whichever matcher made them. To compare matchers, copy the workspace before its matching stage.

**Add the images a finished map left out:**

```bash
scripts/remap_unregistered.sh <workspace> --triton-url <host>:<port>
```

- Pass the same `--frame-rate` as the mapping, if it was not the default 2.
- Run it before generating depths, whose scale follows the map.
- The old map is copied to `sparse_backup_<time>/`. If nothing can be joined, the map is left as it is.
- An interrupted run can be started again.
- To run it again after it replaced the map, first restore the backup: `0/` into `sparse/0/`, and `local_to_world.json`. Pairs that failed are then matched again.

## 5. Checking a joined map

**A full count of registered images does not mean the map is right**: the wrongly scaled map above registered all 5,976. Check these instead:

| Where | Good sign | From the run above |
| --- | --- | --- |
| Log: `Placed … images at scale …` | Printed for each added part, with well over 15 points agreeing | 2,844 images, 91 of 240 points |
| Log: `Left out … frames in … parts` | Not printed | Not printed |
| `horizontal_residual_rms_metres` in `local_to_world.json` | Close to the value in the backup | 0.84 m, against 0.68 m |

The last check needs GPS. Without it, look at the map from the side, as in the picture above: the ground of both parts should line up.

If no pair links the parts, raise `--num-retrieval` above 3. If that fails too, record a video that climbs from one height to the other, so the overlap is gradual. We have tested neither.
