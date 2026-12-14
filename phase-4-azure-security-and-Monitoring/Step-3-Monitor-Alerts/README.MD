# Step 3 – Azure Monitor Alerts Configuration

## 1. Overview

This activity focuses on configuring Azure Monitor metric alerts to monitor virtual machine performance and provide notifications when resource utilization exceeds a defined threshold.

A CPU utilization alert was configured for the Windows Server virtual machine. An Azure Monitor Action Group was also created to deliver email notifications when an alert is triggered.

## 2. Objectives

- Create an Azure Monitor metric alert.
- Monitor Windows Server CPU utilization.
- Configure a static CPU threshold.
- Create an Azure Monitor Action Group.
- Configure email notifications.
- Test Action Group notification delivery.
- Verify alert rule deployment and status.

## 3. Project Environment

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Monitored Resource | Windows Server VM |
| Monitoring Service | Azure Monitor |
| Alert Type | Metric Alert |
| Metric | Percentage CPU |
| Threshold | Greater than 80% |
| Aggregation | Average |
| Evaluation Frequency | 5 minutes |
| Severity | 2 – Warning |
| Action Group | ag-windows-cpu-email |
| Notification | Email |

## 4. Implementation

### Step 1 – Configure CPU Metric Alert

Created an Azure Monitor metric alert for the Windows Server virtual machine.

Alert configuration:
- Metric: Percentage CPU
- Threshold type: Static
- Aggregation: Average
- Operator: Greater than
- Threshold value: 80%
- Evaluation frequency: 5 minutes
- Evaluation window: 5 minutes
- Severity: 2 – Warning

Result: CPU metric alert condition successfully configured.

### Step 2 – Create Azure Monitor Action Group

Created an Action Group named:

ag-windows-cpu-email

The Action Group was configured to send email notifications to the designated email recipient.

Result: Action Group successfully created.

### Step 3 – Configure Email Notification

Added an email notification to the Action Group.

Configuration:
- Notification type: Email
- Email recipient: Verified
- Action Group: ag-windows-cpu-email

Result: Email recipient successfully verified.

### Step 4 – Deploy CPU Alert Rule

Configured the alert rule with the following details:

Alert rule name:
alert-windows-cpu-high

Description:
Alerts when Windows Server CPU utilization exceeds 80% for 5 minutes.

Result:
- Deployment succeeded.
- Alert rule found in Azure Monitor.
- Alert rule status: Enabled.
- Action Group successfully attached.

### Step 5 – Test Action Group

Performed an Action Group test through Azure Monitor.

Test results:
- Action Group test: Successful
- Email notification: Received
- Notification delivery: Verified

The test confirmed that the configured email notification could be delivered successfully.

Note: The Action Group test verified notification delivery. An actual CPU threshold breach was not simulated during this exercise.

## 5. Verification Results

| Verification | Result | Status |
|---|---|---|
| CPU alert configuration | Successful | Completed |
| Action Group creation | Successful | Completed |
| Email notification | Configured | Completed |
| Email recipient verification | Successful | Completed |
| Alert deployment | Succeeded | Completed |
| Alert rule status | Enabled | Completed |
| Action Group test | Successful | Completed |
| Test email received | Yes | Completed |

## 6. Screenshots and Evidence

The following screenshots provide evidence of the completed activity:

1. Azure Monitor CPU alert rule overview.
2. CPU Percentage condition configuration.
3. Action Group configuration.
4. Email notification configuration.
5. Successful alert rule deployment.
6. Enabled alert rule.
7. Successful Action Group test result.
8. Received test email notification.

## 7. Lessons Learned

Through this activity, I learned:

- How to configure Azure Monitor metric alerts.
- How to monitor virtual machine CPU utilization.
- How static thresholds can be used to identify performance issues.
- How Azure Monitor Action Groups handle notification delivery.
- How to configure email notifications.
- How to verify alert rule deployment and status.
- How to test notification delivery without deliberately increasing virtual machine resource utilization.

## 8. Conclusion

Successfully configured and deployed an Azure Monitor CPU utilization alert for the Windows Server virtual machine.

Created an Action Group, configured email notifications, verified the email recipient, and successfully tested notification delivery.

This activity provided practical experience in proactive cloud infrastructure monitoring and alert management.

**Activity Status: COMPLETED**
