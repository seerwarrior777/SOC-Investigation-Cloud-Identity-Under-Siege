# SOC-Investigation-Cloud-Identity-Under-Siege
# SOC Investigation: Cloud Identity Under Siege

**Track:** SOC Analyst Foundations  
**Operation:** 6 of 10  
**Difficulty:** Intermediate  
**Lab Result:** 8/8 Findings Completed

## Overview

Completed a simulated Security Operations Center (SOC) investigation involving a suspected attack against a company environment primarily hosted in Microsoft Azure.

The investigation involved analyzing nine days of simulated security telemetry across Windows endpoints, cloud identity services, Kubernetes infrastructure, network traffic, and storage resources.

The objective was to identify suspicious activity, correlate related events, and collect evidence to reconstruct potential attacker behavior.

## Investigation Tasks

Successfully investigated and identified:

1. **Windows Authentication:** Identified Event ID `4624` as a successful Windows logon event.
2. **Network Investigation:** Identified an unusual internal source IP address, `10.0.1.134`, associated with inbound traffic to a production application server.
3. **Cloud Identity:** Investigated suspicious authentication activity involving a break-glass administrator account.
4. **Kubernetes Investigation:** Identified `kubectl.exe` communicating with the Kubernetes API server over port `6443`.
5. **Directory Enumeration:** Identified the output file `/tmp/graph_objects.json` from an AzureHound directory enumeration command.
6. **Kubernetes Secrets:** Identified `/tmp/etcd_secrets.txt` as a locally created file associated with cluster-secret activity.
7. **File Transfer Investigation:** Identified `.env` as a configuration file downloaded from the production application server.
8. **Firewall Investigation:** Identified an outbound HTTPS connection with a firewall/proxy action of `allowed`.

## Tools and Technologies Practiced

- SIEM log investigation
- XDR investigation
- Windows Security Event Logs
- Windows Sysmon
- Microsoft Azure identity and audit events
- Kubernetes
- DNS and network traffic analysis
- Firewall and proxy logs

## Skills Practiced

- Identifying suspicious authentication activity
- Investigating process creation and command-line activity
- Correlating events across different log sources
- Identifying suspicious file creation and transfers
- Investigating network connections and destination ports
- Understanding firewall verdicts
- Reconstructing potential attack activity from security telemetry

## Key Takeaways

This lab helped me understand how SOC analysts investigate suspicious activity by connecting evidence across multiple security data sources.

I practiced moving beyond individual log entries to understand how authentication events, process execution, file activity, and network connections can contribute to a broader security investigation.

I also learned the importance of distinguishing between observed evidence and assumptions when analyzing potential malicious activity.

**Status:** Completed — 8/8 findings.
