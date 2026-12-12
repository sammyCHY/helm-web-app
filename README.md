# Web Application Helm Chart

A Helm chart project for packaging Kubernetes application resources and practising repeatable releases.

## Chart location

The chart is in `webapp/`, with chart metadata in `Chart.yaml`, default settings in `values.yaml`, and Kubernetes templates under `templates/`.

## Prerequisites

- Helm 3.
- A local or cloud Kubernetes cluster with `kubectl` configured.

## Inspect the chart

Render the templates locally before installing:

```bash
helm lint ./webapp
helm template webapp ./webapp
```

Review the image, service, and resource values in the chart before deploying. Install only into a disposable development namespace:

```bash
helm upgrade --install webapp ./webapp --namespace dev --create-namespace
```

Remove the release when finished:

```bash
helm uninstall webapp --namespace dev
```

## Project context

A Kubernetes and Helm learning project. It is not presented as a production service.
