# Enterprise-network-Topology-and-security-Infrastructure.
🚀 Building My Enterprise Cybersecurity Home Lab

This repository documents the design, implementation and security monitoring of my enterprise cybersecurity home lab.

The objective was to replicate a real-world enterprise environment using Microsoft security technologies, VMware virtualisation, Cisco networking and pfSense firewall to strengthen practical skills in infrastructure, security operations and cloud security.

The environment includes:

✅ Virtualisation

VMware vSphere / ESXi
Multiple Windows Server and Windows 11 virtual machines
Enterprise-style infrastructure deployment

✅ Active Directory

Domain Controller
Group Policy
DNS & DHCP
Organisational Units
Domain-joined endpoints

✅ Network Infrastructure

Cisco Managed Switch
VLAN segmentation
Trunk and Access Ports
Enterprise network design

✅ Firewall & Routing

pfSense Firewall
NAT
Firewall Rules
Inter-VLAN Routing
VPN configuration
DNS Resolver

✅ Microsoft Security Stack

Microsoft Defender for Endpoint
Microsoft Defender XDR
Microsoft Sentinel
Azure Arc
Azure Monitor Agent (AMA)
Data Collection Rules (DCR)
Log Analytics Workspace

✅ Security Monitoring

Endpoint telemetry
Threat hunting with KQL
Analytics Rules
Incident Investigation
MITRE ATT&CK mapping
Automation using Logic Apps

✅ Vulnerability Management

Microsoft Defender Vulnerability Management
Qualys
Patch Management
Security recommendations
Exposure assessment

Building this environment wasn't always straightforward. I encountered challenges involving VLAN configuration, firewall rules, routing, Azure onboarding, Defender integration, Sentinel data ingestion, ESXi networking, and Active Directory deployment. Each problem became an opportunity to deepen my understanding of enterprise infrastructure and security operations.

This hands-on experience has significantly strengthened my practical knowledge across networking, system administration, cloud security, endpoint security, and Security Operations (SOC).

Learning by building has been one of the most rewarding ways to develop real-world cybersecurity skills.

#CyberSecurity #HomeLab #MicrosoftSentinel #MicrosoftDefender #Azure #AzureArc #VMware #vSphere #ESXi #WindowsServer #ActiveDirectory #Networking #Cisco #pfSense #SOC #ThreatHunting #KQL #BlueTeam #ITInfrastructure #CloudSecurity

**Architecture**

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e4cd55cc-b633-4583-8cdf-4ee66a7e4937" />

**Analytic rule generated Alert: Susupicious RDP Log in sessions detected**

<img width="1890" height="806" alt="image" src="https://github.com/user-attachments/assets/05a77176-ebb7-46f1-b191-dc1256cf3e48" />



**Initially I deployed a flat network. I then redesigned the environment using VLAN segmentation to isolate management, servers, workstations and security services, implementing inter-VLAN routing through pfSense and configuring trunk ports on a Cisco managed switch.**

**Technologies:**

VMware ESXi

Windows Server

Active Directory

Group Policy

DNS

DHCP

Cisco Switching

VLANs

pfSense

Microsoft Defender for Endpoint

Microsoft Defender XDR

Azure Arc

Azure Monitor Agent

Microsoft Sentinel

Log Analytics

KQL

Logic Apps

Qualys
