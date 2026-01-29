# Threat Hunt Report

------------------------------------------------------------------

<img width="1000" alt="image" src="https://github.com/SantiagoX86/ThreatHunt_CorpHealth/blob/main/CorpHealth_ThreatHunt_image.png">

**Organization:** LogNPacific  
**Analyst:** Sean Santiago  
**Hunt Name:** CorpHealth Threat Hunt  
**Hunt Type:** Hypothesis-Driven Threat Hunt  
**Environment:** Microsoft Azure / Microsoft Defender for Endpoint  
**Report Date:** 2026-01-23  
**Classification:** Internal Use Only

---

## 1. Executive Summary

A threat hunt was conducted to investigate anomalous endpoint telemetry associated with the CorpHealth operational maintenance platform. Although the originating alerts were categorized as low severity and operational in nature, the timing, execution context, and behavior patterns warranted deeper analysis.

The hunt identified activity inconsistent with approved CorpHealth automation, including interactive use of privileged maintenance accounts, execution of externally sourced PowerShell scripts, outbound network beaconing behavior, data staging, registry manipulation, persistence techniques, and attempted endpoint protection evasion. While no confirmed data exfiltration was observed, the behaviors align with simulated intrusion techniques or misuse of privileged access and exceed the bounds of normal maintenance operations.

---

## 2. Hunt Objectives

- Identify the endpoint responsible for anomalous CorpHealth telemetry
- Establish the timeframe and scope of the activity
- Determine whether observed behavior aligns with authorized maintenance workflows
- Identify indicators of misuse, compromise, or adversary simulation
- Assess organizational risk and escalation requirements

---

## 3. Environment Overview

### CorpHealth Platform Description
CorpHealth is an internal operational platform designed to perform endpoint health checks, collect inventory data, and validate system stability following maintenance or patching activities.

### Account and Permission Model
- Dedicated maintenance account used by CorpHealth
- Local administrative privileges on scoped systems
- Intended for non-interactive, automated execution only

---

## 4. Scope and Data Sources

### Scope
- **Timeframe:** Mid-November 2025 through early December 2025 (UTC)
- **Primary Endpoint Identified:** Single CorpHealth-enabled workstation

### Data Sources
- Microsoft Defender for Endpoint (Advanced Hunting)
- Endpoint Process Events
- Network Events
- File Events
- Registry and Script Execution Telemetry

---

## 5. Investigation Summary

### Endpoint Identification
Initial telemetry clustering identified a single workstation generating all anomalous activity during an off-hours maintenance window. The volume and diversity of event types distinguished this system from peer CorpHealth endpoints.

### Script and Process Activity
Multiple PowerShell scripts were observed executing on the identified endpoint. These scripts were unique to the system and not present across the broader CorpHealth fleet. Execution occurred with execution policy bypass and elevated privileges.

### Network Activity
Outbound TCP connections were initiated shortly after script execution. Repeated connection attempts and successful sessions were observed, behaviorally consistent with beaconing rather than standard maintenance communications.

### Data Staging Behavior
Inventory and diagnostic artifacts were written to CorpHealth directories and duplicated in user-accessible temporary paths. Hash comparison confirmed distinct artifacts rather than routine file movement.

### Registry and Persistence Activity
Registry keys associated with application logging were created and modified. Additional activity included the creation of scheduled tasks, short-lived Run key persistence, and file placement within the Windows Startup directory.

### Privilege and Security Control Manipulation
Telemetry indicated token privilege modification under high-integrity execution contexts. An explicit attempt was made to exclude attacker-controlled directories from Microsoft Defender scanning.

### External Tooling
An unsigned executable was downloaded from an external tunneling service and executed interactively. Subsequent outbound network attempts were observed following execution.

---

## 6. Key Observations

- Interactive use of privileged maintenance accounts outside approved workflows
- Execution of externally sourced PowerShell scripts
- Outbound beaconing behavior inconsistent with CorpHealth functionality
- Staging of diagnostic data in multiple locations
- Deployment of persistence mechanisms
- Attempted endpoint protection evasion
- Execution of unsigned external tooling

---

## 7. Risk Assessment

**Overall Risk Rating:** High

The combination of privilege misuse, persistence attempts, external communications, and defense evasion techniques represents a significant deviation from expected operational behavior and poses elevated organizational risk.

---

## 8. Recommendations

1. Restrict interactive logon permissions for operational maintenance accounts
2. Rotate credentials associated with impacted accounts
3. Enforce PowerShell script signing and execution policy controls
4. Baseline and monitor CorpHealth registry and scheduled task usage
5. Implement alerts for external tunneling services and unsigned binary execution
6. Preserve relevant artifacts for potential incident response escalation

---

## 9. Conclusion

The activity identified during this threat hunt does not align with legitimate CorpHealth operational maintenance. While attribution cannot be conclusively determined, the observed behaviors are consistent with simulated intrusion techniques or misuse of privileged access. Escalation to formal incident review is recommended to ensure appropriate containment and remediation actions are taken.

