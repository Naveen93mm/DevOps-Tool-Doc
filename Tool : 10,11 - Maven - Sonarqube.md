# Maven & SonarQube — Practical Training Guide

> **Amazon Linux 2023.** Run the commands **one by one, in order**. Use an instance with at least **4 GB RAM** and 20 GB disk.
> In the Security Group, allow ports **22** and **9090** from your IP.


## 1. Maven Installation

Maven is a build tool for Java. It downloads libraries, compiles the code, runs tests and packages the application.

```bash
sudo dnf update -y
```
Updates the system.

```bash
sudo dnf install -y java-17-amazon-corretto-devel
```
Installs Java 17, which Maven needs.

```bash
sudo dnf install -y maven
```
Installs Maven.

```bash
java -version
```
Checks the Java version.

```bash
mvn -version
```
Checks the Maven version.


## 2. Create a Demo Project (JAR)

An **archetype** is a ready-made project template. A **JAR** file is a packaged Java application.

```bash
cd ~
```
Goes to the home directory.

```bash
mvn archetype:generate -DgroupId=com.ndyo -DartifactId=student-demo -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
```
Creates a project named `student-demo`, already set for Java 17.

```bash
cd student-demo
```
Moves into the project.

```bash
cat pom.xml
```
Shows `pom.xml`, the project's settings file.

```bash
mvn clean package
```
Removes old output, compiles, tests and creates the JAR. Look for `BUILD SUCCESS`.

```bash
ls -lh target
```
Shows the JAR file inside `target`.

```bash
java -cp target/student-demo-1.0-SNAPSHOT.jar com.ndyo.App
```
Runs the application. It prints `Hello World!`.


## 3. Create a Web Project (WAR)

A **WAR** file is a packaged web application, which is deployed to a server such as Tomcat.

```bash
cd ~
```
Goes to the home directory.

```bash
mvn archetype:generate -DgroupId=com.ndyo -DartifactId=student-web -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.5 -DinteractiveMode=false
```
Creates a web project.

```bash
cd student-web
```
Moves into the project.

```bash
mvn clean package
```
Creates the WAR file.

```bash
ls -lh target/*.war
```
Shows the WAR file.


## 4. SonarQube Installation

SonarQube checks code quality and finds bugs, security issues and duplicate code. We run it as a Docker container.

```bash
sudo dnf install -y docker
```
Installs Docker.

```bash
sudo systemctl enable --now docker
```
Starts Docker now and at boot.

```bash
sudo usermod -aG docker $USER
```
Lets your user run Docker.

```bash
newgrp docker
```
Applies the group change.

```bash
sudo sysctl -w vm.max_map_count=524288
```
Raises a memory limit that SonarQube needs. Run it again after a reboot.

```bash
docker run -d --name sonarqube --restart unless-stopped -p 9090:9000 sonarqube:community
```
Downloads and starts SonarQube on port 9090.

```bash
docker logs -f sonarqube
```
Wait for `SonarQube is operational`, then press **Ctrl+C**.

Open `http://<EC2-public-IP>:9090`. Login with `admin` / `admin` and set a new password.


## 5. SonarScanner Installation

SonarScanner reads your code and sends the results to SonarQube. Maven projects can use Maven itself; other projects use SonarScanner.

```bash
sudo dnf install -y unzip wget git
```
Installs the required tools.

```bash
cd /tmp
```
Moves to the temporary folder.

```bash
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.5.0.16571-linux-x64.zip
```
Downloads SonarScanner.

```bash
unzip -q sonar-scanner-cli-8.5.0.16571-linux-x64.zip
```
Extracts it.

```bash
sudo mv sonar-scanner-8.5.0.16571-linux-x64 /opt/sonar-scanner
```
Moves it to `/opt`.

```bash
echo 'export PATH=$PATH:/opt/sonar-scanner/bin' >> ~/.bashrc
```
Adds it to the PATH.

```bash
source ~/.bashrc
```
Reloads the settings.

```bash
sonar-scanner -v
```
Confirms the installation.


## 6. Analyze Code

### 6.1 Clone the Code

```bash
cd ~
```
Goes to the home directory.

```bash
git clone <repository-url>
```
Downloads the code to your machine.

```bash
cd <repository-folder>
```
Moves into the code folder.

### 6.2 Create the Project in SonarQube UI
1. Click **Create Project → Local project**.
2. Enter the project name and key, and the branch name, then click **Next**.
3. Choose **Use the global setting**, then **Create project**.
4. Select **Locally** as the analysis method.
5. Click **Generate** to create a token, **copy it**, then **Continue**.
6. Choose **Maven** for a Java Maven project, or **Other** (Linux) for other code.
7. **Copy the command** that SonarQube shows.

### 6.3 Run the Command on Your Machine
Paste the copied command inside the code folder. It looks like one of these.

**Maven project**

```bash
mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.projectKey=<project-key> \
  -Dsonar.host.url=http://<EC2-public-IP>:9090 \
  -Dsonar.token=<token>
```
Builds the project and sends the analysis.

**Other projects**

```bash
sonar-scanner \
  -Dsonar.projectKey=<project-key> \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://<EC2-public-IP>:9090 \
  -Dsonar.token=<token>
```
Scans the code in the current folder.

### 6.4 View the Result
Look for `EXECUTION SUCCESS` or `BUILD SUCCESS`, then refresh the SonarQube page.

- **Issues** shows each problem with the **file name and line number**.
- **Code** lets you browse the files.
- **Quality Gate** shows whether the code passed or failed.

---

### End of Lab Document
