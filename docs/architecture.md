# Axew — Architecture

## 1. Overview

Axew is a local DevOps platform designed to demonstrate infrastructure provisioning, container orchestration, observability, autoscaling, centralized logging, and infrastructure validation.

The environment runs on a local Kubernetes cluster provisioned with Kind. Terraform manages both the cluster infrastructure and the Kubernetes resources deployed inside it.

The application is a lightweight Flask API containerized with Docker and deployed to Kubernetes.

The platform includes:

- Terraform for infrastructure provisioning and resource management.
- Kind for running a local Kubernetes cluster.
- Docker for application containerization.
- Kubernetes for workload orchestration.
- Helm for installing platform components.
- Traefik for HTTP ingress.
- Metrics Server and HPA for resource metrics and autoscaling.
- Prometheus for metrics collection.
- Grafana Alloy for Kubernetes log collection.
- Loki for centralized log storage and querying.
- Grafana for metrics visualization and log exploration.
- GitHub Actions for automated infrastructure validation.

## 2. Architecture Diagram

```mermaid
flowchart TB
    Client["HTTP Client"]

    subgraph Provisioning["Infrastructure Provisioning"]
        TFCluster["Terraform - Cluster Module"]
        TFPlatform["Terraform - Platform Module"]
        Helm["Helm Releases"]
        CI["GitHub Actions - Validation"]

        TFCluster --> TFPlatform
        TFPlatform --> Helm
    end

    subgraph Kind["Kind Kubernetes Cluster"]
        subgraph IngressLayer["Ingress Layer"]
            Traefik["Traefik Controller"]
            IngressResource["Ingress: platform.local"]
            IngressResource -. "Routing configuration" .-> Traefik
        end

        subgraph Application["Namespace: devops-platform"]
            Service["ClusterIP Service"]
            Deployment["Deployment: axew-api"]
            Pod1["API Pod"]
            Pod2["API Pod"]
            Config["ConfigMap"]
            Secret["Kubernetes Secret"]
            HPA["Horizontal Pod Autoscaler"]
            ServiceMonitor["ServiceMonitor"]

            Service --> Pod1
            Service --> Pod2
            Deployment --> Pod1
            Deployment --> Pod2
            Config --> Deployment
            Secret --> Deployment
            HPA --> Deployment
        end

        subgraph Monitoring["Namespace: monitoring"]
            Prometheus["Prometheus"]
            Grafana["Grafana"]
            Dashboards["Dashboard ConfigMaps"]
            Alloy["Grafana Alloy DaemonSet"]
            Loki["Loki"]
            LokiGateway["Loki Gateway"]

            Prometheus --> Grafana
            Dashboards --> Grafana
            Alloy -->|"Pushes logs"| LokiGateway
            LokiGateway --> Loki
            Loki -->|"Log queries"| Grafana
        end

        MetricsServer["Metrics Server"]

        Traefik --> Service

        ServiceMonitor -. "Defines scrape targets" .-> Prometheus

        Prometheus -->|"Scrapes /metrics"| Pod1
        Prometheus -->|"Scrapes /metrics"| Pod2

        Pod1 -. "Container logs" .-> Alloy
        Pod2 -. "Container logs" .-> Alloy

        MetricsServer --> HPA
    end

    Client -->|"HTTP :80"| Traefik
    TFCluster --> Kind
    TFPlatform --> Kind
    CI -. "Validates configuration" .-> TFPlatform
```

## 3. Infrastructure Components

### 3.1 Infrastructure Provisioning

Terraform is divided into two independent modules.

| Module               | Responsibility                                  |
| -------------------- | ----------------------------------------------- |
| `terraform/cluster`  | Creates and manages the Kind cluster.           |
| `terraform/platform` | Manages Kubernetes resources and Helm releases. |

The cluster module provisions:

- One control-plane node.
- Configurable worker nodes.
- Kubernetes node image `kindest/node:v1.34.0`.
- Kubeconfig configuration.

The platform module manages the application, ingress, autoscaling, and monitoring resources.

Terraform state is maintained locally in each module and must not be committed to the repository.

### 3.2 Kubernetes Cluster

The local cluster runs using Kind.

Its topology consists of:

- One control-plane node.
- One worker node by default.

The worker count can be configured through Terraform variables.

