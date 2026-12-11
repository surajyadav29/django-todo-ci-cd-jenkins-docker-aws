Django Todo CI/CD Deployment Using AWS EC2, Docker, Docker Compose, Jenkins and Kubernetes

A hands-on DevOps project demonstrating an end-to-end CI/CD pipeline for deploying a Django Todo application using AWS EC2, Docker, Docker Compose, Jenkins, Kubernetes, Git and GitHub.

Project Overview

This project implements an automated CI/CD pipeline for a Django Todo application using Jenkins and GitHub integration.

Whenever code is updated and pushed to GitHub, Jenkins can automatically trigger a deployment process on an AWS EC2 Jenkins Agent.

Jenkins automates the application build and deployment process using Docker and Docker Compose.

The project also demonstrates a separate Kubernetes deployment approach using Kubernetes Deployments and Services to manage application containers.

Technologies Used

- Cloud Platform: AWS EC2
- Operating System: Amazon Linux
- CI/CD: Jenkins
- Version Control: Git, GitHub
- Containerization: Docker, Docker Compose
- Container Registry: Docker Hub
- Container Orchestration: Kubernetes
- Application: Python 3.12, Django
- Application Server: Gunicorn
- Automation: Jenkins Freestyle Project
- Infrastructure: AWS Security Groups

Architecture

Approach 1: Jenkins + Docker Compose

Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Controller (AWS EC2)
    |
    v
Jenkins Agent (AWS EC2)
    |
    v
Git Checkout
    |
    v
Docker Image Build
    |
    v
Docker Compose
    |
    v
Django Todo Application
    |
    v
AWS EC2 Application Server

Approach 2: Jenkins + Kubernetes

Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Controller
    |
    v
Jenkins Agent
    |
    v
Docker Image Build
    |
    v
Docker Hub
    |
    v
Kubernetes Cluster
    |
    v
Deployment and Service
    |
    v
Django Todo Application

Both approaches are separate deployment methods demonstrated in the same project.

---

Step 1: Launch AWS EC2 Instances

Launch two Amazon Linux EC2 instances:

1. Jenkins Controller
2. Jenkins Agent / Application Server

Configure the required Security Group rules.

Port| Purpose
22| SSH access
8000| Django application
8080| Jenkins web interface
30080| Kubernetes NodePort

Restrict SSH, Jenkins and application access to trusted IP addresses or security groups wherever possible.

Connect to EC2:

ssh -i "your-key.pem" ec2-user@YOUR_PUBLIC_IP

Step 2: Install Git and Clone Repository

Install Git:

sudo yum install -y git

Clone the repository:

git clone https://github.com/surajyadav29/django-todo-ci-cd-jenkins-docker-aws.git

Navigate to the project directory:

cd django-todo-ci-cd-jenkins-docker-aws

Step 3: Install Python 3.12

Install Python:

sudo yum install -y python3.12 python3.12-pip

Check Python version:

python3.12 --version

Create a virtual environment:

python3.12 -m venv venv

Activate it:

source venv/bin/activate

Step 4: Install Project Requirements

Upgrade pip:

python -m pip install --upgrade pip

Install project dependencies:

pip install -r requirements.txt

Check Django version:

python -m django --version

Step 5: Configure Django Settings

Open the settings file:

nano todoApp/settings.py

Configure ALLOWED_HOSTS:

ALLOWED_HOSTS = [
    'YOUR_PUBLIC_IP',
    'localhost',
    '127.0.0.1'
]

For production, also configure DEBUG=False and store SECRET_KEY in environment variables instead of committing secrets to GitHub.

Save the file.

Step 6: Check Django and Apply Migrations

Check Django configuration:

python manage.py check

Apply database migrations:

python manage.py migrate

Test the Django application:

python manage.py runserver 0.0.0.0:8000

Access the application:

http://YOUR_PUBLIC_IP:8000/todos/

Stop the development server before starting Docker on the same host port.

Step 7: Create Dockerfile

Create the Dockerfile:

nano Dockerfile

Add the following configuration:

FROM python:3.12

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]


Dockerfile Explanation

Instruction| Purpose
FROM| Selects the Python base image
WORKDIR| Sets the working directory
COPY| Copies project files
RUN| Executes commands during image creation
EXPOSE| Documents the application port
CMD| Starts the Django application

Step 8: Create .dockerignore

Create the file:

nano .dockerignore

Add:

venv/
.venv/
__pycache__/
*.pyc
.git/
.gitignore
.env
*.sqlite3
.vscode/
.idea/

This prevents unnecessary files from being included in the Docker build context.

Step 9: Install Docker on Jenkins Agent

Install Docker:

sudo yum install -y docker

Start and enable Docker:

sudo systemctl enable --now docker

Add the ec2-user to the Docker group:

sudo usermod -aG docker ec2-user

Log out and log back in for the group changes to take effect.

