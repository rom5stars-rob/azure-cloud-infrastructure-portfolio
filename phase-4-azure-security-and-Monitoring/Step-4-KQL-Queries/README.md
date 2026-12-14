# Step 4 – Kusto Query Language (KQL) Practice

## 1. Overview

This activity focuses on using Kusto Query Language (KQL) to analyze and investigate monitoring data collected from Azure virtual machines.

Using Azure Log Analytics Workspace, I performed hands-on exercises involving Windows Event Logs, Ubuntu Syslog, VM Heartbeat records, and CPU performance counters.

These exercises demonstrate how KQL can help cloud administrators investigate system activities, analyze logs, and monitor infrastructure performance.

## 2. Objectives

- Practice basic KQL queries.
- Filter and sort Windows Event Logs.
- Group and count Windows events.
- Analyze Ubuntu Linux Syslog records.
- Monitor VM heartbeat records.
- Analyze Windows Server CPU performance.
- Create CPU performance time-series charts.

## 3. Project Environment

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Log Analytics Workspace | law-azure-portfolio |
| Windows VM | Windows Server |
| Linux VM | Ubuntu Linux |
| Monitoring Agent | Azure Monitor Agent |
| Log Management | Azure Log Analytics |
| Query Language | Kusto Query Language (KQL) |
| Performance Data | Perf table |

## 4. Hands-on KQL Exercises

### Exercise 1 – Windows Event Filtering

**Objective:** Retrieve and filter Windows Event Logs.

Query:

```kusto
Event
| where TimeGenerated > ago(7d)
| project TimeGenerated, Computer,
          EventLevelName, EventLog, Source
| order by TimeGenerated desc
| take 20
```

Result:
- Query executed successfully.
- Windows Event records were returned.
- Windows Server hostname was visible.

### Exercise 2 – Windows Event Analysis

**Objective:** Count Windows events based on severity levels.

Query:

```kusto
Event
| where TimeGenerated > ago(7d)
| summarize EventCount = count() by EventLevelName
| order by EventCount desc
```

Result:
- Query executed successfully.
- Event counts were returned.
- Different event severity levels were identified.

An additional query was used to analyze Windows Error events.

```kusto
Event
| where TimeGenerated > ago(7d)
| where EventLevelName =~ "Error"
| summarize ErrorCount = count() by Computer, EventLog
| order by ErrorCount desc
```

### Exercise 3 – Ubuntu Syslog Analysis

**Objective:** Analyze Linux Syslog records based on facility and severity.

Query:

```kusto
Syslog
| where TimeGenerated > ago(7d)
| summarize LogCount = count()
    by Facility, SeverityLevel
| order by LogCount desc
```

An additional query was used to investigate Linux error-level messages.

```kusto
Syslog
| where TimeGenerated > ago(7d)
| where SeverityLevel in~ ("err", "error")
| project TimeGenerated,
          Computer,
          Facility,
          SeverityLevel,
          ProcessName,
          SyslogMessage
| order by TimeGenerated desc
| take 20
```

Result: Ubuntu Syslog analysis was successfully performed.

### Exercise 4 – VM Heartbeat Analysis

**Objective:** Verify virtual machine monitoring activity.

Query:

```kusto
Heartbeat
| where TimeGenerated > ago(7d)
| summarize
    HeartbeatCount = count(),
    LastHeartbeat = max(TimeGenerated)
    by Computer, OSType
| order by LastHeartbeat desc
```

An additional query was used to inspect recent heartbeat records.

```kusto
Heartbeat
| where TimeGenerated > ago(30m)
| project TimeGenerated, Computer, OSType
| order by TimeGenerated desc
```

Result:
- Heartbeat records successfully retrieved.
- Windows Server appeared in the results.
- Ubuntu Linux appeared in the results.
- Both virtual machines were verified.

### Exercise 5 – CPU Performance Analysis

**Objective:** Analyze Windows Server CPU utilization using performance counter data.

The Windows CPU performance counter was configured using an additional Data Collection Rule.

Performance counter:

`\Processor(_Total)\% Processor Time`

Sampling interval: 60 seconds.

The following query was used to identify collected performance counters.

```kusto
Perf
| where TimeGenerated > ago(7d)
| summarize Records = count()
    by Computer, ObjectName, CounterName
| order by Computer asc, ObjectName asc, CounterName asc
```

Result:
- Performance records successfully received.
- Processor object identified.
- % Processor Time counter identified.
- Windows Server appeared in the results.

#### CPU Average and Maximum Analysis

Query:

```kusto
Perf
| where TimeGenerated > ago(7d)
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| summarize
    Samples = count(),
    AvgCPU = round(avg(CounterValue), 2),
    MaxCPU = round(max(CounterValue), 2),
    LatestRecord = max(TimeGenerated)
    by Computer, InstanceName
| order by LatestRecord desc
```

Result:
- Query executed successfully.
- Average CPU utilization calculated.
- Maximum CPU utilization calculated.
- Latest performance record verified.

#### CPU Performance Time-Series Chart

Query:

```kusto
Perf
| where TimeGenerated > ago(7d)
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| where InstanceName == "_Total"
| summarize AvgCPU = avg(CounterValue)
    by bin(TimeGenerated, 15m), Computer
| render timechart
```

Result: Successfully generated a CPU performance time-series chart.

## 5. Verification Summary

| Exercise | Activity | Status |
|---|---|---|
| 1 | Windows Event Filtering | Completed |
| 2 | Windows Event Analysis | Completed |
| 3 | Ubuntu Syslog Analysis | Completed |
| 4 | VM Heartbeat Analysis | Completed |
| 5 | CPU Performance Analysis | Completed |

## 6. Screenshots and Evidence

The following screenshots provide evidence of the completed exercises:

1. Windows Event filtering query results.
2. Windows Event severity summary.
3. Ubuntu Syslog analysis.
4. VM Heartbeat analysis showing both virtual machines.
5. CPU performance summary showing average and maximum CPU.
6. CPU performance time-series chart.

## 7. Skills Demonstrated

- Kusto Query Language (KQL)
- Azure Log Analytics
- Windows Event Log Analysis
- Linux Syslog Analysis
- Virtual Machine Monitoring
- Heartbeat Monitoring
- Performance Counter Analysis
- CPU Performance Monitoring
- Data Filtering and Aggregation
- Infrastructure Troubleshooting

## 8. Lessons Learned

Through these exercises, I learned:

- How to retrieve and filter monitoring data using KQL.
- How to group and count Windows Event Logs.
- How to investigate Ubuntu Linux Syslog records.
- How to verify Azure virtual machine heartbeat activity.
- How to configure performance counter collection.
- How to calculate average and maximum CPU utilization.
- How to visualize CPU performance trends using time-series charts.

## 9. Conclusion

Successfully completed five hands-on KQL exercises using Azure Log Analytics Workspace.

The activities provided practical experience in analyzing Windows and Linux logs, validating virtual machine monitoring activity, and investigating CPU performance data.

These exercises demonstrate practical skills in Azure monitoring, log analysis, and cloud infrastructure administration.

**Activity Status: COMPLETED**
