# NodeJS-Demo-CI-CD

This repository contains a simple "Hello, World!" Node.js web application with a CI/CD pipeline configured using GitHub Actions.

## Getting Started

To run this application locally, you need to have Docker installed.

1.  **Build the Docker image:**

    ```bash
    docker build -t nodejs-demo-ci-cd .
    ```

2.  **Run the Docker container:**

    ```bash
    docker run -p 3000:3000 nodejs-demo-ci-cd
    ```

Once the container is running, you can access the application at `http://localhost:3000`.

## CI/CD Pipeline

This repository has a CI/CD pipeline configured in `.github/workflows/main.yml`. The pipeline is triggered on every push to the `main` branch and performs the following steps:

1.  **Install Dependencies:** Installs the Node.js dependencies.
2.  **Test:** Runs the automated tests to ensure the application is working correctly.
3.  **Build and Push:** Builds a Docker image of the application and pushes it to Docker Hub.

For the pipeline to successfully push the Docker image to Docker Hub, you need to configure the following secrets in your repository's settings:

*   `DOCKERHUB_USERNAME`: Your Docker Hub username.
*   `DOCKERHUB_TOKEN`: A Docker Hub access token.

## Directory Structure

```
.
├── .github/workflows/main.yml  # GitHub Actions workflow for CI/CD
├── .gitignore                  # Files and directories to be ignored by Git
├── Dockerfile                  # Defines the Docker image for the application
├── index.js                    # The main application file
├── index.test.js               # Tests for the application
├── LICENSE                     # MIT License
├── package.json                # Project metadata and dependencies
└── README.md                   # This file
```
