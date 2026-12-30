# Wazuh SSH Brute-Force Detection and Active Response

## Project Overview

This project demonstrates how to detect SSH brute-force attacks using **Wazuh SIEM** and automatically block the attacker's IP address using Wazuh Active Response and Linux firewall rules.

The project was implemented in an isolated virtual lab using Kali Linux, Ubuntu Linux, and a Wazuh Manager.

## Objectives

- Monitor SSH authentication activity.
- Detect repeated failed SSH login attempts.
- Identify brute-force activity using Wazuh detection rules.
- Automatically block the attacker's IP address.
- Validate the firewall response.

## Lab Architecture

| Component | Operating System | IP Address |
|---|---|---|
| Wazuh Manager | Amazon Linux 2023 | 192.168.50.10 |
| Victim | Ubuntu Linux | 192.168.50.20 |
| Attacker | Kali Linux | 192.168.50.30 |

## Tools and Technologies

- Wazuh SIEM 4.14.11
- Kali Linux
- Ubuntu Linux
- Amazon Linux 2023
- SSH
- iptables
- Oracle VirtualBox

## Detection and Response Workflow

1. Kali Linux generates repeated failed SSH login attempts against the Ubuntu victim.
2. Ubuntu records SSH authentication failures.
3. Wazuh Agent forwards the security events to the Wazuh Manager.
4. Wazuh Rule 5760 detects failed SSH authentication.
5. Wazuh Rule 5763 detects SSH brute-force activity.
6. Wazuh Active Response executes `firewall-drop`.
7. The attacker's IP address is blocked using the Ubuntu firewall.
8. The configured temporary block duration is 600 seconds.

## Detection Rule

**Rule ID:** 5763

- Severity level: 10
- Frequency: 8 events
- Timeframe: 120 seconds
- Same source IP required

## Active Response Configuration

The project uses the `firewall-drop` active response command.

- Execution location: Local agent
- Trigger rule: 5763
- Timeout: 600 seconds

## Testing and Results

The following results were verified during lab testing:

- SSH authentication failures detected by Wazuh.
- SSH brute-force activity detected by Rule 5763.
- Active Response event recorded by Rule 651.
- Firewall DROP rule created for attacker IP `192.168.50.30`.
- Firewall rule verified on the Ubuntu victim.

## Learning Outcomes

- Understanding SIEM monitoring and alert analysis.
- Understanding SSH brute-force attack detection.
- Working with Wazuh detection rules.
- Configuring automated incident response.
- Using Linux firewall rules to block malicious traffic.
- Building a practical cybersecurity home lab.

## Disclaimer

This project was developed for educational purposes in an isolated, authorized virtual lab environment. All security testing was performed on systems under my control.

## Author

Cybersecurity Student | Aspiring Cloud Security Analyst
