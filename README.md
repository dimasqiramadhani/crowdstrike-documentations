# CrowdStrike Falcon Platform Documentation Archive

A curated archive of CrowdStrike Falcon platform documentation in PDF format, organized for security operations study, engineering reference, and certification preparation.

This repository holds the raw reference manuals covering endpoint protection, cloud security, Next-Gen SIEM, identity protection, automation, and API integrations. There are no custom scripts, no configuration packs, and no external dependencies included. Everything is organized directly as standalone PDF modules grouped by domain.

## Scope

The archive currently contains 26 top-level PDF documents and one dedicated subdirectory for the updated Falcon Console experience. All files are original reference manuals captured in 2026.

To keep the repository usable without relying on Git LFS, note that five files exceed GitHub's 50 MB recommended threshold (ranging from 59.72 MB to 89.77 MB), though all remain strictly under the 100 MB hard limit. Cloning the full repository will download roughly 375 MiB of data.

## What's Inside

The documentation is categorized below by operational domain rather than strict alphabetical order.

| Domain | Document | Focus |
| :--- | :--- | :--- |
| **Core Platform & Console** | `Falcon Main View.pdf` | Primary console navigation and dashboards |
| | `Falcon Management.pdf` | Platform administration, RBAC, and tenant settings |
| | `Audit Logs.pdf` | Administrative and user activity tracking |
| | `New Falcon Console Experience/` | Updated console documentation (includes `Guardian for Cloud.pdf`) |
| **Endpoint & Workload** | `Endpoint Security.pdf` | Prevention policies, detections, and EDR workflows |
| | `Sensor Deployment and Maintenance.pdf` | Falcon Sensor installation, upgrades, and health |
| | `File Integrity Monitoring.pdf` | File and registry change tracking |
| | `XIoT Security.pdf` | Extended IoT and OT asset protection |
| | `IT Automation.pdf` | Endpoint hygiene, scripts, and remediation workflows |
| **Cloud & Exposure** | `Cloud Security.pdf` | CSPM, CWPP, and container protection |
| | `Exposure Management.pdf` | Vulnerability and attack surface management |
| | `Falcon Shield.pdf` | SaaS security posture management |
| | `Falcon Guardian.pdf` | Runtime and policy guardrails |
| **SIEM, SOAR & AI** | `Next-Gen SIEM.pdf` | Log ingestion, correlation, and detection engineering |
| | `Event Investigation.pdf` | Threat hunting, process trees, and telemetry search |
| | `Fusion SOAR.pdf` | Automated playbooks and response orchestration |
| | `Charlotte AI.pdf` | Generative AI assistant for SOC analysis |
| | `Falcon Onum.pdf` | Data pipeline and telemetry routing |
| **Identity, Data & Intel** | `Identity Protection and MFA.pdf` | Active Directory, Entra ID, and identity threat detection |
| | `Data Security.pdf` | Data loss prevention and classification |
| | `Counter Adversary Operations.pdf` | Threat intelligence and adversary tracking |
| | `Managed Detection and Response.pdf` | Falcon Complete / MDR operational guides |
| **Integration & Extensibility**            | `CrowdStrike APIs.pdf` | REST APIs, OAuth2 scopes, and endpoints |
| | `Foundry.pdf`                            | Custom app development within Falcon |
| | `CrowdStrike Store.pdf`                  | Third-party apps and partner ecosystem |
| | `Third-Party Integrations.pdf`           | Connectors for external SIEMs and tooling |
| | `Falcon Seraphic Enterprise Browser.pdf` | Enterprise browser security integration |
| | `Tools and Reference.pdf`                | CLI utilities, query syntax, and quick references |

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

## Large Files Note

Five PDFs in this repository trigger GitHub's GH001 large file warning during push operations:

- Falcon Onum.pdf (89.77 MB)
- Next-Gen SIEM.pdf (77.89 MB)
- Cloud Security.pdf (70.46 MB)
- New Falcon Console Experience/Guardian for Cloud.pdf (68.95 MB)
- CrowdStrike APIs.pdf (59.72 MB)

GitHub accepts these files on standard Git branches without requiring Git LFS. If future documentation updates approach or exceed 100 MB, migrating *.pdf tracking to Git LFS is recommended.