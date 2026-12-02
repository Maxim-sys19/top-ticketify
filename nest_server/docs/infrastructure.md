# Ticketify — Infrastructure Reference

> This document describes the current local learning infrastructure for Ticketify running on Minikube.
>
> Pod IPs, ClusterIPs, and NodePorts may change when resources or the cluster are recreated. Before troubleshooting, verify the current values using the commands in the **Verifying the Current State** section.

## 1. Overall Architecture

```text
Local Machine (Linux)
│
├── React frontend: http://localhost:3000
│
├── NestJS backend: port 8000
│   └── Accessible from the Minikube network via 192.168.49.1:8000
│
└── HTTP request to the Gateway:
    http://192.168.49.2:32713/api/
          │
          ▼
    Minikube node: 192.168.49.2
          │
          ▼
    NodePort Service: ticketify-gateway-nginx :32713
          │
          ▼
    NGINX Gateway Fabric data plane
          │
          ▼
    Gateway API: ticketify-gateway
          │
          ▼
    HTTPRoute: ticketify-route
    Host: ticketify.local
          │
          ▼
    Service: nginx :80
          │
          ▼
    NGINX Pod
      ├── /      → NGINX static files (welcome page)
      └── /api/  → proxy_pass http://nest-backend:8000
                         │
                         ▼
                  Service: nest-backend :8000
                         │
                         ▼
                  EndpointSlice: nest-backend-1
                         │
                         ▼
                  Host Linux: 192.168.49.1:8000
                         │
                         ▼
                  NestJS backend
```

In this learning environment, NestJS runs directly on the Linux host rather than inside Kubernetes. Therefore, a request originating from the host travels through Minikube and NGINX, after which NGINX establishes a separate connection to the NestJS process running on the same physical machine.

## 2. Nodes and Network Addresses

| Component / Node                        | Address or Port         | Purpose                                                                                                        |
| --------------------------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| Linux host, virtual bridge              | `192.168.49.1`          | Host address accessible from the Minikube network; the NestJS EndpointSlice points to this address             |
| Minikube node                           | `192.168.49.2`          | Minikube node IP used to access NodePort services                                                              |
| NestJS on the host                      | `192.168.49.1:8000`     | HTTP port for the backend, accessible from Pods after firewall configuration                                   |
| React frontend on the host              | `http://localhost:3000` | Local frontend                                                                                                 |
| Gateway NodePort                        | `192.168.49.2:32713`    | Entry point for HTTP requests to the Gateway from the local machine                                            |
| NGINX Service NodePort                  | `192.168.49.2:32204`    | Separate NodePort for the `nginx` Service, used to test NGINX directly while bypassing the Gateway             |
| NGINX Pod (previously observed)         | `10.244.0.3:80`         | Internal Pod address observed during an earlier check; temporary, not fixed                                    |
| Gateway data-plane Service ClusterIP    | `10.107.101.53`         | ClusterIP of the `ticketify-gateway-nginx` Service; this address was also displayed as the Gateway's `ADDRESS` |
| NGINX Gateway Fabric controller Service | `10.103.25.76`          | ClusterIP of the controller Service in the `nginx-gateway` namespace; ports `443` and `9113`                   |
| NestJS Service ClusterIP                | `10.108.153.133:8000`   | Internal Kubernetes Service used to access the backend                                                         |
| NGINX Service ClusterIP                 | `10.110.89.27:80`       | Internal Kubernetes Service for NGINX                                                                          |

### Important Distinctions

- `192.168.49.1` is the host IP address on the virtual Minikube bridge.
- `192.168.49.2` is the Minikube node IP address.
- `32713` is the NodePort of the Gateway entry-point Service, not the port inside the NGINX container.
- `80` is the NGINX Service/container port to which the HTTPRoute forwards HTTP traffic.
- `8000` is the port used by the NestJS backend on the host and by the `nest-backend-ticketify` Service.
- `10.x.x.x` and `10.244.x.x` are internal Kubernetes addresses. Do not use Pod IPs as permanent addresses because Pods may be recreated.

## 3. Kubernetes Resources

### Namespaces

| Namespace       | Resources                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------- |
| `ticketify-dev` | Gateway, HTTPRoute, NGINX Deployment and Service, and the Service and EndpointSlice for NestJS |
| `nginx-gateway` | NGINX Gateway Fabric controller and its Service                                                |

### Gateway and Routing

| Resource                   | Name                       | Purpose                                                                                                          |
| -------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| GatewayClass               | `nginx`                    | Associates Gateway resources with the `gateway.nginx.org/nginx-gateway-controller` controller                    |
| Gateway                    | `ticketify-gateway`        | Defines an HTTP listener on port `80`                                                                            |
| HTTPRoute                  | `ticketify-route`          | Matches the `ticketify.local` Host and directs requests to the `nginx` Service on port `80`                      |
| Gateway data-plane Service | `ticketify-gateway-nginx`  | Type `NodePort`; NodePort `32713`, with a previously observed ClusterIP of `10.107.101.53`                       |
| Controller Service         | `ngf-nginx-gateway-fabric` | Controller Service in `nginx-gateway`; previously observed ClusterIP `10.103.25.76`, with ports `443` and `9113` |

