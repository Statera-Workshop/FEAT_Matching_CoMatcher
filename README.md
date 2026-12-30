# FEAT_Matching_CoMatcher

**PAI-SG Phase 11 `CoMatcher` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| CoMatcher | `representation.local_feature_matching` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.784 | 5 / 5 |

## Method

Two source views are matched to the target together. Reference: mutual nearest neighbours of the same OpenCV SIFT descriptors; minimum = reference.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Zhang et al., CoMatcher: Multi-view collaborative feature matching, CVPR 2025

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: F1 of the matches (3 px) on up to 256 SIFT points per image.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_comatcher` | 0.784 | 0.729 | 0.729 | 0.718 -> 0.285 | pass |
| 778 | `fm_comatcher_s778` | 0.785 | 0.729 | 0.729 | 0.700 -> 0.284 | pass |
| 779 | `fm_comatcher_s779` | 0.783 | 0.729 | 0.729 | 0.707 -> 0.286 | pass |
| 780 | `fm_comatcher_s780` | 0.786 | 0.729 | 0.729 | 0.702 -> 0.285 | pass |
| 781 | `fm_comatcher_s781` | 0.786 | 0.729 | 0.729 | 0.708 -> 0.287 | pass |

All 5 finished seeds: mean 0.785, range 0.783 - 0.786 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 2024770 |
| bs | 32 |
| precision | 0.9658 |
| mutual_nn_precision | 0.8882 |
| gt_matches | 228.0033 |
| simple_reference | 0.7288 |
| train_min | 12.1 |
| peak_vram_gb | 2.11 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_comatcher_model.pth` (8.1 MB), SHA-256 `e2ad139bcbbbf6cad635f2ab0d3de5e83dcd8e6ee9dc98078d906d2a0eceab0f`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model comatcher --name fm_comatcher
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
