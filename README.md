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

<img width="1543" height="250" alt="Image" src="https://github.com/user-attachments/assets/29a8d834-c5f6-4894-8833-4652f1c41e2e" />

<img width="1800" height="274" alt="Image" src="https://github.com/user-attachments/assets/e8471a52-b3b8-43ec-a323-1cd0db30241c" />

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
![Image](https://github.com/user-attachments/assets/02443b09-9c50-4889-a454-1c10e9eccf05)

<img width="1062" height="953" alt="Image" src="https://github.com/user-attachments/assets/db656e55-6661-46ad-be2a-10724df34485" />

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

<img width="746" height="828" alt="Image" src="https://github.com/user-attachments/assets/e9736027-2432-48bd-949b-d900eda2c1e4" />
<img width="1322" height="513" alt="Image" src="https://github.com/user-attachments/assets/9ac77549-b51f-46b8-9add-47c82998d207" />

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

<img width="807" height="842" alt="Image" src="https://github.com/user-attachments/assets/c46729a5-6952-48bd-b388-3112db2b8d27" />

<img width="1327" height="500" alt="Image" src="https://github.com/user-attachments/assets/2f096d31-5a62-4496-bab7-7250ba056ea9" />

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

<img width="754" height="782" alt="Image" src="https://github.com/user-attachments/assets/4f2a2214-a8f4-440b-9140-5eb57059674e" />

<img width="1401" height="417" alt="Image" src="https://github.com/user-attachments/assets/ad04ff15-f98d-4c73-8128-4377535371bc" />

<img width="1322" height="513" alt="Image" src="https://github.com/user-attachments/assets/086b009a-66c3-4cb7-9d80-ac6bf9d3997c" />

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


this are the three jobs which are creatd to intyegrate with the pipeline

<img width="1199" height="206" alt="Image" src="https://github.com/user-attachments/assets/463cd00f-4f95-4bd7-84c2-792b8f65dbad" />

The final resulf of the pipeline flow

<img width="1565" height="916" alt="Image" src="https://github.com/user-attachments/assets/429cc948-31d9-4569-8b24-2342ed3fdc44" />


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
This is wherw the code has been cloned


<img width="807" height="64" alt="Image" src="https://github.com/user-attachments/assets/3e5921a9-f594-4105-adc2-625c347e4486" />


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
