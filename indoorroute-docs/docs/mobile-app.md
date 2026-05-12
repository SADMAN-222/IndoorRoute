# 📱 Mobile Application

## Overview

The IndoorRoute Android application serves as the user-facing interface for the navigation system. It follows a **client-server architecture** where the mobile app collects user input and displays results, while a Python backend handles all computation.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| IDE | Android Studio |
| Language | Java |
| UI Layout | XML |
| Architecture | Client-Server |
| Backend | Python REST API |
| Pathfinding | Dijkstra's (server-side) |
| Map Rendering | YOLOv8-generated floor plan + OpenCV |

---

## App Workflow

```
1. User opens app
        │
        ▼
2. User enters Start Room (e.g., "main_gate")
   User enters End Room   (e.g., "room101")
        │
        ▼
3. App sends HTTP POST request to backend server
   { "start": "main_gate", "end": "room101", "floor": 1 }
        │
        ▼
4. Server runs Dijkstra's on preloaded graph
   Server renders green path on floor plan via OpenCV
   Server returns:
   { "path_image": <base64_png>, "steps": [...], "distance": 1234.5 }
        │
        ▼
5. App displays:
   - Floor plan image with green route overlay
   - Step-by-step text directions
   - Total estimated distance
```

---

## App Screens

| Screen | Description | Screenshot |
|--------|-------------|------------|
| Home / Input | User enters start and end room numbers | `screenshots/app-input.png` |
| Route Map | Floor plan with green path overlay | `screenshots/app-map.png` |
| Directions | Step-by-step text navigation | `screenshots/app-steps.png` |
| AR View | Forward-facing camera with waypoint overlay (prototype) | `screenshots/app-ar.png` |

---

## Backend API

### Base URL
```
http://<SERVER_IP>:5000
```

### Endpoint: `POST /navigate`

**Request Body:**
```json
{
  "start": "main_gate",
  "end": "room101",
  "floor": 1
}
```

**Response:**
```json
{
  "status": "success",
  "path": ["main_gate", "door_12", "stair_1", "door_34", "room101"],
  "steps": [
    "Start at main gate",
    "Walk straight, pass door 12",
    "Take stairs to Floor 1",
    "Turn right at door 34",
    "Arrive at Room 101"
  ],
  "total_distance_px": 3756.23,
  "path_image": "<base64_encoded_png>"
}
```

**Error Response:**
```json
{
  "status": "error",
  "message": "Node 'room999' not found in graph"
}
```

---

## Running the Backend Server

```bash
# Install Flask
pip install flask

# Start server
python server.py --host 0.0.0.0 --port 5000
```

**`server.py` structure:**

```python
from flask import Flask, request, jsonify
import base64, cv2
from scripts.navigate import dijkstra, visualize_route
from scripts.build_graph import build_graph
import pandas as pd

app = Flask(__name__)

# Preload data at startup
nodes_df = pd.read_csv('data/detected_nodes.csv', index_col='id')
edges_df  = pd.read_csv('data/graph_edges.csv')
graph     = build_graph(edges_df)

@app.route('/navigate', methods=['POST'])
def navigate():
    data  = request.json
    start = data['start']
    end   = data['end']

    src_id = nodes_df[nodes_df['room_number'] == start].index[0]
    dst_id = nodes_df[nodes_df['room_number'] == end].index[0]

    path, distance = dijkstra(graph, src_id, dst_id)
    img_path = f"output/route_{start}_{end}.png"
    visualize_route('floor_plans/ground_floor.png', nodes_df, path, img_path)

    with open(img_path, 'rb') as f:
        img_b64 = base64.b64encode(f.read()).decode('utf-8')

    steps = [f"Step {i+1}: Go to {nodes_df.loc[n, 'room_number']}"
             for i, n in enumerate(path)]

    return jsonify({
        "status": "success",
        "path": [nodes_df.loc[n, 'room_number'] for n in path],
        "steps": steps,
        "total_distance_px": round(distance, 2),
        "path_image": img_b64
    })

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

---

## Android App Setup

1. Open `android-app/` folder in **Android Studio**
2. Update the server IP in `app/src/main/java/config/AppConfig.java`:

```java
public class AppConfig {
    public static final String SERVER_URL = "http://192.168.1.100:5000";
}
```

3. Build and run on a physical Android device or emulator
4. Ensure the device and the backend server are on the **same network**

---

## Future Enhancements

| Feature | Description |
|---------|-------------|
| iOS Support | Port app to Swift for iPhone users |
| Offline Mode | Cache graph data locally for no-internet environments |
| Voice Navigation | NLP-based voice guidance ("Turn left at the next door") |
| AR Overlay | Augmented reality waypoints on live camera view |
| Real-Time Position | QR code or BLE hybrid positioning |
| Multi-Language | Bengali and English direction support |