Verify Docker:

docker --version

Verify Docker Compose:

docker compose version

The Jenkins Agent must have Docker and Docker Compose installed because deployment commands execute on the Agent.

Note: Docker group access grants root-level privileges. Only trusted users should have this permission.

Step 10: Build and Run Docker Image

Build the Docker image:

docker build -t todo .

Check Docker images:

docker images

Run the application:

docker run -d -p 8000:8000 --name todo-app todo

Check running containers:

docker ps

Access the application:

http://YOUR_PUBLIC_IP:8000/todos/

Stop the test container before using Docker Compose on the same host port:

docker stop todo-app

docker rm todo-app

Step 11: Create Docker Compose File

Create the file:

nano docker-compose.yml

Add:

services:
  web:
    build: .
    container_name: todo-app
    ports:
      - "8000:8000"
 

Start the application:

docker compose up -d --build

Check containers:

docker compose ps

View logs:

docker compose logs -f

Stop services:

docker compose down

Docker Compose automatically rebuilds the image when instructed with "--build".

Step 12: Create Kubernetes Deployment and Service

For a separate Kubernetes deployment, build the Docker image and push it to Docker Hub.

Build the image:

docker build -t ajay2929/todo-app:01 .

Login to Docker Hub:

docker login

Push the image:

docker push ajay2929/todo-app:01

Create the Kubernetes manifest:

vi deploy.yml

Add:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-deployment
  labels:
    app: todo-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: todo-app
  template:
    metadata:
      labels:
        app: todo-app
    spec:
      containers:
        - name: todo-app
          image: ajay2929/todo-app:01
          ports:
            - containerPort: 8000
---
apiVersion: v1
kind: Service
metadata:
  name: todo-service
spec:
  selector:
    app: todo-app
  ports:
    - port: 8000
      targetPort: 8000

Deploy Kubernetes Resources

Apply the configuration:

kubectl apply -f deploy.yml

Check Deployments:

kubectl get deployments

Check Pods:

kubectl get pods

Check Services:

kubectl get services

Check application logs:

kubectl logs -l app=todo-app

Check deployment status:

kubectl rollout status deployment/todo-deployment

Important Kubernetes Notes

- A Kubernetes cluster must be installed and running before executing these commands.
- Configure kubectl to connect to the correct cluster.
- Kubernetes nodes must be able to pull the Docker Hub image.
- Configure network and Security Group access for NodePort.
- Three replicas using separate SQLite databases will not share application data. Use a shared database for a multi-replica deployment.

Step 13: Install Jenkins on Controller EC2 Using Docker

Pull Jenkins LTS:

sudo docker pull jenkins/jenkins:lts

Run Jenkins with persistent storage:

sudo docker run -d \
--name jenkins \
--restart unless-stopped \
-p 8080:8080 \
-v jenkins_home:/var/jenkins_home \
jenkins/jenkins:lts

Check the container:

sudo docker ps

Get the initial administrator password:

sudo docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

Open Jenkins:

http://YOUR_CONTROLLER_PUBLIC_IP:8080

Unlock Jenkins, install suggested plugins and create the administrator account.

The Jenkins Docker image includes its own Java runtime. Installing Java separately on the controller host is not necessary just to run the Jenkins container.

Step 14: Configure Jenkins Agent

In Jenkins, navigate to:

Manage Jenkins → Nodes → New Node

Configure:

Setting| Value
Name| todo-agent
Remote Root Directory| /home/ec2-user
Labels| todo
Launch Method| Launch agent by connecting it to the controller

Enable WebSocket connection if available.

Save the configuration and open the agent Status page.

On the Agent EC2:

cd /home/ec2-user

Download agent.jar:

curl -sO http://YOUR_CONTROLLER_PUBLIC_IP:8080/jnlpJars/agent.jar

Connect the agent using the newly generated secret shown on the agent Status page:

nohup java -jar agent.jar \
-url http://YOUR_CONTROLLER_PUBLIC_IP:8080/ \
-secret YOUR_NEW_AGENT_SECRET \
-name todo-agent \
-webSocket \
-workDir /home/ec2-user \
> jenkins-agent.log 2>&1 &

Check the agent process:

ps -ef | grep agent.jar

Check logs:

tail -f jenkins-agent.log

Keep the agent connected while Jenkins jobs are using it.

Use secure controller-agent communication and protect the agent secret.

Step 15: Configure GitHub and Jenkins Integration

Install Jenkins Plugins

Navigate to:

Manage Jenkins → Plugins

Install:

- Git plugin
- GitHub plugin
- Pipeline plugin (if using Jenkinsfile)

Generate GitHub Personal Access Token

Navigate to:

GitHub → Settings → Developer settings → Personal access tokens

Generate a token with the permissions required for your repository integration.

For private repository checkout, grant the required repository access.

