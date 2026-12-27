# Ultimate Microservices — DevSecOps

A polyglot e-commerce microservices application used as a hands-on
DevSecOps practice ground: containerising each service, then layering
CI/CD, image and IaC scanning, Kubernetes deployment and observability
on top of it.

> **Upstream credit:** the service layout follows Google's
> [Online Boutique (`microservices-demo`)](https://github.com/GoogleCloudPlatform/microservices-demo)
> demo application. The application services originate from that project;
> my work in this repository is the DevOps/DevSecOps layer around them,
> not the original service implementations.

## Services

All services live under [`src/`](src/) and communicate over gRPC
(protobuf definitions are vendored per service, e.g. `genproto/` /
`proto/` folders).

| Service | Language | Role |
| --- | --- | --- |
| `frontend` | Go | Web frontend; talks to the backend services over gRPC |
| `productcatalogservice` | Go | Product catalogue (`products.json`) |
| `checkoutservice` | Go | Checkout orchestration |
| `shippingservice` | Go | Shipping quotes and tracking |
| `currencyservice` | Node.js | Currency conversion |
| `paymentservice` | Node.js | Mock payment processing |
| `adservice` | Java (Gradle) | Contextual ads |
| `cartservice` | C# / .NET | Shopping cart (see `src/cartservice/src/`) |
| `emailservice` | Python | Order-confirmation email (mock) |
| `recommendationservice` | Python | Product recommendations |
| `shoppingassistantservice` | Python | Shopping assistant |
| `loadgenerator` | Python (Locust) | Synthetic traffic against the frontend |

Each service has its own `Dockerfile` (the cart service's is at
`src/cartservice/src/Dockerfile`), so images can be built individually:

```bash
docker build -t frontend:local src/frontend
docker build -t cartservice:local src/cartservice/src
```

## Current state

Honest status, so nobody has to guess what is and isn't here yet:

- ✅ Service source for all 12 services, each with a Dockerfile
- ✅ Root `.gitignore` covering build artefacts and local env files
- ❌ No Kubernetes manifests or Helm chart in this repo yet
- ❌ No CI pipeline yet (no build/test/scan workflow)
- ❌ No docker-compose file for running the whole stack locally
- ❌ No LICENSE file yet

## Roadmap

1. `docker-compose.yml` to run the full stack locally with one command.
2. Kubernetes manifests (Deployments, Services, probes, resource
   limits, non-root security contexts) under `k8s/`.
3. CI with per-service image builds plus Trivy image scanning and
   Checkov IaC scanning as merge gates.
4. GitOps delivery (Argo CD) and Prometheus/Grafana observability.
5. Dependabot for base images and language dependencies.

## Notes

- Payment and email services are mocks from the upstream demo — no real
  payments are processed and no real email is sent.
- Never commit real credentials; local secrets belong in a git-ignored
  `.env` file.
