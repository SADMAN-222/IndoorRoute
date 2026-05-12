# 📊 Results & Performance

## Detection Performance

### Ground Floor Results

| Class | Actual | Detected | Precision | Recall | F1 Score | Avg IoU | TP | FP | FN | True Detection % |
|-------|--------|----------|-----------|--------|----------|---------|----|----|-----|-----------------|
| Door  | 85 | 36 | 0.72 | 0.33 | 0.45 | 0.68 | 26 | 10 | 54 | 32.5% |
| Stair | 17 | 17 | **1.00** | **1.00** | **1.00** | 0.85 | 17 | 0  | 0  | **100%** |
| Lift  | 4  | 4  | **1.00** | **1.00** | **1.00** | 0.79 | 4  | 0  | 0  | **100%** |

### First Floor Results

| Class | Actual | Detected | Precision | Recall | F1 Score | Avg IoU | TP | FP | FN | True Detection % |
|-------|--------|----------|-----------|--------|----------|---------|----|----|-----|-----------------|
| Door  | 104 | 56 | 0.71 | 0.39 | 0.51 | 0.68 | 40 | 16 | 62 | 39.2% |
| Stair | 15  | 15 | **1.00** | **1.00** | **1.00** | 0.80 | 15 | 0  | 0  | **100%** |
| Lift  | 4   | 4  | **1.00** | **1.00** | **1.00** | 0.80 | 4  | 0  | 0  | **100%** |

---

## Model Training Summary

| Metric | Value |
|--------|-------|
| Overall mAP@0.5 | **0.773** |
| Overall F1 Score | **0.81** @ confidence 0.111 |
| Best Recall (all classes) | **0.87** @ confidence 0.000 |
| Stairs AP | **0.995** |
| Lifts AP | **0.995** |
| Door AP | **0.328** |
| Training Epochs | 1000 |

### Training Curves
- `screenshots/f1-confidence-curve.png` — F1 vs Confidence
- `screenshots/precision-recall-curve.png` — Precision-Recall
- `screenshots/recall-confidence-curve.png` — Recall vs Confidence
- `screenshots/training-results.png` — Loss curves and metrics over epochs

---

## User Survey Results

**Survey respondents:** 89 (students, faculty, administrative staff)
**Survey focus:** Usefulness, Reliability, User Experience

### Usefulness

| Question | Yes | Maybe | No |
|----------|-----|-------|----|
| Does the system help navigate complex spaces efficiently? | **84.3%** | 14.6% | 1.1% |
| Can it reduce dependency on physical maps/human guidance? | **80.9%** | 14.6% | — |
| Does it assist unfamiliar users in reaching destinations confidently? | **66.3%** | 24.7% | 9.0% |
| Can the system scale to various campus buildings? | **70.8%** | 25.8% | — |
| Would you use this system again in the future? | **71.9%** | 25.8% | — |

**Summary:** 75% confirmed overall usefulness; 21% selected "Maybe"; 4% selected "No".

### Reliability (1–5 Likert Scale)

| Question | Rating 4–5 | Avg |
|----------|-----------|-----|
| Provides accurate navigation paths | 55% | — |
| Object detection across different floor plan styles | 60.6% | — |
| Navigation path updates correctly on location change | 59.5% | — |
| Real-time responses are smooth | 60.6% | — |
| Can rely on system without backup | 61.8% | — |
| **Overall Reliability Average** | — | **3.65 / 5** |

### User Experience (1–5 Likert Scale)

| Question | Rating 4–5 |
|----------|-----------|
| Interface is easy to understand and visually clear | 71.9% |
| App responded quickly to inputs | 62.9% |
| Navigation paths are easy to follow | 67.5% |
| Users feel confident first time | 66.3% |
| System feels engaging overall | 68.6% |
| **Overall UX Average** | **3.84 / 5** |

### Overall Sentiment

| Sentiment | Percentage |
|-----------|-----------|
| Positive | **67%** |
| Neutral | 22% |
| Negative | 11% |

---

## Cost Analysis

| Category | Cost (BDT) |
|----------|-----------|
| Hardware (GPU workstation) | 50,000 – 70,000 |
| Internet & Utilities (6 months) | 9,000 |
| Human Resources (4 members × 50 hrs × 200 BDT/hr) | 40,000 |
| Software (all open-source) | **0** |
| **Total** | **99,000 – 119,000 BDT** |

---

## Key Findings

### Strengths
- ✅ Stairs and lifts detected with **perfect precision and recall**
- ✅ **Zero hardware cost** — fully software-driven
- ✅ Strong user satisfaction in UX (3.84/5)
- ✅ 84.3% of users found it useful for real navigation scenarios
- ✅ Scalable architecture — 70.8% of users confirmed multi-building potential

### Limitations
- ⚠️ Door detection accuracy is lower (F1 = 0.45–0.51) due to symbol variability
- ⚠️ Walls, crosspoints, and junctions not yet detected
- ⚠️ Manual graph construction introduces potential for human error
- ⚠️ Green path overlay can be difficult to distinguish in complex floor plans
- ⚠️ Dijkstra's algorithm slows on very large floor graphs

### Actionable Recommendations
1. Expand annotated dataset with more door symbol variations
2. Apply data augmentation for better model generalization
3. Automate graph construction using k-NN spatial clustering
4. Replace/supplement Dijkstra's with A* for larger graphs
5. Add customizable path colors and voice navigation for accessibility
6. Improve real-time responsiveness (currently rated 3.65/5 by users)
