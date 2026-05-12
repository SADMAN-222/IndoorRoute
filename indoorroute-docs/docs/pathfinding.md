# 🕸️ Graph Construction & Pathfinding

## Overview

After object detection, IndoorRoute constructs a **weighted undirected graph** representing the indoor spatial environment. This graph is then used to compute optimal navigation routes using **Dijkstra's algorithm**.

---

## Graph Model

```
G = (V, E)
```

| Symbol | Description |
|--------|-------------|
| `V` | Set of detected navigational nodes (doors, stairs, lifts) |
| `E` | Set of edges connecting spatially adjacent nodes |
| `w(e)` | Edge weight = Euclidean distance between connected nodes |

---

## Step 1 — Node Extraction

Each row in `detected_nodes.csv` becomes a node in the graph:

```python
import pandas as pd

nodes_df = pd.read_csv('data/detected_nodes.csv')

# Each node:
# {
#   "id": 0,
#   "class": "door",
#   "pixel_x": 1395,
#   "pixel_y": 787,
#   "room_number": "101"
# }
```

---

## Step 2 — Edge Construction

Edges are established between spatially nearby nodes using nearest-neighbor assignment based on visual proximity and architectural layout logic:

```python
import math

def euclidean_distance(node1, node2):
    """
    Compute Euclidean distance between two nodes.
    D = √((x₂-x₁)² + (y₂-y₁)²)
    """
    return math.sqrt(
        (node2['pixel_x'] - node1['pixel_x'])**2 +
        (node2['pixel_y'] - node1['pixel_y'])**2
    )
```

All edges and weights are stored in `graph_edges.csv`:

```csv
node_from,node_to,distance
0,1,312.45
1,2,198.73
2,5,445.12
...
```

---

## Step 3 — Graph Representation

The graph is built as an adjacency list in Python:

```python
from collections import defaultdict

def build_graph(edges_df):
    graph = defaultdict(list)
    for _, row in edges_df.iterrows():
        graph[row['node_from']].append((row['node_to'], row['distance']))
        graph[row['node_to']].append((row['node_from'], row['distance']))
    return graph
```

---

## Step 4 — Dijkstra's Algorithm

```python
import heapq

def dijkstra(graph, source, destination):
    """
    Compute shortest path from source to destination node.
    
    Args:
        graph: adjacency list {node_id: [(neighbor_id, weight), ...]}
        source: starting node ID
        destination: target node ID
    
    Returns:
        path: ordered list of node IDs forming the shortest route
        total_distance: cumulative path distance in pixels
    """
    # Priority queue: (cost, node)
    pq = [(0, source)]
    distances = {source: 0}
    previous = {source: None}
    visited = set()

    while pq:
        current_dist, current_node = heapq.heappop(pq)

        if current_node in visited:
            continue
        visited.add(current_node)

        if current_node == destination:
            break

        for neighbor, weight in graph[current_node]:
            distance = current_dist + weight
            if neighbor not in distances or distance < distances[neighbor]:
                distances[neighbor] = distance
                previous[neighbor] = current_node
                heapq.heappush(pq, (distance, neighbor))

    # Reconstruct path
    path = []
    node = destination
    while node is not None:
        path.append(node)
        node = previous.get(node)
    path.reverse()

    return path, distances.get(destination, float('inf'))
```

---

## Step 5 — Route Visualization

The computed path is rendered on the floor plan image as a green line using OpenCV:

```python
import cv2

def visualize_route(floor_plan_path, nodes_df, path, output_path):
    img = cv2.imread(floor_plan_path)

    # Draw path edges
    for i in range(len(path) - 1):
        n1 = nodes_df.loc[path[i]]
        n2 = nodes_df.loc[path[i+1]]
        pt1 = (int(n1['pixel_x']), int(n1['pixel_y']))
        pt2 = (int(n2['pixel_x']), int(n2['pixel_y']))
        cv2.line(img, pt1, pt2, (0, 255, 0), thickness=4)  # Green line

    # Draw node markers
    for node_id in path:
        node = nodes_df.loc[node_id]
        center = (int(node['pixel_x']), int(node['pixel_y']))
        cv2.circle(img, center, 10, (0, 0, 255), -1)       # Red dot
        cv2.putText(img, node['room_number'], center,
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (255,255,255), 2)

    cv2.imwrite(output_path, img)
    print(f"Route saved to {output_path}")
```

---

## Multi-Floor Navigation

Stairs and lifts serve as **vertical transition nodes** connecting graph layers across floors:

```
Floor 1 Graph ─── stair_node_A ─── Floor 2 Graph
                       │
               [vertical edge weight
                = fixed transition cost]
```

When pathfinding requires moving between floors, Dijkstra's algorithm naturally routes through the nearest stair or lift node.

---

## Full Pipeline Usage

```python
from scripts.build_graph import build_graph
from scripts.navigate import dijkstra, visualize_route
import pandas as pd

# Load data
nodes_df = pd.read_csv('data/detected_nodes.csv', index_col='id')
edges_df = pd.read_csv('data/graph_edges.csv')

# Build graph
graph = build_graph(edges_df)

# Find path (by room number)
source_id = nodes_df[nodes_df['room_number'] == 'main_gate'].index[0]
dest_id   = nodes_df[nodes_df['room_number'] == 'room101'].index[0]

path, total_distance = dijkstra(graph, source_id, dest_id)

print(f"Route: {[nodes_df.loc[n, 'room_number'] for n in path]}")
print(f"Total distance: {total_distance:.2f} pixels")

# Visualize
visualize_route('floor_plans/ground_floor.png', nodes_df, path, 'output/route.png')
```

---

## Known Limitations & Improvements

| Limitation | Proposed Fix |
|-----------|-------------|
| Manual nearest-neighbor selection is error-prone | Automate with k-NN or spatial clustering |
| Dijkstra's is slow on very large graphs | Replace with A* algorithm using heuristic distance |
| Graph quality depends on detection accuracy | Add graph validation rules post-construction |
| Static graph — no real-time updates | Integrate live sensor data in future versions |
