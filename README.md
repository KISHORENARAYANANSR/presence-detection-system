# Presence Detection System for Door Panel Assembly using Computer Vision & PLC Integration

⚠️ This project was developed during an industrial internship. Due to confidentiality, only high-level details are shared.

## Overview
This project involves the development of a real-time computer vision system to verify the presence of critical components in an automotive assembly line before allowing further automated operations. The system was built end-to-end, covering model development, deployment, and industrial integration.

## Problem Statement
A requirement was provided to develop a system capable of verifying the presence of critical components in an assembly station to prevent missing-part defects and ensure process reliability.

## Solution Approach
A vision-based inspection system was designed to detect required components and communicate the result to a PLC, enabling automated control of the manufacturing process.

## System Architecture
- Camera → Captures real-time assembly station images  
- Edge Device (Jetson Nano) → Runs detection model  
- Detection Model → Identifies required components  
- Siemens PLC → Receives OK / NG signals  
- Robot System → Executes or halts operation  

## Workflow
1. Requirement was received for automated presence validation  
2. Designed computer vision–based solution  
3. Collected dataset from the assembly environment  
4. Performed data annotation for required components  
5. Trained object detection model  
6. Fine-tuned model for reliable real-time performance  
7. Deployed model on edge device (Jetson Nano)  
8. Integrated system with Siemens PLC  
9. Tested system in real-time assembly workflow  

## Technologies Used
- Python  
- YOLO (Object Detection)  
- OpenCV  
- Jetson Nano (Edge AI)  
- Siemens PLC (Industrial Integration)  

## Key Contributions
- Contributed to end-to-end system development from requirement to deployment  
- Performed data collection and annotation for model training  
- Trained and fine-tuned object detection model for real-time performance  
- Deployed model on edge device and validated in live environment  
- Implemented PLC integration for automated OK / NG decision control  

## Disclaimer
This repository contains only a conceptual overview of the system.  
All datasets, images, implementation code, PLC configurations, and performance metrics are withheld due to company confidentiality policies.
