# DVWA Multi-Tier Deployment & Security Exploitation Demo on Kubernetes

## Overview
This repository demonstrates a local multi-tier deployment of **Damn Vulnerable Web Application (DVWA)** on **Kubernetes (Minikube)** and showcases three core OWASP web application attack surfaces, along with runtime mitigation strategies aligned with Zero Trust Kubernetes security.

### Architecture
Instead of running a monolithic container, the application is separated into isolated tiers inside a dedicated `dvwa` namespace:

```text
[ Local Browser ]
       │  (minikube service tunnel / NodePort :30080)
       ▼
┌─────────────────────────────────────────┐
│ Namespace: dvwa                         │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │ Service: dvwa-web (NodePort)      │  │
│  └─────────────────┬─────────────────┘  │
│                    ▼                    │
│  ┌───────────────────────────────────┐  │      ┌──────────────────────────┐
│  │ Deployment: dvwa-web              │  │─────▶│ Secret: dvwa-db-secret   │
│  │ (vulnerables/web-dvwa:latest)     │  │      │ (DB credentials)         │
│  └─────────────────┬─────────────────┘  │      └──────────────────────────┘
│                    │ (CoreDNS: dvwa-db) │
│                    ▼                    │
│  ┌───────────────────────────────────┐  │
│  │ Service: dvwa-db (ClusterIP:3306) │  │
│  └─────────────────┬─────────────────┘  │
│                    ▼                    │
│  ┌───────────────────────────────────┐  │
│  │ Deployment: dvwa-db               │  │
│  │ (mariadb:10.11)                   │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
