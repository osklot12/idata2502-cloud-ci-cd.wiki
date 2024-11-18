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
Provide an overview of Docker usage for containerizing the application.

### Dockerization Process
Outline the Dockerization process for both frontend and backend components, including Dockerfile structure, dependency management, and best practices followed.

## 5. Using Packer for Image Management
Explain how Packer was used to create machine images, helping standardize environment setups across cloud infrastructure and supporting consistency in both development and production.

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

