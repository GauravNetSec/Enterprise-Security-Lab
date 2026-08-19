# Enterprise Security Lab

> Building a real-world enterprise security lab using EVE-NG, Splunk, Snort, Windows/Linux servers, Kali Linux, and SOC workflows.

## About

This project is my hands-on Enterprise Security Lab, designed to simulate a small real-world enterprise network and security environment.

The lab will be built, tested, broken, monitored, and improved step by step.

Instead of creating many separate projects, I am using this as an evolving lab where I continuously add new technologies, security controls, detections, troubleshooting scenarios, and SOC workflows.

## Project Goals

- Build an enterprise-style network using EVE-NG
- Configure routers, switches, PCs, servers, and an ISP connection
- Practice IP addressing, subnetting, VLANs, routing, and troubleshooting
- Add Windows and Linux servers
- Deploy Splunk for centralized monitoring and SIEM
- Configure log forwarding into Splunk
- Deploy a Network Intrusion Detection System (NIDS)
- Experiment with Snort and/or Suricata
- Generate controlled security events using Kali Linux
- Detect and investigate security alerts
- Create Splunk dashboards and detection queries
- Practice SOC investigation and incident documentation
- Document every major change and lesson learned

## Technologies

| Technology         | Purpose                                |
| ------------------ | -------------------------------------- |
| **EVE-NG**         | Enterprise network simulation          |
| **Splunk**         | SIEM and security monitoring           |
| **Snort**          | Network Intrusion Detection            |
| **Suricata**       | Network Security Monitoring / IDS      |
| **Kali Linux**     | Security testing and attack simulation |
| **Windows Server** | Enterprise services                    |
| **Linux Server**   | Enterprise and security services       |
| **VirtualBox**     | Virtual machine environment            |
| **GitHub**         | Documentation and version control      |


## Planned Architecture

`
                         Internet
                            |
                           ISP
                            |
                       Enterprise Router
                            |
                       Core Switch
                    ________|________
                   /        |        \
                VLAN 10   VLAN 20   VLAN 30
                 Users     Servers   Security
                   |         |          |
                  PCs    Windows/Linux  IDS
                                      |
                                Snort / Suricata
                                      |
                                Log Forwarding
                                      |
                                    Splunk
                                      |
                              SOC Monitoring
                                      |
                                   Kali Linux
