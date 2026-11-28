# Cloud-Native Movie Recommendation Platform

A cloud-native, microservices-based movie recommendation platform powered by a locally hosted LLM ([Ollama](https://ollama.com/) with `qwen2.5:0.5b`). Users authenticate via Keycloak (OIDC), manage their profiles and watch history, and receive personalized movie recommendations proactively cached in Redis — deployable locally with Docker Compose or on Kubernetes (Kind and GCP) with full OpenTelemetry observability.

> **Demo Video:** [Watch the project walkthrough on YouTube](https://youtu.be/NBkYlZBNThY)

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React, Vite, Nginx |
| **Backend Microservices** | Python, Flask, Gunicorn |
| **LLM Inference** | Ollama (`qwen2.5:0.5b`) |
| **Authentication** | Keycloak (OpenID Connect / PKCE), PostgreSQL |
| **Data & Caching** | PostgreSQL, Redis |
| **Routing & Orchestration** | Kubernetes, KGateway (Gateway API), Helm, Kustomize, Docker Compose |
| **Infrastructure as Code** | Terraform, Ansible, `just` |
| **Observability** | OpenTelemetry Collector, Grafana Mimir, Grafana |

---

## Architecture

![Architecture diagram](static/architecture.drawio.png)

- **API Gateway / Ingress:** KGateway (Kubernetes Gateway API) acts as the single cluster entry point in Kind and GCP deployments; in local Docker Compose, the frontend's Nginx server proxies API routes.
- **Frontend:** React + Vite SPA for authentication, profile management, watch history, and recommendations.
- **Keycloak:** OpenID Connect identity provider backed by PostgreSQL; each microservice independently verifies JWTs using Keycloak's public key.
- **Profiles Service:** Flask REST API + PostgreSQL storing user preferences (favorite genres, actors, movies) and watch history. Triggers asynchronous cache refreshes when profiles change.
- **Movies Service:** Flask REST API + PostgreSQL managing the movie catalog and pre-filtering candidate titles for the LLM.
- **Inference Service:** Flask REST API that combines user profile data and filtered catalog candidates, prompts the local Ollama model (`qwen2.5:0.5b`) to rank recommendations, and exports inference latency metrics.
- **Cache Agent:** Flask REST API + Redis background refresh worker that proactively computes and caches personalized recommendations for fast retrieval on login.

### Observability (Kubernetes)

![Observability stack](static/observability.drawio.png)

In Kubernetes deployments (Kind and GCP), the **OpenTelemetry Collector** scrapes Keycloak metrics and receives LLM inference duration metrics pushed by the Inference Service, writes them to **Mimir**, and visualizes them in **Grafana** dashboards provisioned via Terraform.

---

## Local Setup (Docker Compose)

Local Docker Compose is the quickest way to run the full application.

### Requirements

Install Docker (with the Compose plugin), `just`, Terraform, OpenSSL, `envsubst` (from `gettext`), and `jq`. Docker must be running, and the first startup requires internet access to pull container images and the Ollama model.

### Configure & Start

Review `.env` and `.env.local` for ports and defaults (`qwen2.5:0.5b`). Generated credentials are written to `.env.secrets` (gitignored).

```bash
ENV=local just init
ENV=local just build
ENV=local just local-up
```

- `init` generates local passwords in `.env.secrets` and prepares the Keycloak realm configuration.
- `build` builds the service images and pulls the Ollama image.
- `local-up` configures Keycloak via Terraform and starts all services and databases (first startup takes a few minutes while the model downloads).

Once running:
- **Frontend:** <http://localhost:5173>
- **Keycloak:** <http://localhost:8080> (admin password in `.env.secrets`)

### Cleanup

```bash
ENV=local just local-clean    # Stop containers and remove database volumes
ENV=local just local-destroy  # Also remove generated secrets
```

---

## Kubernetes Setup (Kind & GCP)

Kubernetes deployments additionally require `kubectl`, Helm, and either Kind or a configured GCP project.

### Local Kind Cluster

```bash
ENV=kind just init
ENV=kind just build
ENV=kind just kind-up
```

### Google Cloud Platform (GCP)

1. Provide a GCP service-account key at [`infra/environments/dev/gcp/credentials.json`](infra/environments/dev/gcp/credentials.json).
2. Set `GCP_PROJECT_ID` in [`infra/environments/dev/gcp/terraform.tfvars`](infra/environments/dev/gcp/terraform.tfvars).
3. Initialize, provision, and deploy (note: provisions billable GCP resources):

```bash
ENV=cloud just init
DOCKER_DEFAULT_PLATFORM=linux/amd64 ENV=cloud just build
ENV=cloud just mgmt-up
ENV=cloud just cloud-infra-init
ENV=cloud just cloud-up
```

During deployment, Ansible populates `<MASTER_EXTERNAL_IP>` in `.env.cloud`, and the application becomes available on port `30080` of the control-plane node's external IP. See [`justfile`](justfile) for teardown targets and additional commands.

---

## Evaluation Load Test

[`load_test.py`](load_test.py) simulates concurrent users signing up in Keycloak, authenticating, and requesting recommendations:

```bash
set -a
source .env
source .env.secrets
set +a
python3 load_test.py --clients 1 2 4
```

Requires Python 3.10+ and `requests` (`python3 -m pip install requests`).

---

## Troubleshooting

### Insecure `IP:PORT` Access in Chrome

Browsers block the Web Crypto API (required by Keycloak PKCE) on plain HTTP `IP:PORT` origins. In Chrome:
1. Open `chrome://flags/#unsafely-treat-insecure-origin-as-secure`
2. Enable **Insecure origins treated as secure** and add `http://<MASTER_EXTERNAL_IP>:30080`
3. Relaunch Chrome
