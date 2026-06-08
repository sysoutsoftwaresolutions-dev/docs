# Deployment Architecture

This document defines the production deployment architecture, container configurations, NGINX routing rules, and Redis caching topology.

---

## 1. NGINX Reverse Proxy and Load Balancer Configuration

NGINX serves as our high-performance entry point, load-balancing requests dynamically to backend microservices.

### `nginx.conf`
```nginx
worker_processes auto;

events {
    worker_connections 4096;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    
    sendfile        on;
    keepalive_timeout  65;

    # Backend Microservice Pools
    upstream admission_pool {
        server admission-service-1:8081 max_fails=3 fail_timeout=10s;
        server admission-service-2:8081 max_fails=3 fail_timeout=10s;
    }

    upstream fees_pool {
        server fees-service-1:8082 max_fails=3 fail_timeout=10s;
        server fees-service-2:8082 max_fails=3 fail_timeout=10s;
    }

    upstream graphql_gateway_pool {
        server graphql-gateway-1:4000 max_fails=3 fail_timeout=10s;
        server graphql-gateway-2:4000 max_fails=3 fail_timeout=10s;
    }

    server {
        listen       80;
        server_name  *.educational-erp.com;

        # Redirect HTTP to HTTPS in production
        # return 301 https://$host$request_uri;

        # Extract tenant from subdomain and pass header
        set $tenant "default";
        if ($host ~* "^([a-z0-9\-]+)\.educational-erp\.com$") {
            set $tenant $1;
        }

        # Global headers
        proxy_set_header X-Tenant-ID $tenant;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # REST Routing
        location /api/admission/ {
            proxy_pass http://admission_pool;
        }

        location /api/fees/ {
            proxy_pass http://fees_pool;
        }

        # GraphQL Federation Gateway Routing
        location /graphql {
            proxy_pass http://graphql_gateway_pool;
        }
    }
}
```

---

## 2. Redis Cache Topology

For session states, tenant module configurations, and metadata caching, we implement a **master-replica sentinel cluster** configuration to guarantee high availability.

```mermaid
graph TD
    App[Application] --> Sentinel1[Redis Sentinel]
    App --> Sentinel2[Redis Sentinel]
    
    Sentinel1 --> Master[Redis Master]
    Sentinel2 --> Master
    
    Master -->|Replication| Replica1[Redis Replica]
    Master -->|Replication| Replica2[Redis Replica]
```
*   **Sentinels**: Monitor master and replica health, orchestrating automatic failover if the master node goes offline.
*   **Write operations**: Directed strictly to the Redis Master node.
*   **Read operations**: Distributed across Redis Replicas to optimize query execution times.

---

## 3. Container Orchestration (Docker Compose Template)

We coordinate service startup and database linkages in local and staging environments using a multi-service `docker-compose.yml` template.

### `docker-compose.yml`
```yaml
version: '3.8'

services:
  nginx-lb:
    image: nginx:latest
    container_name: nginx-lb
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    ports:
      - "80:80"
    depends_on:
      - admission-service
      - fees-service
      - graphql-gateway

  redis-master:
    image: redis:7-alpine
    container_name: redis-master
    command: redis-server --appendonly yes
    ports:
      - "6379:6379"

  mongodb:
    image: mongo:6.0
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_DATABASE: shared_educational_erp

  kafka:
    image: confluentinc/cp-kafka:7.4.0
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: 'CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT'
      KAFKA_ADVERTISED_LISTENERS: 'PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092'
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_PROCESS_ROLES: 'broker,controller'
      KAFKA_CONTROLLER_QUORUM_VOTERS: '1@kafka:29093'
      KAFKA_LISTENERS: 'PLAINTEXT://0.0.0.0:29092,CONTROLLER://0.0.0.0:29093,PLAINTEXT_HOST://0.0.0.0:9092'
      KAFKA_INTER_BROKER_LISTENER_NAME: 'PLAINTEXT'
      KAFKA_CONTROLLER_LISTENER_NAMES: 'CONTROLLER'
      KAFKA_LOG_DIRS: '/tmp/kraft-combined-logs'
      CLUSTER_ID: 'MkU3OEVBNTcwNTJENDM2Qk'

  admission-service:
    image: com.core/admission-service:latest
    depends_on:
      - mongodb
      - kafka
      - redis-master
    environment:
      - SPRING_DATA_MONGODB_URI=mongodb://mongodb:27017/shared_educational_erp
      - SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:29092
      - SPRING_DATA_REDIS_HOST=redis-master

  fees-service:
    image: com.core/fees-service:latest
    depends_on:
      - mongodb
      - kafka
      - redis-master
    environment:
      - SPRING_DATA_MONGODB_URI=mongodb://mongodb:27017/shared_educational_erp
      - SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:29092
      - SPRING_DATA_REDIS_HOST=redis-master

  graphql-gateway:
    image: apolloconfig/router:latest
    ports:
      - "4000:4000"
    volumes:
      - ./supergraph-config.yaml:/dist/config/supergraph.yaml
```
