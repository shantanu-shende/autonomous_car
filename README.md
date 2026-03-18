🚗 Autonomous Racing & Tracking System (Raspberry Pi)

This project implements a real-time autonomous vehicle tracking and control system using a Raspberry Pi and computer vision.

🔧 Features

Real-time video capture using USB/HDMI camera (via capture card)

Motion detection + HSV color filtering

Robust object detection using contour analysis

Kalman Filter–based tracking for smooth trajectory prediction

ROI-based optimization for faster processing

Data logging (raw, binary, processed frames)

Designed for integration with Bluetooth-controlled vehicle

🧠 System Pipeline
Camera Input
   ↓
Frame Preprocessing (resize, blur)
   ↓
Motion Detection
   ↓
Color Detection (HSV)
   ↓
Mask Fusion
   ↓
Morphological Filtering
   ↓
Contour Detection
   ↓
Kalman Prediction + Correction
   ↓
Tracking Output
   ↓
Control Logic (Bluetooth)
⚙️ Tech Stack

C++

OpenCV

V4L2 (Linux camera interface)

Raspberry Pi (Linux)

🎯 Goal

To build a low-latency autonomous driving prototype capable of:

Detecting and tracking a moving car

Predicting trajectory

Sending real-time control commands
