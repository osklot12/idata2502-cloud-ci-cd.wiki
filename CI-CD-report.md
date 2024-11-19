# 2502 - Cloud Services
###### Oskar Lothe - Christian Rø - Leander Haddal

## Table of Contents
1. [Introduction](#introduction)
2. [Methods](#methods)  
2.1 [Setup on Azure](#setup-on-azure)  
2.2 [Switch to Google Cloud](#switch-to-google-cloud)  
2.3 [Docker and Packer Implementation](#docker-and-packer-implementation)  
2.4 [Transition to Kubernetes](#transition-to-kubernetes)  
7. [Code Structure and Functionality](#code-structure-and-functionality)
8. [CI/CD Workflows](#cicd-workflows)
9. [Unit Testing](#unit-testing)
10. [Final product](#final-product)
11. [Summary and Future Improvements](#summary-and-future-improvements)

---

## 1. Introduction

Continous Integration (CI) and Continous Deployment (CD) is essential for modern software development. This project is focused on the implementation of CI/CD pipelines to automate the building, testing and deployment of a containerized application. The initial site for hosting and depolyment was Azure, but was quickly exchanged with Google cloud as this was more favorable for the size of the project.

The project began with Azure App Service but transitioned to Google Cloud due to budgetary constraints and a more suitable pricing model. Tools like Docker, Kubernetes, and Terraform were employed to containerize the application and manage infrastructure. The final product integrates CI/CD pipelines via GitHub Actions to ensure efficient, reliable software delivery.

The purpose of this report is to evaluate the effectiveness of the CI/CD processes implemented and to draw insights from transitioning between cloud platforms.

## 2. Methods
### 2.1 Setup on Azure
The initial plan for the project was to pull the containers straight from DockerHub into an Azure App Service. Azure has alot of documentation behind it, which made it an easy choice for hosting. The App Service gave options to host containers in a linux-based environment and a way to add user credentials of the private Docker Hub repository. Azure then exposed the port to a functional end point for the user. 

After everything was set up and the containers appeared with a functional URL, the free resource of Azure ran out. NTNU has resources that can be used by students in Azure, but these were hard to reach and ended up halting the progress of the project. The pricing options with azure were monthly and costly so it made sense to find a service with a "pay as you go" plan.

### 2.2 Switch to Google Cloud

Detail the setup on Google Cloud, including initial configurations, account setup, and service provisioning.

```
- name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v1
        with:
          credentials_json: ${{ secrets.GCP_CREDENTIALS }}
```

### Infrastructure as Code (IaC) with Terraform
Explain the use of Terraform to manage infrastructure as code, describing how it simplified provisioning and allowed for consistent, repeatable setups.

### Configuration as Code (CaC) for Application Management
Describe Configuration as Code (CaC) practices, such as using YAML files for Kubernetes or Docker Compose, to manage application configurations across environments.

### 2.3 Docker and Packer Implementation
Docker was used to containerize the application, making sure that each component and all tis dependencies were capsulated in lightweight containers. This made testing and development much easier as it provided an environment to do so. Frontend, backend and database all had seperate Docker images, allowing for modular and scalable architecture.

HashiCorp’s Packer was employed to create consistent machine images for development and production environments. However, as Kubernetes became the orchestration tool, pre-built machine images became redundant, replaced by container registries.

<details>
<summary>Frontend Docker</summary>

```
# build the svelte app
FROM node:18 AS builder

# set the working directory
WORKDIR /app

# copy package.json and package-lock.json files
COPY package*.json ./

# install dependencies
RUN npm install

# copy the rest the app's source code
COPY . .

# build the svelte app for production
RUN npm run build

# serve with nginx
FROM nginx:alpine

# copy the build output to the nginx html folder
COPY --from=builder /app/dist /usr/share/nginx/html

# expose port 80
EXPOSE 80

# start nginx server
CMD ["nginx", "-g", "daemon off;"]
```
</details>

<details>
<summary>Backend Docker</summary>

```
FROM openjdk:17-jdk-slim

# working directory in the container
WORKDIR /app

# copy the maven build output to the container
COPY target/backend.jar app.jar

# expose the port spring boot runs on
EXPOSE 8080

# run the spring boot application
ENTRYPOINT ["java", "-jar", "app.jar"]
```
</details>

<details>
<summary>Packer config</summary>

```
# installing plugins for packer
packer {
  required_plugins {
    googlecompute = {
      source  = "github.com/hashicorp/googlecompute"
      version = "~> 1"
    }

    ansible = {
      version = "~> 1"
      source = "github.com/hashicorp/ansible"
    }
  }
}
````
</details>

### 2.4 Kubernetes
As the project progressed, Docker Compose proved simple and reliable for development. While Docker Compose excels at development and small-scale testing, it lacks advanced orchestration features, such as automated scaling and load balancing. Kubernetes addresses these limitations by automating deployment, scaling, and managing containerized applications, making it a natural choice for transitioning to a production environment.

The task manager application is not something that "really" outgrew the limits of Docker Compose, but for the purpose of this project it did. Kubernetes are ment to automate alot of the work done on the infrastructure. Especially with a web application it would be inefficent to manually regulate resources as the traffic on the server fluctuates. Kubernetes measures the fluctuations in resource usage and adapts for it.

Switching from Docker Compose and Packer to Kubernetes took alot more research than first anticipated. Following best practice principles is a priority in this project, which ment switching to Kubernetes was a must. Initial setup of the Kuberenetes config is a longer proccess than just using Docker Compose as it requires more details. The time spent setting up for production is worth while for the time saved managing the applications resources while online.

Minikube was used to test Kubernetes configurations locally before deploying to Google Kubernetes Engine (GKE). Minikube allowed for quick iteration of deployment manifests and testing cluster-level configurations without incurring cloud costs.



### Core Application Functionality
Outline the main features of the application and describe how the frontend and backend work together.

## 2.5 CI/CD Workflows
CI/CD workflows automates alot of the important aspect in software. Building, testing and deploying a software while also stopping the deployment of a faulty product. This minimizes the risk for any errors to occur on the production side of the software while allowing for further development. The CI/CD process is a important tool in the modern tech-industry ensuring seamless collarboration, scalability, quick feedback, consistency, improved quality and faster delivery.

##### Linter Workflow
The linter makes sure the code is consistant throughout the whole project. It checks for bad syntaxes, and recommends best practice principles. This ensures only hihg-quality code is merged into the main branch.

Not all files needs to be checked by the linter, which is a trap one could easily fall into. It is important to define the scope the linter tool. In large projects this could slow down deployment, especially if the other workflows rely on the completion of the linter.

<details>
<summary>`super-linter.yml`</summary>

```
name: Lint Code Base

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  run-lint:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Run Super-Linter
        uses: github/super-linter@v5
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          VALIDATE_ALL_CODEBASE: false
          
          # Paths to lint
          FILE_PATHS: |
           backend/src/main/java/ntnu/idata2502/backend/
           backend/src/test/java/ntnu/idata2502/backend/
           backend/src/main/resources/
           backend/Dockerfile
           backend/.env

           frontend/src/
           frontend/src/classes/
           frontend/src/components/
           frontend/src/services/
           frontend/src/stores/
           frontend/src/styles/
           frontend/src/tests/
           frontend/src/utils/
           frontend/index.html
           frontend/Dockerfile
           frontend/package.json
           frontend/vite.config.js
           frontend/tsconfig.json

           infrastructure/cac/ansible/
           infrastructure/iac/terraform/
           infrastructure/k8s/
           infrastructure/packer/

         # File types to validate
         FILE_TYPES: |
           java
           yaml
           dockerfile
           env
           svelte
           javascript
           typescript
           css
           html
           json
           terraform
           hcl

         # Paths to exclude
         FILE_PATHS_EXCLUDE: |
           backend/target/
           frontend/node_modules/
           infrastructure/k8s/secrets/
           **/build/**
           **/*.log
```
</details>

##### Build Workflow
`build.yml` automates the build and packaging process of the front and backend into Docker images. Using Docker Hub to manage the containers and caching the dependecies to increase the efficency of the build process. The integration of Docker Hub is made through GitHub secrets where the username and password of the account is stored, ensuring safe image management.

Having multi-stage builds for both the frontend and the backend is a great "security" feature so that only production-quality assets are included in the final Docker images. It is also made in a modular fashion, making debugging and revising easier.

<details>
<summary>`build.yml`</summary>

```
name: Build and Push Containers

on:
  push:
    branches:
      - main

jobs:
  build-and-push-containers:
    runs-on: ubuntu-latest

    steps:
      # checkout the code
      - name: Checkout code
        uses: actions/checkout@v3

      # set up node.js for svelte app build
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: "18"

      # caching for node.js
      - name: Cache Node.js dependencies
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      # build the svelte app
      - name: Build Svelte app
        run: |
          cd frontend
          npm ci
          npm run build

      # set up JDK 17 for building the spring boot app
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          distribution: "adopt"
          java-version: "17"

      # caching for maven
      - name: Cache Maven dependencies
        uses: actions/cache@v3
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
          restore-keys: |
            ${{ runner.os }}-maven-

      # build the spring boot app using maven
      - name: Build Spring Boot app
        run: |
          cd backend
          ./mvnw clean package -DskipTests

      # log in to docker hub
      - name: Log in to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      # build svelte frontend image
      - name: Build Svelte app container
        run: |
          docker build -t osklot12/svelte-frontend:latest ./frontend

      # build spring backend image
      - name: Build Spring Boot backend image
        run: |
          docker build -t osklot12/spring-backend:latest ./backend

      # push svelte frontend docker image
      - name: Push Svelte frontend Docker image
        run: |
          docker push osklot12/svelte-frontend:latest

      # push spring backend docker image
      - name: Push Spring backend Docker image
        run: |
          docker push osklot12/spring-backend:latest
```

</details>

##### Deploy Workflow
The deployment is triggered only when all previous tests are completed without interuptions. The `deploy.yml` file leverages Terraform for IaC, Google Cloud for managing resources, and SSH security principles. This ensures consistent, efficent and secure deployments. Together with the other workflows, this makes sure all future releases of the application goes seamlessly.

<details>
<summary>`deploy.yml`</summary>

```
name: Deploy Infrastructure and Application

on:
  workflow_run:
    workflows:
      - Build and Push Containers
    types:
      - completed

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      # checkout code
      - name: Checkout code
        uses: actions/checkout@v3

      # authenticate with google cloud using the service account json key
      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v1
        with:
          credentials_json: ${{ secrets.GCP_CREDENTIALS }}

      # set up google cloud sdk
      - name: Set up Google Cloud SDK
        uses: google-github-actions/setup-gcloud@v1
        with:
          version: "latest"
          project_id: "idata2502-ci-cd"

      # set up terraform cli
      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: 1.4.5

      # terraform init
      - name: Terraform Init
        run: terraform init
        working-directory: infrastructure/iac/terraform/

      # refreshing before preceding with any command
      - name: Terraform Refresh
        run: terraform refresh
        working-directory: infrastructure/iac/terraform/

      # terraform plan
      - name: Terraform Plan
        run: terraform plan -out=tfplan
        working-directory: infrastructure/iac/terraform/

      # terraform apply with conditional approval
      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
        working-directory: infrastructure/iac/terraform/

      # set up ssh key for gce access
      - name: Set up SSH key
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.GCE_SSH_PRIVATE_KEY }}" > ~/.ssh/google_compute_engine
          echo "${{ secrets.GCE_SSH_PUBLIC_KEY }}" > ~/.ssh/google_compute_engine.pub
          chmod 600 ~/.ssh/google_compute_engine
          chmod 600 ~/.ssh/google_compute_engine.pub
          
```
</details>


##### Unit Test Workflow
# Write something about the unit tests here?!?!
The `unitTests.yml` workflow is run as the third workflow, right after building the application with `build.yml`. Vitest is used as the testing tool, as the frontend is made with a combination of Svelte and Vite.

<details>
<summary>`unitTests.yml`</summary>

```
name: Unit tests

on:
  push:
    branches:
      - main
      - workflow/testing # Remove in full release
  pull_request:
    branches:
      - main

jobs:
  run-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: List files in frontend directory
        run: ls -la ./frontend

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: "18"

      - name: Cache Node.js dependencies
        uses: actions/cache@v3
        with:
            path: ~/.npm
            key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
            restore-keys: |
              ${{ runner.os }}-node-

      - name: Install dependencies
        working-directory: ./frontend
        run: npm install

      - name: Run Vitest unit tests
        working-directory: ./frontend
        run: npx vitest --run

      - name: Upload test results if tests fail
        if: failure()
        uses: actions/upload-artifact@v3
        with:
          name: vitest-results
          path: frontend/src/tests
```
</details>

![image](https://github.com/user-attachments/assets/8102583c-db8a-4ea3-a282-e0582249fec6)

## 3. Results

## 4. Discussion  
### 4.1 Analysis  

### 4.2 Interpretation  

### 4.3 Conclusions  


## 5. Summary and Future work
Summarize the cloud implementation experience, including key takeaways from transitioning to Google Cloud and Kubernetes. Outline possible future enhancements, as expanding CI/CD workflows, adding monitoring, or optimizing performance.


## Referances  
 ##### Modern DevOps Practices, Gauraw Agarwal, 2021 [link](https://books.google.no/books/about/Modern_DevOps_Practices.html?id=p8s4EAAAQBAJ&printsec=frontcover&source=kp_read_button&hl=en&redir_esc=y#v=onepage&q&f=false)

---

## 7. Code Structure and Functionality (Not sure how/if this should be added to report)
The backend was setup using Springboot and designed to handle security, user managment and task managment. It uses a split up architecture with different controllers and services. These controllers utilize CRUD operations to manage and manipulate data. The backend also hosts important configurations like the JWT (JSON Web Token) authetication and connectivity to the database. 
<details>
<summary>Backend file structure</summary>

```
└── 📁backend
    └── 📁.mvn
        └── 📁wrapper
            └── maven-wrapper.properties
    └── 📁src
        └── 📁main
            └── 📁java
                └── 📁ntnu
                    └── 📁idata2502
                        └── 📁backend
                            └── 📁config
                                └── AppConfig.java
                                └── SecurityConfig.java
                            └── 📁controllers
                                └── AuthController.java
                                └── TaskController.java
                                └── UserController.java
                            └── 📁dto
                                └── LoginRequest.java
                                └── RegisterRequest.java
                                └── TaskRequest.java
                            └── 📁entities
                                └── Task.java
                                └── User.java
                            └── 📁exceptions
                                └── UserRegistrationException.java
                            └── 📁repositories
                                └── TaskRepository.java
                                └── UserRepository.java
                            └── 📁services
                                └── StandardTaskService.java
                                └── StandardUserDetailsService.java
                                └── StandardUserService.java
                                └── TaskService.java
                                └── UserService.java
                            └── 📁util
                                └── AuthUtil.java
                                └── JwtUtil.java
                            └── BackendApplication.java
                            └── JwtAuthenticationFilter.java
            └── 📁resources
                └── application-dev.yml
                └── application-prod.yml
                └── application.yml
        └── 📁test
            └── 📁java
                └── 📁ntnu
                    └── 📁idata2502
                        └── 📁backend
                            └── BackendApplicationTests.java
    └── 📁target
        └── 📁classes
            └── 📁ntnu
                └── 📁idata2502
                    └── 📁backend
                        └── 📁config
                            └── AppConfig.class
                            └── SecurityConfig.class
                        └── 📁controllers
                            └── AuthController.class
                            └── TaskController.class
                            └── UserController.class
                        └── 📁dto
                            └── LoginRequest.class
                            └── RegisterRequest.class
                            └── TaskRequest.class
                        └── 📁entities
                            └── Task.class
                            └── User.class
                        └── 📁exceptions
                            └── UserRegistrationException.class
                        └── 📁repositories
                            └── TaskRepository.class
                            └── UserRepository.class
                        └── 📁services
                            └── StandardTaskService.class
                            └── StandardUserDetailsService.class
                            └── StandardUserService.class
                            └── TaskService.class
                            └── UserService.class
                        └── 📁util
                            └── AuthUtil.class
                            └── JwtUtil.class
                        └── BackendApplication.class
                        └── JwtAuthenticationFilter.class
            └── application-dev.yml
            └── application-prod.yml
            └── application.yml
        └── 📁test-classes
            └── 📁ntnu
                └── 📁idata2502
                    └── 📁backend
                        └── BackendApplicationTests.class
    └── .env
    └── .gitattributes
    └── .gitignore
    └── Dockerfile
    └── mvnw
    └── mvnw.cmd
    └── pom.xml
```
</details>

### Frontend Structure
Provide an overview of the frontend structure, including components, state management, and UI considerations.

<details>
<summary>Frontend file structure</summary>

```
└── 📁frontend
    └── 📁public
        └── vite.svg
    └── 📁src
        └── 📁classes
            └── Task.js
            └── User.js
        └── 📁components
            └── 📁auth
                └── Login.svelte
                └── LoginPage.svelte
                └── Register.svelte
                └── RegisterPage.svelte
            └── 📁task
                └── AssigneeHandler.svelte
                └── Dashboard.svelte
                └── Task.svelte
                └── TaskCreator.svelte
                └── TaskPage.svelte
                └── TaskScroll.svelte
        └── 📁services
            └── 📁api
                └── api.js
        └── 📁stores
            └── authStore.js
            └── taskStore.js
        └── 📁styles
            └── app.css
        └── 📁tests
            └── 📁components
                └── TaskCard.test.ts
                └── TaskList.test.ts
            └── setupTests.ts
        └── 📁utils
            └── formatter.js
            └── routes.js
        └── App.svelte
        └── main.js
        └── svelte.d.ts
    └── .gitignore
    └── Dockerfile
    └── index.html
    └── jsconfig.json
    └── package-lock.json
    └── package.json
    └── README.md
    └── svelte.config.js
    └── tsconfig.json
    └── vite.config.js
    └── vitest.config.js
```
</details>
