# End-to-End CI/CD Automation Using Jenkins, Docker, Kubernetes & Argo CD

**A Practical DevOps Project | Continuous Integration | GitOps Continuous Delivery | Monitoring**

## Project Overview

This project demonstrates an end-to-end DevOps implementation for building, containerizing, deploying, and monitoring a Java-based web application.

The project follows a CI/CD approach using Jenkins for Continuous Integration and Argo CD for GitOps-based Continuous Delivery.

The application is containerized using Docker and deployed on Kubernetes. Prometheus and Grafana are used for monitoring and visualization.

The main objective is to automate the software delivery process, reduce manual deployment activities, and understand how DevOps tools work together in a real-world application environment.

## Technology Stack

| Category | Tools |
|---|---|
| Application | Java Web Application |
| Build Tool | Maven |
| Version Control | Git, GitHub |
| Continuous Integration | Jenkins |
| Code Quality | SonarQube |
| Artifact Repository | Nexus |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Container Orchestration | Kubernetes |
| Continuous Delivery / GitOps | Argo CD |
| Monitoring | Prometheus, Grafana |
| Database | MySQL |
| Infrastructure | Linux, AWS EC2 |

## Project Architecture

```text
                 Developer
                     |
                     v
                  GitHub
                     |
                     v
                 Jenkins
             (Continuous Integration)
                     |
          +----------+-----------+
          |          |           |
          v          v           v
        Maven     SonarQube     Nexus
        Build     Analysis    Artifacts
          |
          v
      Docker Build
          |
          v
     Docker Image
          |
          v
       Docker Hub
          |
          |
          v
       Kubernetes <------- Argo CD
          |               (Continuous
          |                Delivery)
          v
    Running Application
          |
          v
   Prometheus + Grafana
       (Monitoring)
```

## 1. Source Code Management – Git and GitHub

- Maintained application source code in GitHub.
- Used Git for version control and tracking code changes.
- Connected the GitHub repository with Jenkins.
- Maintained deployment configuration files in Git for GitOps-based deployment.

## 2. Continuous Integration – Jenkins

Implemented a Jenkins pipeline to automate the application build and integration process.

### Jenkins Pipeline Stages

**1. Source Code Checkout**
- Jenkins retrieves application source code from GitHub.

**2. Maven Build**
- Uses Maven to resolve dependencies, compile source code, and package the application.

**3. Code Quality Analysis**
- Integrated SonarQube to analyze application source code and review code quality.

**4. Artifact Management**
- Integrated Nexus Repository Manager to store and manage packaged build artifacts.

**5. Docker Image Build**
- Builds Docker images for the application using Dockerfiles.

**6. Docker Hub Push**
- Pushes the generated Docker images to Docker Hub for deployment.

### Benefits
- Automates repetitive build activities.
- Provides a consistent application build process.
- Integrates code quality checks into the CI pipeline.
- Makes container images available for deployment.

## 3. Containerization – Docker

Used Docker to package the application and its dependencies into containers.

### Implementation

- Created Dockerfiles for application and database components.
- Built application Docker images.
- Configured application and database containers.
- Used Docker networking for communication between containers.
- Used Docker volumes where persistent storage was required.
- Used Docker Compose for managing multi-container application environments.
- Published Docker images to Docker Hub.

## 4. Container Orchestration – Kubernetes

Deployed the containerized application on Kubernetes.

Used Kubernetes manifests to define and manage application infrastructure.

### Kubernetes Resources

| Resource | Purpose |
|---|---|
| Namespace | Organizes and isolates Kubernetes resources |
| Deployment | Manages application pods and replicas |
| ReplicaSet | Maintains the required number of pods |
| Service | Provides network access to application pods |
| ConfigMap | Stores application configuration |
| Secret | Stores sensitive configuration |
| StatefulSet | Manages stateful workloads |
| PersistentVolume | Provides persistent storage |
| PersistentVolumeClaim | Requests storage for workloads |
| StorageClass | Defines storage provisioning |
| Ingress | Manages external HTTP/HTTPS access |
| HPA | Automatically scales pods based on metrics |
| PDB | Helps maintain application availability during disruptions |
| NetworkPolicy | Controls network communication between pods |
| ResourceQuota | Controls resource consumption within a namespace |

### Kubernetes Activities

- Deployed application workloads using YAML manifests.
- Configured Kubernetes services for application access.
- Managed application configuration using ConfigMaps and Secrets.
- Worked with persistent storage for stateful workloads.
- Practiced scaling and availability configurations.
- Used kubectl commands to inspect and troubleshoot cluster resources.

## 5. Continuous Delivery – Argo CD (GitOps)

