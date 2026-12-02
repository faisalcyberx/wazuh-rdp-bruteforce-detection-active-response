# Windows Firewall Active Response

## Purpose

This lab uses Wazuh Active Response to invoke a Windows Firewall action through `netsh.exe` when repeated failed authentication activity triggers custom Rule 100125.

## Expected behavior

- The response targets the source IP identified in the correlated alert.
- The firewall block is temporary.
- The configured timeout is 60 seconds.
- The corresponding removal action should restore the prior firewall state after the timeout.

## Validation checklist

1. Confirm the Active Response configuration references the intended rule.
2. Confirm the response is executed on the Windows endpoint.
3. Inspect the firewall rule name, enabled state, and remote/source IP.
4. Test TCP/3389 connectivity from the authorized Kali host while the block is active.
5. After 60 seconds, confirm the temporary rule is removed or disabled as designed.
6. Re-test TCP/3389 connectivity to verify recovery.

## Important

Do not claim successful blocking or recovery unless the firewall state, source IP, connectivity test, and timeout behavior were all checked. Add the exact tested response command/script and configuration excerpt only after confirming them against the live lab.
