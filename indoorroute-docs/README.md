<div align="center">

# 🗺️ IndoorRoute

### Deep Learning Based Indoor Maps Construction from Floor Plans

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=for-the-badge)](https://ultralytics.com)
[![Android](https://img.shields.io/badge/Android-Java-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**An intelligent, hardware-independent indoor navigation system that automatically converts architectural floor plans into navigable maps using deep learning and graph-based pathfinding.**

[📖 Documentation](#documentation) • [🚀 Getting Started](#getting-started) • [📊 Results](#results--performance) • [📱 Mobile App](#mobile-application) • [👥 Team](#team)

---

![IndoorRoute Banner](screenshots/banner.png)
> *Route visualization overlaid on East West University floor plan*

</div>

---

## 📌 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Results & Performance](#results--performance)
- [Mobile Application](#mobile-application)
- [Project Structure](#project-structure)
- [Team](#team)
- [Supervisor](#supervisor)
- [License](#license)

---

## Overview

Indoor navigation is a critical challenge in modern campuses and public buildings. Unlike outdoor environments where GPS is reliable, indoor spaces suffer from signal attenuation and multipath effects. **IndoorRoute** solves this by:

- Automatically processing **DWG/CAD architectural floor plans** into navigable indoor maps
- Using **YOLOv8s deep learning** to detect doors, stairs, and lifts
- Building a **weighted spatial graph** from detected elements
- Computing **shortest paths** using Dijkstra's algorithm
- Delivering routes through an **Android mobile application**

No BLE beacons. No Wi-Fi triangulation hardware. No costly infrastructure.

> 🏫 Developed as a BSc Capstone Project at **East West University**, Dhaka, Bangladesh (August 2025)

---

## Features

| Feature | Description |
|---|---|
| 🏗️ Floor Plan Processing | DWG → PDF → high-resolution PNG pipeline |
| 🤖 Object Detection | YOLOv8s detects doors, stairs, lifts in real-time |
| 🕸️ Graph Construction | Spatial navigation graph with Euclidean edge weights |
| 🔍 Shortest Pathfinding | Dijkstra's algorithm across single and multi-floor layouts |
| 📱 Mobile App | Android app with step-by-step route guidance |
| 🗺️ Route Visualization | Green path overlay rendered on floor plan via OpenCV |
| ♿ Accessibility Ready | Foundation for voice-guided and haptic navigation |
| 💰 Zero Hardware Cost | 100% software-driven, open-source stack |

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        IndoorRoute Pipeline                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  DWG File  ──►  PDF  ──►  PNG (3300×2500px)                │
│                              │                              │
│                    ┌─────────▼──────────┐                   │
│                    │  Preprocessing     │                   │
│                    │  - Grayscale       │                   │
│                    │  - Canny Edge Det. │                   │
│                    │  - Noise Reduction │                   │
│                    └─────────┬──────────┘                   │
│                              │                              │
│                    ┌─────────▼──────────┐                   │
│                    │  YOLOv8s Detection │                   │
│                    │  - Doors           │                   │
│                    │  - Stairs          │                   │
│                    │  - Lifts           │                   │
│                    └─────────┬──────────┘                   │
│                              │                              │
│                    ┌─────────▼──────────┐                   │
│                    │  Graph Construction│                   │
│                    │  G = (V, E)        │                   │
│                    │  Euclidean Weights │                   │
│                    └─────────┬──────────┘                   │
│                              │                              │
│                    ┌─────────▼──────────┐                   │
│                    │  Dijkstra's Algo   │                   │
│                    │  Shortest Path     │                   │
│                    └─────────┬──────────┘                   │
│                              │                              │
│              ┌───────────────▼───────────────┐              │
│              │   OpenCV Route Visualization  │              │
│              │   Android Mobile Application  │              │
│              └───────────────────────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

> 📄 See [docs/architecture.md](docs/architecture.md) for detailed component breakdown.

---

## Getting Started

### Prerequisites

- Python 3.8+
- pip
- Android Studio (for mobile app)
- GPU recommended for training (CPU works for inference)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/IndoorRoute.git
cd IndoorRoute

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Download the trained model weights
# Place best.pt in the /model directory
```

### Running Object Detection

```bash
# Run detection on a floor plan image
python detect.py --source floor_plans/ground_floor.png --weights model/best.pt --save-csv
```

### Running Pathfinding

```bash
# Compute shortest path between two nodes
python navigate.py --source "main_gate" --destination "room101"
```

### Running the Full Pipeline

```bash
python pipeline.py --floor-plan floor_plans/ground_floor.png \
                   --start "main_gate" \
                   --end "room101" \
                   --output output/route.png
```

> 📄 See [docs/setup.md](docs/setup.md) for detailed installation and configuration instructions.

---

## Documentation

| Document | Description |
|---|---|
| [📐 Architecture](docs/architecture.md) | System design, components, and data flow |
| [⚙️ Setup Guide](docs/setup.md) | Installation, dependencies, and configuration |
| [🤖 Model Training](docs/model-training.md) | Dataset preparation, annotation, and YOLOv8 training |
| [🕸️ Graph & Pathfinding](docs/pathfinding.md) | Graph construction and Dijkstra's implementation |
| [📱 Mobile App](docs/mobile-app.md) | Android app setup, API, and usage |
| [📊 Results](docs/results.md) | Detection metrics, survey results, and performance analysis |

---

## Results & Performance

### Object Detection Metrics

#### Ground Floor

| Class | Precision | Recall | F1 Score | Avg IoU |
|-------|-----------|--------|----------|---------|
| Door  | 0.72 | 0.33 | 0.45 | 0.68 |
| Stair | **1.00** | **1.00** | **1.00** | 0.85 |
| Lift  | **1.00** | **1.00** | **1.00** | 0.79 |

#### First Floor

| Class | Precision | Recall | F1 Score | Avg IoU |
|-------|-----------|--------|----------|---------|
| Door  | 0.71 | 0.39 | 0.51 | 0.68 |
| Stair | **1.00** | **1.00** | **1.00** | 0.80 |
| Lift  | **1.00** | **1.00** | **1.00** | 0.80 |

**Overall mAP@0.5 = 0.773 | F1 Score = 0.81 @ confidence 0.111**

### User Survey (89 Respondents)

| Metric | Score |
|--------|-------|
| Finds system useful for navigation | **84.3%** |
| Reduces dependency on physical maps | **80.9%** |
| Would reuse the system | **71.9%** |
| Believes system is scalable | **70.8%** |
| UX Satisfaction (avg) | **3.84 / 5** |
| Reliability (avg) | **3.65 / 5** |
| Overall Positive Sentiment | **67%** |

> 📄 See [docs/results.md](docs/results.md) for full analysis and charts.

---

## Mobile Application

The IndoorRoute Android app connects to a backend server that handles pathfinding using the YOLOv8-generated map and Dijkstra's algorithm.

### App Workflow

```
User inputs Start + End Room  ──►  Server computes path  ──►  App displays route
```

### Screenshots

| Input Screen | Route Map | Step-by-Step |
|:---:|:---:|:---:|
| ![Input](screenshots/app-input.png) | ![Map](screenshots/app-map.png) | ![Steps](screenshots/app-steps.png) |

> 📄 See [docs/mobile-app.md](docs/mobile-app.md) for setup and API documentation.

---

## Project Structure

```
IndoorRoute/
│
├── floor_plans/                # Raw and processed floor plan images
│   ├── ground_floor.png
│   ├── first_floor.png
│   └── ...
│
├── model/                      # YOLOv8 model weights and configs
│   ├── best.pt                 # Best trained weights
│   └── data.yaml               # Dataset configuration
│
├── dataset/                    # Annotated training dataset
│   ├── images/
│   ├── labels/
│   └── classes.txt
│
├── data/                       # Generated CSV data files
│   ├── detected_nodes.csv      # Detected object coordinates & metadata
│   └── graph_edges.csv         # Node adjacency and edge weights
│
├── scripts/
│   ├── preprocess.py           # Floor plan image preprocessing
│   ├── annotate.py             # Annotation helper utilities
│   ├── train.py                # YOLOv8 training script
│   ├── detect.py               # Run object detection
│   ├── build_graph.py          # Construct navigation graph
│   ├── navigate.py             # Run Dijkstra's pathfinding
│   └── visualize.py            # Render route on floor plan
│
├── android-app/                # Android Studio project
│   └── ...
│
├── docs/                       # Documentation files
│   ├── architecture.md
│   ├── setup.md
│   ├── model-training.md
│   ├── pathfinding.md
│   ├── mobile-app.md
│   └── results.md
│
├── screenshots/                # App and result screenshots
├── output/                     # Generated route images
├── requirements.txt
├── pipeline.py                 # Full end-to-end pipeline runner
└── README.md
```

---

## Team

| Name | Student ID | GitHub |
|------|-----------|--------|
| **Md. Sadman Ahmmed Chowdhuri** | 2021-3-60-040 | [@SADMAN-222](https://github.com/SADMAN-222) |
| Mahin Ahmed | 2019-2-60-067 | — |
| Ahnaf Taskin | 2020-3-60-039 | — |
| Tanvir Mridha | 2021-3-60-129 | — |

---

## Supervisor

**Dr. Mostofa Kamla Rasel**
Associate Professor, Department of Computer Science and Engineering
East West University, Dhaka-1212, Bangladesh

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
Made with ❤️ at East West University · August 2025
</div>
