# Step 5 – Azure Security and Infrastructure Troubleshooting

## 1. Overview

This activity focuses on reviewing Azure Network Security Groups, verifying effective security rules, troubleshooting virtual machine connectivity, and investigating simulated network security issues.

The exercises use the Windows Server and Ubuntu Linux virtual machines deployed in the previous phases of the Azure Cloud Infrastructure Portfolio.

Azure Network Watcher and Network Security Group diagnostics were used to investigate network traffic and verify security configurations.

## 2. Objectives

- Review inbound and outbound Network Security Group rules.
- Inspect effective security rules applied to virtual machines.
- Verify RDP and SSH connectivity.
- Troubleshoot network connectivity using Azure Network Watcher.
- Use IP flow verify to investigate allowed and denied traffic.
- Identify which NSG rule allows or denies network traffic.
- Understand basic Azure network security troubleshooting.

## 3. Project Environment

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Network Monitoring | Azure Network Watcher |
| Security | Network Security Groups (NSGs) |
| Windows VM | Windows Server |
| Linux VM | Ubuntu Linux |
| Windows Private IP | 10.0.2.4 |
| Ubuntu Private IP | 10.0.1.4 |
| RDP Protocol | TCP 3389 |
| SSH Protocol | TCP 22 |
| Troubleshooting Tools | Connection Troubleshoot, IP Flow Verify |

## 4. Hands-on Troubleshooting Exercises

### Exercise 1 – Review Network Security Groups

**Objective:** Review existing network security configurations.

Activities:
- Opened the Windows Server Network Security Group.
- Reviewed inbound security rules.
- Reviewed outbound security rules.
- Opened the Ubuntu Network Security Group.
- Reviewed inbound and outbound security rules.
- Identified RDP TCP port 3389 and SSH TCP port 22 rules.

Result:
- Windows Server NSG successfully reviewed.
- Ubuntu NSG successfully reviewed.
- Inbound and outbound rules reviewed.
- RDP and SSH rules identified.

No security rule modifications were required during this exercise.

### Exercise 2 – Effective Security Rules

**Objective:** Verify the combined security rules applied to each virtual machine's network interface.

Reviewed the effective security rules for both Windows Server and Ubuntu.

Verification results:

| Virtual Machine | Direction | Destination Port | Result |
|---|---|---|---|
| Windows Server | Inbound from Ubuntu | TCP 3389 | Allow |
| Windows Server | Outbound to Ubuntu | TCP 22 | Allow |
| Ubuntu Linux | Inbound from Windows | TCP 22 | Allow |
| Ubuntu Linux | Outbound to Windows | TCP 3389 | Allow |

Result: All four intended communication paths showed Allow in the effective security rules.

### Exercise 3 – Network Connectivity Troubleshooting

**Objective:** Verify network connectivity between Windows Server and Ubuntu using Azure Network Watcher.

#### Test 1 – Ubuntu to Windows Server

Configuration:
- Source: Ubuntu Linux
- Source IP: 10.0.1.4
- Destination: Windows Server
- Destination IP: 10.0.2.4
- Protocol: TCP
- Destination port: 3389

Results:
- Connection status: Reachable
- NSG diagnostic: Allowed

#### Test 2 – Windows Server to Ubuntu

Configuration:
- Source: Windows Server
- Source IP: 10.0.2.4
- Destination: Ubuntu Linux
- Destination IP: 10.0.1.4
- Protocol: TCP
- Destination port: 22

Results:
- Connection status: Reachable
- NSG diagnostic: Allowed
- Ubuntu TCP port 22: Reachable

Conclusion: Both communication tests were successful.

### Exercise 4 – IP Flow Verify and Security Rule Troubleshooting

**Objective:** Use Azure Network Watcher IP Flow Verify to investigate permitted and denied inbound traffic.

#### Test 1 – Allowed SSH Traffic

Configuration:
- Target VM: Ubuntu Linux
- Direction: Inbound
- Protocol: TCP
- Local IP: 10.0.1.4
- Local port: 22
- Remote IP: 10.0.2.4
- Remote port: 60000

Result: Allow.

This confirmed that the configured security policy permitted the SSH traffic.

#### Test 2 – Simulated Unauthorized Inbound Traffic

Configuration:
- Target VM: Ubuntu Linux
- Direction: Inbound
- Protocol: TCP
- Local IP: 10.0.1.4
- Local port: 65000
- Remote IP: 203.0.113.10
- Remote port: 60000

Result: Deny.

Matching NSG rule:

DefaultRule_DenyAllInBound

This demonstrated how Azure evaluates inbound network security rules and blocks traffic that does not match an applicable higher-priority Allow rule.

Note: IP Flow Verify evaluates the NSG policy for the specified traffic parameters. It does not send an actual network packet or establish an application connection.

## 5. Verification Summary

| Exercise | Verification | Status |
|---|---|---|
| 1 | Windows and Ubuntu NSGs reviewed | Completed |
| 2 | Effective security rules verified | Completed |
| 3 | Ubuntu to Windows connectivity | Successful |
| 3 | Windows to Ubuntu connectivity | Successful |
| 4 | SSH traffic allowed | Successful |
| 4 | Unapproved inbound port denied | Successful |
| 4 | DefaultRule_DenyAllInBound identified | Verified |

## 6. Screenshots and Evidence

The following screenshots provide evidence of the completed troubleshooting activities:

1. Windows Server NSG inbound and outbound rules.
2. Ubuntu NSG inbound and outbound rules.
3. Windows Server effective security rules.
4. Ubuntu effective security rules.
5. Ubuntu to Windows connectivity test.
6. Windows to Ubuntu connectivity test.
7. IP Flow Verify showing SSH traffic allowed.
8. IP Flow Verify showing unapproved inbound traffic denied by DefaultRule_DenyAllInBound.

## 7. Skills Demonstrated

- Azure Network Security Groups
- Inbound and Outbound Security Rules
- Effective Security Rules
- Azure Network Watcher
- Connection Troubleshoot
- IP Flow Verify
- RDP Connectivity Troubleshooting
- SSH Connectivity Troubleshooting
- TCP/IP Networking
- Cloud Network Security
- Infrastructure Troubleshooting

## 8. Lessons Learned

Through these exercises, I learned:

- How to review inbound and outbound NSG rules.
- How effective security rules combine applicable network security policies.
- How to verify connectivity between Azure virtual machines.
- How to use Azure Network Watcher to troubleshoot connectivity.
- How IP Flow Verify identifies permitted and denied traffic.
- How default NSG rules protect resources from unauthorized inbound connections.
- Why security policies should be reviewed before making configuration changes.

## 9. Conclusion

Successfully completed the Azure security and infrastructure troubleshooting exercises.

Reviewed Network Security Groups, verified effective security rules, tested connectivity between Windows Server and Ubuntu, and used IP Flow Verify to identify allowed and denied network traffic.

Successfully identified DefaultRule_DenyAllInBound as the rule responsible for denying the simulated unauthorized inbound connection.

This activity provided practical experience in Azure network security, connectivity troubleshooting, and infrastructure administration.

**Activity Status: COMPLETED**
