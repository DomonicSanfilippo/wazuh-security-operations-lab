# Wazuh Security Operations Lab

For my M.S. in Cybersecurity and Information Assurance capstone, I built a self-hosted Wazuh SIEM to answer a practical question: could I detect selected endpoint activity and investigate it from one dashboard? I enrolled Ubuntu and macOS agents, tested SSH/PAM and real-time file integrity monitoring (FIM) on Ubuntu, and traced a file-deletion alert back to the endpoint test record.

## Key results

| Capstone acceptance criterion | Observed result | Evidence |
| --- | --- | --- |
| Endpoint enrollment | **2 active agents** running Ubuntu and macOS | [Agent status](evidence/screenshots/active-agents.png) |
| SSH/PAM detection | **3 of 3** controlled failed-login trials detected | [Threat Hunting results](evidence/screenshots/ssh-pam-alerts.png) |
| File integrity monitoring | **3 of 3** controlled file changes detected | [FIM results](evidence/screenshots/fim-detections.png) |
| Benign controls | **4 exercises** completed with no incorrectly attributed SSH/PAM failure or FIM alerts in the observed windows | [Control procedure and results](docs/validation.md#benign-controls) |
| Alert investigation | **1 file-deletion alert** corroborated and classified as authorized test activity | [Case 001](investigations/case-001-authorized-file-deletion.md) |

All five acceptance criteria passed in the October 28–29, 2026 lab validation. Positive detection trials used the Ubuntu endpoint and built-in Wazuh rules. The macOS evidence establishes enrollment and connectivity. [Full validation record](docs/validation.md)

## Architecture and implementation

![Architecture showing the UTM-based Wazuh server and Ubuntu endpoint alongside the macOS agent](architecture/wazuh-lab-architecture.svg)

### 1. Deploy and enroll

I ran Wazuh 4.14.9 Manager, Indexer, Dashboard, and Filebeat on a single Ubuntu Server 24.04.5 LTS VM in UTM on a Mac mini. I enrolled a separate Ubuntu VM and the macOS host, then verified both agents were active in the dashboard. [Deployment record](docs/deployment.md) · [Architecture notes](docs/architecture.md)

<details>
<summary>Dashboard evidence for both active agents</summary>

![Wazuh shows two active agents, one running Ubuntu and one running macOS](evidence/screenshots/active-agents.png)

</details>

### 2. Validate authentication and file integrity alerts

I verified that Ubuntu SSH/PAM failures appeared centrally in Threat Hunting and enabled real-time FIM on a designated test directory. I created, modified, and deleted a synthetic file and checked each resulting event against the expected rule and severity. [Test procedures](docs/test-procedures.md) · [FIM configuration example](configs/wazuh-agent/ossec.conf.fim.example.xml)

| Observed event | Wazuh rule | Level |
| --- | ---: | ---: |
| SSH attempt using a nonexistent user | 5710 | 5 |
| PAM authentication failure | 5503 | 5 |
| File created | 554 | 5 |
| File modified | 550 | 7 |
| File deleted | 553 | 7 |

![Wazuh FIM event rows showing file deletion, modification, and creation with their rule IDs and severity levels](evidence/screenshots/fim-detections.png)

<details>
<summary>SSH/PAM alert records in Threat Hunting</summary>

![Threat Hunting shows 12 related SSH and PAM alert records with rule IDs 5710 and 5503](evidence/screenshots/ssh-pam-alerts.png)

The dashboard displayed 12 related alert records from controlled testing. A login attempt can generate multiple records, so the trial count is the basis for the 3-of-3 result.

</details>

### 3. Check benign activity

I performed an authorized SSH login, read `/etc/hosts`, listed the monitored directory, and created a file outside that directory. Dashboard review found no incorrectly attributed alerts in the two tested categories during the observed windows. The [FIM control capture](evidence/screenshots/benign-control-fim-window.png) shows two earlier positive-test events still present in that window. [Benign-control results](docs/validation.md#benign-controls)

### 4. Investigate a file-deletion alert

I reviewed the affected Ubuntu endpoint, timestamp, path, severity, and `syscheck_deleted` decoder for rule 553. The corresponding terminal record matched the deliberate removal of the synthetic test file. I documented the activity as authorized and recorded that containment and recovery were unnecessary. [Investigation case](investigations/case-001-authorized-file-deletion.md)

<details>
<summary>Rule 553 alert details from the capstone</summary>

![Wazuh alert detail showing the syscheck_deleted decoder, rule 553, and severity level 7](evidence/screenshots/file-deletion-alert.png)

</details>

## Scope and limitations

The lab demonstrated centralized visibility into selected events and a repeatable approach to reviewing alerts. The evaluation covered two agents, a single source endpoint for detection trials, and four benign actions. Investigation time, production-scale coverage, and a statistical false-positive rate were outside the measurement scope.

[Evidence manifest and figure provenance](evidence/manifest.md) · [Roadmap](docs/roadmap.md) · [License](LICENSE)
