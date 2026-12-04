# Axew — Deployment Guide

## 1. Overview

This guide describes how to provision, deploy, access, validate, and destroy the Axew local DevOps platform.

The deployment is divided into two Terraform stages:

1. Cluster provisioning using Kind.
2. Platform provisioning using Kubernetes and Helm providers.

The application is built locally with Docker and loaded into the Kind cluster.

The platform includes application workloads, ingress, autoscaling, metrics monitoring, and centralized log collection.

## 2. Prerequisites

The following tools must be installed on the host machine:

| Tool               | Purpose                             |
| ------------------ | ----------------------------------- |
| Git                | Repository cloning                  |
| Docker             | Application image building          |
| Kind               | Local Kubernetes cluster management |
| kubectl            | Kubernetes resource management      |
| Terraform >= 1.9.0 | Infrastructure provisioning         |
| curl               | HTTP endpoint testing               |

Docker must be running before building the application image.

## 3. Clone the Repository

Clone the repository and enter the project directory:

```bash
git clone <repository-url>
cd axew
```

## 4. Provision the Kubernetes Cluster

Navigate to the cluster Terraform module:

```bash
cd terraform/cluster
```

Initialize Terraform:

```bash
terraform init
```

Review the execution plan:

```bash
terraform plan
```

Provision the cluster:

```bash
terraform apply
```

Confirm the cluster context:

```bash
kubectl config get-contexts
kubectl config use-context kind-axew
```

Verify the cluster nodes:

```bash
kubectl get nodes
```

The expected topology is:

- One control-plane node.
- One worker node.

The cluster name is `axew`, and the default Kubernetes node image is `kindest/node:v1.34.0`.

Return to the repository root:

```bash
cd ../..
```

## 5. Build the Application Image

Build the Axew API Docker image:

```bash
docker build -t axew-api:1.1 ./application
```

Verify the image:

```bash
docker images axew-api
```

Load the image into the Kind cluster:

```bash
kind load docker-image axew-api:1.1 --name axew
```

Verify that the image is available on the cluster nodes:

```bash
for node in $(kind get nodes --name axew); do
  docker exec "$node" crictl images | grep axew-api
done
```

The image must be available on both nodes before deploying the application.

## 6. Deploy the Platform

Navigate to the platform Terraform module:

```bash
cd terraform/platform
```

Initialize Terraform:

```bash
terraform init
```

The platform module manages:

- Application Namespace and Deployment.
- Kubernetes Service and Ingress.
- ConfigMaps and Secrets.
- Traefik Ingress Controller.
- Metrics Server.
- Horizontal Pod Autoscaler.
- Prometheus and Grafana.
- Loki log aggregation.
- Grafana Alloy log collection.
- ServiceMonitor and dashboard ConfigMaps.

### 6.1 Configure the Demonstration Secret

The platform requires the `demo_secret_value` Terraform variable.

Provide a dummy value through an environment variable:

```bash
export TF_VAR_demo_secret_value="replace-with-a-demo-value"
```

This value is only intended to demonstrate Kubernetes Secret integration.

Do not use production credentials in this laboratory environment.

### 6.2 Review and Apply

Review the Terraform execution plan:

```bash
terraform plan
```

Apply the platform configuration:

```bash
terraform apply
```

After successful provisioning, remove the environment variable:

```bash
unset TF_VAR_demo_secret_value
```

## 7. Validate the Deployment

Confirm the application namespace:

```bash
kubectl get namespace devops-platform
```

Check application Pods:

```bash
kubectl get pods -n devops-platform
```

Check the Deployment:

```bash
kubectl get deployment -n devops-platform
```

Check the Service and Ingress:

```bash
kubectl get svc -n devops-platform
kubectl get ingress -n devops-platform
```

Check the HPA:

```bash
kubectl get hpa -n devops-platform
```

The application should initially run with two available replicas.

## 8. Access the Application

The application is exposed through the Traefik Ingress Controller using the hostname:

`platform.local`

The Traefik Service is a ClusterIP Service. To access it from the host machine, create a temporary port-forward:

```bash
kubectl port-forward -n traefik svc/traefik 8080:80
```

Keep this terminal running.

In another terminal, test the application:

```bash
curl -H "Host: platform.local" http://127.0.0.1:8080/
```

Test the health endpoint:

```bash
curl -i -H "Host: platform.local" http://127.0.0.1:8080/health
```

Test the readiness endpoint:

```bash
curl -i -H "Host: platform.local" http://127.0.0.1:8080/ready
```

The health and readiness endpoints should return HTTP 200 when the application is functioning correctly.

## 9. Access Grafana

Grafana is exposed internally through a ClusterIP Service.

Create a port-forward:

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
```

Open the following address in a browser:

`http://localhost:3000`

The default username is:

`admin`

Retrieve the configured password from the Kubernetes Secret:

```bash
kubectl get secret -n monitoring kube-prometheus-stack-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d

echo
```

The following dashboards should be available:

- Axew API.
- Kubernetes HPA.
- Kubernetes Overview.

Dashboard definitions are maintained as JSON files under `monitoring/dashboards/` and provisioned through Terraform-managed ConfigMaps.

### 9.1 Verify Grafana Data Sources

Grafana is configured with Prometheus and Loki data sources.

To verify the configured data sources through the Grafana API, run:

```bash
curl -s -u admin \
  http://127.0.0.1:3000/api/datasources \
  | jq '.[] | {name, type, url, isDefault}'
```

The expected data sources include:

- Prometheus (`prometheus`).
- Loki (`loki`).

