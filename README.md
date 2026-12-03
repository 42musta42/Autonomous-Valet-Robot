# Autonomous Valet Robot

[![Published in Springer](https://img.shields.io/badge/Published-Springer%20Nature-004B87)](https://doi.org/10.1007/s13177-026-00751-5)

This repository contains the official source code, embedded firmware, and companion mobile application for the peer-reviewed research paper:

> **"A Prototype Autonomous Valet Robot with a Companion Mobile Application"**  
> Published in *International Journal of Intelligent Transportation Systems Research*, Vol. 25, Article 19 (2027).  
> **DOI:** https://doi.org/10.1007/s13177-026-00751-5  
> **Free Full-Text Access (Springer SharedIt):** https://rdcu.be/P6Ngqpnt3HQa

## Overview

This project is a functional proof-of-concept for a low-cost, decentralized autonomous valet robot designed to operate in existing structured parking facilities without requiring specialized infrastructure. The system integrates a cross-platform mobile application, a high-level edge processor for computer vision and coordination, and a low-level microcontroller for real-time actuation and sensor feedback.

### Key Features
- **Mobile Application:** A cross-platform Flutter application (Android/iOS) backed by PostgreSQL for user registration and real-time parking/retrieval requests.
- **Dual-Controller Architecture:**
  - **Raspberry Pi 5 (Python):** Hosts the Flask backend server, coordinates high-level mission states, communicates with the microcontroller via serial, and runs real-time computer vision inference.
  - **Arduino Mega 2560 (C++):** Handles deterministic, real-time hardware control, including differential drive DC motors with encoders, dual 5-channel IR line-following arrays, 10 ultrasonic obstacle-avoidance sensors, and 6 rotary servo lifting arms.
- **Computer Vision (YOLO):** Utilizes two Roboflow-hosted YOLOv8 object detection models for:
  1. **Arabic License Plate Recognition** (`95.1% mAP`).
  2. **Empty Parking Spot Detection** (`98.4% mAP`).

## Repository Structure

- `/RPI5 Codes/`: Contains the Python scripts for the Raspberry Pi 5, managing the Flask server, serial communication with the Arduino Mega, and Roboflow inference API requests.
- `/Arduino Code/`: Contains the C++ firmware (`Final_Code.ino`) for the Arduino Mega 2560, implementing line-following control, obstacle avoidance, motor drivers, and servo arm actuation.
- `/Flutter_APP/`: Contains the Dart/Flutter source code for the companion mobile application interface.

## Citation

If you use this code or reference our work in your research, please cite the published paper:

**APA:**
> Mohammed, A., Tarek, F., Fayez, M., Ahmed, R., Mohammed, Y., & El-Mallawany, A. R. (2027). A prototype autonomous valet robot with a companion mobile application. *International Journal of Intelligent Transportation Systems Research*, *25*, 19. https://doi.org/10.1007/s13177-026-00751-5

**BibTeX:**
```bibtex
@article{mohammed2027prototype,
  title={A Prototype Autonomous Valet Robot with a Companion Mobile Application},
  author={Mohammed, Ahmed and Tarek, Farah and Fayez, Mustafa and Ahmed, Rokaya and Mohammed, Youssef and El-Mallawany, A. R.},
  journal={International Journal of Intelligent Transportation Systems Research},
  volume={25},
  pages={19},
  year={2027},
  publisher={Springer},
  doi={10.1007/s13177-026-00751-5}
}
```
