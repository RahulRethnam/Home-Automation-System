# Home Automation System

This project is a small home automation prototype that connects computer vision, MQTT, an ESP32-CAM, and a simple web interface.

The basic idea is to watch a live camera feed, detect how many people are present, and use that information as part of an automation flow for connected relays or other devices.

## What this project includes

This repository has three main parts:

- a Python backend for person detection and live updates
- a Vue frontend for displaying the detected count
- ESP32 / Arduino code for camera streaming and MQTT-based relay control

## How it works

The ESP32-CAM serves images over HTTP on the local network.  
The Python backend fetches those images, runs person detection on them, and sends the results to the frontend through Socket.IO.  
There is also MQTT-related code in the project for sending or receiving messages between the software and ESP32 devices.

In short:

1. ESP32-CAM provides the image feed
2. Python reads the frame
3. YOLO detects people
4. the detected count is sent to the frontend
5. MQTT can be used to drive relay logic on the hardware side

## Project structure

```text
Home Automation System/
├── app.py
├── person_detection.py
├── person_Demo.py
├── mqtt_demo.py
├── yolov8n.pt
├── yolov8n-seg.pt
├── efficientdet_d0_coco17_tpu-32/
├── Frontend/
├── IOT_project/
└── mqtt_sub/
```

## Important files

### `app.py`

This is the main backend file. It starts a Flask application with Socket.IO support, reads frames from the ESP32-CAM URL, runs person detection, and emits the current count to connected clients.

### `person_detection.py`

This file loads the YOLOv8 model and performs person detection on a frame. It returns the number of detected people along with the annotated image.

### `mqtt_demo.py`

This is a small demo script that continuously reads frames, detects people, and publishes the person count to an MQTT topic.

### `person_Demo.py`

This is another detection demo that uses the segmentation model instead of the standard detection model.

### `Frontend/`

This folder contains the Vue 3 frontend. The frontend connects to the Flask backend using `socket.io-client` and displays the detected person count in the browser.

### `IOT_project/`

This folder contains the ESP32-CAM sketch. It handles Wi-Fi connection, starts the camera web server, connects to MQTT, and controls relays based on incoming messages.

### `mqtt_sub/`

This contains an additional MQTT subscriber sketch for testing or simple device-side control.

## Technologies used

- Python
- Flask
- Flask-SocketIO
- OpenCV
- NumPy
- TensorFlow
- Ultralytics YOLOv8
- MQTT
- Vue 3
- Vite
- ESP32 / Arduino

## Before you run it

There are a few values in the code that are currently hard-coded and will probably need to be changed on your machine:

- camera IP addresses
- Wi-Fi SSID and password
- MQTT broker addresses
- MQTT topics

For example, the backend currently reads images from URLs like:

- `http://192.168.200.62/1280x720.jpg`
- `http://192.168.250.62/1280x720.jpg`

You will need to replace those with the IP address of your own ESP32-CAM on your network.

## Python setup

It is a good idea to create a virtual environment first, then install the required packages.

```bash
pip install flask flask-cors flask-socketio opencv-python numpy tensorflow requests paho-mqtt ultralytics
```

Recommended Python version: 3.9 or newer.

## Frontend setup

Move into the frontend folder and install dependencies:

```bash
cd Frontend
npm install
```

To start the development server:

```bash
npm run dev
```

The frontend is configured to connect to the backend at `http://localhost:5000`.

## Running the backend

From the project root:

```bash
python app.py
```

This starts the Flask-SocketIO server on port `5000`.

## Running the MQTT demo

If you just want to test person detection together with MQTT publishing:

```bash
python mqtt_demo.py
```

## ESP32 setup

Open the Arduino sketches and update the network settings before uploading:

- `IOT_project/IOT_project.ino`
- `mqtt_sub/mqtt_sub.ino`

At the moment, the sketches contain hard-coded Wi-Fi credentials and broker settings, so those should be changed before using the project in a real environment.

## Current state of the project

This project already has the main building blocks in place, but it still feels like a prototype rather than a fully finished system.

A few things are worth noting:

- the frontend expects `/auto_mode` and `/relay` endpoints, but those routes are not currently implemented in `app.py`
- the backend loads a TensorFlow EfficientDet model, but the actual detection path being used comes from the YOLO code in `person_detection.py`
- MQTT brokers and topics are not fully consistent across all files
- several configuration values are still hard-coded in the source

So the repo is useful as a working base, but it still needs some cleanup before it becomes a polished end-to-end project.

## Things that would improve it

- add a `requirements.txt`
- move configuration into environment variables
- standardize MQTT topics and broker settings
- implement the missing backend routes used by the frontend
- document the relay control flow more clearly
- remove secrets and local credentials from source files

## Final note

There is no root license file in the repository right now.  
There is also a `venv/` folder inside the project, but in most cases it is better to create a fresh local environment instead of relying on a committed one.
