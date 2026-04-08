# DeepVision CCTV

## Overview

DeepVision CCTV is an AI-powered intelligent surveillance system designed to enhance traditional CCTV monitoring using modern computer vision and deep learning techniques. The system analyzes video feeds from multiple cameras to track individuals, detect safety compliance such as mask and helmet usage, and predict movement paths between camera locations.

## Key Features

- Real-time person detection and tracking
- Mask detection
- Helmet detection
- Cross-camera person tracking
- Movement path prediction
- Timeline generation for each detected individual
- Scalable multi-camera architecture

## System Architecture

The system consists of several AI modules that process CCTV streams and generate analytics.

Main modules:

1. Video Input Module
2. Object Detection Module
3. Person Tracking Module
4. Safety Compliance Detection (Mask & Helmet)
5. Cross-Camera Re-identification
6. Movement Prediction Module
7. Event Logging and Timeline Generation

## Technology Stack

- Python
- OpenCV
- PyTorch
- YOLO (object detection)
- FastAPI (API services)
- React (dashboard interface)

## Project Structure

```
DeepVision-CCTV/
│
├── datasets/
│   └── datasets used for training
│
├── models/
│   └── trained AI models
│
├── src/
│   ├── detection/
│   ├── tracking/
│   ├── mask_detection/
│   ├── helmet_detection/
│   ├── reidentification/
│   └── prediction/
│
├── api/
│   └── FastAPI backend
│
├── dashboard/
│   └── React monitoring interface
│
├── notebooks/
│   └── research experiments
│
├── tests/
│   └── testing scripts
│
└── README.md
```

## Installation

### 1. Clone the Repository

```
git clone https://github.com/your-username/DeepVision-CCTV.git
cd DeepVision-CCTV
```

### 2. Create Virtual Environment

```
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```
pip install -r requirements.txt
```

## Running the System

### Start the Backend API

```
uvicorn api.main:app --reload
```

### Run Video Processing

```
python src/main.py
```

## Example Use Cases

- Smart city surveillance
- Campus security monitoring
- Traffic safety monitoring
- Industrial workplace safety

## Future Improvements

- Behavior anomaly detection
- Crowd density analysis
- Weapon detection
- Automated alert system
- Edge AI deployment

## Research Direction

This project explores the integration of computer vision, multi-object tracking, and predictive analytics to build next-generation intelligent surveillance systems.

## Contributing

Contributions are welcome. Please open an issue or submit a pull request for improvements.
