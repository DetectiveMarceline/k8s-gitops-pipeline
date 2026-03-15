# Kubernetes GitOps Pipeline

Reference architecture for a complete CI/CD pipeline using **GitLab**, **Jenkins**, **Harbor**, **Kubernetes**, and **ArgoCD** with GitOps principles.

## Architecture

```
┌──────────┐    webhook    ┌──────────┐    push     ┌──────────┐
│  GitLab  │──────────────▶│ Jenkins  │────────────▶│  Harbor  │
│  (SCM)   │               │  (CI)    │             │(Registry)│
└──────────┘               └──────────┘             └────┬─────┘
                                │                        │
                           commit to                image pull
                           config repo                   │
                                │                        │
                           ┌────▼─────┐             ┌────▼─────┐
                           │  ArgoCD  │────sync────▶│  K8s     │
                           │ (GitOps) │             │ Cluster  │
                           └──────────┘             └──────────┘
```

## Pipeline Flow

1. **Developer pushes code** to GitLab repository
2. **GitLab webhook** triggers Jenkins build
3. **Jenkins pipeline** runs:
   - Checkout source code
   - Run unit tests
   - Build Docker image
   - Push image to Harbor registry
   - Update Kubernetes manifests in the GitOps config repo (image tag)
4. **ArgoCD detects** the manifest change in the config repo
5. **ArgoCD syncs** the new manifests to the Kubernetes cluster
6. **Application is deployed** with the new version

## Repository Structure

```
.
├── jenkins/
│   └── Jenkinsfile              # CI pipeline definition
├── docker/
│   └── Dockerfile               # Sample multi-stage build
├── argocd/
│   ├── application.yaml         # ArgoCD Application resource
│   └── project.yaml             # ArgoCD AppProject
├── helm/
│   ├── Chart.yaml               # Helm chart metadata
│   ├── values.yaml              # Default values
│   └── templates/
│       ├── deployment.yaml      # K8s Deployment
│       ├── service.yaml         # K8s Service
│       ├── ingress.yaml         # K8s Ingress
│       └── hpa.yaml             # Horizontal Pod Autoscaler
└── README.md
```

## Components

| Component   | Role                    | Details                              |
|-------------|-------------------------|--------------------------------------|
| GitLab      | Source Control           | Application code + GitOps config repo |
| Jenkins     | Continuous Integration   | Build, test, push images             |
| Harbor      | Container Registry       | Image storage with vulnerability scanning |
| ArgoCD      | Continuous Deployment    | GitOps-based sync to Kubernetes      |
| Kubernetes  | Runtime Platform         | Application hosting                  |

## Setup

### Prerequisites
- Kubernetes cluster (tested on RKE2)
- Jenkins with Docker and kubectl access
- Harbor registry with robot account for CI
- ArgoCD installed on the cluster
- GitLab with webhook support

### 1. Configure Jenkins Credentials

Add the following credentials in Jenkins:
- `harbor-credentials` — Harbor robot account (username/password)
- `gitlab-token` — GitLab API token for config repo updates
- `kubeconfig` — Kubernetes cluster config (if not running in-cluster)

### 2. Create the GitLab Webhook

In your GitLab project → Settings → Webhooks:
- URL: `https://jenkins.example.com/project/my-app`
- Trigger: Push events
- Branch filter: `main`

### 3. Deploy ArgoCD Application

```bash
kubectl apply -f argocd/project.yaml
kubectl apply -f argocd/application.yaml
```

### 4. Configure Harbor

- Create a project for your images
- Create a robot account for Jenkins with push permissions
- Enable Trivy scanning on push (optional)

## Customization

- Edit `helm/values.yaml` for application-specific settings
- Modify `jenkins/Jenkinsfile` for your build steps
- Update `argocd/application.yaml` with your repo URLs

## License

MIT
