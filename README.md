🚀 AWS CI/CD Pipeline with Jenkins, Docker & Automatic Rollback

End-to-End DevOps Project | Automated Build | Continuous Integration | Continuous Deployment | AWS EC2

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Jenkins-CI%2FCD-red?logo=jenkins" />
  <img src="https://img.shields.io/badge/Docker-Containerization-blue?logo=docker" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu-orange?logo=ubuntu" />
  <img src="https://img.shields.io/badge/GitHub-Source%20Code-black?logo=github" />
  <img src="https://img.shields.io/badge/Deployment-Automated-success" />
</p>---

📌 1. Project Overview

This project demonstrates an end-to-end CI/CD pipeline using Jenkins, Docker, GitHub, and AWS EC2.

The main objective is to automate the application build and deployment process whenever new code is pushed to the GitHub repository.

Jenkins automatically checks out the source code, builds a Docker image, deploys the application, transfers the Docker image to an AWS EC2 instance, and verifies the deployment.

An automatic rollback mechanism is implemented to restore the previous working Docker image if the new deployment fails its health check.

🎯 Project Objectives

- Automate application deployment using Jenkins.
- Integrate GitHub with Jenkins using a webhook.
- Build Docker images automatically.
- Deploy containerized applications on AWS EC2.
- Implement deployment health checks.
- Restore the previous working version when deployment fails.
- Reduce manual deployment effort and downtime.

🏗️ 2. Project Architecture

flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Webhook]
    C --> D[Jenkins Pipeline]
    D --> E[Checkout Source Code]
    E --> F[Build Docker Image]
    F --> G[Local Docker Deployment]
    F --> H[Save Docker Image as TAR]
    H --> I[SCP Transfer to EC2]
    I --> J[Docker Load on EC2]
    J --> K[Deploy New Container]
    K --> L{Health Check}
    L -->|Success| M[Application Running]
    L -->|Failure| N[Remove Failed Container]
    N --> O[Restore Previous Image]
    O --> P[Previous Application Restored]

🛠️ 3. Technologies Used

Technology| Purpose
AWS EC2| Cloud server for application deployment
Ubuntu Linux| Operating system
Jenkins| CI/CD automation
Docker| Application containerization
Git| Version control
GitHub| Source code management
GitHub Webhook| Pipeline trigger
Shell Scripting| Deployment and rollback automation
SSH| Secure remote server access
SCP| Docker image transfer

⚙️ 4. Project Features

1. Automated pipeline execution.
2. GitHub source code integration.
3. Jenkins Declarative Pipeline.
4. Docker image creation with unique build numbers.
5. Local container deployment.
6. Docker image export using "docker save".
7. Secure image transfer using SCP and SSH.
8. Automated AWS EC2 deployment.
9. Deployment health check.
10. Automatic rollback to the previous Docker image.
11. Jenkins console-based deployment status.

📂 5. Project Repository Structure

aws-cicd-jenkins-pipeline/
│
├── app/
│   └── index.html
│
├── project screenshots/
│
├── Dockerfile
│
├── Jenkinsfile
│
├── .gitignore
│
└── README.md

File Description

File| Description
"app/index.html"| Application frontend
"Dockerfile"| Builds the Nginx-based Docker image
"Jenkinsfile"| Defines CI/CD and rollback stages
".gitignore"| Excludes unnecessary files
"project screenshots/"| Project execution screenshots
"README.md"| Project documentation

---

🚀 6. Complete Project Implementation

Step 1: Install Required Tools

Before starting, make sure the following tools are available:

- Ubuntu Linux
- Git
- Docker
- Jenkins
- AWS account
- GitHub account

Install Git

sudo apt update
sudo apt install git -y

Verify:

git --version

Install Docker

sudo apt update
sudo apt install docker.io -y

Start Docker:

sudo systemctl start docker
sudo systemctl enable docker

Verify:

docker --version

Check Docker service:

sudo systemctl status docker

