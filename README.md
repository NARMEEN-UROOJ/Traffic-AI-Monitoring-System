# 🚦 AI-Based Traffic Monitoring & Adaptive Signal Control System

A real-time AI-powered traffic monitoring system built with YOLOv8, 
Q-Learning, and a Goal-Based Intelligent Agent.


https://github.com/user-attachments/assets/3e7159d5-9dc0-40ca-9076-4243ede9cf05




---

##Author
- Narmeen Urooj

---

## 📌 Project Overview

This system analyzes uploaded traffic surveillance videos to:
- Detect and track vehicles in real time (YOLOv8)
- Estimate traffic density across road zones
- Detect red-light and over-speed violations
- Adaptively control traffic signals using a Goal-Based Agent + Q-Learning
- Generate a detailed CSV report and annotated output video

---

## 🧠 AI Techniques Used

| Technique | Purpose |
|---|---|
| YOLOv8n (Ultralytics) | Vehicle detection — car, truck, bus, motorcycle |
| Multi-Object Tracking | Persistent unique IDs across video frames |
| Goal-Based Agent | Intelligent signal decision-making |
| Q-Learning (RL) | Signal timing optimization |
| OpenCV | Frame processing, violation detection, annotation |

---

## 🗂️ Project Structure
Traffic-AI-Monitoring-System/
│
├── traffic_ai_system.ipynb   ← Main Colab notebook (2 cells)
├── README.md                 ← This file
├── requirements.txt          ← Python dependencies
└── output/                   ← Generated after running (saved to Drive)
├── annotated_output.mp4
├── traffic_report.csv
└── traffic_charts.png
---

## ⚙️ How to Run

1. Open `traffic_ai_system.ipynb` in Google Colab
2. Run **Cell 1** — installs libraries and mounts Google Drive
3. Run **Cell 2** — the full system starts:
   - Q-Learning trains automatically (~3 seconds)
   - Upload button appears → select any traffic MP4 video
   - Live processing begins with real-time stats panel
   - Click **STOP** to end processing
   - CSV report and charts are generated automatically
   - Repeat for multiple videos or exit

---

## 📦 Requirements
ultralytics
opencv-python
numpy
pandas
matplotlib
ipywidgets
---

## 📊 Output Files (per session)

| File | Description |
|---|---|
| `annotated_output.mp4` | Video with bounding boxes, IDs, speeds, signal state |
| `traffic_report.csv` | Per-vehicle: ID, type, speed, violations, timestamps |
| `traffic_charts.png` | Bar charts: vehicle types, violations, speed distribution |

---

## 🚨 Violation Detection

**Red-Light:** Virtual stop line drawn at 60% of frame height.  
Vehicle crossing the line while signal is RED → violation flagged.

**Over-Speed:** Pixel displacement between frames converted to km/h.  
Speed threshold: 60 km/h.

---

## 🔧 Tools & Technologies

- **Python 3** — Google Colab (T4 GPU)
- **Google Drive** — Persistent output storage
- **Ultralytics YOLOv8** — Detection & tracking
- **OpenCV** — Video processing
- **NumPy / Pandas / Matplotlib** — Data & visualization
- **ipywidgets** — Interactive Colab UI
