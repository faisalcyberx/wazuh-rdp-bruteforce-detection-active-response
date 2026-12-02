# RDP Detection Rules

This folder contains the custom Wazuh rules used in the lab. The tested definitions are provided in [rdp_custom_rules.xml](rdp_custom_rules.xml).

## Rule 100124 — qualifying failed authentication

- Parent rule: built-in Windows failed-logon rule 60122.
- Match condition: win.eventdata.logonType equals 3.
- Severity: level 5.
- Purpose: classify qualifying failed Windows network-authentication events for the next correlation stage.

**Important interpretation:** Windows Logon Type 3 means Network authentication. It is not exclusive to RDP. The lab identifies the RDP-related activity by combining the Windows endpoint, controlled Kali test, source address, and event context. Do not use Logon Type 3 alone as proof of RDP.

## Rule 100125 — repeated-failure correlation

- Parent match: Rule 100124.
- Frequency: 5.
- Timeframe: 60 seconds.
- Correlation key: win.eventdata.ipAddress using the same_field condition.
- Severity: level 10.
- Purpose: raise a higher-severity alert when repeated matching failures share the same source IP.

Validate the observed alert and its rule.id, rule.frequency, and source-IP field on the deployed Wazuh version.

## Deployment

1. Back up /var/ossec/etc/rules/local_rules.xml.
2. Open rdp_custom_rules.xml and copy only the two complete <rule>...</rule> blocks into the existing local_rules.xml group. Do not copy the outer <group> wrapper into the existing group, create a nested duplicate group, or replace unrelated local rules.
3. Validate the manager rules:

~~~bash
sudo /var/ossec/bin/wazuh-analysisd -t
~~~

4. If validation succeeds, restart the manager:

~~~bash
sudo systemctl restart wazuh-manager
~~~

5. Confirm it is active:

~~~bash
sudo systemctl is-active wazuh-manager
~~~

6. Generate controlled test events and confirm Rules 100124 and 100125 in the Wazuh dashboard.

The XML is the configuration captured in the lab's custom-rules screenshot. If you adapt the field conditions or rule IDs for another Wazuh version, test the modified rules before deploying them.

## References

- [Wazuh rules XML syntax](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)
- [Wazuh brute-force detection proof of concept](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html)
