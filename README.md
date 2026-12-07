# Wazuh Active Response: VirusTotal & AbuseIPDB Threat Intelligence Integration

Code Academy Cybersecurity Fundamentals capstone project (June 2025), presented as part of the *Code For Future* team.

Automated threat detection and response with Wazuh XDR/SIEM and external threat intelligence: a suspicious file on a Windows endpoint is checked against VirusTotal and removed automatically, and SSH brute-force attempts on a Linux endpoint are enriched with AbuseIPDB IP reputation data.

## Lab architecture

| Component | Role |
| --- | --- |
| Wazuh 4.12 server (manager, indexer, dashboard) | Collects events, runs rules and integrations, triggers active response |
| Windows endpoint (agent group `windows_machine`) | File Integrity Monitoring on the user's `Downloads` folder |
| Linux endpoint, Ubuntu (agent group `linux_machine`) | File Integrity Monitoring on `/usr/bin/`, SSH authentication logs |
| VirusTotal API | File hash reputation (malware detection) |
| AbuseIPDB API | Source IP reputation for SSH login attempts |

## Use case 1: Malware detection and automatic removal (VirusTotal)

1. **FIM:** `syscheck` monitors `C:\Users\Administrator\Downloads` in real time ([config/agent-windows_machine.conf](config/agent-windows_machine.conf)).
2. **Integration:** when FIM reports a new or changed file, the manager sends the file hash to VirusTotal ([config/manager-integrations.xml](config/manager-integrations.xml)).
3. **Test:** the standard EICAR anti-malware test string was saved as `fullControl.txt` in the monitored folder.
4. **Active response:** `remove-threat.py` was compiled to `remove-threat.exe` with PyInstaller on the Windows agent and triggered on rule 87105 (VirusTotal: file is malicious); rules 100092 / 100093 in [rules/local_rules.xml](rules/local_rules.xml) log whether the removal succeeded.
5. **Result:** VirusTotal flagged the file with **62 of 67** engines, and the `remove-threat` active response deleted it from the endpoint.

![VirusTotal detection](docs/screenshots/virustotal-detection-62-of-67.jpg)

## Use case 2: SSH brute-force detection with IP reputation (AbuseIPDB)

1. Repeated SSH login attempts with non-existent users were generated against the Ubuntu agent.
2. Wazuh matched them with its built-in sshd rules (e.g. 5710, 5503, 2502) and a custom rule (ID **100601**, level 10, "sshd: Attempt to login using a non-existent user (AbuseIPDB Alert)").
3. The `custom-abuseipdb.py` integration queried AbuseIPDB for the source IP and added its reputation data to the alert.
4. **Result:** alerts with rule 100601 appeared in the Wazuh dashboard with the attacker IP and AbuseIPDB enrichment.

![AbuseIPDB alerts](docs/screenshots/abuseipdb-ssh-alerts.jpg)

## Use case 3: Blocking web attacks with firewall-drop (Linux)

1. nginx was installed on the Ubuntu agent and its `access.log` was added to the agent's log collection ([config/agent-linux-localfiles.xml](config/agent-linux-localfiles.xml)).
2. A test XSS request (`/<script>alert("...")</script>`) was sent to the web server; Wazuh's built-in web attack rules raised alerts.
3. The `firewall-drop` active response blocks the source IP for 60 seconds on rules 31103, 31104, 31105, 31106 and 31171 ([config/manager-active-response.xml](config/manager-active-response.xml)).
4. **Result:** from the Kali attacker machine, both ping and the web page stopped responding, and access came back after the 60-second timeout.

## Repository contents

```
config/
  manager-integrations.xml      # VirusTotal + AbuseIPDB <integration> blocks (ossec.conf of the manager)
  manager-active-response.xml   # remove-threat (Windows) and firewall-drop (Linux) active responses
  agent-windows_machine.conf    # FIM for the Windows agent group
  agent-linux_machine.conf      # FIM for the Linux agent group
  agent-linux-localfiles.xml    # auth.log and nginx access.log collection on the Ubuntu agent
rules/
  local_rules.xml               # rules 100092 / 100093: result of the remove-threat active response
docs/
  Wazuh_Active_Response_Presentation.pdf   # capstone slides (keys and personal data blurred)
  screenshots/
```

## Scripts and credits

- `remove-threat.py` (active response) and the VirusTotal integration follow the official Wazuh Proof of Concept guide: [Detecting and removing malware using VirusTotal integration](https://documentation.wazuh.com/4.12/proof-of-concept-guide/detect-remove-malware-virustotal.html). The script is © Wazuh Inc. and is not copied here; see the guide.
- The AbuseIPDB integration follows the community `custom-abuseipdb.py` approach for Wazuh custom integrations ([Wazuh docs: custom integrations](https://documentation.wazuh.com/4.12/user-manual/manager/integration-with-external-apis.html)).

## Security note

All API keys in this repository are placeholders (`YOUR_VIRUSTOTAL_API_KEY`, `YOUR_ABUSEIPDB_API_KEY`). Real keys are never committed to this repository.

## Skills demonstrated

SIEM/XDR (Wazuh), File Integrity Monitoring, threat intelligence integration (VirusTotal, AbuseIPDB), active response (file removal, firewall drop), log collection, Windows and Linux agent management, alert triage in the Wazuh dashboard.

---
Author: Afgan Ibrahimov · [LinkedIn](https://www.linkedin.com/in/afganibrahimov)
