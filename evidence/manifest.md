# Evidence manifest

The dashboard captures below come from the D490 Task 3 capstone report and its implementation evidence.

| Capstone source | Public artifact | What it supports |
| --- | --- | --- |
| Figure 1 | [File-deletion alert details](screenshots/file-deletion-alert.png) | Document details show the decoder, rule 553, and severity level 7 |
| Figure 2 | [Active agents](screenshots/active-agents.png) | Dashboard shows two active agents, one Ubuntu and one macOS |
| Figure 3 | [Positive FIM tests](screenshots/fim-detections.png) | Three event rows show added, modified, and deleted activity with their rule IDs and levels |
| Figure 4 | [SSH/PAM alerts](screenshots/ssh-pam-alerts.png) | Filtered dashboard shows 12 related alert records and both authentication rule IDs |
| Figure 5 | [Benign-control FIM window](screenshots/benign-control-fim-window.png) | Window includes two prior positive-test events. The capstone acceptance record documents the four control actions and the review outcome across FIM and authentication. |
| Implementation evidence E03 | [Dashboard before enrollment](screenshots/dashboard-before-enrollment.png) | The dashboard was available before the endpoint agents were registered |
| Implementation evidence E04 | [Ubuntu agent enrolled](screenshots/ubuntu-agent-enrolled.png) | The first Ubuntu agent was active before macOS enrollment |
| Alert investigation and evaluation | [Case 001](../investigations/case-001-authorized-file-deletion.md) | Narrative records comparison with the endpoint terminal record and the resulting disposition |
| Figure 6, adapted | [Architecture diagram](../architecture/wazuh-lab-architecture.svg) | Shows the lab components and the telemetry path |

See the [validation record](../docs/validation.md) for trial counts, rule mappings, and interpretation.
