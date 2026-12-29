# Anatoly (Till) Lazarev

**Platform & MLOps Engineer · GPU Infrastructure, Kubernetes & Model Serving**

I build the platforms other engineers ship on. With 7+ years in infrastructure and DevOps, I architected, built and launched the ML platform at a fintech serving millions of users, and continue to operate and maintain it as its sole MLOps engineer.

Novi Sad, Serbia · [Portfolio](https://lazarev.cloud/work/) · [LinkedIn](https://www.linkedin.com/in/lazarevtill) · [Email](mailto:till@lazarev.cloud)

## Engineering impact

- **ML platform architecture:** as the founding MLOps engineer and architect of the platform, I own the end-to-end AWS ML lifecycle spanning notebooks, training, tracking, registration and serving across five team workspaces. Fractional and multi-GPU allocation with HAMi across a growing, heterogeneous GPU fleet.
- **Platform ownership:** previously led DevOps across 6+ teams, standardised multi-region Kubernetes and reduced allocated CPU and memory by ~10%.
- **Cloud efficiency:** reduced AWS spend by over 50% and accelerated deployments by 60% in earlier roles.
- **Reliability:** built observability infrastructure handling 150,000 metrics per second.

## Open-source contributions

Selected merged pull requests to upstream projects:

- **MLflow:** [3N+1 SQL queries → 4 per page](https://github.com/mlflow/mlflow/pull/25983); [fixed metric-filtered pagination that could drop matching models](https://github.com/mlflow/mlflow/pull/26057).
- **MLflow OIDC Auth:** [UI API route aliases](https://github.com/mlflow-oidc/mlflow-oidc-auth/pull/303); [eliminated unnecessary response re-encoding](https://github.com/mlflow-oidc/mlflow-oidc-auth/pull/371).
- **JetBrains ThinkRail:** [custom model endpoint thinking controls](https://github.com/JetBrains/thinkrail/pull/1132).
- **Coucou:** [preserve edits on failed saves](https://github.com/Louis-CFM/coucou/pull/1003); [native Markdown export](https://github.com/Louis-CFM/coucou/pull/1007).

Closed without merge (experiment): [MLflow #26060](https://github.com/mlflow/mlflow/pull/26060) — optional omission of metric values. Synthetic warm SQLite benchmark (28 models, 20,720 metric values): median protobuf/JSON serialization **235.2 → 1.1 ms**; store queries unchanged. Not an end-to-end production benchmark.

## Featured projects

| Project | Engineering focus |
| --- | --- |
| [Morgan](https://github.com/lazarevtill/Morgan) | Project-scoped AI memory: hybrid SQLite retrieval, provenance and dated facts through CLI/MCP. |
| [ServerGlass](https://github.com/lazarevtill/ServerGlass) | Cross-platform server monitoring with a shared Rust core and a tested single-round-trip refresh. |
| [Strix Halo LLM](https://github.com/lazarevtill/strix-halo-llm) | Measured local inference and reproducible benchmarking on AMD Strix Halo. Windows measured; Linux/macOS ports unproven. |
| [Heimdall](https://github.com/lazarevtill/heimdall) | Deterministic infrastructure observability, with local-model analysis separated from alerting. |

Also building [Commitsmith](https://github.com/lazarevtill/Commitsmith) (editor tooling) and [Smith](https://github.com/lazarevtill/Smith) (native local AI workspace, in development).

**Core stack:** Kubernetes · AWS/EKS · Kubeflow · MLflow · KServe · HAMi · OpenTofu · Python · Go · Rust

[More about my work and self-hosted infrastructure →](https://lazarev.cloud/work/)
