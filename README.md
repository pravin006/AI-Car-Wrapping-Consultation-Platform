# AI Car Wrapping Consultation Platform
This project is a capstone prototype for a real car wrapping consultation workflow.

## Demo
![Demo](readme_assets/Demo.gif)

## Overview
The system combines material estimation for precise material costing, true image previews of vehicle wraps, and automated document generation for quotes and invoices. By utilizing generative AI and computer vision, it replaces manual measurements and generic 3D models with a realistic, data-driven approach.

## Problems Solved
Inaccurate Pricing: Use of a "one-price" model where a full roll of material is charged regardless of the vehicle's actual size.
Visualization Gaps: Existing tool uses a generic 3D car models, which fail to show customers how a wrap will look on their actual vehicle in real-world environments.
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
 - The assets folder containing .keras file for area estimation and the LoRA weights for image generation and logo.png used for branding the generated documents
3. Open the FastAPI notebook and locate NGROK_TOKEN and insert your own personal free ngrok authtoken to create a public tunnel, allowing the local server running in the Colab environment to be accessible via a public URL.
4. Run all cells to install dependencies, load the models and create the app. You will receive a public URL to access the API endpoints.

## Report
You can read the full project report here:
[View the full report](report/ICT499_PROJECT_Pravin005_PravinManirajan.docx)
