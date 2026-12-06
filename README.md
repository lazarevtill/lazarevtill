# Anatoly (Till) Lazarev

**Platform & MLOps engineer | Kubernetes, GPU infrastructure, model serving and reliability**

I build the platforms other engineers ship on. Based in Novi Sad, Serbia, with 7+ years of engineering experience across cloud infrastructure, DevOps and machine learning platforms.

[Website & portfolio](https://lazarev.cloud/work/) · [LinkedIn](https://www.linkedin.com/in/lazarevtill) · [Email](mailto:till@lazarev.cloud)

## Production engineering

As the founding MLOps engineer at a fintech serving millions of users, I designed, implemented and operate its AWS-based ML platform, used across five team workspaces.

- **ML lifecycle:** data access, notebooks, training, experiment tracking, model registration and serving with EKS, Kubeflow, MLflow and KServe.
- **GPU capacity:** fractional GPU sharing and multi-GPU allocation for individual notebooks with HAMi across a growing, heterogeneous GPU fleet; quota-aware placement and on-demand GPU nodes.
- **Developer experience:** an authenticated Python SDK and CLI for researchers, without requiring cluster credentials.
- **Platform reliability:** versioned model deployment, team isolation, identity-based access and GitOps delivery.

Previously, as DevOps Manager, I standardised multi-region Kubernetes infrastructure for six or more teams and reduced allocated CPU and memory by approximately 10%. Earlier work includes reducing AWS spend by over 50%, accelerating deployments by 60%, and building observability infrastructure handling 150,000 metrics per second.

## Selected upstream contributions

These are changes accepted by other projects, not just personal forks.

| Project | Contribution | Status |
| --- | --- | --- |
| MLflow | [Batch relationship loading in logged-model search](https://github.com/mlflow/mlflow/pull/25983) — 3N+1 SQL queries reduced to four per page | Merged |
| MLflow | [Correct metric-filtered pagination](https://github.com/mlflow/mlflow/pull/26057) — prevent duplicate join rows from truncating pages and dropping matching models | Merged |
| MLflow OIDC Auth | [Support UI API route aliases](https://github.com/mlflow-oidc/mlflow-oidc-auth/pull/303) | Merged |
| MLflow OIDC Auth | [Avoid unnecessary response re-encoding](https://github.com/mlflow-oidc/mlflow-oidc-auth/pull/371) — skip conversion when no filtering is needed | Merged |
| JetBrains ThinkRail | [Respect thinking controls for custom model endpoints](https://github.com/JetBrains/thinkrail/pull/1132) | Merged |
| Coucou | [Preserve user edits after failed saves](https://github.com/Louis-CFM/coucou/pull/1003) and [improve native Markdown export](https://github.com/Louis-CFM/coucou/pull/1007) | Merged |

**Open work:** [MLflow #26060](https://github.com/mlflow/mlflow/pull/26060) proposes optional omission of metric values. In a synthetic warm SQLite benchmark (28 models, 20,720 metric values), median protobuf/JSON serialization fell from 235.2 ms to 1.1 ms, with payload size reduced from 7.81 MB to 20.65 KB. Store queries were unchanged; these are not end-to-end production latency numbers.

## Selected projects

| Project | What it demonstrates |
| --- | --- |
| [Morgan](https://github.com/lazarevtill/Morgan) | Project-scoped AI memory with hybrid SQLite retrieval, source provenance, dated facts and explicit MCP project context. Python, SQLite, MCP. |
| [ServerGlass](https://github.com/lazarevtill/ServerGlass) | Agentless cross-platform server monitoring, using a shared Rust core and a tested single-round-trip refresh. |
| [Strix Halo LLM](https://github.com/lazarevtill/strix-halo-llm) | Local inference benchmarking on AMD Strix Halo, with documented measurement mistakes and reproducible evaluation methodology. Windows results are measured; Linux and macOS ports remain unproven. |
| [Heimdall](https://github.com/lazarevtill/heimdall) | Deterministic infrastructure observability with a separate local-model analysis tier; alerts do not depend on model output. Go. |
| [Commitsmith](https://github.com/lazarevtill/Commitsmith) | VS Code and Cursor extension for generating reviewable commit messages from diffs using local or compatible remote models. |
| [Smith](https://github.com/lazarevtill/Smith) | Native Rust/Slint local AI workspace, under active development; macOS exercised, Windows/Linux build CI but runtime qualification ongoing. |

My [self-hosted infrastructure](https://lazarev.cloud/work/) is a separate personal proving ground for Proxmox, OpenTofu, private CI/CD, identity, observability and local ML workloads.

## Technical focus

- **ML infrastructure:** Kubeflow, MLflow, KServe, HAMi, NVIDIA GPUs, local inference.
- **Platform engineering:** Kubernetes, EKS, AWS, Linux, OpenTofu/Terraform, Helm, Argo CD, GitLab CI.
- **Reliability and security:** Prometheus, Grafana, OpenTelemetry, Vault, Keycloak, Istio, Kyverno.
- **Languages:** Python, Go, Rust, Bash.

I care about reproducible measurements, clear operational boundaries, and software that works for the people who use it.
