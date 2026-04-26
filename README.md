# Road Risk Detection

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-TorchVision-ee4c2c?style=flat-square&logo=pytorch)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Road%20Risk-green?style=flat-square)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-f37626?style=flat-square&logo=jupyter)
![OpenCV](https://img.shields.io/badge/OpenCV-Image%20%26%20Video-5c3ee8?style=flat-square&logo=opencv)

This repository contains a notebook-based computer vision project for estimating road risk from urban driving scenes. It combines pretrained semantic segmentation and object detection models from `torchvision`, applies a custom risk-scoring function, and exports visual, tabular, video, and GPS-linked outputs.

The current codebase is centered around [ML Project.ipynb](./ML%20Project.ipynb), with generated artifacts already included in the repository.

## Project Scope

The notebook covers three related workflows:

1. Cityscapes image analysis using 5 pretrained models.
2. Driving-video frame risk scoring and overlay generation.
3. KITTI GPS-linked risk mapping for a driving sequence.

## Models Used

Semantic segmentation models:

- `deeplabv3_resnet101`
- `fcn_resnet50`
- `lraspp_mobilenet_v3`

Detection models:

- `fasterrcnn_resnet50_fpn`
- `maskrcnn_resnet50_fpn`

## Risk Scoring Logic

Risk is computed from detected road hazards and normalized to a `0-100` scale.

Hazard classes:

- `person`
- `bicycle`
- `motorcycle`
- `car`
- `bus`
- `truck`

Main scoring ingredients used in the notebook:

- Hazard presence/weight score `H`
- Proximity score `P` based on detected box height
- ROI occupancy score `O` inside a lower-center road region

Notebook defaults:

- Confidence threshold: `0.25`
- Minimum box area fraction: `0.005`
- ROI fraction: `top=0.60`, `bottom=1.0`, `left=0.20`, `right=0.80`
- Score weights: `alpha=1.0`, `beta=0.8`, `gamma=1.0`

## Data Sources Expected By The Notebook

The notebook is written for Google Colab and expects data under Google Drive paths similar to:

- `cityscapes/leftImg8bit`
- `cityscapes/gtFine`
- `driving50/bdd100k/videos/train`
- KITTI image and OXTS/GPS folders

The exported files in this repo were produced from those external datasets. The raw datasets are not included here.

## Outputs Included In This Repository

### Root-level result files

- [cityscapes_5model_results.csv](./cityscapes_5model_results.csv): combined per-image model results for Cityscapes (`200` data rows across segmentation summaries and detection risk scores)
- [image_risk_distribution.csv](./image_risk_distribution.csv): detector-level image risk scores (`200` data rows)
- [video_frame_risk_scores.csv](./video_frame_risk_scores.csv): per-frame video risk scores (`150` data rows)
- [video_risk_summary.csv](./video_risk_summary.csv): summary stats for `5` driving videos
- [kitti_2011_09_26_drive_0013_sync_gps_risk.csv](./kitti_2011_09_26_drive_0013_sync_gps_risk.csv): KITTI frame-level risk joined with GPS/OXTS data (`72` data rows)
- [kitti_geo_risk_map.html](./kitti_geo_risk_map.html): interactive geo-risk map for the KITTI drive

### Visual outputs

- [outputs/images/example_risk_overlay.png](./outputs/images/example_risk_overlay.png): sample risk overlay image
- [outputs/images/fasterrcnn_resnet50_fpn_panels/fasterrcnn_resnet50_fpn_2x3_grid.png](./outputs/images/fasterrcnn_resnet50_fpn_panels/fasterrcnn_resnet50_fpn_2x3_grid.png): Faster R-CNN step-by-step visualization panel
- [outputs/images/maskrcnn_resnet50_fpn_panels/maskrcnn_resnet50_fpn_2x3_grid.png](./outputs/images/maskrcnn_resnet50_fpn_panels/maskrcnn_resnet50_fpn_2x3_grid.png): Mask R-CNN step-by-step visualization panel
- `outputs/videos/*.png`: sampled frame overlays
- [outputs/videos/00c87627-b7f6f46c_fasterrcnn_resnet50_fpn_risk_overlay.mp4](./outputs/videos/00c87627-b7f6f46c_fasterrcnn_resnet50_fpn_risk_overlay.mp4): generated overlay video

## Snapshot Of Current Results

- Average image risk with `fasterrcnn_resnet50_fpn`: `56.79`
- Average image risk with `maskrcnn_resnet50_fpn`: `56.56`
- Video summaries were generated for `5` videos using up to `150` frames each
- The notebook uses `FRAME_STEP=3` for exported video scoring sections and `FRAME_STEP=2` for the KITTI sequence pass

Example values from [video_risk_summary.csv](./video_risk_summary.csv):

| video | num_frames_used | mean_risk | max_risk | std_risk |
|---|---:|---:|---:|---:|
| `00c87627-b7f6f46c.mov` | 150 | 75.98 | 100.00 | 11.85 |
| `00c50078-6298b9c1.mov` | 150 | 74.29 | 100.00 | 15.71 |
| `00ccf2e8-f8c69860.mov` | 150 | 54.86 | 100.00 | 27.04 |

## Repository Structure

```text
road-risk-detection/
├── ML Project.ipynb
├── cityscapes_5model_results.csv
├── image_risk_distribution.csv
├── video_frame_risk_scores.csv
├── video_risk_summary.csv
├── kitti_2011_09_26_drive_0013_sync_gps_risk.csv
├── kitti_geo_risk_map.html
└── outputs/
    ├── images/
    └── videos/
```

## Environment And Dependencies

The notebook imports these main libraries:

- `torch`
- `torchvision`
- `opencv-python`
- `numpy`
- `pandas`
- `matplotlib`
- `Pillow`
- `folium`
- `branca`
- `tqdm`
- `jupyter`

Example install command:

```bash
pip install torch torchvision opencv-python numpy pandas matplotlib pillow folium branca tqdm jupyter
```

## How To Run

1. Open [ML Project.ipynb](./ML%20Project.ipynb) in Jupyter or Google Colab.
2. Update dataset paths if your Drive or local directory layout differs from the hardcoded notebook paths.
3. Run the setup and model-loading cells.
4. Run the Cityscapes, video-risk, and KITTI mapping sections as needed.

## Notes And Limitations

- This repo is notebook-first; it is not yet packaged as reusable Python modules or CLI scripts.
- Several paths in the notebook are hardcoded for Google Drive and Colab.
- The included outputs are reproducibility artifacts, but the original raw datasets must be obtained separately.
- Because the pipeline relies on pretrained generic `torchvision` models, the risk score is heuristic rather than a trained end-to-end safety model.
