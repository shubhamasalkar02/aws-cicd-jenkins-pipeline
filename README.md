<div align="center">

# 🚀 AWS CI/CD PIPELINE WITH JENKINS, DOCKER & AUTOMATIC ROLLBACK

### End-to-End DevOps Project | Continuous Integration | Continuous Deployment | AWS EC2

![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red?logo=jenkins)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue?logo=docker)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-orange?logo=ubuntu)
![GitHub](https://img.shields.io/badge/GitHub-Repository-black?logo=github)

Automating application deployment using Jenkins, Docker, GitHub and AWS EC2 with an automatic rollback mechanism.

</div>

---

# 📌 1. PROJECT OVERVIEW

This project demonstrates an end-to-end CI/CD (Continuous Integration and Continuous Deployment) Pipeline using GitHub, Jenkins, Docker, Linux and AWS EC2.

Whenever application code is updated in GitHub, Jenkins executes the pipeline to build a Docker image, deploy the application and validate the deployment.

If the new deployment fails its health check, the pipeline attempts to restore the previously running Docker image.

### 🎯 Project Objectives

- Automate application deployment using Jenkins.
- Integrate GitHub with Jenkins.
- Build Docker images automatically.
- Deploy applications on AWS EC2.
- Implement application health checks.
- Configure automatic rollback for failed deployments.
- Understand real-world DevOps CI/CD workflows.

---

# 🏗️ 2. PROJECT ARCHITECTURE

### CI/CD Architecture Diagram

             👨‍💻 Developer
                   |
                   v
            GitHub Repository
                   |
                   v
           GitHub Webhook
                   |
                   v
          Jenkins CI/CD Pipeline
                   |
                   v
             Source Checkout
                   |
                   v
           Docker Image Build
                   |
                   v
           Docker Image Versioning
                   |
                   v
             Docker Save (.tar)
                   |
                   v
              SCP Transfer
                   |
                   v
              AWS EC2 Server
                   |
                   v
             Docker Image Load
                   |
                   v
          New Container Deployment
                   |
                   v
             Health Check
                   |
             +-----+-----+
             |           |
           PASS        FAIL
             |           |
             v           v
       Deployment    Remove Failed
        Successful     Container
                         |
                         v
                   Previous Image
                      Restore
                         |
                         v
                   Rollback Attempt
### 🔄 CI/CD Workflow

1. Developer pushes code to GitHub.
2. Jenkins receives the configured pipeline trigger.
3. Jenkins checks out the latest source code.
4. Docker builds a new image.
5. Image is tagged using the Jenkins build number.
6. Docker image is exported as a TAR archive.
7. SCP transfers the archive to AWS EC2.
8. SSH executes remote deployment commands.
9. The new Docker container starts.
10. Application health check is performed.
11. If successful, the new version remains deployed.
12. If unsuccessful, the pipeline attempts automatic rollback.

---

# ⭐ 3. PROJECT HIGHLIGHTS

| Feature | Description |
|---|---|
| Automated CI/CD | Jenkins pipeline automation |
| GitHub Integration | Source code management |
| Docker Build | Automated Docker image creation |
| Image Versioning | Jenkins build number tagging |
| AWS EC2 Deployment | Cloud-based application hosting |
| SSH & SCP | Secure remote deployment and transfer |
| Health Check | Deployment validation |
| Automatic Rollback | Previous image restoration attempt |
| Jenkins Console | Build and deployment logs |

---

# 🛠️ 4. TECHNOLOGIES USED
| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud Infrastructure |
| Ubuntu Linux | Operating System |
| Jenkins | CI/CD Automation |
| Docker | Containerization |
| Git | Version Control |
| GitHub | Source Code Repository |
| GitHub Webhook | Pipeline Trigger |
| Nginx | Web Server |
| Shell Scripting | Automation |
| SSH | Remote Server Access |
| SCP | File Transfer |

---

# 📂 5. PROJECT STRUCTURE
```text
aws-cicd-jenkins-pipeline/
│
├── app/
│   └── index.html
│
├── project screenshots/
│   ├── Deployment-Console-Output.png
│   ├── Jenkins-Dashboard.png
│   ├── Jenkins-Pipeline-Config.png
│   ├── aws-ec2-deployment.png
│   ├── jenkins-pipeline-success-1.png
│   ├── jenkins-pipeline-success.png
│   └── rollback-success.png
│
├── .gitignore
├── Dockerfile
├── Jenkinsfile
└── README.md
```
### 📄 File Description

| File | Description |
|---|---|
| app/index.html | Application frontend |
| Dockerfile | Docker image configuration |
| Jenkinsfile | CI/CD pipeline stages |
| .gitignore | Git ignored files |
| project screenshots/ | Project screenshots |
| README.md | Project documentation |

---

# ⚙️ 6. PREREQUISITES

Before starting this project, install or configure:

- Git
- Docker
- Jenkins
- AWS Account
- AWS EC2 Ubuntu Instance
- GitHub Account
- SSH Key Pair
- Jenkins Required Plugins

Important: Configure Docker access for the Jenkins agent and store the EC2 SSH private key securely in Jenkins Credentials.

---

# 🚀 7. PROJECT SETUP

## Step 1: Clone Repository
```bash
git clone https://github.com/shubhamasalkar02/aws-cicd-jenkins-pipeline.git

cd aws-cicd-jenkins-pipeline
```
Check files:

```bash
ls -la
```
## Step 2: Install Git

```bash
sudo apt update
sudo apt install git -y
```
Verify:

```bash
git --version
```
## Step 3: Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
```
Start Docker:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```
Verify:

```bash
docker --version
```
## Step 4: Create AWS EC2 Instance

1. Open AWS Management Console.
2. Navigate to EC2.
3. Launch Ubuntu Server.
4. Select an instance type.
5. Create or select an SSH Key Pair.
6. Configure Security Group.
7. Launch the instance.

### Security Group Configuration

| Port | Purpose |
|---|---|
| 22 | SSH |
| 80 | Web Application |
| 8080 | Jenkins (if applicable) |

Restrict SSH and Jenkins access to trusted IP addresses.

## Step 5: Connect to AWS EC2

```bash
chmod 400 your-key.pem
```

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```
Replace the key filename and IP with your actual values.

## Step 6: Install Docker on EC2

```bash
sudo apt update
sudo apt install docker.io -y
```

```bash
sudo systemctl start docker
sudo systemctl enable docker
```
Verify:

```bash
sudo docker --version
```
## Step 7: Configure Jenkins

1. Open Jenkins Dashboard.
2. Install required plugins.
3. Configure Git integration.
4. Install SSH Agent Plugin.
5. Configure Jenkins Credentials.
6. Add EC2 SSH private key.

Credential ID used in the pipeline:

```text
ec2-ssh-key
```
7. Create a Jenkins Pipeline Job.
8. Connect the GitHub repository.
9. Configure the pipeline to use the repository Jenkinsfile.

## Step 8: Configure GitHub Webhook

1. Open GitHub Repository.
2. Navigate to Settings.
3. Open Webhooks.
4. Add Jenkins webhook endpoint.
5. Select Push Events.
6. Save the webhook.
7. Verify webhook delivery.

Configure the Jenkins job to respond to the webhook trigger.

---

# 🐳 8. DOCKERFILE EXPLANATION

### Dockerfile

```dockerfile
FROM nginx:alpine

COPY app/index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```
### Explanation

| Command | Purpose |
|---|---|
| FROM | Uses Nginx Alpine image |
| COPY | Copies application HTML |
| EXPOSE | Documents port 80 |
| CMD | Starts Nginx server |

### Build Docker Image

```bash
docker build -t aws-cicd-app:manual .
```
### Run Docker Container

```bash
docker run -d --name aws-cicd-test -p 8082:80 aws-cicd-app:manual
```
Open:

```text
http://localhost:8082
```

Check container:

```bash
docker ps
```
Cleanup test container:

```bash
docker rm -f aws-cicd-test
```
---
# 🔧 9. JENKINS PIPELINE

The Jenkinsfile automates the complete CI/CD workflow.

### Pipeline Stages

| Stage | Description |
|---|---|
| 1. Checkout | GitHub source checkout |
| 2. Build Docker Image | Builds versioned Docker image |
| 3. Deploy Locally | Runs container on port 8082 |
| 4. Prepare Image | Exports Docker image as TAR |
| 5. Deploy to EC2 | Transfers image using SCP and SSH |
| 6. Health Check | Validates application availability |
| 7. Rollback | Attempts previous image restoration |

### Important Docker Commands

Build image:
```bash
docker build -t aws-cicd-app:${BUILD_NUMBER} .
```
Run container:
```bash
docker run -d --name aws-cicd-app -p 8082:80 aws-cicd-app:${BUILD_NUMBER}
```
Save image:
```bash
docker save -o aws-cicd-app-${BUILD_NUMBER}.tar aws-cicd-app:${BUILD_NUMBER}
```
Transfer image:
```bash
scp aws-cicd-app-${BUILD_NUMBER}.tar ubuntu@YOUR_EC2_PUBLIC_IP:/tmp/
```
Load image:
```bash
sudo docker load -i /tmp/aws-cicd-app-${BUILD_NUMBER}.tar
```
Deploy on EC2:

```bash
sudo docker run -d --name aws-cicd-app -p 80:80 aws-cicd-app:${BUILD_NUMBER}
```
---

# 🔁 10. AUTOMATIC ROLLBACK MECHANISM

Automatic rollback is one of the most important features of this project.

### How Automatic Rollback Works

1. Identify the previously running Docker image.
2. Load the new Docker image.
3. Stop and remove the previous container.
4. Start the new application container.
5. Perform application health check.
6. If successful, continue with the new deployment.
7. If unsuccessful, remove the failed container.
8. Attempt to restore the previous Docker image.

### Rollback Architecture

       New Docker Image
              |
              v
       Deploy on AWS EC2
              |
              v
          Health Check
              |
        +-----+-----+
        |           |
      PASS         FAIL
        |           |
        v           v
   New Version   Remove Failed
    Running       Container
                     |
                     v
                Restore Old
                  Image
                     |
                     v
                Rollback
                 Attempt
Note: The current pipeline uses a basic TCP port availability check. Production deployments should use an HTTP health endpoint and validate the application response. Rollback is an attempted recovery, not a guarantee.

---

# 🧪 11. TESTING & VALIDATION

| Test Case | Expected Result |
|---|---|
| GitHub Push | Jenkins Pipeline Trigger |
| Docker Build | New Docker Image |
| Local Deployment | Container Running |
| SCP Transfer | Image Transferred |
| EC2 Deployment | Application Accessible |
| Health Check | Deployment Validation |
| Failed Deployment | Rollback Attempt |

### Useful Commands

Check running containers:
```bash
docker ps
```
Check Docker images:
```bash
docker images
```
Check application logs:
```bash
docker logs aws-cicd-app
```
Check Jenkins:
```text
Jenkins Dashboard → Pipeline Job → Build History → Console Output
```

---

# 📸 12. PROJECT SCREENSHOTS

### 1. Jenkins Dashboard

![Jenkins Dashboard](project%20screenshots/Jenkins-Dashboard.png)

### 2. Jenkins Pipeline Configuration

![Jenkins Pipeline Configuration](project%20screenshots/Jenkins-Pipeline-Config.png)

### 3. Jenkins Pipeline Success

![Jenkins Pipeline Success](project%20screenshots/jenkins-pipeline-success.png)

### 4. Jenkins Pipeline Build Details

![Jenkins Pipeline Details](project%20screenshots/jenkins-pipeline-success-1.png)

### 5. AWS EC2 Deployment

![AWS EC2 Deployment](project%20screenshots/aws-ec2-deployment.png)

### 6. Deployment Console Output

![Deployment Console Output](project%20screenshots/Deployment-Console-Output.png)

### 7. Automatic Rollback

![Rollback Success](project%20screenshots/rollback-success.png)

---

# 📚 13. KEY LEARNING OUTCOMES

Through this project, I gained practical experience in:
- Understanding end-to-end CI/CD workflows.
- Git and GitHub integration.
- Jenkins Declarative Pipeline.
- Jenkinsfile configuration.
- Docker image building.
- Docker container management.
- Docker image versioning.
- AWS EC2 deployment.
- Linux administration.
- SSH remote connectivity.
- SCP file transfer.
- Shell scripting.
- Application health checks.
- Automatic rollback concepts.
- Deployment troubleshooting.
- Cloud deployment automation.

---

# 💼 14. REAL-WORLD APPLICATIONS 🚀

This project demonstrates concepts used in:

- Automated software releases.
- CI/CD pipeline implementation.
- Container-based application deployment.
- Cloud infrastructure management.
- Deployment failure recovery.
- Version-controlled releases.
- Reducing manual deployment activities.

---

# 🔐 15. SECURITY BEST PRACTICES

- Never upload SSH private keys to GitHub.
- Never expose AWS credentials in source code.
- Use Jenkins Credentials for sensitive information.
- Restrict SSH access through Security Groups.
- Secure Jenkins Dashboard access.
- Use environment variables for configuration.
- Validate deployments using proper HTTP health checks.
- Clean unused Docker images and containers.
- Delete unused AWS resources to avoid unnecessary charges.

---

# 🏁 16. CONCLUSION

This project demonstrates an end-to-end AWS CI/CD Pipeline using Jenkins, Docker, GitHub and AWS EC2.

By implementing automated Docker image building, deployment, health checks and rollback logic, I gained practical experience in real-world DevOps workflows.

This project strengthened my understanding of:

CI/CD Automation | Docker | Jenkins | AWS EC2 | Linux | Git | GitHub | Shell Scripting | Deployment Automation

---

# 👨‍💻 AUTHOR

## Shubham Asalkar

Aspiring DevOps Engineer | AWS Cloud Engineer

- GitHub: https://github.com/shubhamasalkar02
- LinkedIn: https://www.linkedin.com/in/shubham-asalkar-223281285/ 
- Project Repository: https://github.com/shubhamasalkar02/aws-cicd-jenkins-pipeline

---

<div align="center">

### ⭐ If you find this project useful, please give it a STAR!

Thank You for Visiting My Project! 🚀

</div>
