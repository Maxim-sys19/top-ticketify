## 🎟️ Ticketify

### Full-Stack Transportation & Ticket Booking Platform

A hands-on full-stack project combining **React**, **NestJS**, and
**Kubernetes networking**.

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![NestJS](https://img.shields.io/badge/NestJS-10-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?logo=redux&logoColor=white)](https://redux-toolkit.js.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Minikube-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![NGINX](https://img.shields.io/badge/NGINX-Gateway-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Messaging-FF6600?logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![MailDev](https://img.shields.io/badge/%E2%9C%89-MailDev_Email_Testing-4B6BFB?logoColor=white)](https://maildev.github.io/maildev/)

## Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Infrastructure & Networking](#-infrastructure--networking)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Configuration](#-environment-configuration)
- [Local Development](#-local-development)
- [Troubleshooting](#-troubleshooting)
- [Development Roadmap](#-development-roadmap)
- [Learning Objectives](#-learning-objectives)

## 📌 Overview

Ticketify is a transportation and ticket booking application built
with React, TypeScript, and NestJS.

The project combines application development with practical
infrastructure engineering. Alongside the frontend and backend, it
explores containerized dependencies, Kubernetes networking, NGINX
reverse proxying, and the Kubernetes Gateway API.

Ticketify is currently developed as a modular monolith. The backend
remains a single NestJS application, while its business modules and
integration patterns are being developed with clear boundaries in mind.

Current deployment status: React and NestJS run locally on the
development machine. NGINX, MySQL, RabbitMQ, Redis, MailDev, and Gateway API
infrastructure run in a local Minikube cluster. The application frontend
and backend have not yet been deployed as Kubernetes workloads.

## ✨ Key Features

**Application**
- React-based user interface.
- Client-side routing and shared state management.
- API communication and caching with Redux Toolkit Query.
- Transportation and ticket-booking domain functionality.
- JWT authentication and Passport integration.
- Google OAuth integration.
- Email delivery and email confirmation flows.
- Stripe payment integration and webhook support.
- Google Maps integration.

**Backend & Infrastructure**
- REST API built with NestJS.
- MySQL persistence through TypeORM.
- Redis integration.
- RabbitMQ messaging infrastructure.
- MailDev for local email testing.
- Docker Compose for local infrastructure dependencies.
- Minikube-based Kubernetes networking experiments.
- NGINX reverse proxy.
- NGINX Gateway Fabric and Kubernetes Gateway API.

## 🧰 Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, TypeScript |
| State management | Redux Toolkit, React Redux |
| API client | RTK Query |
| Routing | React Router |
| UI | Bootstrap, React Bootstrap |
| Maps | Google Maps integration |
| Backend | NestJS 10, Node.js, TypeScript |
| API & validation | REST, class-validator, class-transformer |
| Database | MySQL |
| ORM | TypeORM |
| Authentication | JWT, Passport, Google OAuth |
| Payments | Stripe |
| Caching | Redis |
| Messaging | RabbitMQ, AMQP |
| Email | Nodemailer, Handlebars, MailDev |
| Local infrastructure | Docker, Docker Compose |
| Orchestration | Kubernetes, Minikube |
| Networking | NGINX, NGINX Gateway Fabric, Gateway API |

## 🏗️ Architecture

### High-Level Architecture

```mermaid
flowchart TD
    User["User / Browser"]
    Frontend["React Frontend"]
    RTK["RTK Query API Layer"]
    Gateway["Kubernetes Gateway API"]
    Nginx["NGINX Reverse Proxy"]
    Backend["NestJS Backend"]
    DB[("MySQL")]
    Redis[("Redis")]
    RabbitMQ["RabbitMQ"]
    Stripe["Stripe API"]
    Mail["MailDev (SMTP / Web UI)"]
    MailDevSvc["MailDev Service (ClusterIP)"]
    MailDevPod["MailDev Deployment / Pod"]

    User --> Frontend
    Frontend --> RTK
    RTK --> Gateway
    Gateway --> Nginx
    Nginx --> Backend
    Backend --> DB
    Backend --> Redis
    Backend --> RabbitMQ
    Backend --> Stripe
    Backend --> Mail
    Mail --> MailDevSvc
    MailDevSvc --> MailDevPod
```

The diagram shows the intended API request path through the gateway and
reverse proxy. During local development, the backend can also be
accessed directly. The NGINX NodePort provides another entry point for
testing the proxy independently.

### Frontend

Located in `react-client/`.

The frontend is responsible for:

- Rendering the user interface.
- Managing client-side navigation.
- Maintaining shared application state.
- Sending API requests through RTK Query.
- Handling API responses and presenting application data.

RTK Query, part of Redux Toolkit, provides a centralized approach to API
requests, caching, and request lifecycle management.

### Backend

Located in `nest_server/`.

The backend is built with NestJS and TypeScript. It handles API
endpoints, business logic, persistence, authentication, and integrations
with external services.

The current backend architecture is a modular monolith. The project
explores modular boundaries and separation of business logic from
infrastructure concerns without claiming that the application has
already been split into microservices.

### Supporting Services

| Service | Purpose |
|---|---|
| MySQL | Relational data persistence |
| Redis | Caching and Redis-backed functionality |
| RabbitMQ | Asynchronous messaging |
| MailDev | Capturing and inspecting test emails during development |
| Stripe CLI | Forwarding Stripe webhook events to the local backend |

## 🌐 Infrastructure & Networking

A major technical focus of Ticketify is learning how to expose and route
API traffic through Kubernetes networking components.

The local Kubernetes environment uses Minikube. At the current
stage, NGINX, MySQL, RabbitMQ, Redis, MailDev, and Gateway API components run
inside the cluster, while the React frontend and NestJS backend remain on the
Linux host machine.

### Current Deployment Topology

```mermaid
flowchart TB
    Browser["Browser"]
    React["React Frontend<br/>Host: localhost:3000"]

    subgraph Host["Linux Host Machine"]
        Nest["NestJS Backend<br/>Host: localhost:8000"]

        MySQLSystemd["systemd User Service<br/>Ticketify MySQL Tunnel"]
        MySQLForward["kubectl port-forward<br/>localhost:3307 → mysql:3306"]

        RabbitSystemd["systemd User Service<br/>Ticketify RabbitMQ Tunnel"]
        RabbitForward["kubectl port-forward<br/>localhost:5672 → rabbitmq:5672<br/>localhost:15672 → rabbitmq:15672"]

        RedisSystemd["systemd User Service<br/>Ticketify Redis Tunnel"]
        RedisForward["kubectl port-forward<br/>localhost:6379 → redis:6379"]

        MailDevSystemd["systemd User Service<br/>Ticketify MailDev Tunnel"]
        MailDevForward["kubectl port-forward<br/>localhost:1025 → maildev:1025<br/>localhost:1080 → maildev:1080"]

        MySQLSystemd --> MySQLForward
        RabbitSystemd --> RabbitForward
        RedisSystemd --> RedisForward
        MailDevSystemd --> MailDevForward

        Nest -->|"MySQL connection<br/>localhost:3307"| MySQLForward
        Nest -->|"AMQP connection<br/>localhost:5672"| RabbitForward
        Nest -->|"Redis connection<br/>localhost:6379"| RedisForward
        Nest -->|"SMTP connection<br/>localhost:1025"| MailDevForward
        Browser -->|"MailDev Web UI<br/>localhost:1080"| MailDevForward
    end

    subgraph Cluster["Minikube Kubernetes Cluster"]

        Gateway["NGINX Gateway Fabric"]
        Route["Gateway / HTTPRoute"]
        Nginx["NGINX Deployment & Service"]
        BackendSvc["Backend Service"]
        Endpoint["EndpointSlice"]

        MysqlSvc["MySQL Service<br/>ClusterIP: 3306"]
        MysqlPod["MySQL Deployment / Pod"]
        MysqlPVC["PersistentVolumeClaim<br/>mysql-pvc"]
        MysqlSecret["Secret<br/>mysql-secret"]

        RabbitSvc["RabbitMQ Service<br/>ClusterIP: 5672, 15672"]
        RabbitHeadless["Headless Service<br/>rabbitmq-headless"]
        RabbitPod["RabbitMQ StatefulSet / Pod<br/>rabbitmq-0"]
        RabbitPVC["PersistentVolumeClaim<br/>rabbitmq-data-rabbitmq-0"]
        RabbitSecret["Secret<br/>rabbitmq-auth"]

        RedisSvc["Redis Service<br/>ClusterIP: 6379"]
        RedisPod["Redis Deployment / Pod"]

        MailDevSvc["MailDev Service<br/>ClusterIP: 1025, 1080"]
        MailDevPod["MailDev Deployment / Pod"]

        Gateway --> Route
        Route --> Nginx
        Nginx --> BackendSvc
        BackendSvc --> Endpoint

        MysqlSvc --> MysqlPod
        MysqlPod --> MysqlPVC
        MysqlPod -.-> MysqlSecret

        RabbitSvc --> RabbitPod
        RabbitHeadless -.-> RabbitPod
        RabbitPod --> RabbitPVC
        RabbitPod -.-> RabbitSecret

        RedisSvc --> RedisPod

        MailDevSvc --> MailDevPod
    end

    Browser --> React
    React --> Gateway
    Endpoint --> Nest

    MySQLForward -.->|"kubectl port-forward"| MysqlSvc
    RabbitForward -.->|"kubectl port-forward"| RabbitSvc
    RedisForward -.->|"kubectl port-forward"| RedisSvc
    MailDevForward -.->|"kubectl port-forward"| MailDevSvc
```

The React frontend and NestJS backend currently run on the host machine
rather than as Kubernetes workloads.

A Kubernetes Service and manually configured EndpointSlice provide
connectivity from the cluster to the host-based backend.

MySQL, RabbitMQ, Redis, and MailDev run inside Minikube. Since NestJS runs on the
host, systemd user services keep `kubectl port-forward` processes running and
forward local host ports to the corresponding Kubernetes Services:

- MySQL: `localhost:3307` → `mysql:3306`.
- RabbitMQ AMQP: `localhost:5672` → `rabbitmq:5672`.
- RabbitMQ Management UI: `localhost:15672` → `rabbitmq:15672`.
- Redis: `localhost:6379` → `redis:6379`.
- MailDev SMTP: `localhost:1025` → `maildev:1025`.
- MailDev Web UI: `localhost:1080` → `maildev:1080`.

This is a local development and learning setup, not a production
deployment architecture.

### Local Access Points

| Component | Address | Purpose |
|---|---|---|
| React development server | `http://localhost:3000` | Frontend |
| NestJS backend | `http://localhost:8000` | Direct backend access |
| Gateway API | `http://ticketify.local:32713` | Gateway entry point |
| NGINX NodePort | `http://192.168.49.2:32204` | Direct NGINX access |
| RabbitMQ Management UI | `http://localhost:15672` | RabbitMQ management interface |
| RabbitMQ AMQP | `amqp://localhost:5672` | Local backend connection via port-forward |
| Redis | `localhost:6379` | Local backend connection via port-forward |
| MailDev SMTP | `localhost:1025` | Local backend SMTP connection via port-forward |
| MailDev Web UI | `http://localhost:1080` | Inspect captured development emails |

The values above describe the current local environment and may change
when Minikube resources are recreated or reconfigured.

### Local Hostname

The Gateway route uses the hostname `ticketify.local`. Add the following
entry to `/etc/hosts` on the development machine:

```text
192.168.49.2 ticketify.local
```

The frontend API base URL for Gateway testing is currently:

```text
http://ticketify.local:32713/api
```

The API prefix must match the prefix configured in the NestJS
application and the NGINX routing configuration.

### Kubernetes Components

The local Kubernetes environment currently includes:

- Minikube --- local Kubernetes cluster.
- NGINX Gateway Fabric --- Gateway API implementation.
- Gateway and HTTPRoute --- traffic routing resources.
- NGINX Deployment and Service --- reverse proxy layer.
- Backend Service and EndpointSlice --- connectivity to the
  host-based NestJS process.
- MySQL Deployment, Service, PersistentVolumeClaim, and Secret.
- RabbitMQ StatefulSet, Services, PersistentVolumeClaim, and Secret.
- Redis Deployment and ClusterIP Service.
- MailDev Deployment and ClusterIP Service.
- ConfigMaps --- non-sensitive configuration.
- Secrets --- sensitive configuration where applicable.

The application namespace is `ticketify-dev`. NGINX Gateway Fabric is
installed in the `nginx-gateway` namespace.

### MySQL Deployment

MySQL is deployed inside the local Minikube cluster
in the `ticketify-dev` namespace.

The database is managed through Kubernetes resources:

- Deployment --- manages the MySQL Pod.
- Service (`mysql`) --- provides stable network access to MySQL.
- PersistentVolumeClaim (`mysql-pvc`) --- provides persistent storage.
- Secret (`mysql-secret`) --- stores the MySQL root password.

**Kubernetes Service**

| Setting | Value |
|---|---|
| Service name | `mysql` |
| Namespace | `ticketify-dev` |
| Service type | `ClusterIP` |
| ClusterIP | `10.96.189.195` |
| Service port | `3306` |
| Internal DNS | `mysql.ticketify-dev.svc.cluster.local` |

The ClusterIP is dynamically assigned and may change
when the Service is recreated. Use the internal DNS name
for application connectivity inside the cluster.

**Local Development Access**

Since the NestJS backend currently runs on the host machine,
`kubectl port-forward` provides local access to the MySQL Service.

```bash
kubectl port-forward svc/mysql 3307:3306 -n ticketify-dev
```

### RabbitMQ Deployment

RabbitMQ is deployed inside the local Minikube cluster in the
`ticketify-dev` namespace.

Unlike MySQL, RabbitMQ is managed through a Kubernetes StatefulSet
because it is a stateful messaging service that maintains persistent
broker data.

The RabbitMQ deployment consists of the following Kubernetes resources:

- StatefulSet (`rabbitmq`) --- manages the RabbitMQ Pod with stable
  identity (`rabbitmq-0`).
- Headless Service (`rabbitmq-headless`) --- provides stable network
  identity and DNS for the StatefulSet Pod.
- ClusterIP Service (`rabbitmq`) --- provides stable in-cluster access
  to AMQP and the Management UI.
- PersistentVolumeClaim (`rabbitmq-data-rabbitmq-0`) --- stores RabbitMQ
  data and allows it to survive Pod replacement.
- Secret (`rabbitmq-auth`) --- provides the initial RabbitMQ username
  and password through `RABBITMQ_DEFAULT_USER` and
  `RABBITMQ_DEFAULT_PASS`.

#### Kubernetes Service

| Setting | Value |
|---|---|
| Service name | `rabbitmq` |
| Namespace | `ticketify-dev` |
| Service type | `ClusterIP` |
| ClusterIP | `10.109.231.34` |
| AMQP service port | `5672` |
| Management service port | `15672` |
| Internal DNS | `rabbitmq.ticketify-dev.svc.cluster.local` |

The ClusterIP is dynamically assigned and may change when the Service
is recreated.

Applications running inside the Kubernetes cluster can use the
internal DNS name `rabbitmq.ticketify-dev.svc.cluster.local` or simply
`rabbitmq` when running in the same namespace.

#### Headless Service

| Setting | Value |
|---|---|
| Service name | `rabbitmq-headless` |
| Namespace | `ticketify-dev` |
| Service type | Headless (`clusterIP: None`) |
| Port | `5672` |
| StatefulSet Pod DNS | `rabbitmq-0.rabbitmq-headless.ticketify-dev.svc.cluster.local` |

The Headless Service is associated with the StatefulSet through
`spec.serviceName`.

It provides stable network identity for StatefulSet Pods. Application
clients normally connect through the regular `rabbitmq` ClusterIP
Service instead.

#### Persistent Storage

The RabbitMQ StatefulSet uses `volumeClaimTemplates` to create a
PersistentVolumeClaim for its Pod.

| Setting | Value |
|---|---|
| PVC name | `rabbitmq-data-rabbitmq-0` |
| Access mode | `ReadWriteOnce` |
| Requested storage | `5Gi` |
| Mount path | `/var/lib/rabbitmq` |

The PVC allows RabbitMQ data to survive Pod replacement. Deleting the
Pod does not normally delete its associated PVC.

#### Secret Configuration

RabbitMQ credentials are provided through the Kubernetes Secret:

- Secret name: `rabbitmq-auth`
- Username key: `username`
- Password key: `password`

The StatefulSet injects these values into the container as:

- `RABBITMQ_DEFAULT_USER`
- `RABBITMQ_DEFAULT_PASS`

These environment variables initialize the default RabbitMQ user when
RabbitMQ starts with an empty data directory. Updating the Kubernetes
Secret alone does not automatically change an existing RabbitMQ user's
password inside the broker.

Do not commit real credentials or passwords to the repository.

#### Local Development Access

The NestJS backend currently runs on the Linux host machine, so it
cannot directly use Kubernetes-only Service DNS.

A systemd user service keeps the following `kubectl port-forward`
command running:

```bash
kubectl port-forward svc/rabbitmq 5672:5672 15672:15672 -n ticketify-dev
```

The local ports are forwarded as follows:

| Host address | Kubernetes Service port | Purpose |
|---|---|---|
| `localhost:5672` | `rabbitmq:5672` | AMQP connection from NestJS |
| `localhost:15672` | `rabbitmq:15672` | RabbitMQ Management UI |

The systemd user service is named:

`ticketify-rabbitmq-tunnel.service`

It can be managed with:

```bash
# Start the tunnel
systemctl --user start ticketify-rabbitmq-tunnel.service

# Check service status
systemctl --user status ticketify-rabbitmq-tunnel.service

# Enable automatic startup
systemctl --user enable ticketify-rabbitmq-tunnel.service

# Stop the tunnel
systemctl --user stop ticketify-rabbitmq-tunnel.service
```

The RabbitMQ Management UI is available at:

`http://localhost:15672`

The NestJS backend connects to RabbitMQ through its local AMQP URL:

```env
RABBITMQ_URL=amqp://<username>:<password>@localhost:5672
```

Replace the placeholders with the actual credentials configured in
the Kubernetes Secret and local NestJS environment.

If a password contains URL-reserved characters, URL-encode it before
placing it in the AMQP URL.

#### RabbitMQ Application Topology

Kubernetes manages the RabbitMQ infrastructure, while the NestJS
application manages the messaging topology required by the application.

During backend startup, the application declares the required:

- Exchanges.
- Queues.
- Bindings.
- Routing keys.

This separates infrastructure provisioning from application-level
messaging configuration.

The RabbitMQ broker can run independently in Kubernetes. When NestJS
starts, its initialization code connects to the broker and declares
the exchanges, queues, and bindings required for application messaging.

### Redis Deployment

Redis is deployed inside the local Minikube cluster in the
`ticketify-dev` namespace.

Unlike RabbitMQ, Redis is managed through a Kubernetes Deployment
rather than a StatefulSet.

The current Redis instance is used as an application cache. The original
Docker Compose configuration did not define persistent storage or
authentication for Redis, so the Kubernetes deployment currently keeps
the same basic approach.

The Redis deployment consists of the following Kubernetes resources:

- Deployment (`redis`) --- manages the Redis Pod.
- ClusterIP Service (`redis`) --- provides stable network access to Redis.

No Headless Service is required for the current single-instance Redis
deployment. Applications connect through the regular ClusterIP Service.

No PersistentVolumeClaim is currently configured because Redis is used
as a cache in this environment. Cached data can be reconstructed from
the primary data source when necessary.

#### Kubernetes Service

| Setting | Value |
|---|---|
| Service name | `redis` |
| Namespace | `ticketify-dev` |
| Service type | `ClusterIP` |
| Service port | `6379` |
| Internal DNS | `redis.ticketify-dev.svc.cluster.local` |

The ClusterIP is dynamically assigned and may change when the Service
is recreated.

Applications running inside the same Kubernetes namespace can connect
to Redis using the short DNS name `redis`.

Applications in other namespaces can use the full internal DNS name:

`redis.ticketify-dev.svc.cluster.local`

#### Deployment Configuration

The Redis Deployment currently uses:

| Setting | Value |
|---|---|
| Deployment name | `redis` |
| Namespace | `ticketify-dev` |
| Container image | `redis:latest` |
| Container port | `6379` |
| Replicas | `1` |
| Readiness probe | `redis-cli ping` |
| Liveness probe | `redis-cli ping` |

The Deployment manages the Redis Pod and Kubernetes recreates the Pod
if it becomes unavailable.

The current configuration uses one Redis replica. It is a local
development setup and does not provide Redis high availability.

#### Local Development Access

The NestJS backend currently runs on the Linux host machine, so it
cannot directly use Kubernetes-only Service DNS.

A systemd user service keeps the following `kubectl port-forward`
command running:

```bash
kubectl port-forward svc/redis 6379:6379 -n ticketify-dev
```

The local port is forwarded as follows:

| Host address | Kubernetes Service port | Purpose |
|---|---|---|
| `localhost:6379` | `redis:6379` | Redis connection from NestJS |

The systemd user service is named:

`ticketify-redis-tunnel.service`

It can be managed with:

```bash
# Start the tunnel
systemctl --user start ticketify-redis-tunnel.service

# Check service status
systemctl --user status ticketify-redis-tunnel.service

# Enable automatic startup
systemctl --user enable ticketify-redis-tunnel.service

# Stop the tunnel
systemctl --user stop ticketify-redis-tunnel.service
```

The NestJS backend connects to Redis through its local host and port:

```env
REDIS_HOST=localhost
REDIS_PORT=6379
```

Since the backend runs on the host machine, `localhost:6379` is used
instead of the Kubernetes Service DNS name.

When the backend is eventually deployed inside Kubernetes, it can
connect directly to the Redis Service using:

`redis:6379`

### MailDev Deployment

MailDev is deployed inside the local Minikube cluster in the
`ticketify-dev` namespace. It captures outgoing development emails so
they can be inspected through its web interface without sending them
to real recipients.

The MailDev deployment consists of the following Kubernetes resources:

- Deployment (`maildev`) --- manages the MailDev Pod.
- ClusterIP Service (`maildev`) --- provides stable in-cluster access to
  the SMTP server and Web UI.

No PersistentVolumeClaim or Secret is currently configured for MailDev.
It is used as a development email-capture tool, and its current setup
does not require persistent message storage or authentication.

#### Kubernetes Service

| Setting | Value |
|---|---|
| Service name | `maildev` |
| Namespace | `ticketify-dev` |
| Service type | `ClusterIP` |
| SMTP service port | `1025` |
| Web UI service port | `1080` |
| Internal DNS | `maildev.ticketify-dev.svc.cluster.local` |

Applications running in the same Kubernetes namespace can connect to
MailDev using the short DNS name `maildev`. Applications in other
namespaces can use the full internal DNS name.

#### Local Development Access

The NestJS backend currently runs on the Linux host machine, so it
cannot directly use Kubernetes-only Service DNS.

A systemd user service keeps the following `kubectl port-forward`
command running:

```bash
kubectl port-forward svc/maildev 1025:1025 1080:1080 -n ticketify-dev
```

The local ports are forwarded as follows:

| Host address | Kubernetes Service port | Purpose |
|---|---|---|
| `localhost:1025` | `maildev:1025` | SMTP connection from NestJS |
| `localhost:1080` | `maildev:1080` | MailDev Web UI |

The systemd user service is named:

`ticketify-maildev-tunnel.service`

It can be managed with:

```bash
# Start the tunnel
systemctl --user start ticketify-maildev-tunnel.service

# Check service status
systemctl --user status ticketify-maildev-tunnel.service

# Enable automatic startup
systemctl --user enable ticketify-maildev-tunnel.service

# Stop the tunnel
systemctl --user stop ticketify-maildev-tunnel.service
```

The MailDev Web UI is available at:

`http://localhost:1080`

For local NestJS development, configure the SMTP client to use:

```env
MAIL_HOST=127.0.0.1
MAIL_PORT=1025
MAIL_SECURE=false
```

Use the environment variable names expected by the application's
configuration. Do not commit credentials or local environment files.

When NestJS is eventually deployed inside Kubernetes, it can connect
directly to the MailDev Service using `maildev:1025`. The local
port-forward tunnel will then only be needed if host access to the
MailDev Web UI is still desired.

### Current Environment Values

| Setting | Current value |
|---|---|
| Minikube node IP | `192.168.49.2` |
| Gateway NodePort | `32713` |
| NGINX NodePort | `32204` |
| Application namespace | `ticketify-dev` |
| Gateway controller namespace | `nginx-gateway` |
| RabbitMQ AMQP local port | `5672` |
| RabbitMQ Management local port | `15672` |
| Redis local port | `6379` |
| MailDev SMTP local port | `1025` |
| MailDev Web UI local port | `1080` |

These are environment-specific values, not fixed defaults for every
installation.

## 📁 Project Structure

```text
top-ticketify/
├── react-client/          # React frontend
├── nest_server/           # NestJS backend
│   └── k8s/                # Kubernetes manifests
├── mysql/                 # MySQL configuration
├── docker-compose.yml     # Local infrastructure services
└── README.md
```

Kubernetes manifests are maintained under `nest_server/k8s/`. They
describe the local cluster resources, including namespace configuration,
backend connectivity, NGINX, Gateway API, MySQL, RabbitMQ, Redis, and MailDev
resources.

## 🚀 Getting Started

### Prerequisites

- Node.js and npm versions compatible with the project.
- Git.
- Docker and Docker Compose.
- Minikube and kubectl for Kubernetes networking.
- Helm if installing NGINX Gateway Fabric.
- Google Maps API key if using map functionality.
- Stripe test credentials if testing payment functionality.

### 1. Clone the Repository

```bash
git clone https://github.com/Maxim-sys19/top-ticketify.git
cd top-ticketify
```

### 2. Configure Environment Variables

Review the project's environment configuration before starting services.

Create local environment files using the variable names expected by the
application and Compose configuration.

Do not commit `.env` files, production credentials, API keys, or real
secrets.

### 3. Start Local Infrastructure Dependencies

MySQL, RabbitMQ, Redis, and MailDev are currently deployed inside the local
Minikube Kubernetes cluster. Do not start a second MailDev instance through
Docker Compose while the Kubernetes MailDev tunnel is using local ports
`1025` and `1080`.

Use Docker Compose only for services that are still managed by the
Compose configuration. Review `docker-compose.yml` before starting them.

Start the Stripe CLI service separately when webhook testing is needed
and its credentials are configured.

The NestJS service definition is currently not enabled in Docker
Compose. The backend is started separately on the host machine.

For the Kubernetes-based infrastructure, make sure Minikube is running
and the corresponding systemd tunnel services are active:

- `ticketify-mysql-tunnel.service`
- `ticketify-rabbitmq-tunnel.service`
- `ticketify-redis-tunnel.service`
- `ticketify-maildev-tunnel.service`

### 4. Start the Backend

```bash
cd nest_server
npm install
npm run start:dev
```

Configure the backend environment variables and database connection
before starting the application.

For the current Kubernetes infrastructure, ensure that the MySQL,
RabbitMQ, Redis, and MailDev tunnel services are running.

The local backend connection settings are:

- MySQL: `localhost:3307`.
- RabbitMQ AMQP: `localhost:5672`.
- Redis: `localhost:6379`.
- MailDev SMTP: `localhost:1025`.

The current local backend port is `8000`.

### 5. Start the Frontend

In a separate terminal:

```bash
cd react-client
npm install
npm start
```

The React development server normally runs at:

`http://localhost:3000`

Configure the frontend API base URL for the entry point you want to
test: direct backend access or the Kubernetes Gateway.

## ⚙️ Environment Configuration

Depending on the enabled features, the application may require
configuration for:

- MySQL connection.
- Redis connection.
- RabbitMQ connection.
- JWT secrets and token expiration.
- Google OAuth credentials.
- Stripe test credentials and webhook configuration.
- SMTP or MailDev settings (`127.0.0.1:1025` for local development).
- Google Maps API key.

Use the environment variable names defined in the project's
configuration as the source of truth. Never publish real credentials in
the repository.

## 🧪 Local Development

### Frontend Commands

```bash
cd react-client

npm start
npm test
npm run build
```

### Backend Commands

```bash
cd nest_server

npm run start:dev
npm run build
npm run test
npm run test:e2e
npm run migration:run
```

Run commands from the appropriate project directory. Available scripts
are defined in each package's `package.json`.

## 🔧 Troubleshooting

<details>
<summary><strong>API returns 404 Cannot GET /</strong></summary>

This does not necessarily mean the backend is unavailable. The root
route may not be defined. Test a known API endpoint using the configured
global prefix.

</details>

<details>
<summary><strong>Gateway returns the NGINX welcome page</strong></summary>

Verify that the request uses the hostname expected by the HTTPRoute,
including `ticketify.local`. Also check the Gateway listener, route
attachment, and NGINX configuration.

</details>

<details>
<summary><strong>Browser cannot reach the API</strong></summary>

Check the frontend API base URL, hostname mapping, Gateway or NGINX
NodePort, backend availability, and backend CORS configuration.

</details>

<details>
<summary><strong>NGINX cannot reach NestJS</strong></summary>

Check the NGINX upstream configuration, Kubernetes Service,
EndpointSlice, host address, and host firewall rules.

</details>

<details>
<summary><strong>NestJS cannot connect to RabbitMQ</strong></summary>

Check that the RabbitMQ Pod is running:

```bash
kubectl get pods -n ticketify-dev
```

Check the RabbitMQ Service and its endpoints:

```bash
kubectl get svc rabbitmq -n ticketify-dev
kubectl get endpoints rabbitmq -n ticketify-dev
```

Check the tunnel service:

```bash
systemctl --user status ticketify-rabbitmq-tunnel.service
```

Verify that local port `5672` is listening:

```bash
ss -lntp | grep 5672
```

Verify that the NestJS AMQP URL uses `localhost:5672` and the correct
RabbitMQ credentials.

</details>

<details>
<summary><strong>RabbitMQ Management UI is unavailable</strong></summary>

Check the RabbitMQ Pod and Service:

```bash
kubectl get pods -n ticketify-dev
kubectl get svc rabbitmq -n ticketify-dev
```

Check whether the tunnel is active:

```bash
systemctl --user status ticketify-rabbitmq-tunnel.service
```

The Management UI should be available at:

`http://localhost:15672`

</details>

<details>
<summary><strong>NestJS cannot connect to Redis</strong></summary>

Check that the Redis Pod is running:

```bash
kubectl get pods -n ticketify-dev
```

Check the Redis Deployment and Service:

```bash
kubectl get deployment redis -n ticketify-dev
kubectl get svc redis -n ticketify-dev
kubectl get endpoints redis -n ticketify-dev
```

Check the tunnel service:

```bash
systemctl --user status ticketify-redis-tunnel.service
```

Verify that local port `6379` is listening:

```bash
ss -lntp | grep 6379
```

Test the local Redis connection:

```bash
redis-cli -h localhost -p 6379 ping
```

A successful connection should return:

```text
PONG
```

Verify that the NestJS Redis configuration uses `localhost` and port
`6379` while the backend is running on the host machine.

</details>

<details>
<summary><strong>NestJS cannot connect to MailDev</strong></summary>

Check that the MailDev Pod is running:

```bash
kubectl get pods -n ticketify-dev
```

Check the MailDev Service and its endpoints:

```bash
kubectl get svc maildev -n ticketify-dev
kubectl get endpoints maildev -n ticketify-dev
```

Check the tunnel service:

```bash
systemctl --user status ticketify-maildev-tunnel.service
```

Verify that the local SMTP and Web UI ports are listening:

```bash
ss -lntp | grep -E '1025|1080'
```

The MailDev Web UI should be available at:

`http://localhost:1080`

For local NestJS development, verify that the SMTP configuration uses
`127.0.0.1` and port `1025`.

If `kubectl port-forward` reports that a local port is already in use,
check whether an old MailDev Docker Compose container or another
port-forward process is still running. Do not run Docker Compose MailDev
and the Kubernetes MailDev tunnel on the same local ports simultaneously.

</details>

## 🧭 Development Roadmap

<details>
<summary>Show development roadmap</summary>

The following items represent potential development directions, not necessarily completed features:

- [ ] Define explicit public interfaces between business modules.
- [ ] Separate domain logic from infrastructure implementations.
- [ ] Explore bounded contexts and service ownership.
- [ ] Develop reliable asynchronous workflows with RabbitMQ.
- [ ] Apply the transactional outbox pattern where appropriate.
- [ ] Improve Kubernetes manifests and service networking.
- [ ] Containerize and deploy the NestJS backend to Kubernetes.
- [ ] Containerize and deploy the React frontend to Kubernetes.
- [ ] Document API contracts and deployment procedures.
- [ ] Expand automated testing and operational observability.

</details>

## 🎯 Learning Objectives

<details>
<summary>Show learning objectives</summary>

Through Ticketify, I am developing practical experience in:

- Full-stack development with React and NestJS.
- REST API integration and centralized client-side data fetching.
- Authentication, authorization, and third-party integrations.
- Relational database modeling and ORM-based persistence.
- Asynchronous messaging and backend integration patterns.
- Modular backend architecture and Domain-Driven Design concepts.
- Docker-based local development environments.
- Kubernetes StatefulSets, Deployments, Services, PVCs, Secrets,
  EndpointSlices, NodePorts, and Gateway API routing.
- Reverse proxy configuration and network troubleshooting.
- Local Kubernetes-to-host networking with `kubectl port-forward`
  and systemd user services for MySQL, RabbitMQ, Redis, and MailDev.

</details>

[GitHub Repository](https://github.com/Maxim-sys19/top-ticketify)
