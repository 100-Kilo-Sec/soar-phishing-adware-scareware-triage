**From:** CrowdStrike Falcon Alert <alerts@crowdstrike.com>  
**Subject:** [CrowdStrike Endpoint Detection] User-Reported Phishing / Adware / Scareware - {{Hostname}}

---

### Endpoint Detection & Triage Summary
CrowdStrike Falcon Fusion SOAR received a Service Desk triage submission for **{{Hostname}}**. An automated CrowdStrike malware scan has been initiated on the endpoint, and a triage bridge invite has been sent to the impacted user.

### Endpoint & User Metadata
* **Hostname:** {{Hostname}}
* **Impacted User:** {{User_Email}}
* **Event Timestamp:** {{Event_Timestamp}}
* **Sensor / Host Status:** Online — Malware Scan Initiated

### Service Desk Intake Context
* **What Happened / URL Clicked:** `{{Sanitized_URL_Or_Details}}`
* **Attack Vector (How It Happened):** {{Vector}}
* **Credentials Entered or File Executed:** {{Credentials_Or_File_Execution}}

### Recommended Triage Actions
1. Join the automated triage bridge with **{{User_Email}}** to confirm user activity.
2. Inspect CrowdStrike host process and network telemetry around **{{Event_Timestamp}}**.
3. Review the completed CrowdStrike malware scan results to determine whether host containment is required.
