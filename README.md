# Cooperative Perception for Occlusion-Aware Vehicle Safety

A research project exploring occlusion-aware detection of vulnerable road users using **YOLOv8 and 3D Skeleton Templates**.

## Project Overview

This project focuses on improving the detection of vulnerable road users (VRUs), particularly objects that may be partially occluded in Indian traffic scenarios.

It combines a fine-tuned YOLOv8 model with a skeleton-based semantic representation to explore how cooperative perception can improve road-user awareness.

## Key Components

- **YOLOv8:** Fine-tuned YOLOv8n model for detecting vulnerable road users.
- **Custom Dataset:** IDD_Annotation dataset containing three classes:
  - Handcart
  - Garbage cart
  - Rickshaw
- **Skeleton Template Library:** Python implementation for skeleton-based semantic representation.
- **Integration:** Notebook connecting object detection and skeleton-template components.
- **Evaluation:** Model performance plots and confusion matrices.

## Repository Structure

- `notebooks/` – Development, training, and integration notebooks.
- `src/` – Python source code.
- `results/` – Model evaluation plots.
- `models/` – Trained model weights.
- `skeleton_templates/` – Skeleton template resources.

## Technologies Used

- Python
- PyTorch
- Ultralytics YOLOv8
- OpenCV
- NumPy
- Google Colab

## Dataset

The project uses a custom-annotated dataset based on the Indian Driving Dataset (IDD).

The dataset is not included in this repository.

## Note

This repository contains the research implementation, experimentation notebooks, and supporting resources developed during the project.
