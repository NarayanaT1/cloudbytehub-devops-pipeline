# ☁️ CloudByteHub DevOps Pipeline

> Modular, AI-augmented CI/CD pipeline for modern cloud-native deployments  
> **Powered by:** GitHub Actions, Terraform, Python, OpenAI (optional)

---

## 📦 Overview

This project demonstrates a **resilient DevOps pipeline** using:
- Infrastructure-as-Code with **Terraform**
- CI/CD with **GitHub Actions**
- Self-healing logic using Python
- Optional **AI-based rollback decisions**

It is built for AWS but can be easily extended to Azure or GCP.

---

## 🧱 Folder Structure

```
cloudbytehub-devops-pipeline/
├── cicd/                # GitHub Actions workflows
│   └── Deploy.yaml
├── iac/                 # Terraform modules (infra setup)
├── scripts/             # Health checks and AI logic
│   └── ai_decision.py
├── monitor/             # (Optional) Prometheus config
└── README.md
```

---

## ⚙️ CI/CD Flow (Deploy.yaml)

GitHub Actions will:
1. Trigger on every push to `main`
2. Build the app using Maven
3. Deploy infrastructure via Terraform
4. Run health check script
5. Optionally trigger **AI-based rollback decision**

📁 **Workflow file:** `cicd/Deploy.yaml`  
🔗 **Sample reference:** [View YAML content](#) <!-- Replace with GitHub permalink after upload -->

---

## 🧠 AI Logic (Optional)

The `scripts/ai_decision.py` script uses OpenAI's GPT model to **decide whether a rollback is needed** based on conditions like error rates.

📁 **Script:** `scripts/ai_decision.py`  
⚠️ Requires an environment variable `OPENAI_KEY` for secure access.

**Example Prompt:**
```python
{"role": "user", "content": "Should we rollback if error_rate > 5%?"}
```

🔗 Full code: [ai_decision.py](#)

---

## 🩺 Health Check

You can define your own service health check in `scripts/health_check.py`.  
Typical checks:
- `/healthz` endpoint
- response time thresholds
- status code validations

---

## 🛠️ Infrastructure

Infrastructure is provisioned using modular **Terraform** scripts inside the `iac/` directory:
- VPC
- EC2 or EKS
- Security Groups
- IAM roles (optional)

---

## 🔔 Monitoring (Optional)

Prometheus and AlertManager configs can be added under `monitor/` to:
- Observe metrics like error rate, latency
- Trigger alerts to Slack/email
- Link with rollback script

---

## ✅ Prerequisites

- GitHub Actions enabled repo
- Terraform 1.3+
- AWS access key and secret configured in secrets
- Optional: OpenAI API key

---

## 🚀 Quick Start

1. Clone the repo:
   ```bash
   git clone https://github.com/NarayanaT1/CloudByte.git
   cd CloudByte/devops-pipeline
   ```

2. Add GitHub secrets:
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `OPENAI_KEY` (optional)

3. Push changes to `main` to trigger the pipeline

---

## 🧠 Future Enhancements

- Digital Twin deployment mapper
- Auto cost-optimizer plugin
- Generative AI for auto-runbook execution

---

## 📜 License

MIT License. Use freely with credit to **CloudByteHub AI**.

> Created with 💡 by [CloudByteHub.ai](https://cloudbytehub.ai/) — Automating the Cloud. Accelerating the Future.