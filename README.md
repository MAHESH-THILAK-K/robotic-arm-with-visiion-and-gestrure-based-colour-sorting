<div align="center">

# Vision & Gesture-Based Automated Robotic Arm for Colour Sorting

### A 4-DOF robotic arm integrating colour-based object sorting, hand-gesture interaction, computer vision and ESP32-based embedded control.

<div align="center">

[![ESP32](https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif)](https://www.espressif.com/)
[![Computer Vision](https://img.shields.io/badge/Vision-YOLO%20%2B%20ESP32--CAM-purple?style=for-the-badge)](#)
[![MediaPipe](https://img.shields.io/badge/Gesture-MediaPipe-orange?style=for-the-badge)](https://mediapipe.dev/)
[![4 DOF](https://img.shields.io/badge/Arm-4--DOF-success?style=for-the-badge)](#)
[![Prototype](https://img.shields.io/badge/Stage-Prototype-informational?style=for-the-badge)](#)

</div>

**Mini Project | Electronics and Communication Engineering**  
**Mepco Schlenk Engineering College, Sivakasi**

</div>

---

## Overview

The **Vision and Gesture-Based Automated Robotic Arm for Colour Sorting** is an intelligent object-handling system designed to identify objects based on their colours and perform pick-and-place operations using a four-degree-of-freedom (4-DOF) robotic arm.

The project combines a camera-based vision interface, hand-gesture recognition, wireless communication and servo-motor control. The ESP32-CAM provides a live video stream, while a laptop/PC runs the vision and gesture-processing interface. Recognised control commands are sent to the ESP32 NodeMCU, which generates PWM signals for the robotic arm.

The system is designed to support **manual, recording and automatic operating modes**.

## Project Gallery

**PCB View**
 <img width="1018" height="723" alt="PCB PIC" src="https://github.com/user-attachments/assets/2c485de9-78b1-4493-8af3-693e605b9055" />
 

Arm and gripper
|:--:|:--:|
<img width="768" height="1024" alt="WhatsApp Image 2026-12-13 at 3 28 13 PM (1)" src="https://github.com/user-attachments/assets/d2ab294e-e8f9-408d-ae22-dbc25f04df26" />
<img width="936" height="1024" alt="WhatsApp Image 2026-12-13 at 3 28 13 PM" src="https://github.com/user-attachments/assets/8a5689f4-f523-4484-80d3-aca5e00f3a85" />
<img width="3035" height="1971" alt="WhatsApp Image 2026-12-13 at 3 28 14 PM" src="https://github.com/user-attachments/assets/3853c401-8ff3-4351-a72a-b21e4f002886" />
<img width="2072" height="2842" alt="WhatsApp Image 2026-12-13 at 3 28 17 PM (1)" src="https://github.com/user-attachments/assets/a8a84eb9-a122-4105-a729-5bbb94585deb" />


## Key Features

- **Colour-based object sorting:** The project is intended to identify objects by colour and sort them into designated locations.
- **4-DOF robotic arm:** Controls the base, shoulder, elbow and gripper.
- **Gesture-based interaction:** MediaPipe hand tracking provides a user-friendly way to control arm movements.
- **Live visual monitoring:** ESP32-CAM streams video over Wi-Fi.
- **Embedded motor control:** ESP32 NodeMCU generates PWM signals for four servo motors.
- **Grip feedback:** A force-sensitive resistor (FSR) provides feedback on gripping pressure.
- **Multiple operating modes:** Manual, recording and automatic modes.

## System Architecture

```text
                 ┌──────────────────────┐
                 │      ESP32-CAM       │
                 │  Live video over Wi-Fi│
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │      Laptop / PC     │
                 │ Python + OpenCV      │
                 │ MediaPipe Gestures   │
                 │ Vision Processing    │
                 └──────────┬───────────┘
                            │ Wi-Fi commands
                            ▼
                 ┌──────────────────────┐
                 │    ESP32 NodeMCU     │
                 │   PWM Servo Control  │
                 └──────────┬───────────┘
                            │
             ┌──────────────┼──────────────┐
             ▼              ▼              ▼
          Base Servo    Shoulder Servo  Elbow Servo
                            │
                            ▼
                       Gripper Servo
                            │
                            ▼
                  Object Pick-and-Place
```

## Working Principle

1. A 12 V DC supply provides power to the system.
2. XL4016 and LM2596 buck converters regulate the supply for the servo and logic sections.
3. The ESP32-CAM captures and streams live video of the working area over Wi-Fi.
4. A laptop/PC uses Python-based vision processing and MediaPipe hand tracking for the vision and gesture interface.
5. The recognised control input is sent wirelessly to the ESP32 NodeMCU.
6. The ESP32 NodeMCU generates PWM signals to operate the base, shoulder, elbow and gripper servos.
7. The robotic arm performs the required pick-and-place movement for the sorting task.
8. The FSR provides grip feedback during object handling.

> **Implementation note:** The project report identifies colour-based object sorting as the system objective. It does not specify a particular colour-thresholding algorithm, colour calibration procedure or detailed colour-classification code. Those implementation details are therefore not assumed in this README.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 NodeMCU | Main controller; receives commands and generates servo PWM signals |
| ESP32-CAM | Captures and streams live video over Wi-Fi |
| 4 × MG90 servo motors | Base, shoulder, elbow and gripper movement |
| 12 V DC adapter / battery | Main power source |
| XL4016 buck converter | Steps down the input supply for the servo rail (approximately 6 V) |
| LM2596 buck converter | Regulated supply for logic circuits (5 V) |
| 4700 µF, 25 V capacitor | Input supply filtering |
| 1000 µF and 470 µF capacitors | Output supply filtering |
| Force Sensitive Resistor (FSR) | Grip-pressure feedback |

## Software & Tools

| Software / Technology | Use |
|---|---|
| Python | Vision and gesture-processing application |
| OpenCV | Camera-frame capture, processing and visual monitoring |
| MediaPipe | Real-time hand tracking and gesture recognition |
| Arduino IDE | ESP32 firmware development and uploading |
| Wi-Fi | Wireless video and control communication |
| YOLO | Mentioned in the report as an object-detection algorithm that may be integrated |

**Note:** YOLO is described in the report as a possible integration; it is not presented here as a confirmed implemented feature.

## Power Management

The system uses a 12 V DC input with separate regulated rails:

- **Servo rail:** XL4016 buck converter adjusted to approximately 6 V.
- **Logic rail:** LM2596 buck converter adjusted to 5 V.
- **Filtering:** Input and output capacitors help reduce supply fluctuations.
- **Common ground:** The power supply, servo system and controller share a common ground reference.

Always verify the output voltage and current capability of each power module before connecting the electronics.

## Applications

- Colour-based object sorting demonstrations
- Manufacturing and production-line automation concepts
- Packaging and material-handling demonstrations
- Warehouse sorting concepts
- Robotics and embedded-systems education


**Department:** Electronics and Communication Engineering  
**Institution:** Mepco Schlenk Engineering College, Sivakasi  
**Academic Project:** 23EC553 – Mini Project III

## Future Improvements

- Improve colour-classification reliability under different lighting conditions.
- Add colour calibration and clearly defined sorting categories.
- Improve object detection and position estimation.
- Enhance gripper design and payload capability.
- Integrate the arm with a conveyor-based sorting setup.
- Improve feedback and repeatability during pick-and-place operations.

## Acknowledgement

We thank our project guide, faculty members and the Department of Electronics and Communication Engineering, Mepco Schlenk Engineering College, for their guidance and support throughout this mini project.

---

<div align="center">

**Built with robotics, embedded systems and computer vision.**

</div>