Add GitHub Credentials in Jenkins

Navigate to:

Manage Jenkins → Credentials → System → Global credentials → Add Credentials

Configure:

Setting| Value
Kind| Secret text
Secret| Your GitHub token
ID| github-token
Description| GitHub Personal Access Token

Save the credentials.

For GitHub checkout, use a credential type supported by your configured Git authentication method, such as username/password with a token as the password or an appropriate GitHub credential.

Configure GitHub Webhook

Navigate to:

GitHub Repository → Settings → Webhooks → Add webhook

Configure:

Payload URL:
http://YOUR_CONTROLLER_PUBLIC_IP:8080/github-webhook/

Content type:
application/json

Events:
Just the push event

Enable GitHub hook trigger for GITScm polling in the Jenkins job.

Use a properly secured, reachable Jenkins endpoint. Avoid unnecessarily exposing Jenkins administration to the public internet.

Step 16: GitHub Commands

Check the current remote repository:

git remote -v

Change remote URL if required:

git remote set-url origin https://github.com/USERNAME/REPOSITORY.git

Check modified files:

git status

Add changes:

git add .

Commit changes:

git commit -m "Update Django Todo application and Docker configuration"

Push changes:

git push origin main

Step 17: Create Jenkins Freestyle Build Job

1. Open Jenkins.
2. Select New Item.
3. Enter the job name: "django-todo-deployment".
4. Select Freestyle project.
5. Open Configure.
6. Under Source Code Management, select Git.
7. Enter your GitHub repository URL.
8. Select your GitHub credentials.
9. Set branch specifier to "*/main".
10. Under General, enable Restrict where this project can be run.
11. Enter the agent label: "todo".
12. Under Build Triggers, enable GitHub hook trigger for GITScm polling.
13. Under Build Steps, select Execute shell.

Jenkins Deployment Script

Add:

cd "$WORKSPACE"

docker compose up -d --build --force-recreate web

docker ps

docker compose ps

Save the job.

Click Build Now to execute the deployment.

The Jenkins Agent must have Docker permissions, Docker Compose installed and the repository's docker-compose.yml file in the workspace.

Step 18: Verify Deployment

Check Jenkins build status:

Jenkins → Your Job → Build History → Console Output

Expected result:

Finished: SUCCESS

Check running containers on the Agent EC2:

docker ps

Check Docker Compose:

docker compose ps

Access the Django application:

http://YOUR_AGENT_PUBLIC_IP:8000/todos/

Update your GitHub repository and verify that Jenkins automatically triggers a new build through the webhook.

---

Step 19: Important .gitignore Configuration

Create or update ".gitignore":

venv/
.venv/
__pycache__/
*.pyc
.env
*.sqlite3
.idea/
.vscode/

This prevents virtual environments, local databases and unnecessary files from being pushed to GitHub.

Do not commit credentials, Django SECRET_KEY values or other sensitive configuration.

Step 20: Important Project Notes

- Jenkins Controller and Jenkins Agent can run on separate EC2 instances.
- Jenkins Controller manages jobs and agents.
- Jenkins Agent performs the actual build and deployment commands.
- Docker and Docker Compose must be configured on the Agent.
- GitHub Webhook can trigger Jenkins automatically after code changes.
- Docker Compose provides one deployment approach.
- Kubernetes provides a separate container orchestration deployment approach.
- Docker containers continue running independently after a Jenkins job is deleted.
- Jenkins configuration and jobs require persistent storage.
- SQLite data inside a container can be lost when the container is removed unless persistent storage is configured.
- Multiple Kubernetes replicas should use a shared database rather than independent SQLite files.
- Django runserver is intended for development and demonstration. Use Gunicorn and an appropriate reverse proxy for production.
- Restrict SSH, Jenkins and application ports to trusted sources.
- Use secure credentials management and environment variables for secrets.

Future Improvements

The following features can make this project more professional:

1. Implement Jenkins Pipeline using Jenkinsfile.
2. Automate Docker Hub image push through Jenkins.
3. Automate Kubernetes deployment through Jenkins.
4. Use Kubernetes ConfigMaps and Secrets.
5. Configure persistent database storage.
6. Configure Nginx as a reverse proxy.
7. Enable HTTPS using SSL certificates.
8. Add Prometheus and Grafana monitoring.
9. Configure centralized application logging.
10. Implement deployment rollback.

Project Author

Ajay Yadav

DevOps Engineer | AWS | Linux | Docker | Jenkins | Kubernetes | CI/CD

Project Summary

This project demonstrates practical DevOps skills by automating the deployment of a Django Todo application on AWS EC2 using Jenkins CI/CD, GitHub, Docker and Docker Compose.

It also demonstrates container orchestration using Kubernetes Deployments and Services.

The project provides hands-on experience with Linux administration, AWS infrastructure, source code management, CI/CD automation, containerization and application deployment.