Prometheus is the default data source.

To verify Loki connectivity, retrieve its UID:

```bash
LOKI_UID=$(curl -s -u admin \
  http://127.0.0.1:3000/api/datasources \
  | jq -r '.[] | select(.name == "Loki") | .uid')
```

Run the health check:

```bash
curl -s -u admin \
  -X POST \
  "http://127.0.0.1:3000/api/datasources/uid/${LOKI_UID}/health" \
  | jq
```

A successful connection returns:

```json
{
  "message": "Data source successfully connected.",
  "status": "OK"
}
```

### 9.2 Explore Application Logs

Grafana Explore provides an interface for querying logs stored in Loki.

1. Open Grafana.
2. Navigate to **Explore**.
3. Select the **Loki** data source.
4. Switch to Code mode.
5. Enter the following LogQL query:

```logql
{namespace="devops-platform"}
```

6. Select a suitable time range, such as **Last 1 hour**.
7. Click **Run query**.

The query returns log streams from the Axew application namespace.

To filter logs by container:

```logql
{namespace="devops-platform", container="axew-api"}
```

To filter log entries containing HTTP 200 responses:

```logql
{namespace="devops-platform"} |= "status=200"
```

The available log labels include:

- `namespace`
- `pod`
- `container`
- `job`
- `stream`

## 10. Access Prometheus

Create a port-forward:

```bash
kubectl port-forward -n monitoring \
  svc/kube-prometheus-stack-prometheus 9090:9090
```

Open:

`http://localhost:9090`

Useful PromQL queries include:

```promql
up{namespace="devops-platform"}
```

```promql
sum(rate(http_requests_total[5m]))
```

```promql
container_memory_working_set_bytes{
  namespace="devops-platform",
  container="axew-api"
} / 1024 / 1024
```

## 11. Validate the Logging Stack

The logging stack consists of Loki and Grafana Alloy.

All components are deployed in the `monitoring` namespace.

### 11.1 Check Monitoring Components

List the monitoring Pods:

```bash
kubectl get pods -n monitoring
```

Check the Alloy DaemonSet:

```bash
kubectl get daemonset alloy -n monitoring
```

The desired, current, and ready Pod counts should match the number of Kubernetes nodes.

Check the Loki StatefulSet:

```bash
kubectl get statefulset loki -n monitoring
```

The expected configuration is one Loki replica.

### 11.2 Check Loki Storage

Inspect the PersistentVolumeClaim:

```bash
kubectl get pvc -n monitoring
```

The Loki storage claim should be in the `Bound` state.

The current laboratory configuration uses a 5 GiB PersistentVolumeClaim backed by the local-path storage provisioner.

### 11.3 Verify Alloy Log Collection

Inspect Alloy logs:

```bash
kubectl logs -n monitoring \
  daemonset/alloy \
  -c alloy --tail=100
```

Check whether Alloy Pods are running on the cluster nodes:

```bash
kubectl get pods -n monitoring \
  -l app.kubernetes.io/name=alloy -o wide
```

Alloy should run as a DaemonSet, with one agent on each node.

### 11.4 Verify Log Ingestion Through Loki

If Loki is accessible through a local port-forward, query its HTTP API.

Create the port-forward:

```bash
kubectl port-forward -n monitoring svc/loki 3101:3100
```

Keep this terminal running.

In another terminal, query recent application logs:

```bash
START=$(date -u -d '1 hour ago' +%s)000000000
END=$(date -u +%s)000000000

curl -G -s 'http://127.0.0.1:3101/loki/api/v1/query_range' \
  --data-urlencode 'query={namespace="devops-platform"}' \
  --data-urlencode "start=${START}" \
  --data-urlencode "end=${END}" \
  --data-urlencode 'limit=20' \
  --data-urlencode 'direction=backward' \
  | jq
```

A successful response should include:

- `"status": "success"`.
- `"resultType": "streams"`.
- Log streams containing the `devops-platform` namespace.
- Kubernetes labels such as Pod and container names.

This verifies the log ingestion path from Alloy to Loki.

## 12. Destroy the Environment

The infrastructure must be destroyed in reverse provisioning order.

### 12.1 Destroy the Platform

Navigate to the platform module:

```bash
cd terraform/platform
```

Run:

```bash
export TF_VAR_demo_secret_value="replace-with-a-demo-value"
terraform destroy
unset TF_VAR_demo_secret_value
cd ../..
```

Confirm the destruction when prompted.

### 12.2 Destroy the Cluster

Navigate to the cluster module:

```bash
cd terraform/cluster
```

Run:

```bash
terraform destroy
```

Confirm the destruction when prompted.

Verify that the Axew cluster no longer exists:

```bash
kind get clusters
```

Only the cluster managed by this Terraform module should be destroyed.

**Do not use `kind delete clusters --all`**, because it can remove unrelated Kind clusters.

## 13. Important Considerations

- Terraform state is stored locally in each module.
- Terraform state files must not be committed to Git.
- Kubernetes Secrets may be stored in Terraform state. Protect local state files accordingly.
- The application image must be loaded into Kind before deploying the application.
- Grafana persistence is disabled, so dashboard data and other runtime changes are not retained after recreation.
- Loki uses a single replica with filesystem-based storage and a 72-hour retention period.
- Loki storage uses a local-path PersistentVolume and does not provide high availability.
- Prometheus retention is limited to three days.
- Metrics Server uses `--kubelet-insecure-tls` as a laboratory-specific workaround.
- The environment is intended for development, testing, and technical demonstration purposes.
