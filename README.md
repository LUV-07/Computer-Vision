# Hand Gesture Volume Controller using MediaPipe and Pycaw
This project implements a real-time hand gesture volume controller that uses your webcam to detect the pinch distance between your thumb and index finger using **MediaPipe**. The detected distance is mapped to the system volume on Windows via **Pycaw**, allowing intuitive and touchless volume control.

## Features
- Real-time hand landmark detection using MediaPipe.
- Pinch distance calculation between thumb and index finger.
- Smooth volume control mapped to pinch distance.
- Visual feedback on video stream with volume bar and gesture highlights.
- Easy-to-use Python script with minimal setup.

## Installation
Before running the project, install the necessary Python packages:

## Usage
1. Connect a webcam to your computer.
2. Run the Python script:
3. Use the pinch gesture (thumb and index finger) in front of the camera to control your system volume.
4. Press `ESC` key to exit the application.

## Technologies Used
- **Python 3.x**
- **MediaPipe** - for robust hand landmark detection.
- **OpenCV** - for webcam handling and visual feedback overlays.
- **Pycaw** - to interface with Windows Core Audio for volume control.







