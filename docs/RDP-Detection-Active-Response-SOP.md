# RDP Detection and Active Response — Execution SOP

## 1. Objective

Configure and validate detection of repeated RDP-related failed authentication attempts on a Windows endpoint using Wazuh, then invoke a temporary Windows Firewall block through Wazuh Active Response.

## 2. Scope and authorization

This procedure applies only to the isolated home-lab systems listed below. Run controlled authentication tests only against systems you own or are explicitly authorized to test.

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
| Authentication failure event | Windows Security Event ID 4625 |
| Custom detection rule | 100124 |
| Correlation rule | 100125 |
| Active Response mechanism | Windows Firewall via netsh.exe |
| Configured timeout | 60 seconds |

## 4. Detection and response workflow

1. Verify that the Wazuh Manager and Windows agent are operational and connected.
2. Verify that Remote Desktop is enabled on the Windows lab endpoint and that TCP/3389 is reachable from the authorized Kali test machine.
3. Generate a controlled set of failed RDP authentication attempts from Kali using the dedicated lab test account.
4. On Windows, verify that Security Event ID 4625 records the failed logons. Record the source address and relevant logon details.
5. In Wazuh, verify that the Windows agent forwards the events to the Manager.
6. Verify that custom Rule 100124 identifies qualifying failed authentication events.
7. Generate repeated failures from the same source IP and verify that Rule 100125 correlates them according to its configured threshold and time window.
8. Verify that the Active Response is associated with Rule 100125 and invokes the Windows Firewall response using netsh.exe.
9. Validate the response on Windows by checking the firewall rule, enabled state, configured source IP, and TCP/3389 connectivity.
10. Wait for the configured 60-second timeout and verify that the temporary block is removed and connectivity is restored as expected.

## 5. Event interpretation

Windows Security Event ID 4625 indicates a failed logon. Logon Type 10 represents RemoteInteractive authentication. Logon Type 3 represents Network authentication; it may occur during RDP authentication involving Network Level Authentication (NLA), but it is not specific to RDP. Correlate the event with source address, target host, account, and other available fields.

## 6. Evidence checklist

Capture screenshots only after each result has been verified.

- [ ] Windows Security Event ID 4625 showing a controlled failed logon.
- [ ] Wazuh alert for Rule 100124.
- [ ] Wazuh alert for Rule 100125 showing repeated-failure correlation.
- [ ] Active Response configuration showing the intended rule association and timeout.
- [ ] Windows Firewall rule showing the expected source IP and enabled state.
- [ ] TCP/3389 connectivity result during the block.
- [ ] Evidence that the temporary block is removed after the 60-second timeout.
- [ ] TCP/3389 connectivity result after recovery.

Evidence files currently uploaded to `screenshots/` (use these exact names):

| Screenshot | Evidence purpose |
|---|---|
| `01-lab-environment-verification.PNG` and `01-lab-environment-verification1.PNG` to `01-lab-environment-verification3.PNG` | Lab environment verification |
| `02-lab-network-connectivity.PNG` | Lab network connectivity |
| `03-windows-rdp-configuration.PNG` | Windows RDP configuration |
| `04-windows-failed-logon-auditing.PNG` | Failed-logon auditing configuration |
| `05-windows-rdp-test-account.PNG` | Dedicated RDP test account |
| `06-wazuh-security-event-collection.PNG` | Wazuh event collection |
| `07-kali-failed-rdp-authentication.PNG` | Controlled failed RDP authentication from Kali |
| `08-windows-event-4625-verification.PNG` | Windows Security Event ID 4625 |
| `09-wazuh-custom-rules-configuration.PNG` | Custom detection rule configuration |
| `10-wazuh-rule-validation.PNG` | Wazuh rule validation |
| `11-kali-repeated-rdp-failures.PNG` | Repeated authentication failures |
| `12-windows-multiple-4625-events.PNG` | Multiple Windows failed-logon events |
| `13-wazuh-individual-authentication-alert.PNG` | Individual authentication alert |
| `14-wazuh-bruteforce-correlation-alert.PNG` | Repeated-failure correlation alert |
| `15-wazuh-attacker-ip-identification.PNG` | Attacker source-IP identification |
| `16-wazuh-active-response-configuration.PNG` | Active Response configuration |
| `17-windows-netsh-executable.PNG` | Windows netsh executable reference |
| `18-windows-active-response-firewall-block.PNG` | Windows Firewall block |
| `19-kali-rdp-connection-blocked.PNG` | RDP connection test during block |
| `20-windows-automatic-unblocking.PNG` | Automatic unblocking after timeout |
| `21-kali-rdp-connectivity-restored.PNG` | Connectivity after recovery |


Use only screenshots captured from the actual lab. Do not create or alter evidence to imply a test passed.

## 7. Troubleshooting guide

**Event ID 4625 is missing**
- Check Windows audit policy and confirm the test generated a failed logon on the intended endpoint.

**RDP port is unavailable**
- Confirm Remote Desktop is enabled, the Windows firewall policy permits the intended lab test, and the target address is correct.

**Rule 100124 does not trigger**
- Inspect the decoded event fields and verify the custom rule's parent-rule and field conditions.

**Rule 100125 does not trigger**
- Confirm the required number of matching events occurs within the configured time window and that the source IP is consistent.

**Active Response does not run**
- Verify the rule association, response configuration, agent-side execution permissions, and Wazuh logs.

**Firewall block is not effective**
- Check the exact source IP, firewall rule state, active firewall profile, and effective policy.

**Block remains after timeout**
- Inspect Active Response logs and verify that the corresponding removal action ran successfully.

## 8. Completion criteria

The lab is complete when the authentication failures are visible in Windows and Wazuh, both custom rules behave as configured, and the Active Response block and timeout recovery have been independently validated. Mark each criterion complete only when supported by actual test evidence.
