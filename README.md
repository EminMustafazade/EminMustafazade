<p align="center">
  <img src="assets/banner.svg" alt="Emin Mustafazade, Senior Cloud and DevOps Engineer" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/emin-mustafazadee/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:emin.mtz01@gmail.com"><img src="https://img.shields.io/badge/Email-1f2937?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Toronto,_Canada-0078D4?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Toronto">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=3200&pause=900&color=3FA9F5&center=true&vCenter=true&width=620&lines=Azure+%2B+Terraform+%2B+a+lot+of+automation;Putting+AI+agents+to+work+in+ops;Shipping+small+projects+in+public" alt="Typing intro">
</p>

## Hey, I'm Emin

- Senior Cloud & DevOps Engineer in Toronto, mostly on Azure
- I design and run cloud infrastructure with Terraform, CI/CD and a lot of automation
- Lately most of my time goes into AI in ops: agents, AI gateways and LLMOps
- I learn by building. Most of it used to sit in private repos, so now I'm posting small projects in public every few days
- Each project ships with real infrastructure code, tests and a short write-up
- Found something useful, or a better way to do it? I'd like to hear about it

## Projects

| Project | What it does |
|---|---|
| [**azure-ai-landing-zone**](https://github.com/EminMustafazade/azure-ai-landing-zone) | Private Azure OpenAI behind an APIM AI gateway with per-team token budgets, a chargeback workbook, content filtering and Azure Policy guardrails. Deployed and smoke-tested from GitHub Actions with OIDC. |
| [**ai-terraform-pr-reviewer**](https://github.com/EminMustafazade/ai-terraform-pr-reviewer) | GitHub Action that runs fmt, validate, tflint and checkov on Terraform PRs, then has an LLM write a prioritized risk review with HCL fixes. [See it on a live PR.](https://github.com/EminMustafazade/ai-terraform-pr-reviewer/pull/1) |

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=azure,aws,gcp,terraform,ansible,docker,kubernetes,githubactions,gitlab,jenkins&perline=10" alt="Cloud, IaC and CI/CD">
  <br>
  <img src="https://skillicons.dev/icons?i=py,go,bash,powershell,fastapi,linux,ubuntu,nginx,postgres,redis&perline=10" alt="Languages and systems">
  <br>
  <img src="https://skillicons.dev/icons?i=prometheus,grafana,git,vscode&perline=10" alt="Observability and tooling">
</p>

| | |
|---|---|
| **Azure** | AKS, Container Apps, Functions, App Service, Azure SQL, Key Vault, Front Door, Application Gateway, Private Link, Azure Policy, Azure Monitor |
| **IaC** | Terraform, OpenTofu, Terragrunt, Bicep, Ansible |
| **CI/CD and GitOps** | GitHub Actions, Azure DevOps, GitLab CI, Argo CD, Flux, Helm, Kustomize |
| **Kubernetes** | Cilium, Istio, KEDA, Gateway API, workload identity |
| **AI and LLMOps** | Azure OpenAI, Microsoft Foundry, LangGraph, MCP, LiteLLM, vLLM, Azure AI Search, pgvector, Langfuse, Promptfoo |
| **Observability** | Azure Monitor, Log Analytics, Prometheus, Grafana, Loki, OpenTelemetry |
| **Security** | Entra ID, managed identities, Defender for Cloud, Checkov, Trivy, OPA, Kyverno |
| **FinOps** | Azure Cost Management, Infracost, OpenCost |

## Into lately

- MCP servers that let AI agents read cloud state and propose changes, with a human approving anything that writes
- Agents for incident response: pull the alert, read the logs, suggest the fix, draft the postmortem
- AI gateways and token budgets, i.e. treating LLM usage like any other shared platform resource
- Evaluating LLM apps the way we test code (Promptfoo, DeepEval) and tracing them with OpenTelemetry
- Self-hosting open models on Kubernetes with vLLM and KServe, and what GPU scheduling actually costs
- Platform engineering: golden paths, self-service environments, Backstage
- Policy as code for AI: which models, which regions, who can call what

---

<p align="center">
  Open to chatting about Azure, DevOps and practical AI in operations.<br>
  <a href="https://www.linkedin.com/in/emin-mustafazadee/">LinkedIn</a> · <a href="mailto:emin.mtz01@gmail.com">emin.mtz01@gmail.com</a>
</p>
