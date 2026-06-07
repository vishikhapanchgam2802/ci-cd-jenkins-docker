# CI/CD Pipeline using Jenkins, Docker & GitHub Webhooks

An automated CI/CD pipeline that triggers Docker image builds and deploys a Node.js Todo application on every GitHub code push using **Jenkins Webhooks**. The entire flow — from code push to live application — is fully automated.

---

## 🏗️ Pipeline Architecture

```
Developer pushes code
        │
        ▼
  GitHub Repository
        │
        │ Webhook (HTTP POST trigger)
        ▼
  Jenkins Server (EC2 - port 8080)
        │
        ├── Stage 1: Clone Repository
        ├── Stage 2: Build Docker Image & Run Tests
        ├── Stage 3: Push Image to DockerHub
        └── Stage 4: Deploy Container (docker compose up)
                │
                ▼
        App Live on EC2 (port 8000)
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Jenkins 2.541.1 | CI/CD automation server |
| Docker | Containerization |
| GitHub | Source code management |
| GitHub Webhooks | Automatic build triggers on push |
| Docker Compose | Container deployment |
| Node.js | Application runtime |
| AWS EC2 | Jenkins + app hosting |

---

## 📁 Project Structure

```
node-todo-cicd/
├── app.js                  # Node.js Todo application
├── Dockerfile              # Container image definition
├── docker-compose.yaml     # Deployment configuration
├── Jenkinsfile             # Declarative CI/CD pipeline
├── test.js                 # Application tests
├── package.json            # Node dependencies
├── views/
│   ├── todo.ejs            # Todo list UI
│   └── edititem.ejs        # Edit item UI
└── k8s/                    # Kubernetes manifests
    ├── deployment.yml
    ├── service.yml
    └── pod.yml
```

---

## ⚙️ Jenkins Pipeline Stages

```
┌──────────────┐   ┌─────────────────┐   ┌──────────────────┐   ┌──────────┐
│  Code Clone  │──▶│ Build & Test    │──▶│ Push to DockerHub│──▶│  Deploy  │
│  from GitHub │   │ docker build    │   │ docker push      │   │ compose  │
└──────────────┘   └─────────────────┘   └──────────────────┘   └──────────┘
```

---

## 🚀 Setup Instructions

### 1. Jenkins Setup on EC2

```bash
# Install Java
sudo apt update && sudo apt install openjdk-17-jdk -y

# Install Jenkins
curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update && sudo apt install jenkins -y
sudo systemctl start jenkins

# Install Docker & add Jenkins user to docker group
sudo apt install docker.io -y
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

### 2. Configure GitHub Webhook

1. Go to GitHub repo → **Settings** → **Webhooks** → **Add webhook**
2. Payload URL: `http://<EC2-Public-IP>:8080/github-webhook/`
3. Content type: `application/json`
4. Trigger: **Just the push event** ✅

### 3. Add DockerHub Credentials in Jenkins

1. Jenkins Dashboard → **Manage Jenkins** → **Credentials**
2. Add: Username + Password
3. ID: `dockerHubCreds`

### 4. Create Jenkins Pipeline Job

1. New Item → **Pipeline**
2. Build Triggers: ✅ **GitHub hook trigger for GITScm polling**
3. Pipeline: **Pipeline script from SCM** → Git → your repo URL

---

## 🔑 Key Concepts Demonstrated

- **Webhook-based automation**: Every `git push` triggers Jenkins automatically — zero manual builds
- **Declarative Pipeline**: Clean `Jenkinsfile` with 4 stages — Clone, Build, Push, Deploy
- **Tests in pipeline**: `npm run test` runs inside Docker build — 4 tests passing
- **DockerHub integration**: Image pushed to registry with credentials managed securely via Jenkins
- **Docker Compose deployment**: Container management handled by Docker Compose

---

## 🧠 What I Learned

- Setting up Jenkins from scratch on EC2 and integrating it with GitHub
- How GitHub Webhooks trigger Jenkins jobs in real-time on every code push
- Writing a declarative `Jenkinsfile` with multiple pipeline stages
- Managing sensitive credentials (DockerHub) securely in Jenkins
- The complete automated DevOps workflow: code → build → test → push → deploy

---

## 📸 Project Demo

*Built as part of my DevOps learning journey | AWS Certified Cloud Practitioner (CLF-C02)*<img width="1920" height="1020" alt="webhook green tick zoomed" src="https://github.com/user-attachments/assets/b01447da-4a4d-45e2-99f1-98ff580f69cd" />
<img width="1920" height="1020" alt="Webhook finalllll App is working " src="https://github.com/user-attachments/assets/359b7cd2-a6e1-418a-a66f-c23723bfacc4" />
<img width="1920" height="1020" alt="Webhook build success " src="https://github.com/user-attachments/assets/8e35ab20-79a8-4016-b7b0-0b678404f387" />
<img width="1920" height="1020" alt="success" src="https://github.com/user-attachments/assets/ec2e3c50-9452-4408-a243-dc499c209714" />
