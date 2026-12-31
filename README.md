# CrowdStrike Falcon Platform Documentation Archive

A curated archive of CrowdStrike Falcon platform documentation in PDF format, organized for security operations study, engineering reference, and certification preparation.

This repository holds the raw reference manuals covering endpoint protection, cloud security, Next-Gen SIEM, identity protection, automation, and API integrations. There are no custom scripts, no configuration packs, and no external dependencies included. Everything is organized directly as standalone PDF modules grouped by domain.

## Scope

The archive currently contains 26 top-level PDF documents and one dedicated subdirectory for the updated Falcon Console experience. All files are original reference manuals captured in 2026.

To keep the repository usable without relying on Git LFS, note that five files exceed GitHub's 50 MB recommended threshold (ranging from 59.72 MB to 89.77 MB), though all remain strictly under the 100 MB hard limit. Cloning the full repository will download roughly 375 MiB of data.

## What's Inside

The documentation is categorized below by operational domain rather than strict alphabetical order.

| Domain                          | Document                                 | Focus                                                             |
| :---                            | :---                                     | :---                                                              |   
| **Core Platform & Console**     | `Falcon Main View.pdf`                   | Primary console navigation and dashboards                         |
|                                 | `Falcon Management.pdf`                  | Platform administration, RBAC, and tenant settings                |
|                                 | `Audit Logs.pdf`                         | Administrative and user activity tracking                         |
|                                 | `New Falcon Console Experience/`         | Updated console documentation (includes `Guardian for Cloud.pdf`) |
| **Endpoint & Workload**         | `Endpoint Security.pdf`                  | Prevention policies, detections, and EDR workflows                |
|                                 | `Sensor Deployment and Maintenance.pdf`  | Falcon Sensor installation, upgrades, and health                  |
|                                 | `File Integrity Monitoring.pdf`          | File and registry change tracking                                 |
|                                 | `XIoT Security.pdf`                      | Extended IoT and OT asset protection                              |
|                                 | `IT Automation.pdf`                      | Endpoint hygiene, scripts, and remediation workflows              |
| **Cloud & Exposure**            | `Cloud Security.pdf`                     | CSPM, CWPP, and container protection                              |
|                                 | `Exposure Management.pdf`                | Vulnerability and attack surface management                       |
|                                 | `Falcon Shield.pdf`                      | SaaS security posture management                                  |
|                                 | `Falcon Guardian.pdf`                    | Runtime and policy guardrails                                     |
| **SIEM, SOAR & AI**             | `Next-Gen SIEM.pdf`                      | Log ingestion, correlation, and detection engineering             |
|                                 | `Event Investigation.pdf`                | Threat hunting, process trees, and telemetry search               |
|                                 | `Fusion SOAR.pdf`                        | Automated playbooks and response orchestration                    |
|                                 | `Charlotte AI.pdf`                       | Generative AI assistant for SOC analysis                          |
|                                 | `Falcon Onum.pdf`                        | Data pipeline and telemetry routing                               |
| **Identity, Data & Intel**      | `Identity Protection and MFA.pdf`        | Active Directory, Entra ID, and identity threat detection         |
|                                 | `Data Security.pdf`                      | Data loss prevention and classification                           |
|                                 | `Counter Adversary Operations.pdf`       | Threat intelligence and adversary tracking                        |
|                                 | `Managed Detection and Response.pdf`     | Falcon Complete / MDR operational guides                          |
| **Integration & Extensibility** | `CrowdStrike APIs.pdf`                   | REST APIs, OAuth2 scopes, and endpoints                           |
|                                 | `Foundry.pdf`                            | Custom app development within Falcon                              |
|                                 | `CrowdStrike Store.pdf`                  | Third-party apps and partner ecosystem                            |
|                                 | `Third-Party Integrations.pdf`           | Connectors for external SIEMs and tooling                         |
|                                 | `Falcon Seraphic Enterprise Browser.pdf` | Enterprise browser security integration                           |
|                                 | `Tools and Reference.pdf`                | CLI utilities, query syntax, and quick references                 |

## Repository Layout

