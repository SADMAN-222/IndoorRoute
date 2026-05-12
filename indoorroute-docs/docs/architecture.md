# 📐 System Architecture

## Overview

IndoorRoute follows a modular pipeline architecture divided into four major stages:

1. **Data Acquisition & Preprocessing**
2. **Object Detection (YOLOv8s)**
3. **Graph Construction & Pathfinding**
4. **Output & Mobile Application**

---

## Component Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                     DATA LAYER                                   │
│                                                                  │
│   DWG (AutoCAD)  ──►  PDF  ──►  PNG (3300×2500px)              │
│                              ├── Color version (annotation/viz)  │
│                              └── Grayscale version (detection)   │
└──────────────────────────────┬───────────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────────┐
│                  PREPROCESSING LAYER                             │
│                                                                  │
│   • Canny Edge Detection   — highlights walls, doors, borders    │
│   • Gaussian Blur          — noise reduction                     │
│   • Morphological Filters  — remove text annotations/artifacts   │
└──────────────────────────────┬───────────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────────┐
│                  DETECTION LAYER (YOLOv8s)                       │
│                                                                  │
│   Input: Grayscale floor plan images                             │
│   Output per detection:                                          │
│     • Class name (door / stair / lift)                           │
│     • Bounding box (YOLO format: cx, cy, w, h normalized)        │
│     • Pixel coordinates (derived from YOLO values)               │
│     • Confidence score                                           │
│     • Room number (manually mapped)                              │
│                                                                  │
│   Saved to: data/detected_nodes.csv                              │
└──────────────────────────────┬───────────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────────┐
│                  GRAPH LAYER                                     │
│                                                                  │
│   Graph Model: G = (V, E)                                        │
│     V = detected navigational nodes (doors, stairs, lifts)       │
│     E = edges between spatially adjacent nodes                   │
│                                                                  │
│   Edge Weight Formula:                                           │
│     D = √((x₂-x₁)² + (y₂-y₁)²)   [Euclidean distance]         │
│                                                                  │
│   Multi-floor transitions via stair/lift nodes                   │
│   Saved to: data/graph_edges.csv                                 │
└──────────────────────────────┬───────────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────────┐
│                  PATHFINDING LAYER                               │
│                                                                  │
│   Algorithm: Dijkstra's Shortest Path                            │
│   Inputs:  detected_nodes.csv + graph_edges.csv + src + dst      │
│   Outputs:                                                       │
│     • Ordered node sequence (optimal route)                      │
│     • Total cumulative distance                                  │
│     • Intermediate waypoints list                                │
└──────────────────────────────┬───────────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────────┐
│                  OUTPUT LAYER                                    │
│                                                                  │
│   • Green path overlay on floor plan image (OpenCV)              │
│   • Step-by-step text directions                                 │
│   • Android mobile app displays result to user                   │
└──────────────────────────────────────────────────────────────────┘
```

---

## Client-Server Architecture (Mobile App)

```
┌─────────────────────┐         HTTP Request          ┌──────────────────────────┐
│   Android Client    │  ─────────────────────────►   │      Backend Server      │
│                     │   { start, end, floor }        │                          │
│  - Input rooms      │                                │  - Load detected_nodes   │
│  - Display map      │  ◄─────────────────────────   │  - Load graph_edges      │
│  - Show directions  │   { path_image, steps[] }      │  - Run Dijkstra's        │
└─────────────────────┘                                │  - Render OpenCV overlay │
                                                       └──────────────────────────┘
```

---

## Data Flow Summary

| Stage | Input | Output |
|-------|-------|--------|
| Format Conversion | `.dwg` file | `3300×2500px .png` |
| Preprocessing | Raw PNG | Grayscale + edge-enhanced PNG |
| Annotation | Raw PNG | YOLO `.txt` label files |
| Model Training | Annotated dataset | `best.pt` weights |
| Detection | Floor plan PNG + `best.pt` | `detected_nodes.csv` |
| Graph Build | `detected_nodes.csv` | `graph_edges.csv` |
| Pathfinding | CSVs + src/dst | Route node sequence + distance |
| Visualization | Route + floor plan | Annotated PNG with green path |

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Floor Plan Processing | AutoCAD DWG, PDF renderer |
| Image Preprocessing | OpenCV, Canny Edge Detector |
| Object Detection | YOLOv8s (Ultralytics), PyTorch |
| Annotation Tool | LabelImg |
| Graph & Pathfinding | Python (custom implementation) |
| Data Storage | CSV files |
| Visualization | OpenCV |
| Mobile App | Java, Android Studio, XML |
| Backend Server | Python (REST API) |
| Version Control | Git, GitHub |
