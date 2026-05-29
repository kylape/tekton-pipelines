# Tekton Pipelines

Collection of Tekton pipelines for building container images in a KinD cluster.

## Structure

```
.
├── infra/              # Shared infrastructure (registry, etc.)
├── common/tasks/       # Reusable Tekton tasks
└── <project>/          # Project-specific pipelines
    ├── pipelines/
    └── pipelineruns/
```

## Setup

Deploy the shared infrastructure and tasks:

```bash
kubectl apply -f infra/
kubectl wait deploy -n tekton-registry registry --for=condition=Available --timeout=60s
kubectl apply -f common/tasks/
```

## Projects

### llm-d-router

EPP (Endpoint Picker) and Sidecar images:

```bash
kubectl apply -f llm-d-router/pipelines/
kubectl create -f llm-d-router/pipelineruns/build-epp-run.yaml
kubectl create -f llm-d-router/pipelineruns/build-sidecar-run.yaml
```

### llm-d-kv-cache

KV Cache Manager and UDS Tokenizer images:

```bash
kubectl apply -f llm-d-kv-cache/pipelines/
kubectl create -f llm-d-kv-cache/pipelineruns/build-all-run.yaml
```

### batch-gateway

API Server, Processor, and Garbage Collector images:

```bash
kubectl apply -f batch-gateway/pipelines/
kubectl create -f batch-gateway/pipelineruns/build-all-run.yaml
```

### llm-d-workload-variant-autoscaler

Workload Variant Autoscaler image:

```bash
kubectl apply -f llm-d-workload-variant-autoscaler/pipelines/
kubectl create -f llm-d-workload-variant-autoscaler/pipelineruns/build-run.yaml
```

### Watch logs

```bash
tkn pipelinerun logs -f
```

## Registry

Images are pushed to the in-cluster registry at:

```
registry.tekton-registry.svc.cluster.local:5000
```

List images:

```bash
kubectl run curl --rm -it --image=curlimages/curl --restart=Never -- \
  curl -s http://registry.tekton-registry.svc.cluster.local:5000/v2/_catalog
```