```text
├── README.md
├── New Falcon Console Experience/
│   ├── About the new Falcon console experience.pdf
│   ├── Agentic SOC.pdf
│   ├── Charlotte AI in the new console experience.pdf
│   ├── Cloud Security in the new console experience.pdf
│   ├── Data Security in the new Falcon console experience.pdf
│   ├── Exposure management in the new console experience.pdf
│   ├── Falcon Privileged Access in the new Falcon console experience.pdf
│   ├── Falcon Seraphic Enterprise Browser.pdf
│   ├── Get started with the new Falcon console experience.pdf
│   ├── Guardian for Cloud.pdf
│   ├── Next-Gen SIEM in the new console experience.pdf
│   └── New Falcon Console Experience/XIoT Security in the new console experience.pdf
├── Audit Logs.pdf
├── Charlotte AI.pdf
├── Cloud Security.pdf
├── Counter Adversary Operations.pdf
├── CrowdStrike APIs.pdf
├── CrowdStrike Store.pdf
├── Data Security.pdf
├── Endpoint Security.pdf
├── Event Investigation.pdf
├── Exposure Management.pdf
├── Falcon Guardian.pdf
├── Falcon Main View.pdf
├── Falcon Management.pdf
├── Falcon Onum.pdf
├── Falcon Seraphic Enterprise Browser.pdf
├── Falcon Shield.pdf
├── File Integrity Monitoring.pdf
├── Foundry.pdf
├── Fusion SOAR.pdf
├── IT Automation.pdf
├── Identity Protection and MFA.pdf
├── Managed Detection and Response.pdf
├── Next-Gen SIEM.pdf
├── Sensor Deployment and Maintenance.pdf
├── Third-Party Integrations.pdf
├── Tools and Reference.pdf
└── XIoT Security.pdf
```

## Large Files & Git LFS

Five PDFs in this repository exceed GitHub's 50 MB recommended threshold (triggering the `GH001` warning on standard pushes):

- `Falcon Onum.pdf` (89.77 MB)
- `Next-Gen SIEM.pdf` (77.89 MB)
- `Cloud Security.pdf` (70.46 MB)
- `New Falcon Console Experience/Guardian for Cloud.pdf` (68.95 MB)
- `CrowdStrike APIs.pdf` (59.72 MB)

If the repository uses Git LFS to track `*.pdf` files, make sure [Git LFS](https://git-lfs.com) is installed before cloning or pulling so you get the actual PDF binaries instead of small pointer files.

### 1. Install Git LFS

Run this once per machine:

```bash
# Windows (via winget)
winget install -e --id GitHub.GitLFS

# macOS (via Homebrew)
brew install git-lfs

# Linux (Debian/Ubuntu)
sudo apt install git-lfs
```

Then initialize Git LFS:

```bash
git lfs install
```

### 2. Clone the Repository

With Git LFS installed, a normal clone will automatically download the PDFs:

```bash
git clone [https://github.com/dimasqiramadhani/crowdstrike-documentations.git](https://github.com/dimasqiramadhani/crowdstrike-documentations.git)
```

Because the total archive size is ~375 MiB, use a shallow clone if you only need the latest copy without full Git history:

```bash
git clone --depth 1 [https://github.com/dimasqiramadhani/crowdstrike-documentations.git](https://github.com/dimasqiramadhani/crowdstrike-documentations.git)
```

### 3. Pull LFS Files Manually (If Needed)

If you already cloned the repository before installing Git LFS and the PDFs only appear as small text pointer files, run:

```bash
git lfs pull
```

To skip downloading all LFS objects during clone and pull only specific files later:

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone [https://github.com/dimasqiramadhani/crowdstrike-documentations.git](https://github.com/dimasqiramadhani/crowdstrike-documentations.git)
cd crowdstrike-documentations
git lfs pull --include="Next-Gen SIEM.pdf"
```

To grab a single file without using Git at all, navigate to the file in the GitHub web interface and select **Download raw file**.

## Author

Dimasqi Ramadhani, Security Engineer

- [Portfolio](https://portfolio.dimasqiramadhani.com)
- [GitHub](https://github.com/dimasqiramadhani)
- [LinkedIn](https://linkedin.com/in/dimasqiramadhani)
