
# Food Delivery — Continuous Delivery Pipeline

An academic DevOps experiment demonstrating continuous delivery using Jenkins and a food delivery web application.

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-Continuous_Delivery-orange?style=for-the-badge)

## Experiment Overview

This project demonstrates a continuous delivery pipeline using Jenkins to automate software delivery activities for a static food delivery web application.

The experiment illustrates how source code changes can progress through pipeline execution, artifact preparation and staging.

## Objectives

- Understand continuous delivery principles.
- Configure a Jenkins pipeline.
- Automate source code retrieval.
- Understand build artifact preparation.
- Demonstrate staging workflows.
- Inspect pipeline execution logs.

## Continuous Delivery Workflow

```mermaid
flowchart TD
    A[Developer Modifies Source Code] --> B[GitHub Repository]
    B --> C[Jenkins Pipeline]
    C --> D[Source Code Checkout]
    D --> E[Build and Validation]
    E --> F[Artifact Preparation]
    F --> G[Staging Environment]
    G --> H[Deployment Readiness]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML | Web application |
| Jenkins | Pipeline automation |
| Git | Source code management |
| GitHub | Remote repository |
| PowerShell | Local development and lab execution |

## Repository Structure

```text
Food-Delivery-CD-Experiment9/
├── index.html
├── Jenkinsfile
└── README.md
```

## Getting Started

```bash
git clone https://github.com/Nehaka-del/Food-Delivery-CD-Experiment9.git
cd Food-Delivery-CD-Experiment9
```

Open index.html to preview the application.

## Jenkins Pipeline Execution

1. Open the Jenkins dashboard.
2. Create or configure a Pipeline job.
3. Select Pipeline script from SCM.
4. Configure Git repository access.
5. Use Jenkinsfile as the script path.
6. Run the build.
7. Inspect pipeline stages and console output.
8. Verify generated artifacts and staging output according to the pipeline configuration.

## Learning Outcomes

- Continuous delivery fundamentals
- Jenkins pipeline configuration
- Automated software delivery
- Build artifact management
- Staging environment concepts
- Git and GitHub integration

## Related Project

[Food Delivery App — GitHub Actions](https://github.com/Nehaka-del/Food-Delivery-App)

## Author

[Neha K A](https://github.com/Nehaka-del)
