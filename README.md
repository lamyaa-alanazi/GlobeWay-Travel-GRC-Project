# GlobeWay Travel – GRC Project

A Governance, Risk & Compliance (GRC) program for **GlobeWay Travel**, a fictional Saudi online travel company (flights, hotels and tour packages through a website and mobile app).

**Authors:** Lamyaa Al-Anazi & Reem Al-Harbi
**Supervisor:** Eng. Adham Ramzy

📄 **Full report:** [PDF](docs/GlobeWay-Travel-GRC-Project.pdf) · [Word](docs/GlobeWay-Travel-GRC-Project.docx)

---

## Scenario

Before the summer travel season, GlobeWay Travel faced four security problems:

- **Credential stuffing:** attackers used externally leaked passwords to take over customer accounts and read traveler information, reservation records, flight codes and contact details.
- **Broken API authorization:** a Partner API endpoint returned booking details without checking the caller's access rights.
- **Over-privileged vendor access:** a hotel service provider had VPN access that was not properly limited.
- **DDoS:** the booking site was down for four hours during peak travel demand.

The project builds a GRC program that responds to these incidents.

## What's inside

| # | Section | Highlights |
|---|---------|-----------|
| 1 | Introduction & Current Environment | Systems, OS, databases, Azure cloud, endpoints, existing controls |
| 2 | Business Scope Brief | Mission, critical services, top 3 objectives, in-scope environments, critical processes, stakeholders |
| 3 | Risk Assessment | 5×5 scoring model, risk appetite, **10-risk register**, heatmap, treatment plans with inherent vs. residual risk |
| 4 | ISO 27001:2022 Control Mapping | Statement of Applicability (SoA) with 23 Annex A controls |
| 5 | Secure Architecture & Segmentation | 7 network zones, segmentation rules, firewall policy snippets, reference diagram |
| 6 | Compliance & Legal Alignment | KSA PDPL, NCA ECC, PCI-DSS, vendor risk approach |
| 7 | Training, Awareness & Governance | Training matrix, ISMS scope, policy stack, governance calendar |

## Risk overview

Risk score = **Likelihood × Impact** (1–5 each) · Low 1–5 · Moderate 6–10 · High 11–15 · Critical 16–25

| ID | Risk | L | I | Score | Rating |
|----|------|---|---|-------|--------|
| R1 | Data breach through phishing or malware | 4 | 5 | 20 | 🔴 Critical |
| R2 | Unauthorized access to client and reservation details | 3 | 5 | 15 | 🟠 High |
| R3 | Compromise of payment information | 3 | 5 | 15 | 🟠 High |
| R4 | Partner API compromise | 3 | 5 | 15 | 🟠 High |
| R5 | Ransomware or malware affecting bookings | 3 | 5 | 15 | 🟠 High |
| R6 | DDoS attack causing booking outage | 4 | 4 | 16 | 🔴 Critical |
| R7 | Non-compliance with data protection requirements | 3 | 4 | 12 | 🟠 High |
| R8 | Reservation details altered without permission | 2 | 5 | 10 | 🟡 Moderate |
| R9 | Third-party supplier security incident | 3 | 4 | 12 | 🟠 High |
| R10 | Customer account takeover | 4 | 4 | 16 | 🔴 Critical |

All ten risks are treated with **Mitigate**; residual scores after controls range from 5 to 12.

## Target secure architecture

![Target Secure Architecture](diagrams/target-secure-architecture.png)

Zones: External · DMZ (WAF + API gateway) · Application · PCI-DSS Payment (isolated) · Database (encrypted) · Management (SIEM, AD, EDR) · User (VPN + MFA)

![Segmentation Rules Matrix](diagrams/segmentation-rules-matrix.png)

## Governance

| Policy hierarchy | Governance structure |
|---|---|
| ![Policy Hierarchy](diagrams/policy-hierarchy.png) | ![Governance Structure](diagrams/governance-structure.png) |

## Frameworks & standards

- ISO/IEC 27001:2022 (Annex A)
- Saudi Personal Data Protection Law (PDPL)
- NCA Essential Cybersecurity Controls (ECC)
- PCI-DSS

## Repository structure

```
GlobeWay-Travel-GRC-Project/
├── README.md
├── docs/
│   ├── GlobeWay-Travel-GRC-Project.pdf
│   └── GlobeWay-Travel-GRC-Project.docx
└── diagrams/
    ├── cover.png
    ├── target-secure-architecture.png
    ├── segmentation-rules-matrix.png
    ├── policy-hierarchy.png
    └── governance-structure.png
```

---

*Academic project. GlobeWay Travel is a fictional company created for this case study.*
