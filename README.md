<div align="center">

# Vision & Gesture-Based Automated Robotic Arm for Colour Sorting

### A 4-DOF robotic arm integrating colour-based object sorting, hand-gesture interaction, computer vision and ESP32-based embedded control.

![Project](assets/robotic-arm-front.webp)

**Mini Project III | Electronics and Communication Engineering**  
**Mepco Schlenk Engineering College, Sivakasi**

</div>

---

## Overview

The **Vision and Gesture-Based Automated Robotic Arm for Colour Sorting** is an intelligent object-handling system designed to identify objects based on their colours and perform pick-and-place operations using a four-degree-of-freedom (4-DOF) robotic arm.

The project combines a camera-based vision interface, hand-gesture recognition, wireless communication and servo-motor control. The ESP32-CAM provides a live video stream, while a laptop/PC runs the vision and gesture-processing interface. Recognised control commands are sent to the ESP32 NodeMCU, which generates PWM signals for the robotic arm.

The system is designed to support **manual, recording and automatic operating modes**.

## Project Gallery

| Robotic arm – front view | Pick-and-place setup |
|:--:|:--:|
| ![Robotic arm front view](assets/robotic-arm-front.webp) | ![Pick and place setup](assets/robotic-arm-pick-place.webp) |

| Side view | Arm and gripper detail |
|:--:|:--:|
| ![Robotic arm side view](assets/robotic-arm-side-view.webp) | ![Robotic arm detail](assets/robotic-arm-detail.webp) |

| Controller and power electronics |
|:--:|
| ![Controller and power electronics](assets/electronics-and-controller.webp) |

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

## Team

- **K. Mahesh Thilak**
- **S. Vishnu Bharathi**
- **J. Yogesh alias Padmanaban**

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
