# DVWA Multi-Tier Deployment & Security Exploitation Demo on Kubernetes

## The Motto & Objective
**Zero-cost, reproducible cloud-native security lab demonstrating how application-layer vulnerabilities cascade across Kubernetes tiers—and why runtime enforcement is essential.**

As part of a Solution Engineer technical assessment, this project deploys **Damn Vulnerable Web Application (DVWA)** onto a local **Minikube** cluster using multi-tier Kubernetes manifests (`Secret`, `ClusterIP`, `NodePort`, and namespace isolation), then executes and documents **three OWASP attack surfaces** across the container, database, and browser layers.

---

## Architecture
Rather than running a single monolithic container, the workload is decoupled into isolated frontend and database tiers inside a dedicated `dvwa` namespace:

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
```

---

## What We Did (Key Design Decisions)
1. **Isolated the Environment (`dvwa` Namespace):** Deployed all resources into a dedicated namespace to prevent resource or network collisions with existing cluster workloads (`istio-system`, `monitoring`, `default`) and allow single-command teardown.
2. **Separated Web & Database Tiers:** Split the frontend PHP/Apache server (`dvwa-web`) from the MariaDB backend (`dvwa-db`). The database is exposed strictly via an internal `ClusterIP` service (`10.109.150.61:3306`) and resolved via Kubernetes CoreDNS—making it unreachable directly from outside the cluster.
3. **Externalized Credentials (`Kubernetes Secret`):** Stored database usernames and passwords in `dvwa-db-secret` and injected them into both pods via `secretRef` / `secretKeyRef` instead of hardcoding credentials in Deployment YAMLs.
4. **Validated Three Attack Surfaces:** Configured DVWA at `Low` security posture and executed three distinct exploits—**OS Command Injection**, **SQL Injection**, and **Reflected XSS**—capturing visual proof for each.

---

## Repository Structure

```text
.
├── manifests/
│   ├── 01-secret.yaml      # Opaque Kubernetes Secret for MariaDB credentials
│   ├── 02-database.yaml    # MariaDB Deployment & internal ClusterIP Service
│   └── 03-webapp.yaml      # DVWA PHP/Apache Deployment & NodePort Service (:30080)
├── screenshots/
│   ├── 01-command-injection.png
│   ├── 02-sql-injection.png
│   ├── 03-sql-injection.png
│   └── 04-xss-reflected.png
└── README.md
```

---

## How We Did It (Step-by-Step Deployment)

### Prerequisites
* `minikube` (v1.38+)
* `kubectl`
* Docker runtime

### 1. Start Minikube & Create Isolated Namespace
```bash
minikube start
kubectl create namespace dvwa
```

### 2. Deploy the Multi-Tier Kubernetes Manifests
```bash
kubectl apply -f manifests/
kubectl get all -n dvwa
```
*Result:* Both `pod/dvwa-db` and `pod/dvwa-web` reach `1/1 Running` status, wired together via `service/dvwa-db` (`ClusterIP`) and exposed locally via `service/dvwa-web` (`NodePort 30080`).

### 3. Expose DVWA Locally & Initialize Database
```bash
minikube service dvwa-web -n dvwa --url
```
1. Open the generated `http://127.0.0.1:<PORT>` URL in a local browser.
2. Authenticate using default DVWA credentials (`admin` / `password`).
3. Click **Create / Reset Database** on the setup screen and log back in.
4. Navigate to **DVWA Security**, switch the security level to **Low**, and click **Submit**.

---

## Attack Execution & Outcomes

| # | Attack Surface | Target Layer | Payload Used | Outcome / Security Impact |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **OS Command Injection** | Container & K8s Secrets | `127.0.0.1; id && whoami && env \| grep DB_` | Executed arbitrary shell commands as `www-data` (`uid=33`) and leaked injected Kubernetes Secret variables (`DB_SERVER`, `DB_USER`, `DB_PASSWORD`). |
| **2** | **SQL Injection** | Backend Data Tier Pivot | `1' OR '1'='1` and `1' UNION SELECT user, password FROM users#` | Bypassed `ClusterIP` isolation by pivoting through the web pod's trusted DB session, dumping all user accounts and password hashes. |
| **3** | **Reflected XSS** | Client Browser Session | `<script>alert("XSS Session Cookie: " + document.cookie)</script>` | Executed arbitrary JavaScript in the victim's browser context, exposing active `PHPSESSID` session tokens. |

### 1. OS Command Injection (`/vulnerabilities/exec/`)
* **What Happened:** The PHP backend passes user input directly into a shell `ping` command without sanitization. Chaining commands via `;` and `&&` granted shell execution inside the `dvwa-web` pod and exposed environment variables mounted from `dvwa-db-secret`.
* **Outcome Proof:**
  ![Command Injection Execution](screenshots/01-command-injection.png)

### 2. SQL Injection (`/vulnerabilities/sqli/`)
* **What Happened:** Unsanitized User ID input allowed breaking out of the SQL query string. Even though `dvwa-db` has no external IP, the attacker leveraged `dvwa-web`'s internal CoreDNS connection to enumerate the entire `users` table and extract password hashes.
* **Outcome Proof:**
  ![SQL Injection Filter Bypass](screenshots/02-sql-injection.png)
  ![SQL Injection UNION Dump](screenshots/03-sql-injection.png)

### 3. Reflected Cross-Site Scripting (`/vulnerabilities/xss_r/`)
* **What Happened:** User input submitted to the greeting form is echoed back into the HTML DOM without output encoding, allowing injected JavaScript to read `document.cookie` (`PHPSESSID`).
* **Outcome Proof:**
  ![Reflected XSS Execution](screenshots/04-xss-reflected.png)

---

## Key Takeaways & Runtime Defense (AccuKnox / KubeArmor Perspective)
* **Network Isolation Alone Is Not Enough:** Putting MariaDB behind a `ClusterIP` service prevented direct external access, yet SQL Injection on the frontend pod still compromised the database.
* **Runtime Enforcement Stops Post-Exploitation:** Applying a **KubeArmor** policy to `dvwa-web` that blocks `apache2` / `www-data` from spawning shells or recon binaries (`/bin/sh`, `whoami`, `env`) neutralizes Command Injection at the Linux kernel LSM layer—even before developers patch the vulnerable PHP code.
* **Least-Privilege Egress:** Restricting `dvwa-web` network egress solely to `dvwa-db:3306` prevents attackers from establishing outbound reverse shells or exfiltrating secrets.

---

## Cleanup
To tear down the entire demo cleanly without affecting other cluster namespaces:
```bash
kubectl delete namespace dvwa
```





