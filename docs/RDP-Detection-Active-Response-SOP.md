# RDP Brute-Force Detection and Active Response — Execution SOP

## 1. Objective

Configure and validate Windows failed-authentication detection and repeated-source correlation with Wazuh, then invoke a temporary Windows Firewall response against the source IP.

## 2. Scope and authorization

This procedure is for the isolated home lab only. Run the authentication test only against systems you own or are explicitly authorized to assess. Use a dedicated lab account and a known incorrect test password. Do not test public or third-party RDP services.

## 3. Lab environment

| Component | Value |
|---|---|
| Wazuh Manager | AWS EC2, Ubuntu 24.04 |
| Wazuh version | 4.14.10 |
| Windows endpoint | Windows 10 Pro |
| Wazuh agent | windows-agent-03 (ID 003) |
| Authorized test source | Kali Linux |
| Windows target IP | 192.168.56.1 |
| Kali test-source IP | 192.168.56.102 |
| RDP port | TCP/3389 |
| Windows failed-logon event | Security Event ID 4625 |
| Individual detection | Rule 100124 |
| Repeated-failure correlation | Rule 100125 |
| Active Response executable | netsh.exe |
| Active Response timeout | 60 seconds |

## 4. Architecture and event flow

Kali test host → Windows RDP (TCP/3389) → Security Event 4625 → Wazuh Agent → Wazuh Manager → Rules 100124/100125 → Active Response → Windows Firewall

## 5. Pre-test checks

### 5.1 Wazuh Manager

Run on the Ubuntu Wazuh Manager:

~~~bash
sudo systemctl is-active wazuh-manager
sudo /var/ossec/bin/agent_control -lc
~~~

Confirm the manager is active and the Windows agent windows-agent-03 is connected.

### 5.2 Windows RDP endpoint

Run in an elevated PowerShell window on Windows:

~~~powershell
Get-Service TermService
Get-NetTCPConnection -LocalPort 3389 -State Listen
auditpol /get /subcategory:"Logon"
~~~

Confirm Remote Desktop Services is running, TCP/3389 is listening, and failure auditing is enabled. If the lab endpoint requires the audit setting, enable failure auditing:

~~~powershell
auditpol /set /subcategory:"Logon" /failure:enable
~~~

### 5.3 Kali network path

Run on Kali before testing:

~~~bash
ip -br address
nc -zv -w 3 192.168.56.1 3389
~~~

Confirm the Kali host is using the expected host-only source address and that the RDP port is reachable before generating failed logons.

## 6. Windows event collection

1. Confirm the Wazuh Windows agent is connected to the Manager.
2. Generate one controlled failed RDP authentication attempt from Kali using the dedicated test account and an incorrect password.
3. On Windows, inspect recent Security Event ID 4625 records:

~~~powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 10 | Select-Object TimeCreated, Id, Message
~~~

4. Verify that the event contains the expected account and source address. The source address should match the Kali test host.
5. In the Wazuh dashboard, filter for the Windows agent and inspect the decoded Windows event fields.

## 7. Custom detection rules

The verified XML is supplied in [rdp_custom_rules.xml](../rules/rdp_custom_rules.xml).

### Rule 100124

- Parent: built-in rule 60122.
- Condition: win.eventdata.logonType matches ^3$.
- Level: 5.
- Purpose: detect qualifying failed Windows network-authentication events.

### Rule 100125

- Parent match: Rule 100124.
- Frequency: 5.
- Timeframe: 60 seconds.
- Correlation field: win.eventdata.ipAddress.
- Level: 10.
- Purpose: correlate repeated failed attempts sharing the same source IP.

**Important:** Logon Type 3 means Network authentication and is not unique to RDP. The lab's RDP interpretation relies on the controlled RDP test, endpoint, source IP, and event context. Do not describe Logon Type 3 alone as proof of RDP.

### Deploy and validate the rules

On the Wazuh Manager:

1. Back up the existing local rules file:

~~~bash
sudo cp /var/ossec/etc/rules/local_rules.xml /var/ossec/etc/rules/local_rules.xml.bak
~~~

2. Open the supplied XML file and copy only the two complete rule elements into the existing /var/ossec/etc/rules/local_rules.xml group. Do not copy the outer group wrapper into the existing group, create a nested duplicate group, or replace unrelated local rules.
3. Validate the rules:

~~~bash
sudo /var/ossec/bin/wazuh-analysisd -t
~~~

4. If validation succeeds, restart and check the Manager:

~~~bash
sudo systemctl restart wazuh-manager
sudo systemctl is-active wazuh-manager
~~~

5. Confirm a single qualifying failure produces Rule 100124. Then generate repeated failures from the same Kali source IP within the 60-second window and confirm Rule 100125.

## 8. Active Response configuration

The verified manager configuration excerpt is supplied in [ossec.conf.example](../active-response/ossec.conf.example).

The lab configuration registers the command netsh with executable netsh.exe and timeout support enabled. It associates Active Response with:

- Triggering rule: 100125
- Location: local
- Timeout: 60 seconds

