# SOC-001 – Windows Authentication Failure & Brute Force Investigation

## Investigation Overview

An end-to-end SOC investigation of simulated Windows password guessing activity using Wazuh SIEM and Windows Event Logs.

## Investigation Details

| Field | Details |
|---|---|
| Investigation ID | SOC-001 |
| Investigation Type | Authentication / Brute Force |
| Endpoint | Windows 11 |
| SIEM | Wazuh |
| Severity | Medium |
| Classification | Benign True Positive |
| Status | Completed |

## Key Findings

- Detected six failed authentication events within approximately 10.76 seconds.
- Identified a subsequent successful interactive logon.
- Correlated seven authentication events between Windows Event Viewer and Wazuh.
- Reconstructed the authentication and logoff timeline.
- Identified the existing brute-force correlation threshold.
- Developed and successfully triggered a custom password-guessing detection rule.

## MITRE ATT&CK Mapping

| Technique | ID |
|---|---|
| Brute Force | T1110 |
| Password Guessing | T1110.001 |
| Local Accounts | T1078.003 |

The mappings represent simulated adversarial behavior in an authorized lab.

## Detection Engineering

A custom Wazuh rule (ID 100100) was developed to detect repeated authentication failures against the same account and endpoint.

- Rule level: 8
- Configured frequency: 5
- Timeframe: 60 seconds
- Positive detection test: Successful
- Below-threshold test: Not performed

## Investigation Reports

- [Executive Investigation Report](./SOC-001-Executive-Report.pdf)
- [Full Investigation Report](./SOC-001-Full-Investigation-Report.pdf)
- [Custom Wazuh Detection Rule](./password-guessing.xml)

## Conclusion

The investigation successfully demonstrated Windows authentication monitoring, event correlation, alert triaging and custom detection engineering within a controlled SOC lab environment.

No actual malicious compromise was established.
