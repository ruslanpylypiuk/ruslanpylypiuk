<h1 align="center">Hi, I'm Ruslan 👋</h1>
<h3 align="center">DevOps &amp; AI Infrastructure Engineer · LLMOps</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&lines=Serving+LLMs+on+GPU+Kubernetes;vLLM+%C2%B7+LLM+gateways+%C2%B7+observability;Terraform+%C2%B7+AWS+%C2%B7+EKS+%C2%B7+CI%2FCD;Making+inference+fast%2C+reliable+and+cheap" alt="typing banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-LLMOps-8A2BE2?style=flat-square" />
  <img src="https://img.shields.io/badge/Cloud-AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/IaC-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Open%20to-opportunities-2ea44f?style=flat-square" />
</p>

---

### 🧠 What I do

I build and run the infrastructure that puts large language models into production — from GPU nodes and model servers to the gateway, metrics and cost controls around them.

- 🚀 **LLM serving** — vLLM / Triton on GPU Kubernetes (EKS), autoscaling incl. scale-to-zero, quantized models, KV-cache & prefix-cache tuning
- 🛡️ **LLM gateways** — OpenAI-compatible routing, fallbacks, rate limiting, guardrails, token accounting
- 📈 **Observability** — Prometheus / Grafana dashboards for TTFT, tokens/s, queue depth, GPU utilization; SLOs and sane alerting
- 🏗️ **Platform & IaC** — Terraform / Terragrunt, multi-account AWS, ECS & EKS, GitHub Actions / GitLab / Bitbucket CI, OIDC everywhere
- 💸 **Cloud cost** — GPU right-sizing, spot, cost-anomaly triage, cost-per-1M-tokens as a first-class metric
- 🔐 **Security** — least-privilege IAM, secrets management, automated security audits

### 🛠️ Toolbox

**Cloud & Infra**<br/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
<img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />

**AI / LLMOps**<br/>
<img src="https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/NVIDIA%20Triton-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/CUDA%20%2F%20GPU-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" />
<img src="https://img.shields.io/badge/Modal-111111?style=for-the-badge" />
<img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />

**Observability & CI/CD**<br/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" />
<img src="https://img.shields.io/badge/Bitbucket-0052CC?style=for-the-badge&logo=bitbucket&logoColor=white" />

**Languages**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" />
<img src="https://img.shields.io/badge/HCL-844FBA?style=for-the-badge&logo=terraform&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />

### 📌 Featured projects

| Project | What it is |
|---|---|
| [**llm-gateway**](https://github.com/ruslanpylypiuk/llm-gateway) | OpenAI-compatible LLM gateway: model routing, fallback, per-key rate limits, streaming, Prometheus metrics + Grafana |
| [**eks-gpu-llm-inference**](https://github.com/ruslanpylypiuk/eks-gpu-llm-inference) | Terraform for EKS with GPU (L4) node groups + NVIDIA plugin, and vLLM manifests with autoscaling & monitoring |
| [**llm-loadtest**](https://github.com/ruslanpylypiuk/llm-loadtest) | Load tester for OpenAI-compatible endpoints: TTFT, ITL, tokens/s, p50/p99, goodput vs SLO, cost per 1M tokens |

### ⚙️ How I work

```yaml
principles:
  - measure first: TTFT, tokens/s and $/1M tokens beat gut feeling
  - everything as code: infra, dashboards, alerts, pipelines
  - boring & reliable > clever: fewer moving parts, clear runbooks
  - least privilege by default: OIDC, short-lived creds, no static keys
  - cost is a feature: scale-to-zero, spot, right-sized GPUs
```

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=ruslanpylypiuk&show_icons=true&theme=github_dark&hide_border=true&count_private=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ruslanpylypiuk&layout=compact&theme=github_dark&hide_border=true" />
</p>

---

<p align="center"><i>Open to DevOps · AI Infrastructure · LLMOps roles and collaborations.</i></p>
