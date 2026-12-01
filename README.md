# PCB Defect Detection

CMPE 677 project using YOLO11 to detect nine PCB defect classes in the DsPCBSD+ dataset.

## Setup

Python 3.11, Ultralytics 8.4.203, PyTorch 2.6.0. Training was done on a GTX 1660 Ti Max-Q.

```bash
python3.11 -m venv .venv311
source .venv311/bin/activate
python -m pip install --upgrade pip
python -m pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cu118
python -m pip install -r requirements.txt
```

## Dataset

Download [DsPCBSD+](https://doi.org/10.1038/s41597-024-03656-8) in YOLO format and extract it to `data/dspcbsd_raw/Data_YOLO/`. This folder should contain `images/train`, `images/val`, `labels/train`, and `labels/val`.

```bash
python scripts/make_splits.py
```

This creates `data/dspcbsd/data.yaml` and the following splits:

| Split | Images |
| --- | ---: |
| Train | 6,977 |
| Validation | 1,231 |
| Test | 2,051 |

Train and validation are split from the original training set. Test uses the original validation set. Split filenames are stored in `splits/`.

## Training

YOLO11n baseline:

```bash
yolo detect train \
  model=yolo11n.pt data=data/dspcbsd/data.yaml \
  epochs=100 patience=20 imgsz=640 batch=16 \
  optimizer=SGD lr0=0.01 lrf=0.01 seed=0 \
  mosaic=1.0 translate=0.1 scale=0.5 fliplr=0.5 \
  hsv_h=0.015 hsv_s=0.7 hsv_v=0.4 close_mosaic=10 \
  name=y11n_640_baseline
```

Other experiments use the same command with these changes:

| Experiment | Changes |
| --- | --- |
| YOLO11s | `model=yolo11s.pt batch=8 name=y11s_640_baseline` |
| No augmentation | `mosaic=0 translate=0 scale=0 fliplr=0 hsv_h=0 hsv_s=0 hsv_v=0 name=y11n_no_augmentation` |
| Lower learning rate | `lr0=0.001 name=y11n_lr0001` |

The configurations used for the completed runs are saved in `results/*/args.yaml`.

## Evaluation

```bash
yolo detect val model=runs/detect/y11n_640_baseline/weights/best.pt data=data/dspcbsd/data.yaml split=test imgsz=640
yolo detect val model=runs/detect/y11s_640_baseline/weights/best.pt data=data/dspcbsd/data.yaml split=test imgsz=640
```

### Validation results

| Model | mAP50 | mAP50-95 |
| --- | ---: | ---: |
| YOLO11n | 0.850 | 0.514 |
| YOLO11s | 0.846 | 0.511 |
| YOLO11n, no augmentation | 0.688 | 0.395 |
| YOLO11n, LR 0.001 | 0.826 | 0.493 |

### Test results

| Model | Precision | Recall | mAP50 | mAP50-95 |
| --- | ---: | ---: | ---: | ---: |
| YOLO11n | 0.829 | 0.783 | 0.843 | 0.504 |
| YOLO11s | 0.813 | 0.802 | 0.847 | 0.506 |

Full metrics and training plots are in `results/`. Model weights and datasets are not committed.

## Dataset note

No exact file duplicates were found across splits. Two near-duplicate train/validation pairs were identified during visual review. The near-duplicate check was not exhaustive.