Implemented GitOps-based Continuous Delivery using Argo CD.

Argo CD continuously monitors the desired Kubernetes configuration stored in Git and compares it with the live cluster state.

### Argo CD Workflow

1. Maintained Kubernetes manifests in a Git repository.
2. Connected the repository to Argo CD.
3. Configured an Argo CD application to track the deployment configuration.
4. Argo CD compares the desired state in Git with the live Kubernetes cluster.
5. Synchronization applies the desired configuration to Kubernetes.
6. Monitored application health and synchronization status through the Argo CD dashboard.

### Benefits

- Git acts as the source of truth for deployment configuration.
- Provides visibility into application synchronization status.
- Helps identify configuration drift.
- Makes Kubernetes deployment management easier.
- Supports a GitOps-based delivery workflow.

## 6. Monitoring – Prometheus and Grafana

Implemented monitoring using Prometheus and Grafana.

### Prometheus

- Used for collecting and storing monitoring metrics.
- Supports monitoring of Kubernetes infrastructure and workloads when the required metric sources are configured.
- Helps identify resource utilization and operational issues.

### Grafana

- Used to visualize metrics through dashboards.
- Provides visibility into monitored infrastructure and Kubernetes resources.
- Helps analyze resource utilization and application health.

## 7. End-to-End CI/CD Workflow

The complete application delivery process follows these steps:

1. Developer makes changes to application source code.
2. Changes are pushed to GitHub.
3. Jenkins checks out the latest source code.
4. Maven builds and packages the application.
5. SonarQube performs code quality analysis.
6. Nexus stores the build artifact.
7. Docker builds the application image.
8. Docker image is pushed to Docker Hub.
9. Kubernetes runs the containerized application.
10. Argo CD synchronizes Kubernetes manifests from Git with the cluster.
11. Prometheus collects monitoring metrics.
12. Grafana visualizes the monitoring data.

**CI is handled by Jenkins, while GitOps-based CD is handled by Argo CD.**

## 8. Project Repository Structure

The repository contains application source code, container configuration, Kubernetes manifests, and deployment-related files.

```text
docker-webapplication-k8s/
│
├── src/
│   └── Application source code
│
├── pom.xml
│
├── Docker-app/
│
├── Docker-db/
│
├── compose.yml
│
├── k8s/
│
├── kops/
│
├── manifests/
│
├── screenshots/
│
└── README.md
```

*Note: Directory names above illustrate the project organization. Refer to the actual repository for the complete file structure.*

## 9. Screenshots – Project Implementation Evidence

Screenshots are included to demonstrate the practical implementation of the project.

Add your screenshots inside the `screenshots/` directory.

### Jenkins CI/CD

![Jenkins Pipeline](screenshots/jenkins-pipeline.png)

### SonarQube Code Quality Analysis

![SonarQube](screenshots/sonarqube-dashboard.png)

### Nexus Artifact Repository

![Nexus](screenshots/nexus-artifact.png)

### Docker Images and Containers

![Docker](screenshots/docker-containers.png)

### Kubernetes Deployment

![Kubernetes](screenshots/kubernetes-pods.png)

### Argo CD – GitOps Deployment

![Argo CD](screenshots/argocd-application.png)

### Prometheus Monitoring

![Prometheus](screenshots/prometheus-targets.png)

### Grafana Dashboard

![Grafana](screenshots/grafana-dashboard.png)

*Replace the screenshot filenames above with the actual names of the images you upload.*

## 10. Key DevOps Skills Demonstrated

- Jenkins pipeline creation and CI automation.
- Maven-based Java application build and packaging.
- SonarQube integration for code quality analysis.
- Nexus artifact repository integration.
- Docker image creation and container management.
- Docker Compose for multi-container environments.
- Docker Hub image publishing.
- Kubernetes deployments, services, and pod management.
- Kubernetes configuration and persistent storage.
- Application scaling and availability configurations.
- GitOps-based Continuous Delivery using Argo CD.
- Prometheus and Grafana monitoring.
- Linux administration and deployment troubleshooting.
- Git and GitHub version control.

## 11. Project Outcome

Successfully worked on an end-to-end DevOps workflow covering application build automation, code quality analysis, artifact management, containerization, Kubernetes deployment, GitOps-based Continuous Delivery, and monitoring.

This project provided practical experience in integrating multiple DevOps tools into a software delivery workflow and understanding how applications are built, deployed, managed, and monitored in a containerized environment.

## GitHub Repository

**Repository:** https://github.com/AkhilaReddy08/docker-webapplication-k8s

## Author

**Akhila Reddy**

DevOps Engineer | AWS | Jenkins | Docker | Kubernetes | Argo CD | CI/CD
