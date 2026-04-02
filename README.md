# Helm Templates

Reusable Helm chart templates and starter packs.

## Structure

- `charts/base-service` – minimal chart with Deployment + Service + HPA support
- `charts/microservice` – opinionated chart for REST/gRPC services (ingress + service monitors)
- `values-examples/` – sample values files for dev/stage/prod
- `docs/` – usage docs

## Usage

```
helm repo add internal-templates https://example.com/charts
helm install my-app charts/microservice -f values-examples/prod.yaml
```

Customize the chart or copy pieces into your own repo.
