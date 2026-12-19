# Emart App (Dockerized)

A containerized version of the Emart e-commerce application, run with Docker Compose. It combines a Node.js API, a Java (Spring) API, an Nginx-served frontend, and two databases behind a single reverse proxy.

## About This Project

The application source code comes from
[devopshydclub/emartapp](https://github.com/devopshydclub/emartapp).
This repository is my **containerization work** on top of it:

- Wrote and fixed Dockerfiles for each service
- Replaced the deprecated `openjdk:8` base image with Eclipse Temurin
- Converted the Java service to a multi-stage build (Maven build stage, JRE runtime stage)
- Orchestrated all services with Docker Compose

## Architecture

| Service | Description |
|---------|-------------|
| `client` | Frontend, built with Node.js and served by Nginx |
| `api` | Node.js backend API |
| `webapi` | Java (Maven) backend API, listens on port 9000 |
| `nginx` | Reverse proxy, the single entry point to the app |
| `emongo` | MongoDB database |
| `emartdb` | MySQL database |

> Service names come from `docker-compose.yaml`. Adjust this table if yours differ.

## Project Structure

```
emartapp/
├── client/               # Frontend source + Dockerfile
├── nodeapi/              # Node.js API source + Dockerfile
├── javaapi/              # Java API source + Dockerfile (multi-stage build)
├── nginx/                # Nginx config + Dockerfile
├── kkartchart/           # Kubernetes Helm chart
├── docker-compose.yaml   # Defines and wires all services
└── Jenkinsfile           # CI pipeline
```

## Prerequisites

- Docker Engine
- Docker Compose v2
- Git

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/bhagwatshingote/emartapp.git
   cd emartapp
   ```

2. Build and start all services:

   ```bash
   docker compose up --build -d
   ```

3. Check that the containers are running:

   ```bash
   docker compose ps
   ```

4. Open the app in your browser:

   ```
   http://<server-ip-or-localhost>
   ```

5. Stop everything:

   ```bash
   docker compose down
   ```

## Dockerfile Highlights

The Java service uses a **multi-stage build**:

- **Build stage** (`maven:3.8-eclipse-temurin-8`): compiles the project and produces the jar.
- **Runtime stage** (`eclipse-temurin:8-jre`): runs only the jar, which keeps the final image small.

## Configuration

Ports, environment variables, volumes and build settings are defined in `docker-compose.yaml`. Do not commit secrets or production credentials. Keep them in a `.env` file, which is listed in `.gitignore`.

## Troubleshooting

View logs for all services:

```bash
docker compose logs -f
```

View logs for one service:

```bash
docker compose logs -f webapi
```

Rebuild from scratch:

```bash
docker compose build --no-cache
```

## Author

**Bhagwat Shingote**

## License

For learning purposes. Application source credit: [devopshydclub/emartapp](https://github.com/devopshydclub/emartapp).
