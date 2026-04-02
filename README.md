# Real-Time Drowsiness Detection using YOLOv8
>\*\* Course Project: CIS583 Deep Learning\*\*

## Overview
This project implements a real-time computer vision system to detect driver fatigue. Using the YOLOv8n (Nano) architecture, the model identifies "Active" and "Fatigue" states with **99.1% accuracy**.

## Key Features
* **Model**: YOLOv8n optimized for real-time inference speed.
* **Performance**: 0.995 mAP50 score over 100 training epochs.
* **Deployment**: Integrated with OpenCV for live webcam monitoring.

## Performance and Results
After 100 epochs of training, the model reached a stable convergence with the following metrics:
* **Accuracy:** 99.1% 
* **mAP50:** 0.995 (Mean Average Precision)
* **Inference Speed:** ~14.1ms per image (Real-time capable)

## Folder Structure
* `/model`: Includes `best.pt` (trained weights).
* `/results`: Statistical proof including Confusion Matrix and F1-curves.
* `/scripts`: Jupyter Notebook for training and inference logic.
* `args.yaml` & `data.yaml`: Configuration and hyperparameter logs.

## Data Source

The dataset used is the \[Drowsiness Prediction Dataset] (https://www.kaggle.com/datasets/rakibuleceruet/drowsiness-prediction-dataset) from Kaggle
