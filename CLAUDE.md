# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Toolkit and project page of "SpaceSense-Bench: A Large-Scale Multi-Modal Benchmark for Spacecraft Perception and Pose Estimation" (IROS 2026, arXiv 2603.09320). The dataset (136 satellites, 74 GB, one `.tar.gz` per satellite) is on Hugging Face, `Alvin16/SpaceSense-Bench`, not gated, CC-BY-NC-4.0. Here: format converters, web visualisers, a scale check, 12 example frames (`data_example/`) and corrected poses for all satellites (`pose_ground_truth_fixed_136sats.zip`). The simulator, the 3D models, the training code and the trained weights of the paper are not included.

## Install and run (from README.md)

```bash
pip install -r requirements.txt            # check_dataset_scale.py also needs pandas
python SpaceSense-Toolkit/convert/airsim_to_semantickitti.py --raw-data data_example --output output/semantickitti \
    --satellite-json SpaceSense-Toolkit/configs/satellite_descriptions.json
python SpaceSense-Toolkit/convert/airsim_to_mmseg.py --raw-data data_example --output output/mmseg
python SpaceSense-Toolkit/convert/airsim_to_yolo.py  --raw-data data_example --output output/yolo
python SpaceSense-Toolkit/visualize/raw_data_web_visualizer.py --raw-data data_example      # port 5001
python SpaceSense-Toolkit/visualize/semantickitti_web_visualizer.py --data-root output/semantickitti  # port 5000
python SpaceSense-Toolkit/visualize/yolo_web_visualizer.py --data-root output/yolo           # port 5001
python -m unittest discover -s tests
```

## Data layout and conventions

`<satellite>/[<satellite>/]<trajectory>/{image,seg,depth,lidar}/<time stamp>.*` and `pose_ground_truth.csv`; 27 trajectories (22 `approach_*`, 5 `orbit_*`), 668 frames per satellite.

- Axes: x forward, y right, z down. Camera: 1024x1024, 50 deg, no distortion.
- `depth` (npz, int32, mm) is the distance along the ray, not z. Background is 10,000,000.
- `seg`: up to four colours per class; the table is repeated in each converter and in the raw visualiser. YOLO classes start at 0, the others at 1.
- `lidar` (.asc, m) is in the LiDAR frame; `p_camera = p_lidar + (0.9, 0, 0)` (`configs/legacy_lidar_camera_calibration_v1.json`). No file is written when there is no return (target beyond 300 m).
- Split by index in `satellite_descriptions.json`: test = 0, 10, ..., 130; validation = 131-135; the rest is training. MMSeg and YOLO converters use lists of names.

## Things to know

- `extract_satellite_name()` (four copies) removes everything up to the first `_`. The released folders have no time stamp, so `ExoMars_TGO` becomes `TGO` and is not found in the lists: 6 of the 14 test and 3 of the 5 validation satellites go to training. `docker/patches/satellite_names.patch` removes only a numeric prefix.
- The target position in `pose_ground_truth.csv` fits the LiDAR frame. For the camera (image and depth) add 0.9 m along x.
- The pose files in `data_example/` are older than the archive of corrected poses and do not match the images.

## Docker

`Dockerfile` (usage in its header) runs `docker/demo/run_demo.sh`: README commands, unit tests, and checks written independently of the toolkit (`check_release.py`: claims about the whole dataset from the pose archive; `check_conversion.py`: converted files, geometry, split; `check_visualizers.py`). It ends with `[demo] RESULT: PASS|FAIL`. As released it prints FAIL, for the reasons above. `FIX_NAMES=1` runs a patched copy.
`docker/Dockerfile.depth` evaluates Depth Anything V2 (Table II d) on unpacked archives.
