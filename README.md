# Umair Aslam

Cloud and DevOps engineer in training, with a background in Flutter development. Final-year BS IT student at The University of Faisalabad and Cloud Intern at HashX Ltd.

[Portfolio](https://umair935-portfolio.vercel.app) · [LinkedIn](https://linkedin.com/in/umair-aslam935) · [Email](mailto:umairanxari935@gmail.com) · Faisalabad, Pakistan

**New preprint:** [ProjectBridge: A Skill-Matched, IP-Aware Platform for University–Industry Final Year Project Collaboration in Pakistan](https://doi.org/10.5281/zenodo.25505229) (Zenodo, 2026)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white)

## What I work on

- **Cloud:** AWS, Azure and GCP resources, Linux administration, Docker and Docker Compose
- **Currently learning:** Terraform, Kubernetes, Helm, GitHub Actions, Prometheus, Grafana, FastAPI and PostgreSQL, through the projects below
- **Apps:** Flutter apps on Firebase, native Android apps in Java
- **Networks:** Cisco switching and routing, and Python tooling to audit and back up device configs

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [campus-attend](https://github.com/umair935/campus-attend) | Class attendance with QR codes that rotate every 15 seconds, verified by a Cloud Function; Firestore rules tested on the emulator. [Live demo](https://umair935.github.io/campus-attend/) | Flutter, Firebase, TypeScript |
| [multicloud-run](https://github.com/umair935/multicloud-run) | One container deployed to Cloud Run and Azure Container Apps with Terraform, shipped by GitHub Actions without cloud keys | Terraform, GCP, Azure |
| [taskflow-api](https://github.com/umair935/taskflow-api) | Team task API with JWT auth, project roles, filtering and Alembic migrations, tested on SQLite and PostgreSQL | FastAPI, PostgreSQL, Docker |
| [devsecops-pipeline](https://github.com/umair935/devsecops-pipeline) | CI that gates the build on CodeQL, gitleaks, pip-audit and Trivy, then publishes an SBOM and a cosign-signed image | GitHub Actions, Trivy, Sigstore |
| [gitops-kind-lab](https://github.com/umair935/gitops-kind-lab) | Laptop Kubernetes lab: kind, a hardened Helm chart and Argo CD syncing from Git, installed and tested on kind in CI | Kubernetes, Helm, Argo CD |
| [ollama-rag-stack](https://github.com/umair935/ollama-rag-stack) | Ask questions about your own PDFs with a local LLM; answers cite the source pages | Python, Ollama, Docker Compose |

## All projects

**Cloud and DevOps**

| Project | What it does | Stack |
|---|---|---|
| [cloudfront-deploy-kit](https://github.com/umair935/cloudfront-deploy-kit) | Private S3 bucket behind CloudFront, deployed through GitHub OIDC | Terraform, AWS |
| [aws-cost-bot](https://github.com/umair935/aws-cost-bot) | Daily AWS bill on Telegram with forecast and budget alerts | AWS Lambda, SAM, Python |
| [docker-mcp-lite](https://github.com/umair935/docker-mcp-lite) | MCP server that lets AI assistants inspect Docker containers, read-only by default | Python, Docker, MCP |
| [pingboard](https://github.com/umair935/pingboard) | Uptime monitor with status page, Prometheus metrics, Grafana dashboard and alerts | Python, Prometheus, Grafana |
| [datapulse-docker](https://github.com/umair935/datapulse-docker) | Hardened multi-tier ingestion stack with internal network and Docker secrets | FastAPI, PostgreSQL, Redis, Nginx |
| [LocalJobGuard](https://github.com/umair935/LocalJobGuard) | File-processing service hardened against denial of service (team project) | Python, Flask |

**Mobile**

| Project | What it does | Stack |
|---|---|---|
| [salah-times-flutter](https://github.com/umair935/salah-times-flutter) | Offline prayer times for 22 Pakistani cities with Qibla, tested against published timetables. [Live demo](https://umair935.github.io/salah-times-flutter/) | Flutter |
| [khata-split](https://github.com/umair935/khata-split) | Expense splitting in PKR with exact, equal and percentage splits and minimal settle-up. [Live demo](https://umair935.github.io/khata-split/) | Flutter |
| [wifi-qr-flutter](https://github.com/umair935/wifi-qr-flutter) | Create and scan Wi-Fi QR codes. [Live demo](https://umair935.github.io/wifi-qr-flutter/) | Flutter |
| [ServerWatch-Android](https://github.com/umair935/ServerWatch-Android) | Uptime monitor for websites, APIs and servers with down, recovery and SSL expiry alerts, all on the phone | Java, Room, WorkManager |
| [DoseMate-Android](https://github.com/umair935/DoseMate-Android) | Medicine reminders with Taken and Snooze from the notification, refill alerts and adherence history | Java, Room, AlarmManager |
| [calculator-app](https://github.com/umair935/calculator-app) | Calculator with a unit-tested calculation engine | Flutter |

**Networking**

| Project | What it does | Stack |
|---|---|---|
| [netops-toolkit](https://github.com/umair935/netops-toolkit) | Audit Cisco IOS configs against a hardening baseline, find VLAN mistakes, back up configs over SSH | Python, Netmiko |
| [TUF-Network-Design](https://github.com/umair935/TUF-Network-Design) | Two-campus university network with VLANs, OSPF and inter-VLAN routing | Cisco Packet Tracer |

**Machine learning**

| Project | What it does | Stack |
|---|---|---|
| [student-dropout-predictor](https://github.com/umair935/student-dropout-predictor) | Compares three models on synthetic student data, with a dashboard | Python, scikit-learn, XGBoost, Streamlit |

**Web**

| Project | What it does | Stack |
|---|---|---|
| [portfolio](https://github.com/umair935/portfolio) | My personal site. [Live](https://umair935-portfolio.vercel.app) | HTML, CSS, JavaScript |

## Experience

| Role | Where | When |
|---|---|---|
| Cloud Intern | HashX Ltd., remote | Apr 2026 – present |
| Flutter Developer Intern | Klash (Private) Limited | Jul 2026 – Sep 2026 |
| IT Intern | Ibrahim Fibres Ltd., head office | Aug 2026 – Sep 2026 |
| Information Technology Intern | Systems Limited | Aug 2025 – Sep 2025 |
| Freelance Web and App Developer | Fiverr and Upwork | Jan 2024 – present |

## Publications

- M. U. Aslam, "ProjectBridge: A Skill-Matched, IP-Aware Platform for University–Industry Final Year Project Collaboration in Pakistan," preprint, Zenodo, 2026. doi: [10.5281/zenodo.25505229](https://doi.org/10.5281/zenodo.25505229) · [Live demo](https://projectbridge-pakistan.vercel.app)

## Education and certifications

- BS Information Technology, The University of Faisalabad, 2023 – 2027
- DEV WEEKEND Cloud and AI Bootcamp, AWS Student Builder Group, Quaid-i-Azam University (2026)
- Supervised Learning with scikit-learn, DataCamp (2026)
- Technical Support Fundamentals, Google via Coursera (2026)
- Practical Live Bug Bounty and Pentesting Workshop, CCSDF (2026)

## Contact

Open to cloud, DevOps and Flutter roles, internships and freelance work. Email **umairanxari935@gmail.com** or message me on [LinkedIn](https://linkedin.com/in/umair-aslam935).
