# AI Object Detection using YOLOv8

## Overview

This project performs real-time object detection using YOLOv8 and OpenCV through a webcam feed.

The system can detect multiple everyday objects such as:

* Person
* cell Phone
* Bottle
* Chair
* Laptop
* Keyboard
* Mouse
* Cup
* Backpack
* And many more objects in real time

This project was developed as part of my learning journey in:

* Artificial Intelligence
* Computer Vision
* Real-Time Video Processing
* Robotics and Automation

The goal of this project is to understand the fundamentals of AI-powered object detection systems before moving toward advanced applications such as:

* Construction Site Safety Monitoring
* PPE Detection
* Smart Surveillance Systems
* Food Detection and Calorie Estimation
* Robotics Vision Systems

---

# Features

* Real-time webcam object detection
* YOLOv8 AI model integration
* Live bounding boxes and object labels
* Fast AI inference using OpenCV
* Beginner-friendly computer vision project
* Easy to run and modify

---

# Technologies Used

* Python
* OpenCV
* YOLOv8
* Ultralytics
* Computer Vision
* Artificial Intelligence

---

# Project Structure

```text
AI-Object-Detection/
│
├── yolo_detection.py
├── README.md
└── screenshots/
```

---

# How Object Detection Works

The project follows this workflow:

```text
Webcam
   ↓
Video Frames Captured
   ↓
YOLOv8 AI Model
   ↓
Object Detection
   ↓
Bounding Boxes and Labels
   ↓
Live Display on Screen
```

The webcam captures live video frames.

YOLOv8 processes each frame using artificial intelligence and detects objects in real time.

The detected objects are displayed with:

* Bounding boxes
* Object labels
* Confidence scores

---

# Installation Guide


---

# Step 1 — Create Project Folder

Create a project folder:

```text
AI-Object-Detection
```

Open this folder in VS Code.

---

# Step 2 — Open Terminal

In VS Code:

```text
Terminal → New Terminal
```

---

# Step 3 — Install Required Libraries

Run:

```bash
pip install ultralytics opencv-python
```

This installs:

* YOLOv8
* OpenCV

---

# Step 4 — Create Python File

Create a file:

```text
yolo_detection.py
```

---

# Step 5 — Add Object Detection Code

Copy and paste the code 


# Step 6 — Run the Project

Run:

```bash
python yolo_detection.py
```

---

# First Run Information

The first time the program runs, YOLOv8 automatically downloads the AI model:

```text
yolov8n.pt
```

This may take a few minutes, depending on internet speed.

---

# Testing the Project

Point the webcam toward objects such as:

* Person
* Bottle
* Mobile Phone
* Chair
* Laptop

The AI model should detect them in real time.

---

# Exit the Program

Click the webcam window and press:

```text
Q
```

to close the application.

---

# Future Improvements

Planned future upgrades include:

* Custom AI model training
* Helmet detection
* PPE detection
* Construction site safety monitoring
* Food calorie detection AI
* Raspberry Pi deployment
* Mobile application integration
* ESP32 alert system

---

# Learning Outcomes

Through this project, I learned:

* Basics of computer vision
* Real-time AI inference
* OpenCV webcam handling
* YOLO object detection workflow
* GitHub project management
* AI model integration

---

# Applications

This type of AI object detection system can be used in:

* Smart surveillance
* Construction safety monitoring
* Robotics
* Automation systems
* Smart traffic systems
* Inventory monitoring
* AI-powered mobile applications

---

# License

This project is licensed under the MIT License.
