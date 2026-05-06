# AI Car Wrapping Consultation Platform
This repository contains the AI Car Wrapping Consultation Platform, an academic prototype developed as a capstone project for Singapore University of Social Sciences (SUSS) and is meant to modernize and streamline the process of a real car wrapping workflow.

## Demo
![Demo](readme_assets/Demo.gif)

## Overview
The system combines material estimation for precise material costing, true image previews of vehicle wraps, and automated document generation for quotes and invoices. By utilizing generative AI and computer vision, it replaces manual measurements and generic 3D models with a realistic, data-driven approach.

## Problems Solved
Inaccurate Pricing: Use of a "one-price" model where a full roll of material is charged regardless of the vehicle's actual size. 

Visualization Gaps: Existing tool uses a 3D car model, which fails to show customers how a wrap will look on their actual vehicle in real-world environments. 

Fragmented Administration: Documentation is often manual, involving physical copies or disjointed storage in Google Drive, leading to administrative delays. 

## System Architecture
![AWS Serveless Architecture](readme_assets/image.png) 

The AWS serverless architecture (API Gateway/Lambda/SageMaker) here and described in the project report is not fully active to manage operational expenses.
This repository focuses on the FastAPI application designed for hosted environments like Google Colab that can be run temporarily.

## Setup Instructions
1. Select a High-Performance GPU Environment with at least 60GB of VRAM, such as the Google Colab A100 80GB High RAM instance. 

2. Download the application folder which includes:
  - The FastAPI Notebook (fastapi_app_final.ipynb)
  - requirements.txt
  - requirements-torch.txt
  - The assets folder containing .keras file for area estimation and the LoRA weights for image generation and logo.png used for branding the generated documents. 
Note: This repository uses Git LFS for large model files such as `.keras` and `.zip`. Before cloning or pulling the repository, install Git LFS:
```bash
git lfs install
``` 

3. Open the application notebook and files in your chosen environment, then locate NGROK_TOKEN in the notebook and insert your own free ngrok authtoken to create the public tunnel, allowing the local server running in the Colab environment to be accessible via a public URL. 

4. Run all cells to install dependencies, load the models and create the app. You will receive a public URL to access the API endpoints. 

## Report
You can read the full project report here: 
[View the full report](report/ICT499_PROJECT_Pravin005_PravinManirajan.docx)