Step 2: Clone the GitHub Repository

Clone the project:

git clone https://github.com/shubhamasalkar02/aws-cicd-jenkins-pipeline.git

Navigate into the project:

cd aws-cicd-jenkins-pipeline

Check project files:

ls -la

Step 3: Create an AWS EC2 Instance

1. Log in to AWS Management Console.
2. Open EC2 Dashboard.
3. Launch a new EC2 instance.
4. Select Ubuntu Server.
5. Choose an appropriate instance type.
6. Create or select a key pair.
7. Configure the security group.
8. Launch the instance.

Security Group Configuration

Configure only the ports required for your setup.

Port| Purpose
22| SSH access
80| Application access
8080| Jenkins access, if Jenkins runs on this instance

Restrict SSH and Jenkins access to trusted IP addresses wherever possible.

Connect to EC2

chmod 400 your-key.pem

ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP

Replace the placeholder with your actual key file and EC2 public IP.

Step 4: Install Docker on AWS EC2

Update packages:

sudo apt update

Install Docker:

sudo apt install docker.io -y

Start Docker:

sudo systemctl start docker
sudo systemctl enable docker

Verify:

sudo docker --version

Step 5: Configure Jenkins

Make sure Jenkins is installed and running on your Jenkins server.

Open Jenkins:

http://YOUR_JENKINS_SERVER_IP:8080

Required Jenkins Configuration

1. Install the required Jenkins plugins.
2. Configure Git integration.
3. Configure Docker access for the Jenkins agent.
4. Install the SSH Agent plugin.
5. Add your EC2 SSH private key in Jenkins Credentials.
6. Set the credential ID to:

ec2-ssh-key

7. Create a Pipeline job.
8. Connect it to your GitHub repository.
9. Configure the Jenkinsfile as the pipeline definition.

Important: The Jenkins agent executing this pipeline needs Docker CLI access, the SSH Agent plugin and appropriate permissions.

Step 6: Configure GitHub Webhook

1. Open your GitHub repository.
2. Navigate to Settings.
3. Open Webhooks.
4. Add a webhook pointing to your Jenkins GitHub webhook endpoint.
5. Select the required push event.
6. Save the webhook.
7. Verify webhook delivery.

The Jenkins job must also be configured to respond to the GitHub push trigger.

Step 7: Understand the Dockerfile

The project uses an Nginx Alpine base image.

FROM nginx:alpine

COPY app/index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

Explanation

- "FROM nginx:alpine" – Uses a lightweight Nginx image.
- "COPY" – Copies the application HTML file into the Nginx web directory.
- "EXPOSE 80" – Documents the application port.
- "CMD" – Starts the Nginx server in the foreground.

Step 8: Understand the Jenkinsfile

The Jenkinsfile contains the automation logic.

Pipeline Stages

Stage 1: Checkout

checkout scm

Retrieves the source code from GitHub.

Stage 2: Build Docker Image

docker build -t aws-cicd-app:${BUILD_NUMBER} .

Creates a Docker image with a unique Jenkins build number.

Stage 3: Deploy Locally

docker rm -f aws-cicd-app || true

docker run -d --name aws-cicd-app \
-p 8082:80 aws-cicd-app:${BUILD_NUMBER}

Runs the newly created image locally on port 8082.

Stage 4: Prepare Docker Image

docker save -o aws-cicd-app-${BUILD_NUMBER}.tar \
aws-cicd-app:${BUILD_NUMBER}

Exports the Docker image into a TAR archive.

Stage 5: Transfer Image to EC2

scp aws-cicd-app-${BUILD_NUMBER}.tar \
ubuntu@YOUR_EC2_PUBLIC_IP:/tmp/

Transfers the image archive to the EC2 server.

Stage 6: Deploy on AWS EC2

sudo docker load -i /tmp/aws-cicd-app-${BUILD_NUMBER}.tar

Loads the Docker image on the EC2 instance.

The pipeline then starts the new container:

