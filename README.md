## Active-Directory-Lab
# Overview
This project demonstrates the design and implementation of a Security Operations Center (SOC) home lab environment focused on security monitoring, log analysis, threat detection, and incident response.

The goal of this project is to simulate the responsibilities of a junior Security Operations Center analyst by collecting security events, analyzing activity, identifying suspicious behavior, and documenting incident response procedures.

## Lab Environment
# Infrastructure 
  |Components|Details|
  |----------|-------|
  |Operating System| Windows/Linux VMs|
  |Security Monitoring| Siem Platform|
  |Log Sources| Endpoint and Network Logs
  |Virtualization| Oracle Virtualbox|
  |Purpose| Security Monitoring and Incident Response Training|
## Soc Architecture
         Network Environment

               |
               |
      +----------------+
      | Security Logs  |
      |                |
      | Endpoints      |
      | Servers        |
      | Network Devices|
      +----------------+
               |
               |
      +----------------+
      |      SIEM      |
      | Log Collection |
      | Detection Rules|
      | Alerting       |
      +----------------+
               |
               |
      +----------------+
      | SOC Analyst    |
      | Investigation  |
      | Documentation |
      +----------------+
