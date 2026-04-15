<!-- GitAds-Verify: V4KO6CPA6FNSMEJK6BWE9D3T6YKXEZS9 -->

# Docker Cheat Sheet (2026)

## GitAds Sponsored
[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/docker-cheatsheet@github)](https://gitads.dev/v1/ad-track?source=atryx/docker-cheatsheet@github)

> **Every Docker command you'll actually use.** Containers, images, volumes, networks, Compose, Buildx, and cleanup — organized for fast lookup. Bookmark this.

[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Table of Contents

- [Containers](#-containers)
- [Images](#-images)
- [Volumes](#-volumes)
- [Networks](#-networks)
- [Docker Compose](#-docker-compose)
- [Dockerfile Reference](#-dockerfile-reference)
- [Buildx & Multi-Platform](#-buildx--multi-platform)
- [Logs & Debugging](#-logs--debugging)
- [Cleanup & Maintenance](#-cleanup--maintenance)
- [Registry & Push/Pull](#-registry--pushpull)
- [Useful One-Liners](#-useful-one-liners)

---

## 📦 Containers

| Command | Description |
|---------|-------------|
| `docker run <image>` | Run a container |
| `docker run -d <image>` | Run in background (detached) |
| `docker run -it <image> /bin/sh` | Run interactive shell |
| `docker run --name myapp <image>` | Run with a custom name |
| `docker run -p 8080:80 <image>` | Map host port 8080 → container port 80 |
| `docker run -v ./data:/app/data <image>` | Mount a volume |
| `docker run -e MY_VAR=value <image>` | Set environment variable |
| `docker run --env-file .env <image>` | Load env vars from file |
| `docker run --rm <image>` | Auto-remove container when it stops |
| `docker run --restart unless-stopped <image>` | Auto-restart on failure |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker stop <container>` | Stop a container |
| `docker start <container>` | Start a stopped container |
| `docker restart <container>` | Restart a container |
| `docker rm <container>` | Remove a stopped container |
| `docker rm -f <container>` | Force remove (even running) |
| `docker exec -it <container> /bin/sh` | Shell into a running container |
| `docker exec <container> <command>` | Run a command in a container |
| `docker cp <container>:/path ./local` | Copy file from container to host |
| `docker cp ./local <container>:/path` | Copy file from host to container |
| `docker rename <old> <new>` | Rename a container |
| `docker stats` | Live resource usage for all containers |
| `docker top <container>` | Show processes in a container |
| `docker inspect <container>` | Full JSON details of a container |

---

## 🖼️ Images

| Command | Description |
|---------|-------------|
| `docker images` | List local images |
| `docker pull <image>` | Pull image from registry |
| `docker pull <image>:<tag>` | Pull specific tag |
| `docker build -t myapp .` | Build image from Dockerfile |
| `docker build -t myapp:v1 .` | Build with tag |
| `docker build -f Dockerfile.prod .` | Build with custom Dockerfile |
| `docker build --no-cache .` | Build without cache |
| `docker tag <image> <new-name>:<tag>` | Tag an image |
| `docker rmi <image>` | Remove an image |
| `docker image prune` | Remove dangling images |
| `docker image prune -a` | Remove all unused images |
| `docker history <image>` | Show image layers |
| `docker save -o backup.tar <image>` | Export image to tar |
| `docker load -i backup.tar` | Import image from tar |

---

## 💾 Volumes

| Command | Description |
|---------|-------------|
| `docker volume create mydata` | Create a named volume |
| `docker volume ls` | List volumes |
| `docker volume inspect mydata` | Volume details |
| `docker volume rm mydata` | Remove a volume |
| `docker volume prune` | Remove all unused volumes |
| `docker run -v mydata:/app/data <image>` | Mount named volume |
| `docker run -v $(pwd)/data:/app/data <image>` | Bind mount (host dir) |
| `docker run -v /app/node_modules <image>` | Anonymous volume |
| `docker run --mount type=tmpfs,target=/tmp <image>` | tmpfs mount (RAM) |

---

## 🌐 Networks

| Command | Description |
|---------|-------------|
| `docker network ls` | List networks |
| `docker network create mynet` | Create a network |
| `docker network inspect mynet` | Network details |
| `docker network rm mynet` | Remove a network |
| `docker network connect mynet <container>` | Connect container to network |
| `docker network disconnect mynet <container>` | Disconnect from network |
| `docker run --network mynet <image>` | Run container on a specific network |
| `docker network prune` | Remove unused networks |

---

## 🐙 Docker Compose

| Command | Description |
|---------|-------------|
| `docker compose up` | Start all services |
| `docker compose up -d` | Start in background |
| `docker compose up --build` | Rebuild images + start |
| `docker compose down` | Stop + remove containers |
| `docker compose down -v` | Stop + remove containers + volumes |
| `docker compose ps` | List running services |
| `docker compose logs` | View logs for all services |
| `docker compose logs -f <service>` | Follow logs for one service |
| `docker compose exec <service> /bin/sh` | Shell into a service |
| `docker compose build` | Build all images |
| `docker compose pull` | Pull latest images |
| `docker compose restart <service>` | Restart a single service |
| `docker compose stop` | Stop without removing |
| `docker compose config` | Validate and view merged config |
| `docker compose --profile debug up` | Start with a specific profile |

### Minimal `docker-compose.yml`

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - ./src:/app/src
    environment:
      - NODE_ENV=development
    depends_on:
      - db

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  pgdata:
```

---

## 📄 Dockerfile Reference

```dockerfile
# Base image
FROM node:20-alpine AS builder

# Set working directory
WORKDIR /app

# Copy dependency files first (cache layer)
COPY package.json pnpm-lock.yaml ./

# Install dependencies
RUN npm install -g pnpm && pnpm install --frozen-lockfile

# Copy source code
COPY . .

# Build
RUN pnpm build

# Production stage
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
USER node
CMD ["node", "dist/index.js"]
```

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Base image |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files from host |
| `ADD` | Copy + extract archives / fetch URLs |
| `RUN` | Execute command during build |
| `CMD` | Default command when container starts |
| `ENTRYPOINT` | Fixed command (CMD becomes arguments) |
| `EXPOSE` | Document which port the app uses |
| `ENV` | Set environment variable |
| `ARG` | Build-time variable |
| `VOLUME` | Create mount point |
| `USER` | Switch to non-root user |
| `HEALTHCHECK` | Define health check command |

---

## 🏗️ Buildx & Multi-Platform

| Command | Description |
|---------|-------------|
| `docker buildx create --use` | Create + activate a new builder |
| `docker buildx ls` | List builders |
| `docker buildx build --platform linux/amd64,linux/arm64 -t myapp .` | Multi-platform build |
| `docker buildx build --push -t user/myapp .` | Build + push in one step |
| `docker buildx build --cache-from type=registry,ref=user/myapp:cache .` | Use registry cache |
| `docker buildx prune` | Clean build cache |

---

## 🔍 Logs & Debugging

| Command | Description |
|---------|-------------|
| `docker logs <container>` | View container logs |
| `docker logs -f <container>` | Follow logs (live) |
| `docker logs --tail 100 <container>` | Last 100 lines |
| `docker logs --since 1h <container>` | Logs from last hour |
| `docker inspect <container>` | Full container details (JSON) |
| `docker inspect -f '{{.NetworkSettings.IPAddress}}' <container>` | Get container IP |
| `docker diff <container>` | Files changed in container |
| `docker events` | Real-time Docker events |
| `docker system info` | Docker system information |

---

## 🧹 Cleanup & Maintenance

| Command | Description |
|---------|-------------|
| `docker system df` | Show disk usage |
| `docker system prune` | Remove stopped containers + dangling images + unused networks |
| `docker system prune -a` | Remove ALL unused data |
| `docker system prune -a --volumes` | Nuclear option — remove everything unused |
| `docker container prune` | Remove stopped containers |
| `docker image prune -a` | Remove unused images |
| `docker volume prune` | Remove unused volumes |
| `docker builder prune` | Remove build cache |

---

## 📤 Registry & Push/Pull

| Command | Description |
|---------|-------------|
| `docker login` | Login to Docker Hub |
| `docker login <registry-url>` | Login to private registry |
| `docker push <user>/<image>:<tag>` | Push image to registry |
| `docker pull <user>/<image>:<tag>` | Pull image from registry |
| `docker tag myapp:latest user/myapp:v1` | Tag for push |
| `docker search <term>` | Search Docker Hub |

---

## ⚡ Useful One-Liners

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all stopped containers
docker rm $(docker ps -aq)

# Remove all images
docker rmi $(docker images -q)

# Get container IP
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>

# Enter the last started container
docker exec -it $(docker ps -lq) /bin/sh

# Show container resource usage (sorted by memory)
docker stats --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.CPUPerc}}"

# Export all container logs to a file
docker logs <container> > container.log 2>&1

# Run a quick throwaway container
docker run --rm -it alpine /bin/sh
```

---

## Related Cheat Sheets

- [Git Cheat Sheet](https://github.com/atryx/git-cheatsheet)
- [SQL JOINs Cheat Sheet](https://github.com/atryx/sql-joins-cheatsheet)
- [Regex Cheat Sheet](https://github.com/atryx/regex-cheatsheet)
- [Linux One-Liners](https://github.com/atryx/linux-one-liners)
- [Prompt Engineering Cheat Sheet](https://github.com/atryx/prompt-engineering-cheatsheet)
- [Docker vs Podman](https://github.com/atryx/docker-vs-podman)
- [Awesome Dev Errors](https://github.com/atryx/awesome-dev-errors)

---

## Contributing

Found a missing command? See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

> **Last updated:** April 2026 | Docker 27.x / Compose v2
