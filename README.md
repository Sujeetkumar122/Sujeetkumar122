<div align="center">

<img src="./assets/banner.svg" alt="Sujeet Kumar - Sr. DevOps Consultant | Azure | Terraform | CI/CD | Docker | Cloud Security" width="100%" />

<a href="https://readme-typing-svg.demolab.com/">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=20&pause=1200&color=00E5FF&center=true&vCenter=true&width=920&height=60&lines=Sr.+DevOps+Consultant+%7C+Azure+%7C+Terraform+%7C+CI%2FCD+%7C+Docker+%7C+Cloud+Security;17%2B+Years+of+IT+Experience+%7C+7%2B+Years+in+Azure%2C+Terraform+%26+DevSecOps;Shift-Left+Security%3A+SAST+%E2%80%A2+DAST+%E2%80%A2+SCA+%E2%80%A2+Secret+%26+Container+Scanning;Azure+CAF+Landing+Zones+%7C+Hub-and-Spoke+%7C+Policy-as-Code+(Checkov%2C+OPA%2C+TFLint)" alt="Sujeet Kumar Headline" />
</a>

### 🛡️ Sr. DevOps Consultant | Azure · Terraform · CI/CD · Docker · Cloud Security
📍 **Noida, Uttar Pradesh, India** &nbsp;|&nbsp; 💼 **17+ Years IT Experience (7+ Years Azure & IaC)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sujeetkumarDevOps-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/sujeetkumarDevOps)
[![GitHub](https://img.shields.io/badge/GitHub-Sujeetkumar122-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sujeetkumar122?tab=repositories)
[![Email](https://img.shields.io/badge/Email-shu8881@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shu8881@gmail.com)
[![Status](https://img.shields.io/badge/Role-Sr._DevOps_Consultant_@_RIL-16803D?style=for-the-badge)](#-professional-experience)

</div>

---

## 👋 About Me

I am a **Sr. DevOps Consultant** with **17+ years of overall IT experience**, including **7+ years specializing in Microsoft Azure, Terraform (Infrastructure as Code), and secure CI/CD pipelines**.

I design, automate, and harden scalable cloud architectures aligned with the **Microsoft Cloud Adoption Framework (CAF)**, embedding **shift-left security checks** early in CI/CD pipelines (SAST, DAST, secret scanning, SCA/dependency scanning, container scanning, and Policy-as-Code) so vulnerabilities and misconfigurations are caught well before production release.

---

## 📊 Career Impact & Highlights

* 🚀 **Accelerated Release Velocity:** Automated CI/CD pipelines in Azure DevOps and GitHub Actions, cutting release time from **3 days to 4 hours** and reducing manual deployment errors by **~70%**.
* 🏗️ **Standardized IaC Delivery:** Built reusable Terraform modules and Landing Zones, reducing new environment setup time from **2 days to under 2 hours** across 3 product teams.
* 🛡️ **Zero-Rollback Production Track Record:** Supported **50+ production deployments with zero rollback failures**, slashing manual effort per release by **65%** and lowering build failure rate from **~30% to under 8%**.
* 👨‍🏫 **Team Mentorship:** Mentored **5 engineers** across Terraform, Azure DevOps, and DevSecOps practices, reducing pipeline support tickets by **60%** within 6 months.
* 💰 **FinOps & Cost Optimization:** Leveraged **OpenCost**, **Infracost**, and Azure Cost Management to detect idle/oversized workloads and reduce multi-subscription cloud spend.

---

## 🧭 Enterprise DevSecOps & Azure Architecture Flow

```mermaid
flowchart LR
    subgraph SCM["Source Code & Shift-Left"]
        A[GitHub / Azure Repos] -->|Pull Request| B[Secret & Code Scan<br/>Gitleaks · TruffleHog · SonarQube · Semgrep]
    end

    subgraph SEC["IaC & Container Security Gates"]
        B --> C[IaC & Policy Checks<br/>TFLint · Checkov · Tfsec · Terrascan · OPA]
        C --> D[Container & SCA<br/>Trivy · Syft SBOM · Cosign · Snyk · Hadolint]
    end

    subgraph CD["CI/CD & Testing"]
        D -->|Approval Gate| E[Terratest + Azure Pipelines / GH Actions<br/>Terraform Plan & Apply + OWASP ZAP]
    end

    subgraph Azure["Microsoft Azure CAF Landing Zone"]
        E --> F[Hub-and-Spoke Networking<br/>Azure Firewall · NSGs · Bastion · Private DNS]
        E --> G[Governance & Identity<br/>Entra ID · PIM · RBAC · Azure Policy · Key Vault]
        E --> H[Workloads & Data<br/>VM · VMSS · App Service · AKS · PostgreSQL]
    end

    subgraph Ops["Observability, SecOps & FinOps"]
        F & G & H --> I[Defender for Cloud · Sentinel · Monitor<br/>Log Analytics · App Insights · OpenCost]
    end

    classDef blue fill:#0B1F3A,stroke:#0078D4,stroke-width:2px,color:#fff;
    classDef sec fill:#3b0764,stroke:#a855f7,stroke-width:2px,color:#fff;
    classDef amber fill:#331a00,stroke:#f59e0b,stroke-width:2px,color:#fff;
    classDef green fill:#052e16,stroke:#10b981,stroke-width:2px,color:#fff;
    class A,B blue;
    class C,D sec;
    class E amber;
    class F,G,H,I green;
```

---

## 🧰 Technical Skills & DevSecOps Toolchain

<div align="center">

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=azure,terraform,githubactions,docker,kubernetes,powershell,bash,python,linux,git,github,prometheus,grafana,vscode&perline=7" alt="Tech Stack" />
</a>

</div>

<br/>

| Domain | Tools & Technologies |
|---|---|
| 🏗️ **Infrastructure as Code** | Terraform (modules, remote state, workspaces), Azure Landing Zone automation, Terragrunt, Bicep |
| ☁️ **Azure Cloud & Networking** | Entra ID, MFA, PIM, RBAC, Management Groups, Landing Zone (CAF), Azure Policy, VNet, Hub-Spoke, NSG, Azure Firewall, Load Balancer, Application Gateway, Front Door, Traffic Manager, Bastion, VPN Gateway, Private Endpoints, Private DNS, VM, VMSS, Managed Identities |
| 🔄 **CI/CD & Automation** | Azure DevOps, Azure Pipelines (YAML), GitHub Actions, Release Management, Deployment Automation |
| 🔍 **SAST & Code Quality** | SonarQube, Semgrep, Super-Linter, Snyk Code |
| 🌐 **Dynamic Scanning (DAST)** | OWASP ZAP, Burp Suite |
| 🔑 **Secret Scanning** | Gitleaks, TruffleHog, detect-secrets, GitHub Secret Scanning |
| 📦 **Dependency / SCA** | Snyk, OWASP Dependency-Check, Dependabot, Trivy |
| 🐳 **Container Security** | Docker, Trivy, Grype, Syft (SBOM), Cosign (image signing), Azure Container Registry (ACR), Hadolint |
| 📜 **IaC Security & Policy-as-Code** | Checkov, Tfsec, Terrascan, TFLint, Terratest, OPA / Conftest, Azure Policy |
| 🛡️ **Cloud Security & Secrets** | Microsoft Defender for Cloud, Microsoft Sentinel, Azure Key Vault, HashiCorp Vault, Managed Identities, Private Endpoints |
| 📊 **Monitoring & Observability** | Azure Monitor, Log Analytics, Application Insights, Prometheus, Grafana, Datadog |
| 💰 **FinOps & Cost Management** | OpenCost, Infracost, Azure Cost Management |
| 💾 **Backup & Disaster Recovery** | Azure Site Recovery, Azure Backup, Recovery Services Vault, RTO/RPO planning |
| 💻 **Scripting, OS & Tools** | PowerShell, Bash, Python, Linux (RHEL, CentOS, Ubuntu), Windows Server, Git, GitHub, Azure Repos, JIRA |

---

## 💼 Professional Experience

### **Sr. DevOps Consultant — Reliance Industries Ltd**
*August 2023 – Present (3+ Years) | Noida, Uttar Pradesh, India*
* Designed secure, highly available Azure Landing Zone architectures aligned with **Microsoft CAF** using Terraform (Management Groups, RBAC, Azure Policy, Blueprints, tagging, shared services, identity).
* Engineered Hub-and-Spoke topologies with **Azure Firewall**, NSGs, Private Endpoints, and VPN/ExpressRoute for secure workload onboarding.
* Embedded **Shift-Left Security** (SAST, DAST, secret scanning, SCA, container image scanning, IaC & Policy-as-Code) across Azure DevOps and GitHub Actions using **Checkov, Trivy, Gitleaks, SonarQube, Defender for Cloud, and Azure Key Vault**.
* Standardized reusable Terraform modules and validated infra code with **Terratest**; reduced release time from **3 days to 4 hours** and new environment setup from **2 days to <2 hours**.
* Implemented **OpenCost** for multi-subscription FinOps savings, secured pipelines with Managed Identities & Approval Gates, led on-prem-to-Azure migrations, and mentored 5 engineers.

### **Cloud and DevOps Engineer — Reliance Pro & Prop ManSer Ltd**
*September 2019 – July 2023*
* Managed core Azure infrastructure (Resource Groups, VNets, NSGs, Storage Accounts, Virtual Machines) and authored **20+ modular Terraform configurations**, cutting manual effort by **~50%**.
* Built CI/CD pipelines in Azure DevOps and GitHub Actions integrating **Super-Linter, TFLint, and TruffleHog**.
* Delivered **50+ production deployments with zero rollback failures**, decreasing build failure rates from **~30% to under 8%**.

### **Linux and Infrastructure Support Engineer — Reliance Jio Infocomm Limited**
*November 2015 – January 2019*
* Administered HA Linux servers (**RHEL, CentOS, Ubuntu**) across UAT & Production, managing Apache, Nginx, SSH key auth, DNS, FTP, Tomcat, LVM, Bash/Cron automation, patching, and server hardening.

*(Earlier IT & Network Support Foundation: 2009 – 2015 across Airtel/Ericsson network projects, Cisco ASR routers, LAN/Wi-Fi L1/L2 infrastructure)*

---

## 🚀 Featured DevSecOps & Azure Repositories

| Repository | Architecture & DevSecOps Highlights | Link |
|---|---|---|
| 🌐 **`corp-azure-enterprise-hub-spoke-topology`** | Multi-Spoke Hub-and-Spoke topology with Azure Firewall, Azure Bastion, UDR Forced Tunneling (`0.0.0.0/0`), NSGs, Key Vault & Private VMs in pure HCL | [Explore →](https://github.com/Sujeetkumar122/corp-azure-enterprise-hub-spoke-topology) |
| 🛡️ **`enterprise-terraform-governance-tooling`** | Shift-Left IaC Governance: TFLint Azure ruleset, security/policy-as-code checks, pre-commit hooks & CI quality gates | [Explore →](https://github.com/Sujeetkumar122/enterprise-terraform-governance-tooling) |
| 🏛️ **`corp-azure-landingzone-orchestration`** | CAF Landing Zone orchestrator uniting Front Gate App Gateway, Public LB, VMSS, VMs & Private Key Vault | [Explore →](https://github.com/Sujeetkumar122/corp-azure-landingzone-orchestration) |
| 🔐 **`corp-azure-platform-security`** | Enterprise Platform Security: Key Vault with purge protection, Private Endpoints, TFLint rules & HCL compliance guardrails | [Explore →](https://github.com/Sujeetkumar122/corp-azure-platform-security) |
| 🧩 **`corp-azure-webapp-postgresql-stack`** | Full-stack VNet-isolated Azure Linux Web App + PostgreSQL Flexible Server + Private DNS Zone + Key Vault integration | [Explore →](https://github.com/Sujeetkumar122/corp-azure-webapp-postgresql-stack) |
| ⚡ **`corp-azure-nextops-frontend-vm-platform`** | Automated Azure DevOps Build & SSH Deploy Pipeline (`Npm@1` -> `CopyFilesOverSSH@0`) paired with Nginx Cloud-Init Linux VM Terraform infra | [Explore →](https://github.com/Sujeetkumar122/corp-azure-nextops-frontend-vm-platform) |
| ☸️ **`azure-kubernetes-aks-terraform`** | Modular Terraform provisioning for Azure Kubernetes Service (AKS) with Azure CNI, Managed Identity & Azure Monitor | [Explore →](https://github.com/Sujeetkumar122/azure-kubernetes-aks-terraform) |
| 💰 **`azure-cost-optimization-automation`** | Azure FinOps automation scripts for detecting orphaned disks, snapshots & idle Public IPs with scheduled cost cleanup | [Explore →](https://github.com/Sujeetkumar122/azure-cost-optimization-automation) |

---

## 🎓 Education, Certifications & Awards

* 🎓 **MSc – Electronics & Communication**, Lucknow University (2008)
* 🌐 **CCNA Certified** (Cisco Certified Network Associate)
* 🏆 **Quarterly Star Performer (2024)** – For improving CI/CD pipelines and deployment speed
* 🏆 **Team Excellence Award (2024)** – For maintaining 99.9% application uptime and reliable deployments
* 🏆 **Annual Excellence Award (2023)** – For Terraform automation reducing manual effort by 60%

---

## 📈 GitHub Activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Sujeetkumar122&show_icons=true&theme=radical&hide_border=true&include_all_commits=true&count_private=true" alt="Sujeet Kumar's GitHub Stats" width="48%" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Sujeetkumar122&theme=radical&hide_border=true" alt="GitHub Streak" width="48%" />

</div>

---

## 🤝 Connect With Me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sujeetkumarDevOps-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/sujeetkumarDevOps)
[![GitHub](https://img.shields.io/badge/GitHub-Sujeetkumar122-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sujeetkumar122)
[![Email](https://img.shields.io/badge/Email-shu8881@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shu8881@gmail.com)

<br/>

<img src="./assets/footer.svg" alt="Sujeet Kumar Footer" width="100%" />

</div>
