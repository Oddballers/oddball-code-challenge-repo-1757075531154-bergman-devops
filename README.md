# oddball-code-challenge-repo-1757075531154-bergman-devops

# Coding Challenge

## Problem Description
Hello Josh! As a DevOps Engineer at Oddball, you will be responsible for building and maintaining CI/CD pipelines and ensuring the smooth deployment of applications in a federal environment. In this challenge, you will create a CI/CD pipeline using GitHub Actions that automates the deployment of a sample application to AWS using Terraform and Ansible. Your task is to build a basic web application, containerize it using Docker, provision the infrastructure using Terraform, and configure the CI/CD pipeline to deploy the application automatically.

## Requirements
1. **Create a simple web application** that responds with "Hello, World!" when accessed. You can use any programming language you're comfortable with (e.g., Python, Node.js).
2. **Dockerize the application** so it can be run in a container.
3. **Use Terraform** to provision the following AWS resources:
   - An S3 bucket for static file hosting.
   - An ECS cluster for running the application container.
   - An RDS instance for any required database.
4. **Write Ansible playbooks** to configure the server and deploy the application.
5. **Set up a GitHub Actions CI/CD pipeline** that:
   - Builds the Docker image.
   - Pushes the image to a Docker registry (such as Docker Hub).
   - Deploys the application to AWS using Terraform and Ansible when changes are pushed to the main branch.

## Technical Specifications
- You will be provided with the following starter code files. Each file contains small bugs that you will need to identify and fix:
  - **app.py** (Sample web application)
  - **Dockerfile** (Docker configuration)
  - **main.tf** (Terraform configuration for AWS)
  - **playbook.yml** (Ansible playbook for deployment)
  - **ci.yml** (GitHub Actions workflow)

### Starter Code

**app.py**
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**Dockerfile**
```dockerfile
# Use the official Python image from the Docker Hub
FROM python:3.8-slim

# Set the working directory
WORKDIR /app

# Copy the requirements.txt file and install dependencies
COPY requirements.txt ./
RUN pip install -r requirements.txt

# Copy the application code
COPY . .

# Expose the port the app runs on
EXPOSE 5000

# Command to run the application
CMD ["python", "app.py"]
```

**main.tf**
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-app-bucket"
  acl    = "private"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_rds_instance" "my_db" {
  allocated_storage    = 20
  engine             = "mysql"
  engine_version     = "5.7"
  instance_class     = "db.t2.micro"
  name               = "mydb"
  username           = "admin"
  password           = "password"
  db_subnet_group_name = "default"
  vpc_security_group_ids = [aws_security_group.default.id]
}
```

**playbook.yml**
```yaml
- hosts: all
  become: yes
  tasks:
    - name: Install Docker
      apt:
        name: docker.io
        state: present

    - name: Start Docker service
      service:
        name: docker
        state: started
        enabled: yes

    - name: Run Docker container
      docker_container:
        name: myapp
        image: myapp:latest
        state: started
        ports:
          - "5000:5000"
```

**ci.yml**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker image
        run: |
          docker build -t myapp .

      - name: Push Docker image
        run: |
          docker tag myapp myrepo/myapp:latest
          docker push myrepo/myapp:latest

      - name: Deploy to AWS
        run: |
          terraform init
          terraform apply -auto-approve
```

## Evaluation Criteria
- **Functionality**: The application correctly returns "Hello, World!" and is successfully containerized and deployed.
- **Code Quality**: The code should be clean, well-organized, and follow best practices.
- **Infrastructure Management**: Terraform and Ansible scripts should successfully provision the required AWS resources and deploy the application.
- **CI/CD Pipeline**: The GitHub Actions workflow should work as intended, automating the build and deployment process.

## Submission Instructions
- Fork the provided repository and clone it to your local machine.
- Complete the coding challenge by making the necessary changes and fixing any bugs in the provided files.
- Push your changes to your forked repository.
- Submit a pull request to the original repository with a description of your changes and the steps to test your application.

You have 90 minutes to complete this challenge. Good luck, Josh!