# Traefik Docker Network PoC

This repository is a proof of concept for a Traefik routing issue that can happen when an nginx container is attached to multiple Docker networks and each application is started from a separate Docker Compose project.

The working examples explicitly set `traefik.docker.network=traefik_web_proxy`.

The broken examples intentionally omit that label so Traefik may pick the wrong network when resolving the backend container IP.

## Project Structure

- `traefik/`: reverse proxy and dashboard
- `app1/`, `app2/`, `app3/`: working nginx examples
- `brokenapp1/`, `brokenapp2/`, `brokenapp3/`: broken nginx examples

## Prerequisites

- Docker
- Docker Compose
- A shared external Docker network named `traefik_web_proxy`

Create the shared network once before starting the containers:

```bash
docker network create traefik_web_proxy
```

Add local host entries so the test domains resolve to your machine:

```text
127.0.0.1 app1.local app2.local app3.local broken-app1.local broken-app2.local broken-app3.local
```

## Start Containers

Start each stack from its own folder.

### 1. Start Traefik

```bash
cd traefik
docker compose up -d
```

Traefik dashboard:

- `http://localhost:8080`

### 2. Start Working Apps

```bash
cd app1
docker compose up -d --build
```

```bash
cd app2
docker compose up -d --build
```

```bash
cd app3
docker compose up -d --build
```

### 3. Start Broken Apps

```bash
cd brokenapp1
docker compose up -d --build
```

```bash
cd brokenapp2
docker compose up -d --build
```

```bash
cd brokenapp3
docker compose up -d --build
```

## Test URLs

Working routes:

- `http://app1.local`
- `http://app2.local`
- `http://app3.local`

Broken routes:

- `http://broken-app1.local`
- `http://broken-app2.local`
- `http://broken-app3.local`

## Why The Broken Apps Fail

Each nginx container is attached to:

- the shared `traefik_web_proxy` network
- a second app-specific internal network

When `traefik.docker.network=traefik_web_proxy` is missing, Traefik can select the wrong container network. That leads to routing failures even though the container is visible in Docker and the router is created.

The working apps avoid this by setting:

```yaml
labels:
	- "traefik.docker.network=traefik_web_proxy"
```

## Stop Containers

Stop each stack from its folder:

```bash
cd traefik && docker compose down
cd app1 && docker compose down
cd app2 && docker compose down
cd app3 && docker compose down
cd brokenapp1 && docker compose down
cd brokenapp2 && docker compose down
cd brokenapp3 && docker compose down
```
