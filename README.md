# Kubernetes Manifests Portfolio - AI Prompt Engineering

## Overview

This repository demonstrates professional prompt engineering skills for Kubernetes manifest generation and analysis using AI tools. Each prompt is crafted following Google's Prompt Engineering best practices based on the [go-demo-app workshop](https://github.com/den-vasyliev/go-demo-app).

## 📋 Kubernetes Manifests Portfolio

| NAME | PROMPT | DESCRIPTION | EXAMPLE |
|------|--------|-------------|---------|
| **Basic Pod** | `Generate a Kubernetes Pod manifest named 'app' with labels 'app: demo' and 'run: demo'. Use image 'gcr.io/k8s-k3s/demo:v1.0.0' with container name 'app'. Expose port 8000 with name 'http'.` | Creates a basic Pod with demo application from GCR | [app.yaml](yaml/app.yaml) |
| **Liveness Probe** | `Create a Kubernetes Pod named 'app-livenessprob' in namespace 'demo'. Use image 'gcr.io/smartcity-gl/demo:v1.0.1'. Configure HTTP liveness probe on path '/' port 8000: initialDelaySeconds 5, timeout 1, period 10, failureThreshold 3. Expose port 8080.` | Pod with liveness probe for automatic restart | [app-livenessProbe.yaml](yaml/app-livenessProbe.yaml) |
| **Readiness Probe** | `Generate Pod 'app-readinessprob' with image 'gcr.io/smartcity-gl/harmonic:v2.0.2'. Include liveness probe (path '/' port 8000) and readiness probe (path '/ready' port 8000, period 2, initial 0, failure 3, success 1).` | Pod with liveness and readiness probes | [app-readinessProbe.yaml](yaml/app-readinessProbe.yaml) |
| **Volume Mounts** | `Create Pod 'app-volume' with 'gcr.io/kuar-demo/kuard-amd64:1'. Add probes on port 8080. Mount hostPath volume '/var/lib/app' to '/data'.` | Pod with hostPath volume mount | [app-volumeMounts.yaml](yaml/app-volumeMounts.yaml) |
| **CronJob** | `Generate CronJob 'app-cronjob' schedule '*/5 * * * *'. Image 'bash' command '["echo", "Hello world"]'. restartPolicy OnFailure. apiVersion batch/v1beta1.` | CronJob running every 5 minutes | [app-cronjob.yaml](yaml/app-cronjob.yaml) |
| **Job** | `Create Job 'app-job' with gcePersistentDisk volumes. initContainer 'google/cloud-sdk:275.0.0-alpine' syncing GCS. Container 'glowtools/soccer:latest-4e4254a' with lifecycle hooks. restartPolicy Never, backoffLimit 0.` | Job with init containers and GCP disk | [app-job.yaml](yaml/app-job.yaml) |
| **Multi-Container** | `Generate Pod 'app-two-containers' with emptyDir 'html'. Container 1: nginx mount '/usr/share/nginx/html'. Container 2: debian mount '/html' writing timestamp loop.` | Multi-container pod with shared volume | [app-multicontainer.yaml](yaml/app-multicontainer.yaml) |
| **Resources** | `Create Pod 'app-resource' with 'gcr.io/kuar-demo/kuard-amd64:1'. Probes on 8080. Resources: requests cpu 100m memory 128Mi, limits cpu 1000m memory 256Mi.` | Pod with resource requests and limits | [app-resources.yaml](yaml/app-resources.yaml) |
| **Secret Env** | `Generate Pod 'app-secret-env' image 'redis'. Env vars SECRET_USERNAME, SECRET_PASSWORD from secret 'mysecret1' keys 'username', 'password'. restartPolicy Never.` | Pod with secret environment variables | [app-secret-env.yaml](yaml/app-secret-env.yaml) |

## 🚀 Usage

Optimized for [kubectl-ai](https://github.com/GoogleCloudPlatform/kubectl-ai) and AI tools following [Google Prompt Engineering](https://www.kaggle.com/whitepaper-prompt-engineering) principles.

## 👤 Author

**Repository**: https://github.com/yurii-bielodied/k8s-prompts-portfolio
