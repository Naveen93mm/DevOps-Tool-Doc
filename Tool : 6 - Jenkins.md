# Jenkins — Practical Training Guide

> Jenkins is an automation tool that builds, tests and deploys code.

## 1. Before You Start
- Use an Amazon Linux 2023 EC2 instance with at least 2 GB RAM.
- In the AWS **Security Group**, allow ports **22** and **8080** from your IP. No `firewalld` is needed.

## 2. Install Jenkins with One Script

```bash
nano install-jenkins.sh
```
Creates the script file.

Paste this inside nano:
```bash
#!/bin/bash
set -e

dnf update -y
dnf install -y java-21-amazon-corretto fontconfig git docker wget

wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
dnf install -y jenkins

systemctl enable --now docker
usermod -aG docker jenkins

systemctl enable jenkins
systemctl restart jenkins

# Wait up to 2 minutes for the password file
PASS_FILE=/var/lib/jenkins/secrets/initialAdminPassword
for i in $(seq 1 60); do
  [ -f "$PASS_FILE" ] && break
  sleep 2
done

# Get the public IP (Amazon Linux 2023 needs a metadata token)
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300" || true)
PUBLIC_IP=$(curl -sf -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/public-ipv4 || true)

echo "========================================"
git --version
java -version
docker --version
echo "Jenkins status: $(systemctl is-active jenkins)"
echo "Docker status : $(systemctl is-active docker)"
echo "========================================"
echo "Jenkins URL   : http://${PUBLIC_IP:-YOUR_PUBLIC_IP}:8080"
echo "Password      : $(cat "$PASS_FILE" 2>/dev/null || echo 'not found (already set up?)')"
echo "========================================"
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
sudo bash install-jenkins.sh
```
Runs the script. At the end it prints the **URL and password**.

**What the script does**
- Installs Java 21, Git, Docker and Jenkins.
- Lets the `jenkins` user run Docker.
- Starts both services and waits for the password file.
- Prints versions, status, URL and password.

## 3. First Login
1. Open the printed URL in your browser.
2. Paste the password.
3. Click **Install suggested plugins**.
4. Create the admin user.

## 4. Generate Pipeline Code (No Need to Memorize)
Open your pipeline job and click **Pipeline Syntax**.

**Snippet Generator** (creates a single step)
1. Choose a step, for example `git: Git`.
2. Fill in the URL, branch and credentials.
3. Click **Generate Pipeline Script**, then copy it into `steps { }`.

**Declarative Directive Generator** (creates a block)
1. Choose a directive, for example `stage`, `environment`, `triggers` or `post`.
2. Fill in the values.
3. Click **Generate Declarative Directive**, then copy it into the pipeline.

## 5. Build Triggers (Schedule)
In the job, open **Configure** and find **Triggers**.

```text
H/2 * * * *
```
Runs about every 2 minutes. The fields are minute, hour, day of month, month and day of week.

- **Build periodically:** builds every time, even without code changes.
- **Poll SCM:** checks on schedule and builds only when the code has changed.

## 6. Add Credentials
Go to **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**.

| ID | Kind | Value |
| --- | --- | --- |
| `git-for-jk` | Username with password | GitHub username and Personal Access Token |
| `dockerhub` | Username with password | Docker Hub username and access token |
| `vm-ssh-key` | SSH Username with private key | `ec2-user` and the `.pem` key content |

## 7. SAMPLE Pipeline 1: Git Checkout
**New Item → Pipeline → Pipeline script**, paste, **Save**, then **Build Now**.

```groovy
pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', changelog: false, credentialsId: 'git-for-jk', poll: true, url: 'https://github.com/Naveen93mm/devopsclass.git'
            }
        }
        stage('List Files') {
            steps {
                sh 'ls -la'
            }
        }
    }
}
```
It downloads the code from GitHub and lists the files.

## 8. SAMPLE Pipeline 2: Build, Push and Deploy
**Before running**
- Install the **SSH Agent** plugin from **Manage Jenkins → Plugins**.
- Install and start Docker on the deploy server, and add `ec2-user` to the `docker` group.
- Allow SSH (22) from the Jenkins server and port 9089 from your IP on the deploy server.
- Replace `<dockerhub-username>` and `<deploy-server-ip>`.

```groovy
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "<dockerhub-username>/novaloc93"
        DOCKER_TAG = "${BUILD_NUMBER}"
        DEPLOY_SERVER = "<deploy-server-ip>"
    }

    stages {
        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Naveen93mm/sample.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:$DOCKER_TAG .'
            }
        }
        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo "$PASS" | docker login -u "$USER" --password-stdin'
                }
            }
        }
        stage('Push Image') {
            steps {
                sh 'docker push $DOCKER_IMAGE:$DOCKER_TAG'
            }
        }
        stage('Deploy to VM') {
            steps {
                sshagent(['vm-ssh-key']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ec2-user@${DEPLOY_SERVER} '
                        docker pull ${DOCKER_IMAGE}:${DOCKER_TAG}
                        docker stop novaloc93 || true
                        docker rm novaloc93 || true
                        docker run -d -p 9089:9090 --name novaloc93 ${DOCKER_IMAGE}:${DOCKER_TAG}
                    '
                    """
                }
            }
        }
    }

    post {
        success { echo 'Deployment Successful' }
        failure { echo 'Pipeline Failed, check Console Output' }
    }
}
```

| Stage | Purpose |
| --- | --- |
| Clone Code | Downloads the code from GitHub |
| Build Docker Image | Builds the image with the build number as tag |
| Login to Docker Hub | Logs in using the saved credential |
| Push Image | Uploads the image to Docker Hub |
| Deploy to VM | Replaces the old container on the deploy server |

`-p 9089:9090` means the application inside the container must listen on port **9090**. For an nginx image, use `9089:80`.

---

### End of Lab Document
