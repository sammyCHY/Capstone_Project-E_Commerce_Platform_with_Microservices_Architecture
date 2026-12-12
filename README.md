# E-commerce Microservices: Containers, Kubernetes, and GitOps

A DevOps capstone that organizes a sample e-commerce application into product, cart, and order services. The repository includes Dockerfiles, Kubernetes manifests, Argo CD application definitions, workflow configuration, and monitoring-related materials.

## Architecture scope

- Three Node.js services: product, cart, and order.
- Docker packaging for each service.
- Kubernetes and Argo CD configuration.
- Monitoring examples using Prometheus and Grafana.
- API gateway material and CI workflow files.

Consult the manifests and workflow files for the exact image names, ports, and automation steps. The README documents a learning exercise; components may require environment-specific configuration before they run together.

## Local review

Inspect each service's `package.json` and Dockerfile before building. Use a local Kubernetes cluster for deployment practice and render/review manifests before applying them. The screenshots are supporting evidence, not proof of production operation.

## Security

Replace sample secrets and image references with safe local values. Do not commit credentials, kubeconfig files, or live registry tokens. Use least-privilege Kubernetes access.

## Project context

A training capstone demonstrating container and deployment concepts. No commercial or production achievement is claimed.