Merge these elements into the existing manager /var/ossec/etc/ossec.conf under its existing ossec_config root. Do not create a duplicate root element. Back up the file before editing and validate the manager configuration before restarting.

The Windows evidence shows the executable under:

C:\Program Files (x86)\ossec-agent\active-response\bin\netsh.exe

Confirm this executable is present on the endpoint before testing. Do not copy an unrelated system binary or replace the Wazuh-provided executable with an unverified script.

## 9. Active Response verification

### 9.1 Trigger the response

From Kali, repeat the controlled failed RDP authentication against the lab Windows endpoint using the dedicated test account. Keep the attempts within the configured 60-second correlation window and stop when the correlated alert appears.

### 9.2 Confirm the Windows firewall state

On Windows PowerShell:

~~~powershell
Get-NetFirewallRule -DisplayName "WAZUH ACTIVE RESPONSE BLOCKED IP" | Select-Object DisplayName, Enabled, Direction, Action
~~~

Inspect the associated remote-address filter as well; do not rely only on the display name.

### 9.3 Test connectivity during the block

On Kali:

~~~bash
nc -zv -w 3 192.168.56.1 3389
~~~

The connection should fail while the temporary source-IP block is active. Compare this with the pre-test successful connectivity check.

### 9.4 Verify timeout recovery

Wait for the configured 60-second timeout. Re-check the Windows firewall rule and repeat the Kali TCP/3389 connectivity test. Confirm the temporary block has been removed or disabled and that connectivity is restored.

## 10. Evidence checklist and screenshot index

Capture or retain screenshots only after verifying the corresponding result. The following 24 original lab screenshots are uploaded to the repository:

| Screenshot | Evidence |
|---|---|
| 01-lab-environment-verification.PNG and 01-lab-environment-verification1.PNG to 01-lab-environment-verification3.PNG | Lab environment verification |
| 02-lab-network-connectivity.PNG | Network connectivity |
| 03-windows-rdp-configuration.PNG | Windows RDP configuration |
| 04-windows-failed-logon-auditing.PNG | Failed-logon auditing |
| 05-windows-rdp-test-account.PNG | Dedicated test account |
| 06-wazuh-security-event-collection.PNG | Wazuh event collection |
| 07-kali-failed-rdp-authentication.PNG | Controlled Kali authentication failure |
| 08-windows-event-4625-verification.PNG | Windows Security Event ID 4625 |
| 09-wazuh-custom-rules-configuration.PNG | Rules 100124 and 100125 configuration |
| 10-wazuh-rule-validation.PNG | Rule validation |
| 11-kali-repeated-rdp-failures.PNG | Repeated Kali failures |
| 12-windows-multiple-4625-events.PNG | Multiple Windows 4625 events |
| 13-wazuh-individual-authentication-alert.PNG | Individual detection alert |
| 14-wazuh-bruteforce-correlation-alert.PNG | Correlation alert |
| 15-wazuh-attacker-ip-identification.PNG | Source IP identification |
| 16-wazuh-active-response-configuration.PNG | Manager Active Response configuration |
| 17-windows-netsh-executable.PNG | Windows Active Response executable |
| 18-windows-active-response-firewall-block.PNG | Firewall block state |
| 19-kali-rdp-connection-blocked.PNG | Connectivity during block |
| 20-windows-automatic-unblocking.PNG | Timeout recovery |
| 21-kali-rdp-connectivity-restored.PNG | Connectivity restored |

Use only screenshots captured from the actual lab. Do not create or alter evidence to imply a test passed.

## 11. Troubleshooting

**Event ID 4625 is missing**
- Confirm the failed attempt reached the intended Windows endpoint.
- Check failure auditing and inspect the Security log locally.

**Rule 100124 does not trigger**
- Confirm the event matches parent rule 60122.
- Inspect the decoded values of win.eventdata.logonType and confirm the value is 3.

**Rule 100125 does not trigger**
- Confirm at least the configured number of qualifying Rule 100124 events occur within 60 seconds.
- Confirm all events have the same populated win.eventdata.ipAddress.
- Verify the correlation rule is loaded and inspect the manager analysis logs.

**Active Response does not execute**
- Confirm the command name matches the active-response command name.
- Confirm Rule 100125 is the configured trigger and the Windows agent is connected.
- Check the agent's ossec.log and active-responses.log, and the manager logs.

**Firewall block does not affect the test**
- Verify the exact source address, active firewall profile, rule direction, and associated remote-address filter.
- Confirm the Kali test traffic is actually sourced from the address identified in the alert.

**Block is not removed**
- Inspect the Active Response timeout/reversion logs and confirm the response executable supports timeout handling.
- Verify that the Windows agent remains online for the timeout period.

## 12. Completion criteria

The lab workflow is demonstrated when the failed logons are visible in Windows and Wazuh, Rules 100124 and 100125 behave as configured, and the Windows Firewall block plus 60-second recovery are independently verified. The uploaded screenshots provide the recorded lab evidence; repeat the checks if adapting this configuration to another endpoint or Wazuh release.

## 13. References

- [Wazuh rules XML syntax](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)
- [Wazuh brute-force detection proof of concept](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html)
- [Wazuh Active Response documentation](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/index.html)