sudo docker run -d --name aws-cicd-app \
-p 80:80 aws-cicd-app:${BUILD_NUMBER}

Stage 7: Health Check

timeout 5 bash -c '</dev/tcp/127.0.0.1/80'

Checks whether the application port is accepting TCP connections.

Stage 8: Automatic Rollback

If the new deployment fails its health check:

1. The failed container is removed.
2. The previous Docker image is identified.
3. The previous image is started again.
4. Jenkins reports the failed deployment.

This provides a basic automated recovery mechanism.

---

🧪 7. Testing and Validation

The following scenarios are included in the project testing workflow.

Test Scenario| Expected Result
GitHub code push| Jenkins pipeline trigger
Docker image build| New image created
Local deployment| Container runs on port 8082
EC2 image transfer| TAR file transferred
EC2 deployment| Application accessible on port 80
Successful health check| Deployment succeeds
Failed health check| Previous image restored

Verify Docker Containers

docker ps

Verify Docker Images

docker images

Check Jenkins Console Output

Open the Jenkins job and select:

Build History → Console Output

Check the deployment and rollback messages.

---

📸 8. Project Screenshots

Screenshots are available in the "project screenshots/" directory.

1. Jenkins Pipeline Execution

Shows Jenkins pipeline execution and build status.

2. Docker Image Build

Shows Docker image creation and build version.

3. AWS EC2 Deployment

Shows application deployment on the AWS EC2 instance.

4. Application Running

Shows the deployed application in the browser.

5. Automatic Rollback

Shows rollback execution in Jenkins Console Output.

Add the corresponding repository screenshot files below each section using relative Markdown image paths.

---

📚 9. Learning Outcomes

Through this project, I gained practical experience in:

- Understanding end-to-end CI/CD workflows.
- Integrating GitHub with Jenkins.
- Creating Jenkins Declarative Pipelines.
- Writing and understanding Jenkinsfiles.
- Building Docker images.
- Managing Docker containers.
- Using Docker image versioning.
- Deploying applications on AWS EC2.
- Performing remote deployment using SSH.
- Transferring Docker images using SCP.
- Implementing deployment health checks.
- Understanding automated rollback strategies.
- Troubleshooting deployment failures.
- Understanding cloud infrastructure and automation.

💼 10. Real-World Applications

This project demonstrates concepts used in real-world DevOps environments:

- Automated application releases.
- Container-based deployments.
- CI/CD pipeline automation.
- Cloud server deployment.
- Deployment failure recovery.
- Application availability improvement.
- Version-controlled deployments.

🔐 11. Security and Best Practices

- Never upload private SSH keys to GitHub.
- Never expose AWS credentials in source code.
- Use Jenkins Credentials for sensitive information.
- Restrict SSH access using security group rules.
- Avoid hardcoding EC2 public IP addresses in Jenkinsfiles.
- Prefer environment variables or managed configuration for deployment targets.
- Use proper HTTP-level health checks for production applications.
- Retain previous image versions until rollback is no longer required.

🏁 12. Conclusion

This project demonstrates an automated CI/CD deployment workflow using Jenkins, Docker, GitHub, and AWS EC2.

By implementing automated image building, remote deployment, health checks, and rollback functionality, the project demonstrates practical knowledge of DevOps automation and cloud deployment.

It helped me understand how application deployment can be automated, how deployment failures can be handled, and how previous working versions can be restored.

---

👨‍💻 Author

Shubham Asalkar

Aspiring DevOps Engineer | AWS Cloud Engineer

- GitHub: https://github.com/shubhamasalkar02
- LinkedIn: https://www.linkedin.com/in/shubham-asalkar-223281285/

🔗 Project Repository

"View AWS CI/CD Pipeline Project on GitHub" (https://github.com/shubhamasalkar02/aws-cicd-jenkins-pipeline)

---

⭐ If you find this project useful, consider giving the repository a star!

Thank you for visiting my project!
