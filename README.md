# Security Alert Triage Lab

## Project Overview

Hands-on cybersecurity lab demonstrating SOC analyst competencies through network traffic investigation, Windows authentication analysis, endpoint process verification, threat intelligence, alert classification, and simulated incident response.

## Tools and Technologies

- Windows 10
- Windows Event Viewer
- Windows PowerShell
- Wireshark
- VirusTotal
- ICANN Registration Data Lookup
- SHA-256 Hashing
- Authenticode Digital Signature Verification

## Technical Investigations

### 1. Network Traffic Analysis

- Captured and analyzed 142 network packets using Wireshark.
- Investigated an isolated TCP RST/ACK packet.
- Verified external IP address ownership through registration records.
- Evaluated suspicious activity and packet capture limitations.

### 2. Windows Authentication Analysis

- Investigated Windows Security Event IDs 4624, 4625, and 4672.
- Analyzed successful service authentication and failed local authentication.
- Correlated authentication events, account identities, logon types, and process information.
- Evaluated audit policy configuration and telemetry limitations.

### 3. Endpoint Process and Threat Intelligence Analysis

- Correlated process identifiers, executable paths, and process start times.
- Identified the Windows Secondary Logon service.
- Verified Microsoft digital signatures using PowerShell.
- Generated and validated SHA-256 file hashes.
- Evaluated executable reputation using VirusTotal.

### 4. Simulated Incident Response

- Evaluated a hypothetical security incident.
- Assessed indicators of compromise and potential business impact.
- Determined appropriate escalation and containment recommendations.
- Documented investigative findings and response priorities.

## Investigation Outcomes

| Investigation | Classification |
|---|---|
| TCP connection reset | Likely benign |
| Windows service authentication | Likely benign |
| Controlled failed authentication | Likely benign |
| Simulated security incident | Escalation warranted |

## Competencies Demonstrated

- Security alert triage
- Network traffic analysis
- Windows security log analysis
- Event correlation
- Endpoint process investigation
- Threat intelligence analysis
- Evidence-based decision-making
- Incident classification and escalation
- Technical documentation
- Investigative resource prioritization

## Evidence and Documentation

Project artifacts include:

- Network packet capture
- SHA-256 reputation report
- Security alert triage investigation report
- Simulated incident response report
- Consolidated project overview

## Scope and Limitations

This project was conducted in a personal laboratory environment using actual system telemetry, controlled authentication testing, and a separate simulated security incident.

Investigative conclusions reflect the available evidence and acknowledge telemetry gaps. Valid digital signatures and favorable threat intelligence results do not independently establish the absence of malicious activity.

Sensitive system and network information is excluded from public documentation.
