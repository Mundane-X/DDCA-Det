# DDCA-Det

A source-only runtime package for **multimodal oriented bounding box (OBB) detection** with DEIM. It includes the training engine, base/pro model architectures, and experiment configurations for **DroneVehicle** and **RGBTDronePerson**.

> This package contains source code and configuration files only. Datasets, pretrained weights, checkpoints, and experiment outputs are not included.

## Features

- RGB and auxiliary-modality image input
- Four-scale multimodal feature fusion
- YOLO-OBB four-point polygon labels
- Base and Pro configuration variants
- Optional Florence2-based VLM integration
- Training and evaluation through a single entry point

## Repository Structure

```text
DEIM_base_pro_runtime/
├── train.py
├── requirements.txt
├── engine/                         # Training and model implementation
├── configs/
│   └── mutilmodality/yaml/         # Base and Pro model architectures
└── configs_easy/                   # Experiment configurations
    ├── dronevehicle/
    │   ├── base.yml
    │   └── pro.yml
    └── rgbtdroneperson/
        ├── base.yml
        └── pro.yml
```

## Installation

Use a Python environment with PyTorch and torchvision installed for your CUDA version, then install the remaining dependencies:

```bash
pip install -r requirements.txt
```

Run all commands from the repository root.

## Dataset Preparation

Each dataset should follow this structure:

```text
dataset_root/
├── data.yaml
├── images/
│   ├── train/
│   └── val/
├── modality_images/
│   ├── train/
│   └── val/
└── labels/
    ├── train/
    └── val/
```

- `images/`: RGB images
- `modality_images/`: paired auxiliary-modality images
- `labels/`: YOLO-OBB text annotations
- Filenames must match across images, modality images, and labels

Each annotation line uses normalized coordinates:

```text
class_id x1 y1 x2 y2 x3 y3 x4 y4
```

Before training, update the dataset paths in the selected YAML file. The packaged configurations use `./datasets/` as their base location.

## Training

### DroneVehicle

```bash
# Base
python train.py -c configs_easy/dronevehicle/base.yml

# Pro
python train.py -c configs_easy/dronevehicle/pro.yml
```

### RGBTDronePerson

```bash
# Base
python train.py -c configs_easy/rgbtdroneperson/base.yml

# Pro
python train.py -c configs_easy/rgbtdroneperson/pro.yml
```

### Resume Training

```bash
python train.py \
  -c configs_easy/dronevehicle/pro.yml \
  -r /path/to/checkpoint.pth
```

## Evaluation

```bash
python train.py \
  -c configs_easy/dronevehicle/pro.yml \
  --test-only \
  -r /path/to/checkpoint.pth
```

## Configuration Notes

- Model architectures are selected through `DEIM_MG.yaml_path`.
- VLM integration is controlled by `DEIM_MG.vlm_enable`.
- When VLM integration is enabled, prepare Florence2-base separately and update `DEIM_MG.vlm_cfg.model_path`.
- The supplied `configs_easy/rgbtdroneperson/pro.yml` preserves its original settings: VLM is disabled and the base model architecture is referenced. Review these fields before starting a VLM-enabled Pro experiment.
- Output directories, batch size, learning rate, and training epochs can be adjusted in each experiment YAML file.

## Acknowledgements

This work builds upon DEIM, D-FINE, RT-DETR, HGNetv2, and Florence2. Please retain the original copyright and license notices in the source code.
