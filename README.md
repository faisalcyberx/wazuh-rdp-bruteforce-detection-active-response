# RDP Brute-Force Detection and Active Response Using Wazuh SIEM

A practical home-lab project demonstrating Windows RDP authentication monitoring, custom Wazuh detection rules, repeated-failure correlation, and automated source-IP blocking with Windows Firewall.

## Lab overview

The authorized Kali Linux test machine generates controlled failed RDP authentication attempts against a Windows 10 Pro endpoint. Windows Security Event ID **4625** records failed logons. The Wazuh agent forwards the events to the Wazuh Manager, where custom rules identify and correlate authentication failures.

When the configured correlation threshold is reached, Wazuh Active Response invokes the Windows `netsh.exe` mechanism to apply a temporary Windows Firewall block to the source IP. The configured response timeout is **60 seconds**.

> Perform these tests only on systems you own or are explicitly authorized to assess.

## Lab architecture

```text
Kali Linux (authorized test source)
        |
        | RDP authentication attempts (TCP/3389)
        v
Windows 10 Pro (RDP target)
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
```

## Environment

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
| Response timeout | 60 seconds |

**Event interpretation:** Logon Type 10 represents RemoteInteractive authentication. Logon Type 3 represents Network authentication and may appear in RDP/NLA-related activity, but is not exclusive to RDP. Interpret event fields together rather than treating Type 3 alone as proof of an RDP logon.

## Repository contents

- [Execution SOP](docs/RDP-Detection-Active-Response-SOP.md) — workflow, validation points, and evidence checklist.
- [Detection rules notes](rules/README.md) — purpose and validation notes for Rules 100124 and 100125.
- [Active Response notes](active-response/README.md) — Windows Firewall response and recovery validation.
- [Screenshots](screenshots/) — add verified lab evidence here.

## Key validation points

- Confirm Event ID 4625 is present in the Windows Security log.
- Confirm the Wazuh agent forwards the event and Rule 100124 matches.
- Confirm repeated failures from the same source IP trigger Rule 100125.
- Confirm the firewall block is associated with the expected source IP.
- Confirm the firewall rule state and TCP/3389 behavior during the block.
- Confirm the response is removed after the configured 60-second timeout.

Only report blocking and automatic recovery as successful when the corresponding checks have passed and evidence has been captured.

## Author

**Faisal CyberX** — Aspiring SOC Analyst | Cybersecurity | SIEM (Wazuh) | Threat Detection | Incident Investigation

- GitHub: https://github.com/faisalcyberx
- LinkedIn: https://linkedin.com/in/faisalcyberx
- Medium: https://medium.com/@faisalcyberx
