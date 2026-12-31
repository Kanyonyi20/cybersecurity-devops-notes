Docker & Docker Compose Basics

Quick commands for managing containers, images, volumes, and multi-container apps on a VPS.

Container Lifecycle

• docker ps : List currently running containers
• docker ps -a : List all containers (running and stopped)
• docker run -d --name web -p 8080:80 nginx : Run an Nginx container in the background on port 8080
• docker stop <container> : Gracefully stop a running container
• docker start <container> : Start a stopped container
• docker rm <container> : Remove a stopped container

Debugging & Logs

• docker logs -f <container> : Follow live logs from a container
• docker exec -it <container> /bin/bash : Open an interactive shell inside a running container (use /bin/sh for Alpine images)
• docker stats : View live CPU, memory, and network usage of containers

Images & Cleanup

• docker images : List locally downloaded images
• docker pull ubuntu:24.04 : Download an image from Docker Hub
• docker rmi <image> : Delete an image
• docker system prune -f : Remove unused containers, networks, and dangling images

Docker Compose

• docker compose up -d : Build and start all services defined in docker-compose.yml in the background
• docker compose down : Stop and remove containers and networks created by Compose
• docker compose ps : Check status of services in the current Compose project
• docker compose logs -f : View combined logs for all Compose services
