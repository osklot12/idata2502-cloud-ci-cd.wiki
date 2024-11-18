# Cloud Implementation Report

## Table of Contents
1. [Introduction](#introduction)
2. [Initial Attempt with Azure](#initial-attempt-with-azure)
   - [Setup on Azure](#setup-on-azure)
   - [Challenges Faced on Azure](#challenges-faced-on-azure)
   - [Decision to Switch to Google Cloud](#decision-to-switch-to-google-cloud)
3. [Switch to Google Cloud](#switch-to-google-cloud)
   - [Google Cloud Setup](#google-cloud-setup)
   - [Infrastructure as Code (IaC) with Terraform](#infrastructure-as-code-iac-with-terraform)
   - [Configuration as Code (CaC) for Application Management](#configuration-as-code-cac-for-application-management)
4. [Docker Implementation](#docker-implementation)
   - [Overview](#overview)
   - [Dockerization Process](#dockerization-process)
5. [Using Packer for Image Management](#using-packer-for-image-management)
6. [Transition to Kubernetes](#transition-to-kubernetes)
7. [Code Structure and Functionality](#code-structure-and-functionality)
8. [CI/CD Workflows](#cicd-workflows)
9. [Unit Testing](#unit-testing)
10. [Final product](#final-product)
11. [Summary and Future Improvements](#summary-and-future-improvements)

---

## 1. Introduction

Continous Integration (CI) and Continous Deployment (CD) is essential for modern software development. This project is focused on the implementation of CI/CD pipelines to automate the building, testing and deployment of a containerized application. The initial site for hosting and depolyment was Azure, but was quickly exchanged with Google cloud as this was more favorable for the size of the project.

GitHub workflows is used to automate the tasks of linting, building, testing and deploying. With the use of Infrastructure as code (IaC) and Configuration as code (CaC) to ensure reproducability and scalability. Docker and Docker Compose were used for containerization, and Kuberenetes were later introduced to take over for Docker Compose in the orchestration of the containers.

The application is a simple task manager setup for the soul purpose of demonstrating the approach of deploying and managing applications in a cloud-based environment.

## 2. Initial Attempt with Azure

### Setup on Azure
Describe the initial setup using Azure, including resources provisioned, deployment configurations, and the application’s structure on the platform.

### Challenges Faced on Azure
List the primary issues encountered with Azure, such as limitations, integration difficulties, or technical constraints.

### Decision to Switch to Google Cloud
Explain the rationale for switching to Google Cloud, including benefits and the setup adjustments required to transition to a new cloud provider.

## 3. Switch to Google Cloud

### Google Cloud Setup
Detail the setup on Google Cloud, including initial configurations, account setup, and service provisioning.

### Infrastructure as Code (IaC) with Terraform
Explain the use of Terraform to manage infrastructure as code, describing how it simplified provisioning and allowed for consistent, repeatable setups.

### Configuration as Code (CaC) for Application Management
Describe Configuration as Code (CaC) practices, such as using YAML files for Kubernetes or Docker Compose, to manage application configurations across environments.

## 4. Docker Implementation

### Overview
Docker was used to containerize the application, making sure that each component and all tis dependencies were capsulated in lightweight containers. This made testing and development much easier as it provided an environment to do so. Frontend, backend and database all had seperate Docker images, allowing for modular and scalable architecture.

### Dockerization Process
#### Frontend
* **Dockerfile structure:** 
The Dockerfile for the frontend was made using a Node.js image:
```
FROM node:16-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install
COPY . .
CMD ["npm", "start"]
EXPOSE 3000
```
* **Steps:**
  1. Used a lightweight base image (`node:16-alpine`) for faster builds.
  2. Had layer chaching for the Docker by copying dependency files before adding source code.
  3. Exposed port 3000 for communication to the frontend service
  4. Set the entry point as `npm start`.
* **Best practices:**
  * A slim base image to reduce the image size and time to build
  * Used a `.dockerignore` file to exclude redundant files from the build context
  * Isolated the installation of dependencies to leverage Docker caching.

#### Backend
* **Dockerfile structure:** 
The backend docker was made using Python:
```
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt ./
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
EXPOSE 5000
```
* **Steps:**
  1. Chose a image that would reduce resource usage (`python:3.9-slim`).
  2. Used `pip` for intallation of dependencies from `requirements.txt`.
  3. Exposed port 5000 for communication access to the backend.
  4. Set the entry point as `python app.py`.
* **Best practices:**
  * Utilized caching during dependency intallation.
  * Multi-stage builds were planned for production stage to ensure quality of final image.

#### Database
* **Dockerfile structure:**
The database used a PostgreSQL image with environment variables for configuration:
```
FROM postgres:latest
ENV POSTGRES_DB=tomorrow_db
```
Username and password were hidden using secrets, but during development they were used directly in the docker file:
```
ENV POSTGRES_USER=••••••
ENV PSOTGRES_PASSWORD=••••••••
```


## 5. Using Packer for Image Management
### Overview
Packer created consistent machine images that could be used for deployment. These images stored all the necessary dependecies and configurations needed for both development and production environments. These pre-built images made deployment times shorter and provided standard environments.

### Packerization Process
* **Template Configuration:**
HashiCorp Configuration Language (HCL) was used to write the templates, with defined variabled for project-spesific settings:
```
variable "project

## 6. Transition to Kubernetes

### Overview of Kubernetes
Introduce Kubernetes as the solution for orchestration, explaining its role in scaling, load balancing, and managing containers.

### Deploying to Kubernetes
Describe the process of deploying Docker containers to a Kubernetes cluster, detailing the steps taken to test with Minikube and eventually deploy to Google Kubernetes Engine (GKE).

## 7. Code Structure and Functionality

### Backend Structure
Describe the backend structure, including key components and primary functionalities.

### Frontend Structure
Provide an overview of the frontend structure, including components, state management, and UI considerations.

### Core Application Functionality
Outline the main features of the application and describe how the frontend and backend work together.

## 8. CI/CD Workflows

### Overview of CI/CD Process
Explain the purpose of CI/CD workflows and the benefits they bring to the deployment process.

### Build Workflow
Describe the build workflow, focusing on Docker image creation and testing steps.

### Deploy Workflow
Detail the deployment workflow, explaining how code progresses from GitHub to the Kubernetes cluster.

### Linter Workflow
Outline the linter workflow and its importance for code quality.

### Unit Test Workflow
Explain the unit test workflow, including how it validates code functionality before deployment.

## 9. Unit Testing

### Purpose of Unit Tests
Outline the significance of unit tests in validating core functionality and ensuring reliability.

### Implementation of Unit Tests
Describe the structure and scope of unit tests, with examples of key areas tested.

### Testing Tools and Frameworks
List the tools and frameworks used for unit testing, such as JUnit for Java, and describe any challenges faced during implementation.

## 10. Final product
Describe how the final product turned out and how everything is streamlined

### Pictures of completed test
Add pictures of the completed test

## 11. Summary and Future Improvements
Summarize the cloud implementation experience, including key takeaways from transitioning to Google Cloud and Kubernetes. Outline possible future enhancements, such as expanding CI/CD workflows, adding monitoring, or optimizing performance.

---

