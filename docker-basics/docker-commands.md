
# Docker Basics - Hands-on Learning

## 1. What is Docker?

Docker is a containerization platform used to package applications and their dependencies into containers.

Containers help applications run consistently across different environments.

## 2. Docker Architecture

Main Docker components:

- Docker Client: Accepts commands from users.
- Docker Daemon: Manages images, containers, networks and volumes.
- Docker Images: Templates used to create containers.
- Docker Containers: Running instances of images.
- Docker Registry: Stores and distributes Docker images.

## 3. Basic Docker Commands

### Check Docker Version

```bash
sudo docker version
```

### Check Docker Information

```bash
sudo docker info
```

### List Running Containers

```bash
sudo docker ps
```

### List All Containers

```bash
sudo docker ps -a
```

### List Available Images

```bash
sudo docker images
```

### Download Nginx Image

```bash
sudo docker pull nginx
```

### Run an Nginx Container

```bash
sudo docker run -d --name my-nginx -p 8081:80 nginx
```

### Stop Container

```bash
sudo docker stop my-nginx
```

### Start Container

```bash
sudo docker start my-nginx
```

### View Container Logs

```bash
sudo docker logs my-nginx
```

## 4. Important Docker Concepts

| Concept | Explanation |
|---|---|
| Image | Application template |
| Container | Running instance of an image |
| Registry | Stores Docker images |
| Port Mapping | Connects host and container ports |
| Volume | Provides persistent data storage |
| Network | Enables container communication |

## 5. Practical Learning

- Installed Docker Engine on Ubuntu WSL2.
- Downloaded and ran the Nginx image.
- Accessed Nginx through localhost.
- Practised container start and stop operations.
- Worked with bind mounts.

## 6. Troubleshooting Notes

### Issue: Docker daemon is not running

Resolution:

```bash
sudo service docker start
```

### Issue: Container is not accessible

Check:

```bash
sudo docker ps
sudo docker logs my-nginx
sudo docker port my-nginx
```

## 7. Future Learning

- Dockerfile
- Building custom images
- Image layers
- Docker volumes
- Docker networking
- Docker Compose
- GitHub Actions CI/CD
