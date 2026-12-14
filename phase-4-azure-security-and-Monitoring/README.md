# Phase 4 – Azure Security and Monitoring

## 1. Project Overview

Phase 4 focuses on implementing Azure monitoring, security, log analysis, and infrastructure troubleshooting capabilities.

This phase uses Windows Server and Ubuntu Linux virtual machines deployed in Microsoft Azure.

The project demonstrates practical experience with Azure Monitor, Log Analytics Workspace, Azure Monitor Agent, Data Collection Rules, Azure Monitor Alerts, Kusto Query Language (KQL), Network Security Groups, and Azure Network Watcher.

## 2. Project Objectives

- Monitor Azure virtual machine performance.
- Configure centralized log collection.
- Implement Azure Monitor metric alerts.
- Configure email notifications using Action Groups.
- Analyze Windows and Linux logs using KQL.
- Monitor CPU performance.
- Review network security configurations.
- Troubleshoot Azure virtual machine connectivity.
- Investigate allowed and denied network traffic.

## 3. Project Environment

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Operating Systems | Windows Server and Ubuntu Linux |
| Monitoring | Azure Monitor |
| Log Management | Log Analytics Workspace |
| Monitoring Agent | Azure Monitor Agent |
| Data Collection | Data Collection Rules |
| Alerting | Azure Monitor Metric Alerts |
| Notifications | Azure Monitor Action Groups |
| Query Language | Kusto Query Language |
| Network Security | Network Security Groups |
| Network Diagnostics | Azure Network Watcher |
| Documentation | GitHub |

## 4. Phase 4 Activities

### Step 1 – Azure Monitor and Virtual Machine Metrics

Activities:
- Accessed Azure Monitor.
- Reviewed Windows Server performance metrics.
- Reviewed Ubuntu Linux performance metrics.
- Verified CPU Percentage metrics.

Result: Successfully accessed and verified monitoring metrics for both virtual machines.

**Status: COMPLETED**

### Step 2 – Log Analytics Workspace and Data Collection

Activities:
- Created a Log Analytics Workspace.
- Configured Windows Event Log collection.
- Configured Ubuntu Syslog collection.
- Created Data Collection Rules.
- Configured Azure Monitor Agent.
- Executed KQL queries to verify log collection.
- Verified heartbeat records from both virtual machines.

Result:
- Windows Event records successfully received.
- Ubuntu Syslog records successfully received.
- Heartbeat records verified for both virtual machines.

**Status: COMPLETED**

### Step 3 – Azure Monitor Alerts

Activities:
- Created a CPU Percentage metric alert.
- Configured an 80% static threshold.
- Configured average aggregation.
- Set a five-minute evaluation frequency and window.
- Created an Azure Monitor Action Group.
- Configured email notifications.
- Deployed and enabled the alert rule.
- Tested Action Group email delivery.

Result:
- Alert rule successfully deployed.
- Alert rule enabled.
- Action Group test succeeded.
- Test email successfully received.

Note: The Action Group notification was tested successfully. An actual CPU threshold breach was not simulated.

**Status: COMPLETED**

### Step 4 – Kusto Query Language (KQL) Practice

Activities:
- Filtered Windows Event Logs.
- Analyzed Windows Event severity levels.
- Analyzed Ubuntu Syslog records.
- Verified virtual machine heartbeat records.
- Configured Windows CPU performance counter collection.
- Calculated average and maximum CPU utilization.
- Generated a CPU performance time-series chart.

Result: Successfully completed five KQL exercises using Azure Log Analytics.

**Status: COMPLETED**

### Step 5 – Security and Infrastructure Troubleshooting

Activities:
- Reviewed Windows and Ubuntu Network Security Groups.
- Inspected effective security rules.
- Verified RDP and SSH traffic permissions.
- Tested Ubuntu-to-Windows connectivity.
- Tested Windows-to-Ubuntu connectivity.
- Used Azure Network Watcher Connection Troubleshoot.
- Used IP Flow Verify to investigate allowed and denied traffic.
- Identified DefaultRule_DenyAllInBound during an inbound traffic denial test.

Result:
- Both VM connectivity tests succeeded.
- Both intended communication paths were allowed by effective security rules.
- SSH traffic was allowed by IP Flow Verify.
- Simulated traffic to port 65000 was denied by DefaultRule_DenyAllInBound.

**STATUS: COMPLETED**

## 5. Skills Demonstrated

### Azure Monitoring and Administration
- Azure Monitor
- Log Analytics Workspace
- Azure Monitor Agent
- Data Collection Rules
- Azure Monitor Alerts
- Action Groups

### Log Analysis
- Kusto Query Language
- Windows Event Log Analysis
- Ubuntu Syslog Analysis
- Heartbeat Monitoring
- Performance Counter Analysis
- CPU Performance Monitoring

### Network Security and Troubleshooting
- Network Security Groups
- Effective Security Rules
- Azure Network Watcher
- Connection Troubleshoot
- IP Flow Verify
- RDP and SSH Connectivity
- TCP/IP Troubleshooting

## 6. Phase 4 Completion Checklist

- [x] Step 1 – Azure Monitor and VM Metrics
- [x] Step 2 – Log Analytics Workspace
- [x] Step 3 – Azure Monitor Alerts
- [x] Step 4 – KQL Queries
- [x] Step 5 – Security and Infrastructure Troubleshooting

## 7. Learning Outcomes

Through this phase, I gained hands-on experience in:

- Monitoring Azure virtual machine performance.
- Centralizing and analyzing Windows and Linux logs.
- Creating alert rules and configuring email notifications.
- Using KQL to investigate infrastructure events.
- Analyzing CPU performance data.
- Reviewing network security configurations.
- Troubleshooting connectivity between Azure virtual machines.
- Identifying allowed and denied network traffic.

## 8. Conclusion

Successfully completed Phase 4 of my Azure Cloud Infrastructure Portfolio.

This phase provided practical experience in Azure monitoring, log analysis, alert configuration, network security, and infrastructure troubleshooting.

The activities helped strengthen my understanding of cloud infrastructure administration and developed practical skills relevant to Azure Administrator and Cloud Systems Administrator responsibilities.

**PHASE 4 STATUS: COMPLETED**
