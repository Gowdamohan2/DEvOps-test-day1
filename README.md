# Node.js CI/CD Pipeline with GitHub Actions, Docker, and AWS ECR

This project demonstrates a fully automated CI/CD pipeline for a Node.js web application using:

- GitHub Actions for Continuous Integration & Deployment
- ESLint for code quality
- Docker for containerization
- Docker Hub for image storage
- AWS ECR for production-grade container registry

---

## 🛠️ What I Did

1. Built a simple Node.js app using Express.js.
2. Added ESLint for maintaining consistent code quality.
3. Wrote a complete CI/CD pipeline using GitHub Actions, with secure environment setup via GitHub Secrets.
4. Created a production-ready `Dockerfile` to containerize the application.
5. Set up Docker Hub and AWS ECR to push images automatically.
6. Integrated Trivy security scanner to scan Docker images for vulnerabilities.
7. Used GitHub Actions secrets to securely pass credentials without exposing them in code.
8. Ensured the entire deployment process requires no manual Docker commands — everything runs on code push.

---

## 🚀 How CI/CD Works

On each push to the `main` branch:

1. Node.js is initialized with versions 16, 18, and 20 (parallel jobs).
2. `npm ci` installs dependencies.
3. `npm run lint` ensures code quality.
4. Docker image is built using the included `Dockerfile`.
5. Image is pushed to Docker Hub.
6. Image is scanned with Trivy for vulnerabilities.
7. Image is tagged and pushed to AWS ECR.
8. (Optional) The container can be deployed to ECS or EC2 from ECR.

All of this is done automatically through the GitHub Actions workflow.

---
