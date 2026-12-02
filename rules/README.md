# Detection Rules — Notes

This folder documents the custom Wazuh rules used in this lab.

## Rule 100124 — Failed authentication detection

Purpose: identify qualifying Windows failed authentication events (Security Event ID 4625) received from the Windows agent.

## Rule 100125 — Repeated-failure correlation

Purpose: correlate repeated qualifying authentication failures from the same source IP according to the configured threshold and time window.

## Validation

- Confirm the decoded event contains the expected Windows event ID and source address.
- Validate Rule 100124 against a representative event.
- Validate Rule 100125 using repeated events from the same source IP.
- Confirm the actual alert IDs and fields in the Wazuh dashboard before documenting a successful result.

**Configuration note:** The exact XML rule definitions are not included yet because their deployed contents have not been supplied in this conversation. Add the tested `local_rules.xml` excerpt when available; do not substitute an unverified example.
