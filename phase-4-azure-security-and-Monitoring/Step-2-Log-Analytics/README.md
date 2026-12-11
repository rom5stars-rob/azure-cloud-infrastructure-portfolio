# Step 2 – Azure Log Analytics Workspace and Data Collection

## 1. Overview

This activity focuses on implementing centralized log collection and monitoring using Azure Log Analytics Workspace.

A Log Analytics Workspace was created to collect and analyze monitoring information from two Azure virtual machines: Windows Server and Ubuntu Linux.

Azure Monitor Agent (AMA) and Data Collection Rules (DCRs) were configured to collect operating system logs and send them to the workspace.

## 2. Objectives

- Create an Azure Log Analytics Workspace.
- Configure Windows Server log collection.
- Configure Ubuntu Linux log collection.
- Configure Data Collection Rules (DCRs).
- Verify Azure Monitor Agent data collection.
- Execute Kusto Query Language (KQL) queries.
- Verify virtual machine heartbeat records.

## 3. Project Environment

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Log Analytics Workspace | law-azure-portfolio |
| Windows VM | Windows Server |
| Linux VM | Ubuntu Linux |
| Monitoring Agent | Azure Monitor Agent |
| Windows DCR | dcr-windows-events |
| Linux DCR | dcr-linux-syslog |
| Log Management | Azure Log Analytics |
| Query Language | Kusto Query Language (KQL) |

## 4. Implementation

### Step 1 – Create Log Analytics Workspace

Created a Log Analytics Workspace in Microsoft Azure.

Configuration:
- Selected the existing Azure subscription.
- Used the existing project Resource Group.
- Selected the appropriate Azure region.
- Created the workspace successfully.

Result: Log Analytics Workspace deployment succeeded.

### Step 2 – Configure Windows Server Data Collection

Created a Data Collection Rule named:

dcr-windows-events

Configured Windows Event Logs collection and selected the Windows Server virtual machine as the target resource.

Selected event log categories:
- System
- Application

Selected severity levels:
- Critical
- Error
- Warning

Destination: Azure Monitor Logs – Log Analytics Workspace.

Result: Windows Event records successfully received in the workspace.

### Step 3 – Configure Ubuntu Linux Data Collection

Created a Data Collection Rule named:

dcr-linux-syslog

Configured Linux Syslog collection and selected the Ubuntu virtual machine as the target resource.

Configuration:
- Facilities: All facilities
- Minimum log level: Warning

Destination: Azure Monitor Logs – Log Analytics Workspace.

Result: Ubuntu Syslog records successfully received in the workspace.

### Step 4 – Verify Windows Event Logs Using KQL

Executed the following query:

```kusto
Event
| where TimeGenerated > ago(1h)
| take 20
```

Result: Query executed successfully and returned Windows Event records.

### Step 5 – Verify Ubuntu Syslog Using KQL

Executed the following query:

```kusto
Syslog
| where TimeGenerated > ago(1h)
| take 20
```

Result: Query executed successfully and returned 20 Ubuntu Syslog records.

### Step 6 – Verify Virtual Machine Heartbeat

Executed the following query:

```kusto
Heartbeat
| where TimeGenerated > ago(30m)
| summarize LastHeartbeat=max(TimeGenerated),
            OSType=any(OSType)
    by Computer
| order by LastHeartbeat desc
```

Result: Both Windows Server and Ubuntu virtual machines appeared in the Heartbeat query results.

This confirmed that both virtual machines were reporting monitoring information to Azure Monitor.

## 5. Verification Results

| Activity | Result | Status |
|---|---|---|
| Workspace deployment | Successful | Completed |
| Windows DCR configuration | Successful | Completed |
| Linux DCR configuration | Successful | Completed |
| Windows Event collection | Records received | Completed |
| Ubuntu Syslog collection | 20 records received | Completed |
| Windows Heartbeat | Verified | Completed |
| Ubuntu Heartbeat | Verified | Completed |

## 6. Screenshots and Evidence

The following screenshots provide evidence of the completed implementation.

1. Log Analytics Workspace overview.
2. Windows Data Collection Rule configuration.
3. Ubuntu Data Collection Rule configuration.
4. Windows Event KQL query results.
5. Ubuntu Syslog KQL query results.
6. Heartbeat query results showing both virtual machines.

## 7. Lessons Learned

Through this activity, I learned:

- How to create and configure an Azure Log Analytics Workspace.
- How Azure Monitor Agent collects monitoring information.
- How Data Collection Rules control the data collected from virtual machines.
- How to collect Windows Event Logs.
- How to collect Linux Syslog records.
- How to use Kusto Query Language to search and analyze monitoring information.
- How to verify virtual machine connectivity to Azure Monitor through heartbeat records.

## 8. Conclusion

Successfully implemented centralized log collection for Windows Server and Ubuntu Linux virtual machines using Azure Log Analytics Workspace, Azure Monitor Agent, and Data Collection Rules.

Successfully executed KQL queries and verified that both virtual machines were sending monitoring data to the workspace.

This activity provided practical experience in centralized cloud monitoring, log analysis, and Azure infrastructure administration.

**Activity Status: COMPLETED**