Gateway API uses declarative Kubernetes resources. HTTP traffic is actually processed by the data plane created by NGINX Gateway Fabric. The Gateway resource itself is not a separate server process.

### NGINX

| Resource   | Name           | Purpose                                                                                                                    |
| ---------- | -------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Deployment | `nginx`        | Runs the NGINX Pod in `ticketify-dev`                                                                                      |
| Service    | `nginx`        | Internal port `80`; previously observed ClusterIP `10.110.89.27` and NodePort `32204`                                      |
| ConfigMap  | `nginx-config` | Stores `default.conf` with reverse-proxy rules, provided that the ConfigMap has been applied and mounted in the Deployment |

Expected NGINX behavior:

- `location /api/` proxies requests to `http://nest-backend:8000`.
- `location /` serves static files from `/usr/share/nginx/html`, including the default welcome page.

With the current `proxy_pass http://nest-backend:8000;` directive, which has no trailing slash, the original URI is preserved. For example, `/api/auth` is forwarded to the backend as `/api/auth`. This is consistent with the NestJS global prefix configured through `app.setGlobalPrefix('api')`.

If the ConfigMap is mounted using `subPath`, updating the ConfigMap alone will not update the file mounted inside an already running Pod. After changing the configuration, restart the Deployment or perform a rollout, then validate the configuration using `nginx -t`.

### NestJS Backend

| Resource      | Name                     | Purpose                                                                             |
| ------------- | ------------------------ | ----------------------------------------------------------------------------------- |
| Service       | `nest-backend-ticketify` | Service without a selector, using port `8000` and `targetPort: 8000`                |
| EndpointSlice | `nest-backend-1`         | Manually managed EndpointSlice with the host address `192.168.49.1` and port `8000` |
| Application   | NestJS on the host       | Runs outside Kubernetes; the global HTTP prefix is configured as `/api`             |

The `nest-backend-ticketify` Service does not select Pods through labels because the backend is not running in a Pod. Instead, a manually managed EndpointSlice points to the host IP. This is a learning-oriented approach for integrating Kubernetes with a service running outside the cluster.

Connectivity to `192.168.49.1:8000` from Minikube was verified after adding a restricted UFW rule for the `br-eb920bfba58e` interface. Do not replace this rule with a broad inbound access rule.

## 4. How to Test the Route

### Test Access Through the Gateway

Run the following command on the local machine:

```bash
curl -i \
  -H "Host: ticketify.local" \
  http://192.168.49.2:32713/api/
```

- `192.168.49.2:32713` is the Minikube node IP and the Gateway NodePort.
- `Host: ticketify.local` is the header used by the HTTPRoute to select the route.
- `/api/` is the path that NGINX should forward to NestJS.

If NestJS does not have a handler for `GET /api/`, a `404` response is expected. A JSON response from NestJS instead of the default NGINX HTML welcome page indicates that the request reached the backend. For a complete verification, however, use an existing application endpoint.

### Verify the NGINX Configuration

```bash
kubectl exec -n ticketify-dev deploy/nginx -- nginx -t
kubectl exec -n ticketify-dev deploy/nginx -- nginx -T
kubectl rollout status deployment/nginx -n ticketify-dev
```

`nginx -t` validates the configuration syntax. `nginx -T` prints the configuration that NGINX can read inside the container.

### Verify Kubernetes Resources

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -n ticketify-dev -o wide
kubectl get svc -n ticketify-dev
kubectl get endpointslices -n ticketify-dev
kubectl get gateway,httproute -n ticketify-dev
kubectl get svc -n nginx-gateway
```

To test connectivity to the backend through the Service from a Pod, you can start a temporary curl container:

```bash
kubectl run nest-service-test \
  --image=curlimages/curl \
  --restart=Never \
  -n ticketify-dev \
  --rm -i \
  -- curl -i --connect-timeout 5 http://nest-backend:8000/
```

A `404 Cannot GET /` response does not necessarily indicate a networking problem. The application may simply have no handler for `/`. The response still helps verify that the HTTP connection reached NestJS.

## 5. Stable vs. Temporary Values

**Prefer the following names for communication between Kubernetes Services:**

- `nginx:80`
- `nest-backend:8000`

These names use Kubernetes DNS and do not require hardcoding Pod IPs or ClusterIPs in the application.

**Treat the following values as potentially changeable:**

- Pod IPs, such as `10.244.0.3`;
- Service ClusterIPs, such as `10.108.153.133`;
- assigned NodePorts, unless explicitly fixed in the manifests;
- the Minikube IP and cluster state after the cluster is recreated.

The IP addresses listed above are values observed during configuration. Always verify them against the current output of the relevant `kubectl get ...` commands when troubleshooting.

## 6. Security Rule for Secrets

This document is intended for network addresses, ports, and architecture. Do not add passwords, private keys, tokens, `.env` values, or other secrets to it.

Use a secure password manager or Secret Manager for such information. Kubernetes Secrets require additional security configuration and should not automatically be considered an encrypted storage system.