The cluster provides the Kubernetes environment used by all application and monitoring workloads.

### 3.3 Ingress Layer

Traefik is installed using Helm.

Its configuration includes:

- A single controller replica.
- Deployment on the control-plane node.
- HTTP exposure through host port 80.
- Kubernetes Ingress provider enabled.
- IngressClass named `traefik`.

The application is exposed through the hostname:

`platform.local`

The Ingress resource forwards HTTP requests to the application's internal Kubernetes Service.

### 3.4 Application Layer

The application is a Flask API running with Gunicorn.

The Docker image uses Python 3.12 slim and runs under an unprivileged user with UID 10001.

The application exposes:

| Endpoint   | Purpose                              |
| ---------- | ------------------------------------ |
| `/`        | Application information and version. |
| `/health`  | Liveness health check.               |
| `/ready`   | Readiness health check.              |
| `/metrics` | Prometheus metrics endpoint.         |

The Kubernetes Deployment includes:

- Two initial replicas.
- CPU and memory requests and limits.
- Liveness and readiness probes.
- ConfigMap and Secret environment variables.
- Non-root execution.
- Read-only root filesystem.
- Dropped Linux capabilities.
- Restricted privilege escalation.

The application is exposed internally through a ClusterIP Service on port 80, forwarding traffic to container port 8080.

### 3.5 Autoscaling

The Horizontal Pod Autoscaler manages the number of application replicas based on CPU utilization.

| Setting                | Value |
| ---------------------- | ----: |
| Minimum replicas       |     2 |
| Maximum replicas       |     5 |
| Target CPU utilization |   70% |

Metrics Server provides resource metrics to Kubernetes.

The HPA uses these metrics to adjust the Deployment replica count.

Terraform ignores changes to the Deployment replica field to avoid conflicting with the HPA's runtime scaling decisions.

### 3.6 Monitoring and Observability

The observability stack is installed using Helm releases managed by Terraform.

It includes Prometheus, Grafana, Grafana Alloy, and Loki.

**Prometheus**

- Collects application and Kubernetes metrics.
- Uses a three-day retention period.
- Uses a 30-second scrape interval.
- Discovers ServiceMonitors across namespaces.

**Grafana**

- Provides dashboards for application and Kubernetes observability.
- Uses ConfigMaps for dashboard provisioning.
- Discovers dashboards through the Grafana sidecar.
- Includes Prometheus and Loki data sources.
- Provides Grafana Explore for querying and inspecting application logs.
- Runs without persistent storage in this laboratory environment.

**Grafana Alloy**

- Runs as a Kubernetes DaemonSet in the `monitoring` namespace.
- Deploys one agent on each cluster node.
- Discovers Kubernetes Pods through the Kubernetes API.
- Collects container log files from `/var/log/pods`.
- Extracts Kubernetes metadata such as namespace, Pod, container, and job labels.
- Processes containerd CRI log entries.
- Forwards collected logs to the Loki Gateway.

The node-local log collection approach allows each Alloy instance to collect logs from Pods running on its own node.

**Loki**

- Provides centralized log storage and querying.
- Runs in monolithic mode with one replica.
- Uses filesystem-based storage backed by a 5 GiB PersistentVolumeClaim.
- Uses a 72-hour log retention period.
- Exposes an internal Gateway Service for log ingestion and queries.

**Metrics Server**

- Provides resource metrics used by the HPA.

Alertmanager is disabled in the current implementation.

### 3.7 Dashboards

Grafana dashboards are maintained as JSON files in:

```text
monitoring/
├── dashboards/
│   ├── axew-api.json
│   ├── kubernetes-hpa.json
│   └── kubernetes-overview.json
└── values.yaml
```

Terraform creates ConfigMaps from these dashboard files.

Grafana's dashboard sidecar detects the ConfigMaps and provisions the dashboards automatically.

### 3.8 Log Collection and Storage

The log collection pipeline uses Alloy and Loki.

Alloy runs on every Kind node and discovers the Pods assigned to its own node.

The agent reads container log files from the node's `/var/log/pods` directory, extracts Kubernetes metadata, and forwards the processed entries to Loki through its Gateway Service.

Loki stores the received log streams and makes them available through its query API.

Grafana connects to Loki through an internal Kubernetes Service URL and provides log exploration through LogQL.

