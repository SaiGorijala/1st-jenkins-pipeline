# 1st jenkins CI/CD Pipeline Setup on AWS EC2
## Overview
This documentation explains the steps used to set up a **Continuous Integration (CI) pipeline**
using **Jenkins** on an **AWS EC2 Ubuntu instance** for the project
■ **Java-Web-Calculator-App**
The pipeline automates:
1. Cloning source code from GitHub
2. Validating the Maven project
3. Building a `.war` package automatically when version changes are pushed to GitHub.
---
## 1. EC2 Instance Setup
### Steps Performed
1. Launched an Ubuntu EC2 instance on AWS.
2. Connected to the instance via terminal (SSH).
3. Executed installation script to install Jenkins, Java (OpenJDK 21), Maven, and all dependencies.
### Installation Script
```
sudo apt update
sudo apt install fontconfig openjdk-21-jre -y
sudo apt install maven -y
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" https://pkg.jenkins.io/debian-stable
binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update -y
sudo apt install jenkins -y
sudo systemctl enable jenkins
sudo systemctl start jenkins
```
---
## 2. Jenkins Login & Initial Configuration
1. Open a browser and go to: `http://:8080`
2. Retrieve Jenkins initial admin password:
```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
3. Paste the password into the setup wizard.
4. Install the Suggested Plugins.
5. Create your Admin user and log in.
6. Verify Jenkins is running:
```
sudo systemctl status jenkins
```
---
## 3. Job 1 — Clone Job
### Purpose
To clone the latest version of the repository from GitHub.
**Configuration**
- Job Type: Freestyle Project
- Git Repository URL: `https://github.com/SaiGorijala/Java-Web-Calculator-App.git`
- Branch: `main`
- Build Step (Execute Shell):
```
rm -rf Java-Web-Calculator-App
git clone https://github.com/SaiGorijala/Java-Web-Calculator-App.git
```
- Post-build Action: Trigger next job → `Test job`
---
## 4. Job 2 — Test Job
**Purpose:** To validate the Maven project structure and dependencies.
**Configuration**
- Job Type: Freestyle Project
- Upstream Project: `Clone-job`
- Build Step:
```
cd Java-Web-Calculator-App
mvn validate
```
- Post-build Action: Trigger next job → `Build job`
---
## 5. Job 3 — Build Job
**Purpose:** To compile and package the Maven project into a `.war` file.
**Configuration**
- Job Type: Freestyle Project
- Upstream Project: `Test-job`
- Build Step:
```
cd Java-Web-Calculator-App
mvn clean package
```
---
## 6. Pipeline Integration
A Jenkins pipeline was configured to run automatically when code changes are committed to
GitHub.
**Pipeline Flow:**
1. Clone-job → clones latest repo version.
2. Test-job → validates Maven project.
3. Build-job → packages `.war` file.
When a version (e.g., 0.0.2 → 0.0.3) is committed, Jenkins triggers the full 3-job pipeline
automatically.
---
## 7. Final Verification
**Observations**
- Jenkins automatically builds on Git push.
- Build completes successfully:
```
[INFO] BUILD SUCCESS
```
- `.war` artifact path:
```
/var/lib/jenkins/workspace/Clone-job/Java-Web-Calculator-App/target/
```
---
## Outcome
| Stage | Description | Status |
|--------|--------------|--------|
| Clone | Fetch latest code from GitHub | ■ Successful |
| Test | Run `mvn validate` | ■ Successful |
| Build | Run `mvn package` | ■ Successful |
| Pipeline Trigger | Auto on version commit | ■ Successful |
---
## Optional Improvements
- Add **GitHub Webhook** for instant triggers.
- Archive the `.war` file as Jenkins artifact.
- Add **Deploy stage** to Tomcat or another server.
- Convert Freestyle jobs into a **Jenkinsfile**.
