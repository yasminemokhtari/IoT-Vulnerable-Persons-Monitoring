# IoT-Based Vulnerable Persons Monitoring System

## 1. Project Overview

This project aims to design and develop an Internet of Things (IoT)-based monitoring system for vulnerable persons using a multi-sensor architecture.

The proposed system will collect data from different sensors, process and transmit measurements through an IoT communication infrastructure, and provide monitoring, analysis and alert functionalities.

The project focuses on reliable data acquisition, sensor measurement accuracy, communication, data management and intelligent monitoring.

**Project status:** Research and Planning

## 2. Problem Statement

Monitoring vulnerable persons can require continuous observation and the ability to identify potentially abnormal situations.

Traditional monitoring approaches may have limitations in terms of real-time data collection, remote supervision and rapid notification.

This project proposes an IoT-based solution that combines multiple sensors, embedded systems, communication technologies and data processing to support remote monitoring and emergency alert management.

## 3. Project Objectives

The main objectives are to:

- Design a multi-sensor monitoring architecture.
- Use ESP32 microcontrollers for sensor data acquisition.
- Study sensor characteristics, accuracy and calibration.
- Establish reliable communication between sensor nodes and a central server.
- Store and manage collected measurements.
- Validate sensor measurements using calibrated reference instruments where available.
- Explore machine learning techniques for identifying abnormal situations.
- Develop a supervision interface.
- Design an emergency notification system.

## 4. Proposed System Architecture

The proposed architecture consists of the following main components:

1. **Sensor Layer:** Collects measurements using selected sensors.
2. **Embedded System Layer:** ESP32-based nodes acquire measurements and associate them with timestamps and sequence numbers.
3. **Communication Layer:** Transfers data using suitable technologies such as Wi-Fi, LoRa/LoRaWAN or GSM/4G, depending on system requirements.
4. **Gateway and Data Management:** Receives, buffers and forwards measurements using technologies such as MQTT and SQLite.
5. **Database Layer:** Stores measurements and related information in PostgreSQL.
6. **Validation Layer:** Evaluates measurement quality, calibration, bias and errors using reference measurements.
7. **Processing and Machine Learning:** Explores data analysis and machine learning methods for abnormal-situation detection.
8. **Supervision and Alert Layer:** Provides monitoring information and notification mechanisms.

*Note: This architecture is proposed and will be refined during the research and development phases.*

## 5. Technologies Under Study

| Category | Proposed technologies |
|---|---|
| Microcontroller | ESP32 |
| Sensors | Multi-sensor technologies (to be selected) |
| Communication | MQTT, Wi-Fi, LoRa/LoRaWAN, GSM/4G |
| Gateway | Linux-based gateway |
| Local storage | SQLite |
| Database | PostgreSQL |
| Data analysis | Python |
| Machine learning | To be selected |
| Monitoring | Web dashboard and supervision API |
| Version control | Git and GitHub |

## 6. Project Development Phases

The project is organized into the following phases:

1. Research and Planning
2. Hardware and Sensors
3. Communication
4. Data Management
5. Measurement Validation
6. Machine Learning
7. Supervision and Dashboard
8. Alerts and Emergency Management
9. Testing and Documentation

## 7. Repository Structure

```text
IoT-Vulnerable-Persons-Monitoring/
│
├── README.md
├── docs/
├── hardware/
├── software/
├── images/
├── datasets/
└── tests/
```

The repository structure will be expanded as the project progresses and technical files become available.

## 8. Current Progress

The project is currently in the **Research and Planning** phase.

Current activities include:

- Reviewing scientific literature on IoT monitoring systems.
- Studying multi-sensor technologies and specifications.
- Studying sensor accuracy, calibration and measurement errors.
- Defining system requirements and functional specifications.
- Preparing the project development plan.

Project tasks and progress are managed using GitHub Issues and GitHub Projects.

## 9. Future Work

Future development will include:

- Sensor selection and hardware implementation.
- ESP32 data acquisition.
- Communication and MQTT integration.
- Database implementation.
- Measurement validation and error analysis.
- Machine learning model development and evaluation.
- Supervision dashboard development.
- Emergency notification implementation.
- System integration and testing.

## 10. Disclaimer

This project is under development for research and educational purposes. The proposed system is not yet validated for clinical, medical or safety-critical use.
![Proposed System Architecture](images/system_architecture.png)
