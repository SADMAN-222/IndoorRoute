# 🤖 Model Training Guide

## Model: YOLOv8s

**YOLOv8s** (You Only Look Once, Version 8 — Small variant) was selected for its:
- High accuracy on small, densely packed objects
- Real-time inference capability
- Efficient architecture suitable for constrained environments
- Single-pass multi-class detection

---

## Dataset

### Classes

| Class ID | Class Name | Description |
|----------|-----------|-------------|
| 0 | `door` | Room entry/exit doors |
| 1 | `stair` | Staircase symbols on floor plan |
| 2 | `lift` | Elevator/lift symbols |

### Dataset Structure

```
dataset/
├── images/
│   ├── train/        # Training images
│   ├── val/          # Validation images
│   └── test/         # Test images
├── labels/
│   ├── train/        # YOLO format .txt labels
│   ├── val/
│   └── test/
└── classes.txt       # Class names
```

### YOLO Label Format

Each `.txt` label file contains one row per object:

```
<class_id> <center_x> <center_y> <width> <height>
```

All values are normalized between 0 and 1 relative to image dimensions.

**Example:**
```
0 0.423 0.315 0.048 0.062    # door
1 0.712 0.158 0.091 0.087    # stair
2 0.889 0.502 0.055 0.073    # lift
```

---

## Annotation Process

Annotations were created using **LabelImg**:

```bash
# Install LabelImg
pip install labelImg

# Launch
labelImg
```

**Annotation Steps:**
1. Open image directory in LabelImg
2. Draw bounding boxes around: doors, stairs, lifts
3. Assign correct class label
4. Save in YOLO format
5. Repeat for all floor plan images

> 📸 See `screenshots/annotation-tool.png` for annotation interface reference.

---

## Dataset Configuration (`data.yaml`)

```yaml
path: ./dataset
train: images/train
val: images/val
test: images/test

nc: 3
names: ['door', 'stair', 'lift']
```

---

## Training

### Training Script

```python
from ultralytics import YOLO

# Load base model
model = YOLO('yolov8s.pt')

# Train
results = model.train(
    data='dataset/data.yaml',
    epochs=1000,
    imgsz=640,
    batch=16,
    name='indoorroute_v1',
    device=0          # GPU (use 'cpu' if no GPU)
)
```

### Run via CLI

```bash
python scripts/train.py --data dataset/data.yaml --epochs 1000 --batch 16
```

Or using Ultralytics CLI directly:

```bash
yolo detect train data=dataset/data.yaml model=yolov8s.pt epochs=1000 imgsz=640
```

---

## Training Outputs

After training, the following are saved to `runs/detect/indoorroute_v1/`:

| Output | Description |
|--------|-------------|
| `weights/best.pt` | Best performing model weights |
| `weights/last.pt` | Final epoch weights |
| `confusion_matrix.png` | Class-wise prediction matrix |
| `F1_curve.png` | F1 score vs confidence curve |
| `PR_curve.png` | Precision-Recall curve |
| `R_curve.png` | Recall vs confidence curve |
| `results.csv` | Training metrics per epoch |
| `val_batch*.jpg` | Sample validation predictions |

---

## Key Training Metrics

| Metric | Value |
|--------|-------|
| Overall mAP@0.5 | **0.773** |
| Overall F1 Score | **0.81** @ confidence 0.111 |
| Stairs AP | **0.995** |
| Lifts AP | **0.995** |
| Door AP | **0.328** |
| Best Recall (all classes) | **0.87** @ confidence 0.000 |

---

## Running Inference

```python
from ultralytics import YOLO

model = YOLO('model/best.pt')

results = model.predict(
    source='floor_plans/ground_floor.png',
    save=True,
    conf=0.25
)

for r in results:
    for box in r.boxes:
        print(f"Class: {r.names[int(box.cls)]}, Confidence: {box.conf:.2f}")
        print(f"BBox: {box.xywhn}")  # normalized cx, cy, w, h
```

---

## Post-Detection CSV Output

After detection, results are structured into `detected_nodes.csv`:

```csv
class_id,class_name,yolo_x_center,yolo_y_center,yolo_width,yolo_height,pixel_x,pixel_y,room_number
0,door,0.423,0.315,0.048,0.062,1395,787,101
1,stair,0.712,0.158,0.091,0.087,2349,395,stair_1
2,lift,0.889,0.502,0.055,0.073,2933,1255,lift_1
```

---

## Improving Detection Accuracy

Known limitation: door detection accuracy is lower due to symbol variability in floor plans.

**Recommended improvements:**
- Add more annotated images with varied door symbol styles
- Apply data augmentation (rotation, brightness, scale jitter)
- Implement multi-scale detection heads
- Use post-processing NMS tuning to reduce false positives
