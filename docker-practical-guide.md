# Docker — Practical Training Guide

> Run the commands **one by one, in order**. Replace values inside `< >` with your own.

## Choose Your Practice Mode
- **Mode 1: Amazon Linux 2023.** Follow this guide as written.
- **Mode 2: Your own computer.** Install Docker Desktop from https://www.docker.com/products/docker-desktop, start it and use Git Bash. Skip section 1 (Compose is included) and use `localhost` instead of the public IP. In Git Bash, add `winpty` before `docker exec -it` and write `//bin/bash`.

On EC2, open the ports you use (8080–8085, 9090, 9091, 80, 82) in the Security Group, only for your own IP.

---

## 1. Install Docker

Docker packs an application with everything it needs into a **container**, so it runs the same on any machine. We install it first.

```bash
sudo dnf update -y
```
Updates the system packages.

```bash
sudo dnf install docker -y
```
Installs Docker.

```bash
sudo systemctl start docker
```
Starts the Docker service.

```bash
sudo systemctl enable docker
```
Starts Docker automatically after a reboot.

```bash
sudo usermod -aG docker ec2-user
```
Lets `ec2-user` run Docker without `sudo`.

```bash
exit
```
Log out, then connect again so the group change takes effect.

```bash
docker --version
```
Confirms Docker is installed.

## 2. Install Docker Compose

Docker Compose runs multiple containers from one YAML file. We install it as a Docker plugin.

```bash
sudo mkdir -p /usr/local/lib/docker/cli-plugins
```
Creates the plugin directory.

```bash
sudo curl -SL "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-$(uname -m)" -o /usr/local/lib/docker/cli-plugins/docker-compose
```
Downloads Compose.

```bash
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
```
Gives permission to run it.

```bash
docker compose version
```
Confirms Compose is installed.

---

## 3. Images

An **image** is a read-only template. A **container** is a running copy of an image.

```bash
docker search nginx
```
Searches Docker Hub for an image.

```bash
docker pull nginx
```
Downloads the image.

```bash
docker images
```
Lists downloaded images.

## 4. Create, Start, Stop and Remove

This is the life cycle of a container. A container must be stopped before it is removed.

```bash
docker create --name web1 nginx
```
Creates a container but does not start it.

```bash
docker start web1
```
Starts it.

```bash
docker ps
```
Lists running containers.

```bash
docker stop web1
```
Stops it.

```bash
docker ps -a
```
Lists all containers, including stopped ones.

```bash
docker rm web1
```
Removes it. You can use the container name or ID.

## 5. Run

`docker run` creates and starts a container in one step.

```bash
docker run --name web2 nginx
```
Runs in the foreground. Press **Ctrl+C** to stop.

```bash
docker run -d --name web3 nginx
```
`-d` runs it in the background.

## 6. Port Binding

A container has its own network. Port binding `-p host-port:container-port` lets you reach it from outside.

```bash
docker run -d --name web4 -p 8081:80 nginx
```
Host port 8081 goes to container port 80. Open `http://<public-ip>:8081`.

## 7. Inspect

Inspect shows the full details of a container or image, such as IP address, ports and volumes.

```bash
docker inspect web4
```
Shows container details.

```bash
docker inspect nginx
```
Shows image details.

## 8. Volumes

Data inside a container is lost when the container is removed. A volume keeps it outside.

- **Named volume:** Docker manages the storage location.
- **Local folder (bind mount):** you choose a folder on your machine.

```bash
docker run -d --name jenkins -p 8080:8080 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```
Runs Jenkins with the named volume `jenkins_home`.

```bash
docker volume ls
```
Lists volumes.

```bash
mkdir ~/site
```
Creates a local folder.

```bash
cd ~/site
```
Moves into it.

```bash
nano index.html
```
Creates a web page.

Type this inside nano:
```html
<h1>Hello from my local folder</h1>
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
docker run -d --name web5 -p 8082:80 -v ~/site:/usr/share/nginx/html nginx
```
Uses your local folder inside the container. Open port 8082.

## 9. Exec

Exec runs a command inside a running container.

```bash
docker exec -it jenkins /bin/bash
```
Opens a shell inside the Jenkins container.

```bash
cat /var/jenkins_home/secrets/initialAdminPassword
```
Shows the Jenkins first-time password.

```bash
exit
```
Returns to your machine.

## 10. Logs

Logs are the messages printed by the application in the container. Check them when something is not working.

```bash
docker logs jenkins
```
Shows the logs.

```bash
docker logs -f jenkins
```
Follows live logs. Press **Ctrl+C** to exit.

