# Wazuh-SIEM-SOC-Home-Lab
A hands-on SOC home lab using Wazuh SIEM, Suricata IDS, Sysmon and Jira integration.

## Project Overview

This project demonstrates the deployment and configuration of a Security Operations Center (SOC) home lab using Wazuh SIEM on Ubuntu Server.

The lab integrates endpoint monitoring, network intrusion detection, security event analysis, and incident ticket management to simulate a real-world SOC environment.

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu Server 24.04 LTS | SIEM server |
| Wazuh 4.14.11 | Security Information and Event Management |
| Suricata 8.0.8 | Network Intrusion Detection |
| Sysmon | Windows endpoint monitoring |
| Windows 11 | Monitored endpoint |
| Jira | Incident ticket management |
| Oracle VirtualBox | Virtualization |

## Implemented Features

### 1. Wazuh SIEM Deployment
- Installed and configured Wazuh Manager, Indexer and Dashboard.
- Configured Windows and Ubuntu endpoint monitoring.
- Monitored security events through the Wazuh dashboard.

### 2. Suricata Integration
- Installed and configured Suricata IDS.
- Configured network traffic monitoring.
- Integrated Suricata EVE JSON logs with Wazuh.
- Monitored network security events.

### 3. Sysmon Integration
- Installed Sysmon on Windows 11.
- Integrated Windows Sysmon event logs with Wazuh.
- Monitored process creation and command-line activity.
- Investigated endpoint security events.

### 4. Jira Integration
- Configured custom Jira integration with Wazuh.
- Created custom detection rules to trigger incident tickets.
- Tested automated SOC ticket creation.

### 5. Security Configuration Assessment
- Investigated Windows security configuration against CIS benchmark recommendations.
- Reviewed password policies, account lockout settings and inactivity policies.

## SOC Lab Architecture

Windows 11 Endpoint (Sysmon + Wazuh Agent)

Ubuntu Server (Wazuh Manager + Indexer + Dashboard)

Suricata (Network Intrusion Detection)

Wazuh (Security Monitoring and Alerting)

Jira (Incident Tracking)

## Skills Demonstrated

- SIEM Deployment and Administration
- Security Event Monitoring
- Endpoint Detection and Monitoring
- Network Intrusion Detection
- Log Analysis
- Security Alert Investigation
- Custom Detection Rules
- Incident Management
- Security Configuration Assessment
- Linux Administration

## Project Outcome

Successfully built a practical SOC home lab integrating endpoint monitoring, network intrusion detection, centralized security monitoring and incident ticket management.

This project provided hands-on experience with security monitoring and incident management workflows commonly used in Security Operations Centers.



This project was developed in a controlled personal virtual lab environment for educational and cybersecurity learning purposes.

No production credentials, sensitive information or private security logs should be included in this repository.
