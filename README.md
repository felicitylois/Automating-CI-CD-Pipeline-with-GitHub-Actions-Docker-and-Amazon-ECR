# Automating-CI-CD-Pipeline-with-GitHub-Actions-Docker-and-Amazon-ECR

In this project, I built a fully automated CI/CD pipeline using GitHub Actions to containerize an application, run tests, and push the Docker image to Amazon Elastic Container Registry (ECR).

My goal was to eliminate manual deployment steps and create a fast, reliable, and consistent application delivery process.

## **Tools**

- CI/CD Tool: GitHub Actions
- Containerization: Docker
- Cloud Provider: Amazon Web Services
- Registry: Amazon Elastic Container Registry
- Language (example): Node.js / Python
- Version Control: GitHub

## Architecture Flow
<img width="1402" height="1022" alt="image" src="https://github.com/user-attachments/assets/aa900cf0-1dff-45cb-a8ea-2149a5d89e8e" />

1. Developer pushes code to GitHub repository
2. GitHub Actions workflow is triggered
3. Application is built and tested
4. Docker image is created
5. Image is tagged and authenticated with AWS
6. Image is pushed to Amazon ECR

## Project Structure
```
project/
│── app/
│   └── app.py / index.js
│── tests/
│   └── test_app.py
│── Dockerfile
│── requirements.txt / package.json
│── .github/
│   └── workflows/
│       └── ci-cd.yml
```

## **Step 1: Create Amazon ECR Repository**

- Go to AWS Console
- Navigate to ECR
- Create a new repository

Example repository URI:
```
123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app
```

## **Step 2: Create Dockerfile**
```
Example for a Python app:

FROM python:3.9-slim

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

CMD ["python","app/app.py"]
```

## **Step 3: Configure GitHub Secrets**

In your GitHub repository, add the following secrets:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `ECR_REPOSITORY`

## **Step 4: Create GitHub Actions Workflow**

Path:
```
.github/workflows/ci-cd.yml
```
```
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build-test-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Login to Amazon ECR
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build Docker Image
        run:|
          docker build -t ${{ secrets.ECR_REPOSITORY }}:latest .

      - name: Tag Image
        run:|
          docker tag ${{ secrets.ECR_REPOSITORY }}:latest \
          ${{ secrets.ECR_REPOSITORY }}:latest

      - name: Run Tests
        run:|
          pip install -r requirements.txt
          pytest

      - name: Push to ECR
        run:|
          docker push ${{ secrets.ECR_REPOSITORY }}:latest
```

## **Step 5: Trigger the Pipeline**

- Push code to the `main` branch
- GitHub Actions automatically runs the pipeline
- Check workflow logs in GitHub
