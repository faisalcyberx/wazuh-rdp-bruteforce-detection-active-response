# Windows Firewall Active Response

## Purpose

The lab uses Wazuh Active Response to invoke the Windows netsh.exe executable when repeated failed authentication activity triggers custom Rule 100125.

## Verified configuration

The exact configuration excerpt captured in the lab is available in [ossec.conf.example](ossec.conf.example).

- Command name: netsh
- Executable: netsh.exe
- Timeout support: enabled
- Triggering rule: 100125
- Execution location: local
- Configured timeout: 60 seconds
- Windows executable location shown in evidence: C:\\Program Files (x86)\\ossec-agent\\active-response\\bin\\netsh.exe

The manager configuration screenshot shows the command registration and the active-response block. The Windows evidence shows the Wazuh firewall-block rule enabled for inbound and outbound directions.

## Deployment notes

1. On the Wazuh Manager, back up /var/ossec/etc/ossec.conf.
2. Merge the command and active-response elements from ossec.conf.example into the existing ossec_config root. Do not add a second root element or remove existing configuration.
3. Confirm that the Windows agent has netsh.exe in its active-response/bin directory.
4. Validate the manager configuration and restart the manager only after validation succeeds.
5. Confirm the Windows agent is connected and that the Active Response configuration references Rule 100125.

## Validation

1. Confirm the Rule 100125 alert identifies the expected source IP.
2. Confirm the response runs on the Windows endpoint.
3. Inspect the firewall rule named WAZUH ACTIVE RESPONSE BLOCKED IP, including enabled state and direction.
4. From the authorized Kali host, test TCP/3389 while the block is active.
5. Wait for the configured 60-second timeout.
6. Confirm the temporary firewall block is removed or disabled as designed.
7. Re-test TCP/3389 to verify connectivity recovery.

Example Windows PowerShell verification:

~~~powershell
Get-NetFirewallRule -DisplayName "WAZUH ACTIVE RESPONSE BLOCKED IP" | Select-Object DisplayName, Enabled, Direction, Action
~~~

Example Kali connectivity check:

~~~bash
nc -zv -w 3 192.168.56.1 3389
~~~

A failed connection during the block and a successful connection after timeout should be recorded with the firewall state. Do not infer the source-IP filter solely from the rule name; inspect the associated address filter when validating a deployment.

## Operational caution

The local execution location is intended to run the response on the endpoint that generated the matching event. Test this in an isolated lab first. A 60-second timeout is the value used in this lab, not a universal production recommendation.

## References

- [Wazuh Active Response documentation](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/index.html)
- [Wazuh Active Response executables reference](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/active-response-script.html)