---

## 11. Compose File

Instead of typing a long `docker run` for each container, we describe all of them in one file. This file uses **different names, ports and volumes** from the earlier sections, so both can be practised together without conflicts.

```bash
mkdir ~/compose-demo
```
Creates a project folder.

```bash
cd ~/compose-demo
```
Moves into it.

```bash
nano docker-compose.yml
```
Creates the Compose file. Use spaces, not tabs.

Type this inside nano:
```yaml
services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: compose-jenkins
    ports:
      - "9090:8080"
      - "50000:50000"
    volumes:
      - compose_jenkins_home:/var/jenkins_home
    restart: always

  tomcat:
    image: tomcat:9
    container_name: compose-tomcat
    ports:
      - "9091:8080"
    volumes:
      - compose_tomcat_webapps:/usr/local/tomcat/webapps
    restart: always

volumes:
  compose_jenkins_home:
  compose_tomcat_webapps:
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

- `services`: the containers to run
- `image`: the image to use
- `container_name`: the container's name
- `ports`: host port : container port
- `volumes`: where data is saved
- `restart: always`: restarts the container if it stops

```bash
docker compose config
```
Checks the file for mistakes.

```bash
docker compose up -d
```
Creates and starts all services in the background.

```bash
docker compose ps
```
Lists the services.

```bash
docker compose logs tomcat
```
Shows the logs of one service.

```bash
docker compose down
```
Stops and removes the containers. Volumes are kept.

Tomcat shows a **404** page at port 9091 until you deploy an application. This is normal.

---

## 12. Create Your Own Image

A **Dockerfile** is a list of instructions to build your own image. Here we put our website into an nginx image.

```bash
mkdir ~/my-website
```
Creates a project folder.

```bash
cd ~/my-website
```
Moves into it.

```bash
nano index.html
```
Creates the website page.

Type this inside nano:
```html
<h1>My first Docker image</h1>
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
nano Dockerfile
```
Creates the Dockerfile (capital D, no extension).

Type this inside nano:
```dockerfile
# Use the official nginx image
FROM nginx:alpine
# Remove the default nginx files
RUN rm -rf /usr/share/nginx/html/*
# Copy project files to the nginx folder
COPY . /usr/share/nginx/html
# Document the port
EXPOSE 80
# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
docker build -t my-website .
```
Builds the image. The `.` means the current folder.

```bash
docker run -d --name mysite -p 8085:80 my-website
```
Tests the image. Open port 8085.

## 13. Push to Docker Hub

Docker Hub stores images online so other machines can use them. Create an account at https://hub.docker.com first.

```bash
docker login
```
Logs in. Follow the instructions on screen.

```bash
docker tag my-website <dockerhub-username>/my-website:latest
```
Adds your username to the image name.

```bash
docker push <dockerhub-username>/my-website:latest
```
Uploads the image.

---

## 14. Create the Swarm

Swarm joins many Docker servers into one cluster. The **manager** controls it and **workers** run containers. Install Docker on every server. Between the servers, open TCP 2377, TCP/UDP 7946 and UDP 4789.

```bash
docker swarm init --help
```
Shows the options.

```bash
docker swarm init --advertise-addr <manager-private-ip>
```
Run on the manager. It prints a join command.

```bash
docker swarm join --token <token> <manager-private-ip>:2377
```
Run on each worker.

```bash
docker swarm join-token worker
```
Run on the manager to see the join command again.

```bash
docker node ls
```
Lists all nodes (manager only).

## 15. Node Availability

Availability decides whether a node can receive work, for example during maintenance.

```bash
docker node update --availability pause <node-name>
```
No new tasks; existing tasks keep running.

```bash
docker node update --availability drain <node-name>
```
Moves tasks to other nodes.

```bash
docker node update --availability active <node-name>
```
Makes the node available again.

## 16. Services

A **service** runs copies of a container across the cluster and replaces them if they fail. Run these on the manager.

```bash
docker service create --replicas 2 -p 80:80 --name web-replica nginx:alpine
```
Runs exactly 2 copies.

```bash
docker service create --mode global -p 82:80 --name web-global nginx:alpine
```
Runs 1 copy on every active node.

```bash
docker service ls
```
Lists services.

```bash
docker service ps web-replica
```
Shows where each copy is running.

```bash
docker service update --image httpd:alpine web-replica
```
Updates the image, one copy at a time.

```bash
docker service rollback web-replica
```
Returns to the previous version.

```bash
docker service rm web-replica
```
Removes the service.

```bash
docker service rm web-global
```
Removes the second service.

---

### End of Lab Document
