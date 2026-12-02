# RDP Brute-Force Detection and Active Response Using Wazuh SIEM

A practical home-lab project demonstrating Windows RDP authentication monitoring, custom Wazuh detection rules, repeated-failure correlation, and automated source-IP blocking with Windows Firewall.

> **Authorization:** Perform these tests only on systems you own or are explicitly authorized to assess.

## Project overview

An authorized Kali Linux test machine generates controlled failed RDP authentication attempts against a Windows 10 Pro endpoint. Windows Security Event ID **4625** records failed logons. The Wazuh agent forwards the events to the Wazuh Manager, where custom rules identify qualifying failures and correlate repeated attempts.

When the configured correlation threshold is reached, Wazuh Active Response invokes the Windows netsh.exe mechanism to apply a temporary Windows Firewall block to the source IP. The configured response timeout is **60 seconds**.

## Lab architecture

~~~text
Kali Linux (authorized test source: 192.168.56.102)
        |
        | RDP authentication attempts (TCP/3389)
        v
Windows 10 Pro (RDP target: 192.168.56.1)
        |
        | Windows Security Event ID 4625
        v
Wazuh Windows Agent (windows-agent-03, ID 003)
        |
        v
Wazuh Manager (AWS EC2 / Ubuntu 24.04 / Wazuh 4.14.10)
        |
        | Rule 100124: qualifying failed authentication
        | Rule 100125: repeated-failure correlation
        v
Wazuh Active Response
        |
        v
Windows Firewall via netsh.exe
        |
        v
Temporary source-IP block; configured 60-second timeout
~~~

## Lab environment

| Component | Lab details |
|---|---|
| SIEM | Wazuh 4.14.10 |
| Manager | AWS EC2, Ubuntu 24.04 |
| Windows endpoint | Windows 10 Pro |
| Wazuh agent | windows-agent-03 (ID 003) |
| Test machine | Kali Linux |
| Windows target IP | 192.168.56.1 |
| Kali test-source IP | 192.168.56.102 |
| RDP | TCP/3389 |
| Windows event | Security Event ID 4625 |
| Initial detection | Custom Rule 100124 |
| Repeated-failure correlation | Custom Rule 100125 |
| Active Response | Windows Firewall using netsh.exe |
| Configured timeout | 60 seconds |

**Event interpretation:** Logon Type 10 represents RemoteInteractive authentication. Logon Type 3 represents Network authentication and may appear in RDP/NLA-related activity, but is not exclusive to RDP. Interpret event fields together rather than treating Type 3 alone as proof of an RDP logon.

## Evidence gallery

The following selected screenshots provide a quick visual walkthrough. Open the [screenshots folder](screenshots/) to view all 24 original lab evidence images.

### 1. Lab environment and Windows event collection

| Lab environment verification | Wazuh event collection |
|---|---|
| ![Lab environment verification](screenshots/01-lab-environment-verification.PNG) | ![Wazuh security event collection](screenshots/06-wazuh-security-event-collection.PNG) |

### 2. Detection and brute-force correlation

| Windows Event ID 4625 | Wazuh repeated-failure correlation |
|---|---|
| ![Windows Event ID 4625 verification](screenshots/08-windows-event-4625-verification.PNG) | ![Wazuh brute-force correlation alert](screenshots/14-wazuh-bruteforce-correlation-alert.PNG) |

### 3. Active Response and firewall validation

| Active Response configuration | Windows Firewall block |
|---|---|
| ![Wazuh Active Response configuration](screenshots/16-wazuh-active-response-configuration.PNG) | ![Windows Active Response firewall block](screenshots/18-windows-active-response-firewall-block.PNG) |

### 4. Automatic recovery

| Automatic unblocking | RDP connectivity restored |
|---|---|
| ![Windows automatic unblocking](screenshots/20-windows-automatic-unblocking.PNG) | ![Kali RDP connectivity restored](screenshots/21-kali-rdp-connectivity-restored.PNG) |

## Repository contents

| Path | Description |
|---|---|
| [Execution SOP](docs/RDP-Detection-Active-Response-SOP.md) | Step-by-step lab procedure, validation commands, evidence index, and troubleshooting |
| [Custom rules XML](rules/rdp_custom_rules.xml) | Verified Rule 100124 and Rule 100125 definitions |
| [Rules guide](rules/README.md) | Rule logic, deployment notes, and validation |
| [Active Response configuration](active-response/ossec.conf.example) | Verified netsh command and 60-second response configuration excerpt |
| [Active Response guide](active-response/README.md) | Deployment and firewall validation notes |
| [All screenshots](screenshots/) | Original lab evidence screenshots |

## Key validation points

- Confirm Event ID 4625 is present in the Windows Security log.
- Confirm the Wazuh agent forwards the event and Rule 100124 matches.
- Confirm repeated failures from the same source IP trigger Rule 100125.
- Confirm the firewall block is associated with the expected source IP.
- Confirm the firewall rule state and TCP/3389 behavior during the block.
- Confirm the response is removed after the configured 60-second timeout and connectivity is restored.

Only report blocking and automatic recovery as successful when the corresponding checks have passed and evidence has been captured.

## Author

**Faisal CyberX** — Aspiring SOC Analyst | Cybersecurity | SIEM (Wazuh) | Threat Detection | Incident Investigation

- GitHub: https://github.com/faisalcyberx
- LinkedIn: https://linkedin.com/in/faisalcyberx
- Medium: https://medium.com/@faisalcyberx