The main labels available for log filtering include:

| Label       | Description                                     |
| ----------- | ----------------------------------------------- |
| `namespace` | Kubernetes namespace.                           |
| `pod`       | Kubernetes Pod name.                            |
| `container` | Container name.                                 |
| `job`       | Namespace and Pod identifier.                   |
| `stream`    | Container log stream, such as stdout or stderr. |

Example LogQL query:

```logql
{namespace="devops-platform"}
```

This query returns log streams from the Axew application namespace.

## 4. Communication Flow

### 4.1 Application Request Flow

1. An HTTP client sends a request to `platform.local`.
2. Traefik receives the request through its HTTP entry point.
3. The Ingress resource routes the request to the `axew-api` Service.
4. The Service forwards traffic to an available application Pod.
5. The Flask API processes the request and returns an HTTP response.

### 4.2 Metrics Collection Flow

1. The application exposes Prometheus metrics through `/metrics`.
2. The ServiceMonitor identifies the application Service.
3. Prometheus discovers the ServiceMonitor and scrapes the application endpoints.
4. Metrics are stored in Prometheus.
5. Grafana queries Prometheus to display dashboards.

### 4.3 Log Collection Flow

1. Application containers write logs to their standard output and standard error streams.
2. Kubernetes exposes the container log files under the node's `/var/log/pods` directory.
3. Alloy discovers Pods running on its local node.
4. Alloy reads and processes the container log entries.
5. Kubernetes metadata is attached to the log streams.
6. Alloy forwards the processed logs to the Loki Gateway.
7. Loki stores the log streams.
8. Grafana queries Loki through its configured data source.
9. Operators use Grafana Explore and LogQL to inspect application logs.

### 4.4 Autoscaling Flow

1. Metrics Server collects resource utilization information.
2. The Kubernetes Metrics API makes resource metrics available.
3. The HPA evaluates the application's CPU utilization.
4. When the configured target is exceeded, the HPA adjusts the Deployment replica count.
5. Kubernetes schedules additional Pods when required.

## 5. Provisioning Workflow

The infrastructure is provisioned in two stages.

```text
Terraform Cluster Module
          |
          v
     Kind Cluster
          |
          v
Terraform Platform Module
          |
          +------> Traefik
          |
          +------> Metrics Server
          |
          +------> Application Resources
          |
          +------> Horizontal Pod Autoscaler
          |
          +------> Prometheus and Grafana
          |
          +------> Loki
          |
          +------> Grafana Alloy
          |
          v
    Operational Platform
```

The separation allows the Kubernetes cluster lifecycle to be managed independently from the workloads and platform components.

## 6. Security Considerations

The application container follows several security practices:

- Runs as a non-root user.
- Uses a read-only root filesystem.
- Drops all Linux capabilities.
- Disables privilege escalation.
- Uses the RuntimeDefault seccomp profile.
- Receives configuration through a ConfigMap and a Kubernetes Secret.

Alloy requires access to Kubernetes metadata and node-local container log files to perform log collection.

The Loki Gateway and application monitoring services are exposed internally through Kubernetes Services.

The Metrics Server currently uses `--kubelet-insecure-tls` to accommodate the local Kind laboratory environment.

This setting disables kubelet serving certificate verification and must not be treated as a production security configuration.

The current environment is intended for development and demonstration purposes, not as a production-ready deployment.

## 7. Known Limitations

- Kind runs locally and is not a production Kubernetes distribution.
- Grafana persistence is disabled.
- Loki runs with a single replica and does not provide high availability.
- Loki uses filesystem-based storage backed by a local-path PersistentVolume.
- Loki retention is limited to 72 hours.
- Prometheus retention is limited to three days.
- Alertmanager is disabled.
- Terraform state is stored locally.
- Metrics Server uses an insecure kubelet TLS configuration for the laboratory environment.
- The platform does not currently include a production-grade secret management solution.
- Log collection depends on node-local container log files being available to Alloy.

## 8. Repository Structure

```text
axew/
├── .github/
│   └── workflows/
│       └── terraform-validation.yml
├── application/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── docs/
├── monitoring/
│   ├── dashboards/
│   └── values.yaml
├── terraform/
│   ├── cluster/
│   └── platform/
├── .gitignore
├── .tflint.hcl
└── README.md
```
