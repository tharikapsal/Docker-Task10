Docker Task 10 – Docker Commands on AWS EC2

Objective

Install Docker on an AWS EC2 instance and explore Docker images, containers, volumes, and networks.

Technologies Used

- AWS EC2
- Amazon Linux 2023
- Docker
- Nginx

Practical Implementation

1. Docker Installation

Installed Docker on Amazon Linux 2023 and started the Docker service.

2. Docker Images

- Pulled the "nginx:alpine" image.
- Verified using "docker images".

3. Docker Containers

- Created a container named "task10-nginx".
- Verified using "docker ps" and "docker ps -a".
- Configured port mapping: "8080:80".

4. Docker Volumes

- Created a named volume called "my-volume".
- Mounted it at "/usr/share/nginx/html".
- Verified using "docker volume inspect".

5. Docker Networks

- Created a custom bridge network called "my-network".
- Connected the Nginx container to this network.
- Verified using "docker network inspect".

6. Application Testing

Tested Nginx using:

"curl http://localhost:8080"

Received the Nginx welcome page successfully.

Result

Successfully installed Docker on AWS EC2 and explored Docker images, containers, volumes, and networks.