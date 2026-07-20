# 🚀 Dockerized Apache Web Server with CI/CD Automation Using GitHub Actions

A simple DevOps project that demonstrates how to containerize an Apache web server using Docker and automate the build and deployment process using GitHub Actions. Every code push triggers a CI/CD pipeline that builds the Docker image, pushes it to Docker Hub, and verifies the deployment automatically. :contentReference[oaicite:0]{index=0}

---

## 📌 Project Overview

This project showcases:

- Docker containerization of an Apache web server
- Automated CI/CD pipeline using GitHub Actions
- Secure authentication using Docker Hub Personal Access Token
- Automatic Docker image build and push
- Running the container locally for deployment verification

---

## 🛠️ Technologies Used

- Docker
- Apache Web Server
- Git
- GitHub
- GitHub Actions
- Docker Hub
- Ubuntu Linux

---

## 📂 Project Structure

```
.
├── .github
│   └── workflows
│       └── main.yml
├── Dockerfile
├── index.html
└── README.md
```

---

## ⚙️ Workflow

```text
Developer
     │
     ▼
GitHub Repository
     │
     ▼
GitHub Actions
     │
 ┌─────────────┐
 │Build Image  │
 └─────────────┘
     │
     ▼
Docker Hub
     │
     ▼
Pull Docker Image
     │
     ▼
Run Apache Container
     │
     ▼
Application Available on Browser
```

---

## 📦 Dockerfile

The Dockerfile performs the following tasks:

- Uses Ubuntu as the base image
- Installs Apache Web Server
- Copies the custom HTML page
- Exposes port **80**
- Starts Apache in the foreground :contentReference[oaicite:1]{index=1}

---

## 🔄 CI/CD Pipeline

Whenever code is pushed to the **main** branch:

- Checkout source code
- Login to Docker Hub
- Build Docker image
- Push image to Docker Hub
- Pull latest image
- Run Docker container
- Verify application deployment automatically :contentReference[oaicite:2]{index=2}

---

## 🔐 GitHub Secrets

Create the following repository secrets:

| Secret | Description |
|---------|-------------|
| DOCKERHUB_USERNAME | Docker Hub Username |
| DOCKERHUB_TOKEN | Docker Hub Personal Access Token |

These secrets securely authenticate GitHub Actions with Docker Hub without exposing credentials. :contentReference[oaicite:3]{index=3}

---

## 🚀 Getting Started

### Clone Repository

```bash
git clone https://github.com/your-username/project.git

cd project
```

---

### Build Docker Image

```bash
docker build -t apache-server .
```

---

### Run Container

```bash
docker run -d -p 8080:80 apache-server
```

---

### Verify

Open your browser:

```
http://localhost:8080
```

The Apache web page should be displayed successfully. :contentReference[oaicite:4]{index=4}

---

## 🐳 Pull Image from Docker Hub

```bash
docker pull your-dockerhub-username/apache-ubuntu:latest
```

Run it:

```bash
docker run -d -p 8080:80 your-dockerhub-username/apache-ubuntu:latest
```

---

## 📸 Project Screenshots

- Project Structure
- Dockerfile
- GitHub Actions Workflow
- GitHub Secrets
- Docker Hub Repository
- Successful Workflow Execution
- Running Docker Container
- Apache Web Page

---

## 🎯 Key Features

- Automated Docker image build
- Continuous Integration using GitHub Actions
- Secure Docker Hub authentication
- Continuous Deployment workflow
- Lightweight Apache web server
- Simple and beginner-friendly DevOps project

---

## 📈 Learning Outcomes

Through this project, I gained hands-on experience in:

- Docker containerization
- Writing Dockerfiles
- Git version control
- GitHub repository management
- GitHub Actions workflows
- Docker Hub integration
- CI/CD automation
- Linux command-line operations

---

## 🔮 Future Enhancements

- Deploy on AWS EC2
- Add Kubernetes deployment
- Integrate Jenkins pipeline
- Add Nginx reverse proxy
- Implement monitoring using Prometheus & Grafana

---

## 👨‍💻 Author

**Shivaji D. Bedre**

- Linux Administrator
- DevOps Enthusiast
- AWS | Docker | Kubernetes | GitHub Actions

---

## ⭐ Support

If you found this project useful, don't forget to ⭐ star the repository and share your feedback.
