# ⚙️ Setup Guide

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Python | 3.8+ | Required |
| pip | Latest | Required |
| CUDA (optional) | 11.x+ | Strongly recommended for training |
| Android Studio | Latest | For mobile app only |
| AutoCAD / DWG viewer | Any | For initial floor plan export |

---

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/IndoorRoute.git
cd IndoorRoute
```

---

## 2. Python Environment Setup

It's recommended to use a virtual environment:

```bash
# Create virtual environment
python -m venv venv

# Activate (Linux/Mac)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### `requirements.txt` contents:

```
ultralytics>=8.0.0
opencv-python>=4.8.0
torch>=2.0.0
torchvision>=0.15.0
numpy>=1.24.0
pandas>=2.0.0
Pillow>=9.5.0
matplotlib>=3.7.0
scikit-learn>=1.3.0
labelImg>=1.8.6
```

---

## 4. Download Model Weights

Download the pre-trained `best.pt` weights and place them in the `/model` directory:

```bash
mkdir -p model
# Place best.pt inside /model/
```

> If retraining from scratch, see [Model Training Guide](model-training.md).

---

## 5. Prepare Floor Plan Images

1. Export your DWG floor plan as a **high-resolution PDF** from AutoCAD.
2. Convert PDF to PNG at **3300×2500 px** resolution:

```bash
python scripts/preprocess.py --input floor_plans/ground_floor.pdf --output floor_plans/ground_floor.png
```

This will also automatically generate:
- Grayscale version for detection
- Edge-enhanced version for visualization

---

## 6. Run Object Detection

```bash
python scripts/detect.py \
  --source floor_plans/ground_floor.png \
  --weights model/best.pt \
  --save-csv \
  --output data/detected_nodes.csv
```

---

## 7. Build Navigation Graph

```bash
python scripts/build_graph.py \
  --nodes data/detected_nodes.csv \
  --output data/graph_edges.csv
```

---

## 8. Run Pathfinding

```bash
python scripts/navigate.py \
  --nodes data/detected_nodes.csv \
  --edges data/graph_edges.csv \
  --start "main_gate" \
  --end "room101" \
  --floor-plan floor_plans/ground_floor.png \
  --output output/route.png
```

---

## 9. Run Full Pipeline

```bash
python pipeline.py \
  --floor-plan floor_plans/ground_floor.png \
  --start "main_gate" \
  --end "room101" \
  --output output/route.png
```

---

## 10. Android App Setup

See [Mobile App Documentation](mobile-app.md) for detailed Android Studio setup and backend server configuration.

---

## Directory Setup Checklist

```
✅ IndoorRoute/ cloned
✅ Python venv activated
✅ requirements.txt installed
✅ model/best.pt placed
✅ floor_plans/ contains PNG images
✅ data/ directory exists (auto-generated)
✅ output/ directory exists (auto-generated)
```

---

## Common Issues

| Issue | Fix |
|-------|-----|
| `ModuleNotFoundError: ultralytics` | Run `pip install ultralytics` |
| CUDA out of memory | Reduce batch size in training config |
| Low detection accuracy | Ensure image resolution is 3300×2500px |
| Empty `detected_nodes.csv` | Check model weights path and image format |
| Android app can't connect | Ensure backend server IP is correctly set in `app/config.java` |
