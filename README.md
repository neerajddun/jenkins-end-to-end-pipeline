# Jenkins End-to-End CI/CD Pipeline (GitOps)

An end-to-end CI/CD pipeline for a Spring Boot application. Jenkins builds, tests, scans and publishes the application, pushes a container image to Amazon ECR, and then updates the image tag in the Kubernetes manifest in this repository. Argo CD watches the repository and deploys the change to the cluster, so Jenkins never runs `kubectl` directly.

## Architecture

```
GitHub ──► Jenkins ──► Test ──► Build ──► SonarQube + Quality Gate ──► Nexus
                                                                          │
              Argo CD ◄── Git commit (k8s/deployment.yaml) ◄── ECR ◄── Trivy ◄── Docker build
                 │
                 ▼
          Kubernetes (EKS)
```

## Tech Stack

| Area | Tools |
|------|-------|
| CI | Jenkins |
| Build | Maven 3.8.7, JDK 21, Spring Boot |
| Code quality | SonarQube with quality gate |
| Artifact repository | Nexus (Maven deploy) |
| Container security | Trivy |
| Container registry | Amazon ECR (ap-southeast-1) |
| CD | Argo CD (GitOps) |
| Orchestration | Kubernetes on AWS EKS |
| Monitoring | Prometheus, Grafana, Alertmanager (Slack and email alerts) |

## Repository Structure

```
.
├── Jenkinsfile        # Pipeline definition
├── Dockerfile         # Application image
├── pom.xml            # Maven build
├── src/               # Application source
└── k8s/
    ├── deployment.yaml   # Image tag is updated automatically by the pipeline
    └── ...               # Service, monitoring and alerting manifests
```

## Pipeline Stages

| Stage | What it does |
|-------|--------------|
| Checkout | Pulls the source from SCM |
| Unit Test | `mvn test` |
| Integration Test | `mvn clean verify` in batch mode |
| Build | `mvn clean install` |
| SonarQube Scan | Static analysis through the `SonarQube` server configured in Jenkins |
| Quality Gate | Waits up to 5 minutes and aborts the pipeline if the gate fails |
| Publish to Nexus | `mvn deploy` using a Maven `settings.xml` from Jenkins managed config files |
| Docker Image | Builds the image and tags it `v1.<build number>` and `latest` for ECR |
| Trivy Image Scan | Fails the stage as UNSTABLE on CRITICAL findings and archives `trivy-report.json` (HIGH and CRITICAL) as a build artifact |
| Docker push | Logs in to ECR and pushes both tags |
| Update GitOps manifest | Rewrites the `image:` line in `k8s/deployment.yaml`, commits with `[skip ci]` and pushes to `master` |

The OWASP Dependency-Check stage is present in the Jenkinsfile but commented out. To enable it, add the `nvd-api-key` credential and the `OWASP-DC` tool installation in Jenkins, then uncomment the stage.

After the manifest commit, Argo CD detects the new image tag and syncs it to the cluster. The workspace is cleaned after every run.

## Prerequisites

- Jenkins with Pipeline, SonarQube Scanner, Config File Provider, AWS Credentials, and Credentials Binding plugins
- Maven `Maven 3.8.7` and JDK `jdk 21` configured under Manage Jenkins, Tools
- A SonarQube server registered in Jenkins under the name `SonarQube`
- A Nexus repository and a Maven settings file stored as a Jenkins managed file
- Docker and Trivy installed on the Jenkins agent
- An ECR repository named after `APP_NAME`
- An EKS cluster with Argo CD installed and an Application pointing at the `k8s` folder of this repository

## Jenkins Credentials

| ID | Type | Purpose |
|----|------|---------|
| `aws-creds` | AWS credentials | ECR login and push |
| `github-creds` | Username and password (token) | Push the manifest update to GitHub |
| `nvd-api-key` | Secret text | Only needed if Dependency-Check is enabled |

Never commit credentials or tokens to the repository.

## Pipeline Configuration

The environment block at the top of the Jenkinsfile controls where images go:

```groovy
environment {
    EKS_CLUSTER  = "test-cluster"
    ECR_REGISTRY = "<aws-account-id>.dkr.ecr.ap-southeast-1.amazonaws.com"
    APP_NAME     = "my-repo"
    IMAGE_TAG    = "v1.${BUILD_NUMBER}"
}
```

## Argo CD Setup

Install Argo CD and create an Application that tracks the `k8s` folder:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: jenkins-end-to-end-pipeline
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/neerajddun/jenkins-end-to-end-pipeline.git
    targetRevision: master
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: <app-namespace>
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

## Monitoring and Alerting

Prometheus, Grafana and Alertmanager run from the `kube-prometheus-stack` Helm chart with release name `monitoring`:

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager -n monitoring 9093:9093
```

Alerts are routed through an `AlertmanagerConfig` labelled `release: monitoring`, using a Slack webhook secret and a Gmail app password secret created in the application namespace.

## Troubleshooting

- **Quality Gate times out**: confirm the SonarQube webhook to `<jenkins-url>/sonarqube-webhook/` is configured.
- **`git push` rejected in the GitOps stage**: pull before pushing and make sure the `github-creds` token has write access to the repository.
- **Build loops after the manifest commit**: the commit message contains `[skip ci]`; make sure the SCM skip plugin or webhook filter honours it.
- **Argo CD shows OutOfSync but does not update**: check that the Application path is `k8s` and the branch is `master`.
- **ECR push denied**: verify the repository exists and `aws-creds` has ECR push permissions in `ap-southeast-1`.

## Author

Neeraj, DevOps / Cloud Engineer
