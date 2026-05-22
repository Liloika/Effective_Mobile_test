# Effective Mobile — Test Assignment

Simple web application: Python HTTP backend behind an Nginx reverse proxy, orchestrated with Docker Compose.

## Architecture

```
Client (browser / curl)
        │  HTTP :80
        ▼
  ┌───────────┐
  │   nginx   │  container: nginx
  │   :80     │  (exposed to host)
  └─────┬─────┘
        │  HTTP :8080  (internal docker network only)
        ▼
  ┌───────────┐
  │  backend  │  container: backend
  │  :8080    │  (not exposed to host)
  └───────────┘
```

Both containers share the isolated bridge network `network`.
The backend port **8080 is not published to the host** - reachable only inside the Docker network.

## Technologies

| Component     | Technology                  |
|---------------|-----------------------------|
| Backend       | Python 3.12 (`http.server`) |
| Reverse proxy | Nginx 1.27 Alpine           |
| Orchestration | Docker Compose v2           |

## Prerequisites

- Docker
- Docker Compose plugin (`docker compose`)

## Project Structure

```
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Quick Start

1. Clone the repository:

```bash
git clone https://github.com/Liloika/Effective_Mobile_test.git
cd Effective_Mobile_test
```

2. Build and start containers:

```bash
docker compose up -d --build
```

3. Check running containers:

```bash
docker compose ps
```

## Verification

Check the application through Nginx:

```bash
curl http://localhost
```

Expected response:

```
Hello from Effective Mobile!
```

Verify the backend is **not** accessible directly from the host:

```bash
curl http://localhost:8080
```

This request should fail — the backend port is not published to the host.

## How It Works

1. The client sends a request to `localhost:80`.
2. **Nginx** receives the request in the `nginx` container.
3. Nginx forwards the request to the `backend` service using the Docker service name.
4. The **backend** application listens on port `8080` inside the Docker network.
5. The backend returns `Hello from Effective Mobile!`.
6. Nginx sends the response back to the client.

## Stopping

```bash
docker compose down
```
