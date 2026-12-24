# Automated Phishing, Adware & Scareware Triage Playbook (Fusion SOAR)

> **Portfolio Disclaimer:** This repository is a sanitized reference architecture created for portfolio demonstration. No proprietary company data, internal configurations, or live credentials are included.

## Overview
This project showcases an end-to-end Security Orchestration, Automation, and Response (SOAR) workflow built using **CrowdStrike Falcon Fusion SOAR**, **Microsoft Forms**, and **Power Automate**. 

Designed to eliminate repetitive Tier 1/Tier 2 tasks and reduce Mean Time to Respond (MTTR), this playbook streamlines the handoff between Service Desk intake and Information Security (InfoSec) triage—gathering telemetry and running automated scans to help engineers determine whether containment is required based on the telemetry captured.

---

## The Operational Bottleneck
Before automating this workflow, handling user-reported malicious links, adware, or scareware popups created a significant gap and crucial time lost during the handoff between Service Desk and InfoSec:
* **Inconsistent Intake:** Service Desk analysts collected varying levels of detail during initial user calls, forcing InfoSec engineers to spend valuable triage time chasing basic context.
* **Repetitive Tier 1/Tier 2 Overhead:** Analysts manually compiled event timelines, drafted escalation emails, scheduled triage bridges, and triggered on-demand endpoint scans.
* **Delayed Investigation:** Waiting on manual handoffs slowed down initial host scanning and user outreach during critical credential-harvesting or malware execution windows.

---

## Architecture & Workflow

```mermaid
graph TD
    A[User Reports Phishing, Adware, or Scareware] --> B[Service Desk Submits Microsoft Form]
    B -->|Triggers Flow| C[Microsoft Power Automate]
    C -->|API / Webhook Payload| D{CrowdStrike Falcon Fusion SOAR}
    D -->|Action 1: Enrich & Notify| E[Email Metadata & Event Timeline to InfoSec]
    D -->|Action 2: Escalate & Coordinate| F[Dispatch Bridge Invite to User & InfoSec Engineer]
    D -->|Action 3: Automated Scan| G[Run CrowdStrike Malware Scan on Target Host]
```

### Step-by-Step Execution
1. **Standardized Service Desk Intake (Microsoft Forms):** A Service Desk analyst interviews the impacted user and submits a structured form capturing:
   * Target Hostname & Impacted User Email
   * Incident Description & Clicked URL / Popup Behavior
   * Exact Timestamp & Attack Vector (how it happened)
   * High-Risk Indicators (whether credentials were entered or a downloaded file was executed)
2. **Cross-Platform Orchestration (Power Automate):** Form submission triggers a Power Automate flow that parses the responses and passes the structured payload into CrowdStrike.
3. **InfoSec Enrichment & Timeline Creation (CrowdStrike Falcon Fusion):** CrowdStrike compiles the intake data with endpoint metadata and emails the InfoSec team to establish an immediate incident timeline.
4. **Automated Triage Bridge:** The playbook automatically sends a bridge invite to connect the impacted user directly with the investigating InfoSec engineer.
5. **Automated Endpoint Scanning:** CrowdStrike initiates a remote malware scan on the reported hostname so scan results and telemetry are ready to inform containment decisions.

---

## Tech Stack
* **Intake & Triage Form:** Microsoft Forms
* **Integration & Middleware:** Microsoft Power Automate
* **SOAR, EDR & Malware Scanning:** CrowdStrike Falcon Fusion

---

## Impact & Business Value
* **Reduced Mean Time to Respond (MTTR):** Automated triage, notification, and scan execution cut initial response overhead from ~20 minutes of manual coordination down to under 2 minutes.
* **Eliminated Repetitive Tier 1/Tier 2 Work:** Freed Service Desk and InfoSec analysts from manual data formatting, bridge scheduling, and repetitive scan execution.
* **100% Standardized Escalations:** Every incident reaches InfoSec with complete, structured baseline context ready for immediate investigation.

---

## Repository Contents
* `README.md` – Project overview, operational problem statement, and architecture diagram.
* `templates/form-schema.json` – Sanitized schema of the Service Desk Microsoft Form.
* `templates/email-alert-template.md` – Sanitized template of the automated InfoSec metadata alert.
