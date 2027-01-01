# POSE_Hand_HandPointNet

**PAI-SG Phase 11 `HandPointNet` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| HandPointNet | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.979 | 8 / 8 |

## Method

Points and normals in an oriented bounding box, hierarchical PointNet, fingertip refinement. Reference: the mean pose; minimum 0.30.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Ge et al., Hand PointNet: 3D hand pose estimation using point sets, CVPR 2018

## Results

Data: synthetic articulated hands (no human images, no licensed data); 2,048 fixed test samples.

Value: skill = 1 - MPJPE / MPJPE of the mean pose.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_handpointnet` | 0.979 | 0.000 | 0.300 | 0.190 -> 0.031 | pass |
| 778 | `pp_handpointnet_s778` | 0.980 | 0.000 | 0.300 | 0.193 -> 0.031 | pass |
| 779 | `pp_handpointnet_s779` | 0.980 | 0.000 | 0.300 | 0.195 -> 0.031 | pass |
| 780 | `pp_handpointnet_s780` | 0.980 | 0.000 | 0.300 | 0.194 -> 0.031 | pass |
| 781 | `pp_handpointnet_s781` | 0.980 | 0.000 | 0.300 | 0.191 -> 0.031 | pass |
| 782 | `pp_handpointnet_s782` | 0.980 | 0.000 | 0.300 | 0.198 -> 0.031 | pass |
| 783 | `pp_handpointnet_s783` | 0.979 | 0.000 | 0.300 | 0.191 -> 0.031 | pass |
| 784 | `pp_handpointnet_s784` | 0.980 | 0.000 | 0.300 | 0.194 -> 0.031 | pass |

All 8 finished seeds: mean 0.980, range 0.979 - 0.980 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 776258 |
| bs | 64 |
| simple_reference | 0.0 |
| train_min | 13.5 |
| peak_vram_gb | 1.56 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_handpointnet_model.pth` (3.1 MB), SHA-256 `80f5f42d52cc5976ce9f34ca53c9d50749ca7cd6f39157c75a688e65953c5a25`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model handpointnet --name pp_handpointnet
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
