# 15.Automate-CI/CD-Pipelines-using-Lambda

## Project Overview
This project demonstrates how to **automatically trigger a CI/CD pipeline using AWS Lambda**.Instead of manually starting deployments, a Lambda function is used to trigger AWS CodePipeline, enabling fully automated workflows.

---

## Objective
To:
- Automate CI/CD pipeline execution  
- Reduce manual deployment effort  
- Enable event-driven DevOps workflows  

---

## AWS Services Used

- AWS Lambda – Executes automation logic  
- AWS CodePipeline – Handles CI/CD pipeline  
- :contentReference[oaicite:2]{index=2} – Stores artifacts / source files  

---

## Architecture Flow

Trigger/Event → Lambda Function → CodePipeline → Deployment

---

## Features

-  Automatic pipeline trigger  
-  Serverless execution using Lambda  
-  Faster deployments  
-  Event-driven architecture  

---

1. S3 Bucket:

<img width="1594" height="299" alt="Screenshot 2026-04-29 193714" src="https://github.com/user-attachments/assets/7bb1b258-ccb7-468e-b216-10deedd919f5" />


2. Pipeline Structure:

<img width="1701" height="468" alt="Screenshot 2026-04-29 193829" src="https://github.com/user-attachments/assets/b3d5cc1d-9448-4e04-9a82-50704b1a1f2f" />

3. Output:

<img width="1634" height="186" alt="Screenshot 2026-04-29 193926" src="https://github.com/user-attachments/assets/d923a0cc-6904-4cf3-a21f-82947740ae85" />

## Conclusion
This project shows how to automate CI/CD pipelines using AWS Lambda, making deployments faster, efficient, and fully automated.
