# Custom Tomcat Docker Project

## Project Overview

This project demonstrates how to create a custom Docker image using Apache Tomcat and deploy a static website inside a Docker container.

The project covers Dockerfile creation, building custom images, running containers, port mapping, and accessing the application through a browser.

## Technologies Used

- Docker
- Apache Tomcat 11
- HTML
- CSS
- Ubuntu Linux

## Project Structure

```text
custom-docker-file/
├── Dockerfile
├── index.html
└── README.md
```

## Step 1: Install Docker

Update the package list:

```bash
sudo apt update
```

Check Docker installation:

```bash
docker --version
```

## Step 2: Create the Project Directory

```bash
mkdir custom-docker-file
cd custom-docker-file
```

## Step 3: Create the Website

Create an HTML file:

```bash
nano index.html
```

Add your website HTML and CSS content, then save the file.

## Step 4: Create a Dockerfile

```bash
nano Dockerfile
```

Add the following instructions:

```dockerfile
FROM tomcat:11

RUN mkdir -p /usr/local/tomcat/webapps/ROOT

COPY index.html /usr/local/tomcat/webapps/ROOT/index.html

EXPOSE 8080

CMD ["catalina.sh", "run"]
```

### Dockerfile Explanation

- `FROM`: Uses the official Tomcat 11 base image.
- `RUN`: Creates the ROOT application directory.
- `COPY`: Copies the website into the Tomcat web application directory.
- `EXPOSE`: Documents the port used by Tomcat.
- `CMD`: Starts the Tomcat server.

## Step 5: Build the Custom Docker Image

```bash
sudo docker build -t my-custom-docker-file:v1 .
```

Verify the image:

```bash
sudo docker images
```

## Step 6: Run the Docker Container

```bash
sudo docker run -d \
--name custom-dockerfile \
-p 8084:8080 \
my-custom-docker-file:v1
```

### Port Mapping Explanation

`8084:8080`

- 8084: Port on the host machine.
- 8080: Port inside the Docker container where Tomcat listens.

## Step 7: Verify the Container

```bash
sudo docker ps
```

Check container logs:

```bash
sudo docker logs custom-dockerfile
```

Check port mapping:

```bash
sudo docker port custom-dockerfile
```

## Step 8: Access the Website

Open the following URL in your browser:

```text
http://YOUR_EC2_PUBLIC_IP:8084
```

If running locally, use:

```text
http://localhost:8084
```

For AWS EC2, allow inbound TCP traffic on port 8084 in the instance's Security Group.

## Step 9: Useful Docker Commands

List running containers:

```bash
sudo docker ps
```

List all containers:

```bash
sudo docker ps -a
```

Stop a container:

```bash
sudo docker stop custom-dockerfile
```

Remove a container:

```bash
sudo docker rm -f custom-dockerfile
```

List Docker images:

```bash
sudo docker images
```

Remove an image:

```bash
sudo docker rmi my-custom-docker-file:v1
```

## Step 10: Clean Up All Containers

```bash
sudo docker rm -f $(sudo docker ps -aq)
```

## Learning Outcomes

After completing this project, you will understand:

1. How to create a Dockerfile.
2. How to build a custom Docker image.
3. How to run a Docker container.
4. How Docker port mapping works.
5. How to deploy a website using Tomcat.
6. How to troubleshoot containers using Docker logs.
7. How to access a containerized application through a browser.

## Author

Created as part of my hands-on Docker and DevOps learning journey.
