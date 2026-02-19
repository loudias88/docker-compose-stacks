# Docker Compose Stacks

![Docker](https://img.shields.io/badge/Docker-Compose%203.8+-blue?logo=docker)
![License](https://img.shields.io/badge/License-MIT-green)
![Stacks](https://img.shields.io/badge/Stacks-10-blue)

Production-ready Docker Compose stacks for common infrastructure services. Each stack features health checks, resource limits, persistent volumes, isolated networks, and structured logging configuration.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Stacks](#stacks)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Networking](#networking)
- [Persistent Storage](#persistent-storage)
- [Monitoring and Health](#monitoring-and-health)
- [Contributing](#contributing)
- [License](#license)

## Overview

Each stack provides:

- `docker-compose.yml` with version 3.8+ syntax
- `.env.example` with all configurable variables
- Named volumes for data persistence
- Isolated Docker networks
- Health checks on all services
- Resource limits (CPU/memory)
- JSON logging configuration

## Prerequisites

- Docker Engine >= 24.0
- Docker Compose V2 (plugin)
- Minimum 4GB RAM for individual stacks
- Minimum 16GB RAM for running multiple stacks

## Project Structure

```
docker-compose-stacks/
├── monitoring/
│   ├── docker-compose.yml
│   ├── .env.example
│   ├── prometheus/
│   ├── grafana/
│   ├── alertmanager/
│   └── README.md
├── logging/
│   ├── docker-compose.yml
│   ├── .env.example
│   ├── loki/
│   ├── promtail/
│   └── README.md
├── database/
│   ├── docker-compose.yml
│   ├── .env.example
│   ├── postgres/
│   ├── backup/
│   └── README.md
├── cache/
├── proxy/
├── ci-cd/
├── observability/
├── secrets/
├── mail/
├── cms/
└── README.md
```

## Stacks

| Stack | Services | Ports | Use Case |
|-------|----------|-------|----------|
| **monitoring** | Prometheus, Grafana, AlertManager, Node Exporter | 9090, 3000, 9093 | Infrastructure monitoring and alerting |
| **logging** | Loki, Promtail, Grafana | 3100, 3000 | Centralized log aggregation |
| **database** | PostgreSQL, PgAdmin, pg_dump backup | 5432, 5050 | Relational database with admin UI |
| **cache** | Redis Cluster, Redis Commander | 6379, 8081 | In-memory caching layer |
| **proxy** | Traefik, Let's Encrypt ACME | 80, 443, 8080 | Reverse proxy with auto-TLS |
| **ci-cd** | Gitea, Drone CI, Docker Registry | 3000, 8080, 5000 | Self-hosted CI/CD pipeline |
| **observability** | Jaeger, OpenTelemetry Collector | 16686, 4317, 4318 | Distributed tracing |
| **secrets** | Vault, Consul | 8200, 8500 | Secrets management |
| **mail** | Mailhog (dev) / Postal (prod) | 1025, 8025 | Email testing and delivery |
| **cms** | WordPress, MariaDB, Redis | 80, 443 | Content management system |

## Quick Start

```bash
cd monitoring/
cp .env.example .env
docker compose up -d

docker compose ps
docker compose logs -f

docker compose down
docker compose down -v  # remove volumes
```

## Configuration

Each stack uses environment variables via `.env` files:

```bash
# monitoring/.env.example
GRAFANA_ADMIN_PASSWORD=changeme
GRAFANA_PORT=3000
PROMETHEUS_PORT=9090
PROMETHEUS_RETENTION=30d
ALERTMANAGER_PORT=9093
```

## Networking

```yaml
networks:
  monitoring:
    driver: bridge
  proxy:
    external: true  # Shared with proxy stack
```

## Persistent Storage

```yaml
volumes:
  prometheus_data:
    driver: local
  grafana_data:
    driver: local
```

## Monitoring and Health

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:9090/-/healthy"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s

deploy:
  resources:
    limits:
      cpus: "1.0"
      memory: 512M
    reservations:
      cpus: "0.25"
      memory: 128M
```

## Contributing

1. Fork the repository
2. Include `.env.example` and README for new stacks
3. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
