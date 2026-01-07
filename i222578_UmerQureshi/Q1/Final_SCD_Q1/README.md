# Healthcare Microservices Backend

This repository contains a microservices-based backend for a doctor appointment management system, containerized with Docker.

## Commands Reference

Here is a list of all commands used to manage this project, with brief descriptions.

### Docker Compose (Recommended)

| Command | Description |
|---------|-------------|
| `docker-compose up --build` | Builds images and starts all services (api-gateway, auth, patient, doctor, appointment, notification) in the foreground. |
| `docker-compose up -d` | Starts all services in detached mode (background). |
| `docker-compose down` | Stops all running containers and removes the network. |
| `docker-compose logs -f` | Follows the logs of all running services. |
| `docker-compose ps` | Lists the status of the containers managed by Compose. |

### Docker (Manual)

| Command | Description |
|---------|-------------|
| `docker build -t <image_name> .` | Builds a Docker image from the Dockerfile in the current directory. |
| `docker network create <network_name>` | Creates a custom bridge network for containers to communicate. |
| `docker run --network <network_name> --name <container_name> -p <host>:<container> <image_name>` | Runs a container on a specific network with a specific name and port mapping. |
| `docker stop <container_name>` | Stops a specific running container. |
| `docker rm <container_name>` | Removes a specific stopped container. |
| `docker images` | Lists all created Docker images. |
