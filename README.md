# Jenkins End-to-End CI/CD Pipeline

A DevSecOps pipeline for a Java 21 Spring Boot application, using Jenkins for CI and Argo CD for GitOps-based deployment to Kubernetes.

On a code push, a GitHub webhook triggers Jenkins, which tests and builds the app with Maven, runs a Trivy filesystem scan, checks code quality with a SonarQube quality gate, and publishes the artifact to Nexus. It then builds a Docker image, scans dependencies with OWASP Dependency-Check and the image with Trivy, and pushes the image to Amazon ECR. Finally, Jenkins updates the image tag in the Kubernetes manifest, and Argo CD syncs the change to the cluster.

Flow: GitHub → Jenkins → Maven → Trivy → SonarQube → Nexus → Docker → OWASP → ECR → Argo CD → Kubernetes

Monitoring: Prometheus and Grafana (kube-prometheus-stack) monitor the application, with Alertmanager configured to send alerts to Slack and email.

Tools:Jenkins, Maven, SonarQube, Nexus, Docker, Trivy, OWASP Dependency-Check, AWS ECR, Argo CD, Kubernetes, Prometheus, Grafana, Slack

