# Docker Compose Examples & Templates

*Reference implementations for common docker-compose.yaml patterns following best practices from Docker Docs, Haufe-Lexware Style Guide, and community standards.*

---

## 📁 Table of Contents

1. [Basic Structure](#-basic-structure)
2. [Development Environment](#-development-environment)
3. [Production Environment](#-production-environment)
4. [Common Service Patterns](#-common-service-patterns)
5. [Networking & Volumes](#-networking--volumes)
6. [Environment Variables](#-environment-variables)
7. [Health Checks](#-health-checks)
8. [Security Hardening](#-security-hardening)
9. [Multi-file Configuration](#-multi-file-configuration)
10. [Validation & Formatting](#-validation--formatting)

---

## 🏗️ Basic Structure

### Minimal Valid Compose File
```yaml
---
# YAML document start marker - preserves formatting in some IDEs
version: "3.8"

services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"

# YAML document end marker - preserves formatting in some IDEs
...
```

### Recommended Structure with All Common Sections
```yaml
---
version: "3.8"

# Named volumes for persistent data
volumes:
  db_data:
    driver: local
  redis_data:
    driver: local

# Custom networks for isolation
networks:
  app_network:
    driver: bridge
  db_network:
    driver: bridge
    internal: true

# Service definitions
services:
  web:
    image: nginx:alpine
    container_name: web-server
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./html:/usr/share/nginx/html
      - ./config/nginx.conf:/etc/nginx/nginx.conf
    networks:
      - app_network
    depends_on:
      - app
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.web.rule=Host(`example.com`)"

  app:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        APP_ENV: development
    container_name: app-container
    restart: unless-stopped
    environment:
      - APP_ENV=development
      - DB_HOST=db
      - DB_PORT=5432
    env_file:
      - .env
    volumes:
      - ./src:/var/www/html
    networks:
      - app_network
      - db_network
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy

  db:
    image: postgres:15-alpine
    container_name: db-server
    restart: unless-stopped
    environment:
      - POSTGRES_DB=app_db
      - POSTGRES_USER=app_user
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - db_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app_user -d app_db"]
      interval: 5s
      timeout: 5s
      retries: 5
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    read_only: true
    tmpfs:
      - /tmp
      - /var/run/postgresql

  redis:
    image: redis:7-alpine
    container_name: redis-server
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - db_network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3
    read_only: false

...
```

---

## 💻 Development Environment

### PHP + MySQL + Redis Stack
```yaml
---
version: "3.8"

volumes:
  mysql_data:
  redis_data:

networks:
  app_network:

services:
  php:
    build:
      context: .
      dockerfile: Dockerfile.php
    container_name: php-app
    user: "1000:1000"
    restart: unless-stopped
    working_dir: /var/www/html
    environment:
      - XDEBUG_CONFIG=client_host=host.docker.internal
      - PHP_IDE_CONFIG=serverName=localhost
    volumes:
      - ./src:/var/www/html
      - ./php.ini:/usr/local/etc/php/conf.d/custom.ini
    networks:
      - app_network
    depends_on:
      - mysql
      - redis

  nginx:
    image: nginx:alpine
    container_name: nginx-server
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./src:/var/www/html
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./sites:/etc/nginx/conf.d
    networks:
      - app_network
    depends_on:
      - php

  mysql:
    image: mysql:8.0
    container_name: mysql-db
    restart: unless-stopped
    environment:
      - MYSQL_DATABASE=app_db
      - MYSQL_USER=app_user
      - MYSQL_PASSWORD=dev_password
      - MYSQL_ROOT_PASSWORD=root_password
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"
    networks:
      - app_network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: redis-cache
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    networks:
      - app_network

  mailhog:
    image: mailhog/mailhog:latest
    container_name: mailhog
    restart: unless-stopped
    ports:
      - "1025:1025"  # SMTP
      - "8025:8025"  # Web UI
    networks:
      - app_network

...
```

### Golang Development Stack
```yaml
---
version: "3.8"

volumes:
  postgres_data:

networks:
  app_network:

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: dev
    container_name: go-app
    user: "1000:1000"
    restart: unless-stopped
    working_dir: /app
    environment:
      - GIN_MODE=release
      - DB_HOST=postgres
      - DB_PORT=5432
    volumes:
      - ./:/app
      - go_mod:/go/pkg/mod
      - go_build:/root/.cache/go-build
    ports:
      - "8080:8080"
    networks:
      - app_network
    command: air -c .air.toml
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:15-alpine
    container_name: postgres-db
    restart: unless-stopped
    environment:
      - POSTGRES_DB=app_db
      - POSTGRES_USER=app_user
      - POSTGRES_PASSWORD=dev_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    networks:
      - app_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app_user -d app_db"]
      interval: 5s
      timeout: 5s
      retries: 5

  swagger:
    image: swaggerapi/swagger-ui
    container_name: swagger-ui
    restart: unless-stopped
    ports:
      - "8081:8080"
    volumes:
      - ./api/swagger.yaml:/usr/share/nginx/html/swagger.yaml
    environment:
      - SWAGGER_JSON=/usr/share/nginx/html/swagger.yaml
    networks:
      - app_network

volumes:
  go_mod:
  go_build:

...
```

---

## 🚀 Production Environment

### Production-Ready Stack with Security
```yaml
---
version: "3.8"

volumes:
  db_data:
    driver: local
  app_data:
    driver: local

networks:
  public:
    driver: bridge
  private:
    driver: bridge
    internal: true

services:
  web:
    image: myapp/web:1.2.3
    container_name: web
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - app_data:/var/www/html
    networks:
      - public
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.5"
          memory: 256M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 30s
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    security_opt:
      - no-new-privileges:true
    labels:
      - "com.example.description=Web Server"
      - "com.example.version=1.2.3"

  app:
    image: myapp/app:1.2.3
    container_name: app
    restart: unless-stopped
    environment:
      - APP_ENV=production
      - LOG_LEVEL=info
    env_file:
      - .env.production
    networks:
      - private
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: "0.5"
          memory: 256M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 20s
      timeout: 5s
      retries: 3
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy

  db:
    image: postgres:15-alpine
    container_name: db
    restart: unless-stopped
    environment:
      - POSTGRES_DB=${DB_NAME}
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - private
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: 2G
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 10s
      timeout: 5s
      retries: 5
    read_only: false
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - SYS_NICE

  cache:
    image: redis:7-alpine
    container_name: cache
    restart: unless-stopped
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - cache_data:/data
    networks:
      - private
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 256M
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3
    read_only: false
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true

  traefik:
    image: traefik:v2.10
    container_name: traefik
    restart: unless-stopped
    command:
      - --api.insecure=true
      - --providers.docker
      - --entrypoints.web.address=:80
      - --entrypoints.websecure.address=:443
      - --certificatesresolvers.myresolver.acme.email=admin@example.com
      - --certificatesresolvers.myresolver.acme.storage=/letsencrypt/acme.json
      - --certificatesresolvers.myresolver.acme.httpchallenge.entrypoint=web
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"  # Dashboard
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./letsencrypt:/letsencrypt
    networks:
      - public
      - private
    deploy:
      resources:
        limits:
          cpus: "0.25"
          memory: 128M

volumes:
  cache_data:

...
```

---

## 🔧 Common Service Patterns

### Database Services

#### PostgreSQL
```yaml
services:
  postgres:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 5s
      timeout: 5s
      retries: 5
    command: >
      postgres -c 'max_connections=100'
              -c 'shared_buffers=1GB'
              -c 'effective_cache_size=3GB'
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

volumes:
  postgres_data:
```

#### MySQL
```yaml
services:
  mysql:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      TZ: UTC
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    command: >
      --innodb-buffer-pool-size=1G
      --innodb-log-file-size=256M
      --max-connections=200
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

volumes:
  mysql_data:
```

#### MongoDB
```yaml
services:
  mongodb:
    image: mongo:7
    restart: unless-stopped
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_ROOT_USER}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_ROOT_PASSWORD}
      MONGO_INITDB_DATABASE: ${MONGO_DB}
    volumes:
      - mongodb_data:/data/db
      - ./mongo-init.js:/docker-entrypoint-initdb.d/mongo-init.js:ro
    ports:
      - "27017:27017"
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017/test --quiet
      interval: 10s
      timeout: 5s
      retries: 5
    command: mongod --quiet --logpath /dev/null
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

volumes:
  mongodb_data:
```

### Cache Services

#### Redis
```yaml
services:
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: >
      redis-server
      --appendonly yes
      --maxmemory 256mb
      --maxmemory-policy allkeys-lru
      --save 60 1000
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3
    read_only: false
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

volumes:
  redis_data:
```

#### Memcached
```yaml
services:
  memcached:
    image: memcached:1.6-alpine
    restart: unless-stopped
    command: memcached -m 256 -c 1024 -I 1m
    ports:
      - "11211:11211"
    healthcheck:
      test: ["CMD", "echo", "stats", "|", "nc", "localhost", "11211"]
      interval: 10s
      timeout: 5s
      retries: 3
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
```

### Message Queues

#### RabbitMQ
```yaml
services:
  rabbitmq:
    image: rabbitmq:3.12-management-alpine
    restart: unless-stopped
    environment:
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USER}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD}
      RABBITMQ_DEFAULT_VHOST: /
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
      - rabbitmq_logs:/var/log/rabbitmq
    ports:
      - "5672:5672"    # AMQP
      - "15672:15672"  # Management UI
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "status"]
      interval: 10s
      timeout: 5s
      retries: 5
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

volumes:
  rabbitmq_data:
  rabbitmq_logs:
```

### Monitoring & Logging

#### Prometheus + Grafana
```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'
    networks:
      - monitoring
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

  grafana:
    image: grafana/grafana:latest
    restart: unless-stopped
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
      - GF_USERS_ALLOW_SIGN_UP=false
    networks:
      - monitoring
    depends_on:
      - prometheus
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

  node-exporter:
    image: prom/node-exporter:latest
    restart: unless-stopped
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    ports:
      - "9100:9100"
    networks:
      - monitoring
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

volumes:
  prometheus_data:
  grafana_data:

networks:
  monitoring:
```

---

## 🌐 Networking & Volumes

### Network Configuration

#### Multiple Networks
```yaml
networks:
  # Public network for external-facing services
  public:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/24
          gateway: 172.20.0.1

  # Private network for internal services
  private:
    driver: bridge
    internal: true  # Isolates from host and other containers
    ipam:
      config:
        - subnet: 172.21.0.0/24
          gateway: 172.21.0.1

  # Database network with additional isolation
  db_network:
    driver: bridge
    internal: true
    attachable: false  # Only containers in same compose can use
```

#### Network Aliases
```yaml
services:
  app:
    image: myapp:latest
    networks:
      app_network:
        aliases:
          - app
          - app.internal
          - legacy-app
```

### Volume Configuration

#### Named Volumes
```yaml
volumes:
  # Default local driver
  app_data:
    driver: local

  # With options
  db_data:
    driver: local
    driver_opts:
      type: none
      device: ./data/db
      o: bind

  # NFS volume
  nfs_data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=nfs.example.com,nolock,soft,rw
      device: ":/path/to/nfs/share"
```

#### Volume Permissions
```yaml
services:
  app:
    image: myapp:latest
    volumes:
      - app_data:/var/www/html
    user: "1000:1000"  # Match host user UID:GID
    security_opt:
      - no-new-privileges:true

volumes:
  app_data:
    driver: local
    driver_opts:
      type: none
      device: ./app_data
      o: bind,uid=1000,gid=1000
```

---

## 🌍 Environment Variables

### Best Practices

#### 1. Using `.env` Files
```yaml
# docker-compose.yaml
services:
  app:
    image: myapp:latest
    env_file:
      - .env                # Base environment
      - .env.local          # Local overrides (gitignored)
      - .env.${NODE_ENV}    # Environment-specific
    environment:
      - NODE_ENV=${NODE_ENV:-development}
      - DEBUG=${DEBUG:-false}
```

#### 2. Variable Substitution
```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: ${DB_NAME:-myapp}
      POSTGRES_USER: ${DB_USER:-postgres}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      # Default with fallback
      POSTGRES_HOST_AUTH_METHOD: ${DB_AUTH_METHOD:-trust}
```

#### 3. Multiple `.env` Files
```yaml
# .env (committed)
APP_ENV=development
DB_HOST=db
DB_PORT=5432

# .env.local (gitignored)
DB_PASSWORD=secret123
API_KEY=abc123xyz

# .env.production
APP_ENV=production
DB_PASSWORD=${PROD_DB_PASSWORD}
```

#### 4. Secrets Management (Better than env files)
```yaml
# docker-compose.yaml
services:
  app:
    image: myapp:latest
    secrets:
      - db_password
      - api_key
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password
      API_KEY_FILE: /run/secrets/api_key

secrets:
  db_password:
    file: ./secrets/db_password.txt
  api_key:
    file: ./secrets/api_key.txt
```

---

## ❤️ Health Checks

### Health Check Examples

#### HTTP Service
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
```

#### Database
```yaml
# PostgreSQL
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
  interval: 5s
  timeout: 5s
  retries: 5

# MySQL
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
  interval: 10s
  timeout: 5s
  retries: 5

# MongoDB
healthcheck:
  test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017/test --quiet
  interval: 10s
  timeout: 5s
  retries: 5
```

#### Custom Script
```yaml
healthcheck:
  test: /usr/local/bin/health-check.sh
  interval: 60s
  timeout: 30s
  retries: 3
```

### Dependencies with Health Conditions
```yaml
services:
  app:
    image: myapp:latest
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
      cache:
        condition: service_started
```

---

## 🔒 Security Hardening

### Security Best Practices

#### 1. Non-Root User
```yaml
services:
  app:
    image: myapp:latest
    user: "1000:1000"  # UID:GID
    # OR create user in Dockerfile
```

#### 2. Read-Only Filesystem
```yaml
services:
  app:
    image: myapp:latest
    read_only: true
    tmpfs:
      - /tmp
      - /var/tmp
```

#### 3. Capability Dropping
```yaml
services:
  app:
    image: myapp:latest
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
      - CHOWN
```

#### 4. Security Options
```yaml
services:
  app:
    image: myapp:latest
    security_opt:
      - no-new-privileges:true
      - seccomp:unconfined  # Only if needed
    seccomp_profile: default
```

#### 5. Resource Limits
```yaml
services:
  app:
    image: myapp:latest
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 256M
          pids: 100
        reservations:
          cpus: "0.25"
          memory: 128M
    cpus: 0.5
    mem_limit: 256M
    memswap_limit: 256M
```

---

## 📂 Multi-file Configuration

### Extending Compose Files
```yaml
# docker-compose.base.yaml
version: "3.8"

services:
  app:
    image: myapp:latest
    restart: unless-stopped
    networks:
      - app_network

  db:
    image: postgres:15
    restart: unless-stopped
    networks:
      - app_network

networks:
  app_network:
```

```yaml
# docker-compose.dev.yaml
# Extends base configuration
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - ./src:/app/src
    ports:
      - "8080:8080"
    environment:
      - APP_ENV=development

  db:
    environment:
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
```

```yaml
# docker-compose.prod.yaml
# Production overrides
services:
  app:
    image: myapp:1.2.3
    environment:
      - APP_ENV=production
    deploy:
      replicas: 3

  db:
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

### Using Multiple Files
```bash
# Development
docker compose -f docker-compose.base.yaml -f docker-compose.dev.yaml up

# Production
docker compose -f docker-compose.base.yaml -f docker-compose.prod.yaml up -d
```

---

## ✅ Validation & Formatting

### Validation Commands

#### 1. Syntax Validation
```bash
# Validate YAML syntax and schema
docker compose config

# Check for errors
docker compose config > /dev/null
```

#### 2. Using docker-compose-linter
```bash
# Install globally
npm install -g docker-compose-linter

# Run linting
dclint docker-compose.yaml

# With auto-fix
dclint --fix docker-compose.yaml

# Specific rules only
dclint --rules service-has-healthcheck,service-has-restart docker-compose.yaml
```

#### 3. Using compose_format
```bash
# Format a file
docker run -i funkwerk/compose_format < docker-compose.yaml > docker-compose.formatted.yaml

# Or with cat
cat docker-compose.yaml | docker run -i funkwerk/compose_format
```

### Common Linting Rules

| Rule | Description | Severity |
|------|-------------|----------|
| `service-has-restart` | Services should have restart policy | Warning |
| `service-has-healthcheck` | Services should have health checks | Warning |
| `no-latest-tag` | Avoid `latest` tag in production | Error |
| `no-hardcoded-passwords` | No passwords in compose files | Error |
| `no-volumes-from` | `volumes_from` is deprecated | Error |
| `service-name-format` | Service names should be lowercase-with-dashes | Warning |
| `no-root-user` | Avoid running as root | Warning |
| `no-read-only-false` | Containers should be read-only where possible | Warning |

### Pre-commit Hook Example
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/zavoloklom/docker-compose-linter
    rev: v3.1.0
    hooks:
      - id: docker-compose-lint
        args: [--fix, --no-color]

  - repo: local
    hooks:
      - id: docker-compose-format
        name: Format docker-compose
        entry: docker run -i funkwerk/compose_format
        language: system
        types: [yaml]
        files: docker-compose\.yaml$
```

---

## 📝 Quick Reference Card

### Field Order Priority
1. **Image/Build** (required)
2. **Container Config** (container_name, restart)
3. **Ports**
4. **Volumes**
5. **Environment** (environment, env_file)
6. **Networks**
7. **Dependencies** (depends_on)
8. **Runtime** (command, entrypoint, args)
9. **Health & Security** (healthcheck, user, read_only)
10. **Resources** (deploy, cpus, mem_limit)

### Common Commands
```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# View logs
docker compose logs -f

# Execute command in container
docker compose exec app bash

# Build and start
docker compose up -d --build

# Pull latest images
docker compose pull

# Validate configuration
docker compose config

# List services
docker compose ps

# View resource usage
docker compose top
```

### Version Compatibility
| Compose Version | Docker Version | Notes |
|----------------|----------------|-------|
| 3.8 | 19.03+ | Latest stable |
| 3.7 | 18.09+ | |
| 3.6 | 18.02+ | |
| 2.4 | 17.12+ | Last v2.x |

---

## 🔗 Additional Resources

- [Docker Compose Specification](https://github.com/compose-spec/compose-spec)
- [Docker Compose CLI Reference](https://docs.docker.com/reference/cli/docker/compose/)
- [Docker Compose Linter](https://github.com/zavoloklom/docker-compose-linter)
- [Compose Format Tool](https://github.com/funkwerk/compose_format)
- [Haufe-Lexware Docker Style Guide](https://github.com/Haufe-Lexware/docker-style-guide)
- [Docker Security Best Practices](https://docs.docker.com/engine/security/)

---

*Last updated: August 2026*
