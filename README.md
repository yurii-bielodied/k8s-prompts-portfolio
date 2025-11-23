# Kubernetes Manifests Portfolio - AI Prompt Engineering

## Overview

This repository demonstrates professional prompt engineering skills for Kubernetes manifest generation and analysis using AI tools. Each prompt is crafted following Google's Prompt Engineering best practices to generate production-ready Kubernetes configurations.

**Context**: This portfolio is designed for the [go-demo-app](https://github.com/den-vasyliev/go-demo-app) workshop project, showcasing various deployment patterns and operational scenarios for a Go-based demonstration application.

## 🎯 Prompt Engineering Approach

All prompts follow these principles:
- **Clear and Specific**: Explicit instructions with technical context
- **Role-Based**: AI assumes DevOps/SRE engineer perspective
- **Structured Output**: Requests follow Kubernetes API specifications
- **Best Practices**: Incorporates security, reliability, and scalability patterns

## 📋 Kubernetes Manifests Portfolio

| NAME | PROMPT | DESCRIPTION | EXAMPLE |
|------|--------|-------------|---------|
| **Basic Deployment** | `Generate a Kubernetes Deployment manifest for a Go web application named 'go-demo-app' running on port 8080. Use image 'den-vasyliev/go-demo-app:latest' with 2 replicas. Include proper labels (app: go-demo-app, version: v1.0.0) and selectors. Add container port configuration and ensure best practices for metadata naming.` | Creates a standard deployment with replica management and basic pod template configuration | [app.yaml](yaml/app.yaml) |
| **Liveness Probe** | `Create a Kubernetes Deployment manifest for 'go-demo-app' with liveness probe configuration. The application exposes a health check endpoint at '/healthz' on port 8080. Configure HTTP GET liveness probe with: initial delay of 15 seconds, period of 10 seconds, timeout of 5 seconds, failure threshold of 3. Use image 'den-vasyliev/go-demo-app:latest' with 2 replicas. Include all standard deployment metadata and labels.` | Deployment with liveness probe to automatically restart unhealthy containers | [app-livenessProbe.yaml](yaml/app-livenessProbe.yaml) |
| **Readiness Probe** | `Generate a Kubernetes Deployment for 'go-demo-app' including both liveness and readiness probes. Readiness probe should check '/ready' endpoint on port 8080 with: initial delay of 10 seconds, period of 5 seconds, timeout of 3 seconds, success threshold of 1, failure threshold of 3. Liveness probe on '/healthz' with initial delay of 15 seconds. Use 2 replicas and image 'den-vasyliev/go-demo-app:latest'. This ensures pods only receive traffic when fully ready.` | Deployment with readiness probe to control traffic routing to healthy pods | [app-readinessProbe.yaml](yaml/app-readinessProbe.yaml) |
| **Volume Mounts** | `Create a Kubernetes Deployment for 'go-demo-app' with persistent volume configuration. Mount an emptyDir volume at '/data' for temporary storage and a configMap volume named 'app-config' at '/config'. Include volume definitions in spec and volumeMounts in container spec. Add liveness probe on '/healthz'. Use image 'den-vasyliev/go-demo-app:latest' with 2 replicas. Ensure proper indentation and YAML structure.` | Deployment demonstrating volume mounts for data persistence and configuration injection | [app-volumeMounts.yaml](yaml/app-volumeMounts.yaml) |
| **CronJob** | `Generate a Kubernetes CronJob manifest named 'go-demo-cronjob' that runs every day at 2 AM (schedule: '0 2 * * *'). The job should execute a batch processing task using image 'den-vasyliev/go-demo-app:latest' with command ['./app', '--batch-process']. Configure: successfulJobsHistoryLimit: 3, failedJobsHistoryLimit: 1, concurrencyPolicy: Forbid, restartPolicy: OnFailure. Include proper labels and annotations.` | CronJob for scheduled batch processing with job history management | [app-cronjob.yaml](yaml/app-cronjob.yaml) |
| **Job** | `Create a Kubernetes Job manifest named 'go-demo-job' for one-time data migration task. Use image 'den-vasyliev/go-demo-app:latest' with command ['./app', '--migrate-db']. Configure: completions: 1, parallelism: 1, backoffLimit: 3, ttlSecondsAfterFinished: 100, restartPolicy: Never. Add appropriate labels (app: go-demo-app, job-type: migration) and ensure the job will be cleaned up after completion.` | One-time job execution with automatic cleanup and retry logic | [app-job.yaml](yaml/app-job.yaml) |
| **Multi-Container Pod** | `Generate a Kubernetes Deployment for 'go-demo-app' with multi-container pod pattern. Main container: 'go-demo-app' with image 'den-vasyliev/go-demo-app:latest' on port 8080. Sidecar container: 'log-aggregator' using 'fluent/fluent-bit:latest' to collect logs. Configure shared emptyDir volume at '/var/log/app' mounted in both containers. Main container writes logs, sidecar reads them. Include resource limits and proper container lifecycle.` | Multi-container deployment showcasing sidecar pattern for log aggregation | [app-multicontainer.yaml](yaml/app-multicontainer.yaml) |
| **Resource Management** | `Create a Kubernetes Deployment for 'go-demo-app' with comprehensive resource management. Configure resource requests: CPU 100m, memory 128Mi. Resource limits: CPU 500m, memory 512Mi. Add horizontal pod autoscaler annotations. Include liveness and readiness probes. Use image 'den-vasyliev/go-demo-app:latest' with 2 replicas. Add quality-of-service (QoS) class through proper resource configuration.` | Deployment with resource requests/limits for optimal cluster resource allocation | [app-resources.yaml](yaml/app-resources.yaml) |
| **Secret Environment** | `Generate a Kubernetes Deployment for 'go-demo-app' that consumes secrets as environment variables. Create a Secret named 'app-secret' with keys: DATABASE_URL, API_KEY, JWT_SECRET (use base64 encoded placeholder values). In the Deployment, inject these secrets as environment variables using secretKeyRef. Include security context with runAsNonRoot: true, readOnlyRootFilesystem: true. Use image 'den-vasyliev/go-demo-app:latest' with 2 replicas.` | Deployment demonstrating secure secrets management and injection pattern | [app-secret-env.yaml](yaml/app-secret-env.yaml) |

## 🚀 Usage with kubectl-ai

These prompts are optimized for use with [kubectl-ai](https://github.com/GoogleCloudPlatform/kubectl-ai):

```bash
# Example usage
kubectl-ai "Generate a Kubernetes Deployment manifest for a Go web application..."
```

## 🎨 Advanced Use Cases

### Workshop Context

This portfolio is aligned with the [go-demo-app](https://github.com/den-vasyliev/go-demo-app) workshop, which demonstrates:

- **Container Orchestration**: From basic containers to complex deployments
- **Service Mesh Integration**: Istio patterns and configurations
- **Canary Deployments**: Progressive rollout strategies
- **Observability**: Logging, monitoring, and tracing
- **GitOps Workflows**: Infrastructure as Code practices

### Real-World Scenarios Covered

1. **Rolling Updates**: Zero-downtime deployments with proper health checks
2. **Resource Optimization**: CPU/memory management for cost efficiency
3. **Security Hardening**: Non-root users, read-only filesystems, secrets management
4. **Stateful Workloads**: Volume persistence and configuration injection
5. **Batch Processing**: Scheduled jobs and one-time migrations
6. **Sidecar Patterns**: Log aggregation, service mesh, monitoring agents

## 📚 Prompt Engineering Principles Applied

1. **Specificity**: Each prompt includes exact technical requirements (ports, paths, timings)
2. **Context Setting**: Prompts establish the application context (Go web app, health endpoints)
3. **Best Practices**: Incorporate Kubernetes patterns (probes, resource limits, security contexts)
4. **Structured Requests**: Clear hierarchical structure matching Kubernetes API objects
5. **Completeness**: All necessary fields specified to generate production-ready manifests

## 🔧 Technical Considerations

- All manifests follow Kubernetes API version `apps/v1`
- Image references use specific tags (avoid `latest` in production)
- Resource limits prevent resource exhaustion
- Health checks ensure high availability
- Security contexts follow principle of least privilege
- Labels and selectors enable proper service discovery

## 📖 References

- [Google Prompt Engineering Whitepaper](https://www.kaggle.com/whitepaper-prompt-engineering)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- [kubectl-ai GitHub Repository](https://github.com/GoogleCloudPlatform/kubectl-ai)
- [go-demo-app Workshop](https://github.com/den-vasyliev/go-demo-app)

## 🔗 Integration with go-demo-app Workshop

This portfolio complements the go-demo-app workshop by providing:

1. **AI-Generated Manifests**: Each YAML file can be generated using AI tools with the provided prompts
2. **Best Practices**: Incorporates learnings from production Kubernetes deployments
3. **Progressive Learning**: Start with basic deployments, advance to complex patterns
4. **Reproducibility**: Prompts ensure consistent manifest generation across environments

### Quick Start with Workshop

```bash
# Clone the workshop repository
git clone https://github.com/den-vasyliev/go-demo-app.git

# Use manifests from this portfolio
kubectl apply -f yaml/app.yaml
kubectl apply -f yaml/app-livenessProbe.yaml
kubectl apply -f yaml/app-resources.yaml

# Monitor deployment
kubectl get pods -w
kubectl describe deployment go-demo-app
```

### Deployment Progression

**Level 1 - Basic**: app.yaml  
**Level 2 - Reliability**: app-livenessProbe.yaml, app-readinessProbe.yaml  
**Level 3 - Production**: app-resources.yaml, app-secret-env.yaml  
**Level 4 - Advanced**: app-multicontainer.yaml, app-volumeMounts.yaml  
**Level 5 - Operations**: app-job.yaml, app-cronjob.yaml

## 👤 Author

**GitHub Repository**: https://github.com/yurii-bielodied/k8s-prompts-portfolio

DevOps Engineer Portfolio - Marketing Automation Project Candidate

---

*This portfolio demonstrates advanced prompt engineering skills for infrastructure automation and Kubernetes manifest generation using AI-assisted tools.*
