# Building and Validating a Wazuh SIEM

For my M.S. in Cybersecurity and Information Assurance capstone, I built a self-hosted Wazuh lab to solve a monitoring problem. In the simulated business, an analyst investigating a failed login or an unexpected file change would have to look for logs on individual systems. I wanted to see whether I could collect those events in one place, verify that the expected alerts fired, and use the dashboard to make an investigation decision.

I used my Mac mini and two Ubuntu virtual machines to represent the environment. I handled both sides of the project: deploying and maintaining the platform, then acting as the analyst who validated and investigated the alerts.

## Results

| Acceptance criterion | What I observed | Evidence |
| --- | --- | --- |
| Enroll two agents | **2 active agents**, Ubuntu and macOS | [Endpoints view](evidence/screenshots/active-agents.png) |
| Detect controlled authentication failures | **3 of 3** SSH login-failure trials detected on Ubuntu | [Threat Hunting view](evidence/screenshots/ssh-pam-alerts.png) |
| Detect changes in the monitored directory | **3 of 3** file changes detected on Ubuntu | [File Integrity Monitoring view](evidence/screenshots/fim-detections.png) |
| Check ordinary activity | **4 benign actions** reviewed, with no incorrectly attributed alerts in the tested categories during the observed windows | [Control review](#6-check-benign-activity) |
| Investigate an alert | **1 file-deletion alert** corroborated against the endpoint record and classified as authorized test activity | [Investigation](#7-investigate-the-deletion-alert) |

## 1. Design the lab and define what success looks like

The capstone scenario represented a business of about 500 employees. The implementation was a two-endpoint proof of concept. I defined the five acceptance criteria above so I could demonstrate that the system worked from deployment through investigation.

I ran two ARM64 Ubuntu VMs in UTM Shared NAT on an Apple Mac mini. One VM hosted Wazuh 4.14.9 and the other generated the test telemetry. The Mac mini also ran a Wazuh agent and was the workstation I used to access the dashboard.

![Wazuh lab topology showing the Mac mini, the Ubuntu VMs, agent traffic, and dashboard access](architecture/wazuh-lab-architecture.svg)

Both agents sent events to Wazuh Manager over TCP 1514. The manager applied decoders and rules, Filebeat forwarded the resulting alerts to the indexer, and I reviewed the indexed records in Wazuh Dashboard over HTTPS. [Architecture notes](docs/architecture.md)

## 2. Bring up the monitoring server

I provisioned an Ubuntu Server 24.04.5 LTS VM and installed the manager, indexer, dashboard, and Filebeat together. Before enrolling an agent, I checked service availability and signed in to the dashboard from the Mac. That gave me a working server baseline before I started testing endpoint connectivity. [Deployment record](docs/deployment.md)

![Wazuh dashboard reachable before any endpoint agents were registered](evidence/screenshots/dashboard-before-enrollment.png)

*The dashboard was reachable and the agent summary showed no registered endpoints.*

## 3. Enroll Ubuntu and macOS

I installed and enrolled the agent on the separate Ubuntu VM first. Once I saw agent **001** report as active, I enrolled the agent on the macOS host and checked the dashboard again. It showed both Ubuntu and macOS active, with neither agent pending or disconnected.

<details>
<summary>First checkpoint with only the Ubuntu agent enrolled</summary>

![The Endpoints view shows one active Ubuntu agent](evidence/screenshots/ubuntu-agent-enrolled.png)

</details>

![The Endpoints view shows active Ubuntu and macOS agents](evidence/screenshots/active-agents.png)

*This validated enrollment and connectivity on both operating systems. The detection tests below exercised the Ubuntu endpoint.*

## 4. Configure telemetry and validate file changes

On the Ubuntu endpoint, I collected SSH/PAM events through system logging and enabled real-time file integrity monitoring for a dedicated `d490-fim` directory. I kept the scope to one directory so I could tell which changes belonged to the test and compare them with activity outside that directory. [FIM configuration example](configs/wazuh-agent/ossec.conf.fim.example.xml)

I created one synthetic file, changed its contents, and then deleted it. In the FIM Events view, I compared each action with the event type, path, timestamp, and built-in Wazuh rule.

| Action on the test file | Dashboard result | Rule | Level |
| --- | --- | ---: | ---: |
| Create it | File added to the system | 554 | 5 |
| Edit its contents | Integrity checksum changed | 550 | 7 |
| Delete it | File deleted | 553 | 7 |

![All three controlled file changes visible in File Integrity Monitoring with rule IDs and levels](evidence/screenshots/fim-detections.png)

## 5. Validate failed SSH logins

I ran controlled failed-login trials against the Ubuntu VM and used the authentication-failure and agent filters in Threat Hunting to isolate the resulting alerts. I saw Wazuh rule **5710** for SSH attempts using a nonexistent user and rule **5503** for PAM authentication failures. Both appeared at level **5**.

![Threat Hunting showing SSH and PAM authentication failures for the Ubuntu agent](evidence/screenshots/ssh-pam-alerts.png)

*The filtered view contained 12 related alert records. A login attempt can generate multiple records, so I evaluated the result by trial. All three required trials generated corresponding alerts.* [Validation record](docs/validation.md)

## 6. Check benign activity

After confirming that expected alerts fired, I checked four ordinary actions that should fall outside the two alert categories I was testing.

| Control action | What I checked |
| --- | --- |
| Authorized SSH login | The successful login was handled without an incorrectly attributed authentication-failure alert |
| Read `/etc/hosts` | Read-only activity produced no incorrectly attributed FIM alert |
| List the monitored directory | Listing the directory produced no incorrectly attributed FIM alert |
| Create a file outside the monitored directory | The out-of-scope write produced no incorrectly attributed lab FIM alert |

![FIM review window showing only two earlier positive-test records](evidence/screenshots/benign-control-fim-window.png)

*The FIM window still showed the earlier modification and deletion. I checked which actions produced those records before concluding that none of the benign actions had triggered them. The capstone’s validation record covers both the FIM and authentication checks.*

## 7. Investigate the deletion alert

I opened the level-7 deletion alert and checked the affected agent, timestamp, path, and decoder. The event came from Ubuntu agent **001**, used rule **553** and the `syscheck_deleted` decoder, and named the synthetic test file. I compared it with the Ubuntu terminal record, which confirmed the deliberate removal at about **02:43:18 UTC on October 29, 2026**.

<details>
<summary>Open the rule 553 document details</summary>

![Wazuh alert detail showing syscheck_deleted, rule 553, and severity level 7](evidence/screenshots/file-deletion-alert.png)

</details>

I recorded the disposition as **authorized test activity**. Because the endpoint evidence corroborated the scheduled test action, I closed the case without containment or recovery. The alert also carried ATT&CK labels for file deletion and data destruction. Those labels gave me context for triage, and the terminal record established what happened in this case. [Case 001](investigations/case-001-authorized-file-deletion.md)

## 8. Document what it would take to operate the lab

I left a maintenance plan for checking agent connectivity, service health, and gaps in collection. It called for reviewing recurring alerts weekly, checking storage, updates, and backup status monthly, and rerunning the relevant detection tests after configuration changes.

The proof of concept put endpoint telemetry and alert review in one dashboard. Its coverage was two enrolled agents, two tested telemetry categories on Ubuntu, and a small control sample. I did not measure investigation time or a statistical false-positive rate. The single server also remained a point of failure, so tested recovery and broader endpoint coverage were the main considerations for expanding the design.

[Evidence manifest](evidence/manifest.md) · [Validation procedures](docs/test-procedures.md) · [Roadmap](docs/roadmap.md) · [License](LICENSE)
