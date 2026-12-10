# Phase 2 – Azure Virtual Machine Deployment

## 1. Project Overview

This phase focuses on deploying Windows Server and Ubuntu Linux virtual machines inside the existing Azure Virtual Network created in Phase 1.

## 2. Objectives

- Deploy a Windows Server virtual machine.
- Deploy an Ubuntu Linux virtual machine.
- Connect both VMs to the existing Azure Virtual Network.
- Configure secure remote access.
- Verify network connectivity.
- Document deployment and troubleshooting steps.

## 3. Existing Azure Infrastructure

| Resource | Name |
|---|---|
| Resource Group | `rg-azure-portfolio` |
| Virtual Network | `vnet-portfolio` |
| Windows VM Subnet | `snet-management` |
| Ubuntu VM Subnet | `snet-servers` |
| Region | EastUS |

## 4. Planned Virtual Machines

### Windows Server

- VM Name: `vm-windows01`
- Operating System: Windows Server
- Subnet: `snet-management`

### Ubuntu Linux

- VM Name: `vm-ubuntu01`
- Operating System: Ubuntu Server
- Subnet: `snet-servers`

## Security Configuration

- Restrict RDP access to authorized IP addresses.
- Restrict SSH access to authorized IP addresses.
- Apply least-privilege access.
- Avoid exposing administrative ports to the entire Internet.
- Enable automatic shutdown to control costs.

## Evidence and Screenshots

Deployment screenshots will be stored in the screenshots folder.


## 5. Implementation Tasks

- [x] Verify existing Azure networking resources.
- [x] Deploy Windows Server VM.
- [x] Deploy Ubuntu Linux VM.
- [x] Configure network interfaces.
- [x] Configure secure remote access.
- [x] Test connectivity.
- [x] Capture deployment screenshots.
- [x] Document troubleshooting and lessons learned.

## 6. Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Network
- Network Security Groups
- Azure Portal
- GitHub
- Windows Server Administration
- Linux Administration
- Network Troubleshooting
- Azure Resource Management
- Cloud Cost Optimization

## 7. Learning Outcomes

This phase demonstrates practical knowledge of Azure virtual machine deployment, virtual networking, operating system administration, and secure remote access.

## Windows Server Deployment

- [x] Verify VNet region
- [x] Configure management subnet
- [x] Configure NSG
- [x] Deploy Windows Server VM
- [x] Test RDP connectivity

### Windows VM Configuration

- VM Name: vm-windows01
- Region: East US
- Operating System: Windows Server 2022
- Virtual Network: vnet-portfolio
- Subnet: snet-management
- NSG: nsg-management


## Windows Server Remote Administration

### RDP Configuration

- [x] Windows Server VM deployed
- [x] RDP inbound security rule verified
- [x] Remote Desktop connection tested
- [x] Windows Server login successful
- [x] Hostname verified
- [x] Private IP verified

### Windows Server Verification

Hostname: vm-windows01

Operating System: Windows Server 2022

Remote Administration: RDP

### Evidence

Screenshots:
- Windows Server desktop
- Hostname verification
- IP configuration

### Skills Demonstrated

- Remote Desktop Protocol (RDP)
- Windows Server administration
- Azure NSG configuration
- Network connectivity troubleshooting


## Ubuntu Server Deployment

### VM Configuration

- VM Name: vm-ubuntu01
- Region: East US
- Operating System: Ubuntu Server 24.04 LTS
- Virtual Network: vnet-portfolio
- Subnet: snet-servers
- Authentication: SSH Public Key

### Deployment Checklist

- [x] Ubuntu VM deployed
- [x] SSH inbound security rule configured
- [x] SSH access restricted to authorized IP
- [x] SSH connection successful
- [x] Hostname verified
- [x] Operating system verified
- [x] Private IP verified

### Linux Administration

### login
ssh -i <private-key-file-path> azureuser@20.115.104.72

Commands practiced:

- hostname
- cat /etc/os-release
- ip addr
- free -h

### Evidence

- Ubuntu VM Overview
- Ubuntu Networking Configuration
- NSG SSH Inbound Rule
- Successful SSH Connection
- Linux System Verification

## Ubuntu SSH Connectivity Testing

### SSH Configuration

- [x] Ubuntu VM deployed
- [x] SSH inbound rule configured
- [x] SSH connection established

### Linux Verification

- [x] Hostname checked
- [x] Operating system checked
- [x] Private IP address checked
- [x] Memory checked
- [x] Disk capacity checked
- [x] Network connectivity tested

### Administration Commands

hostname
cat /etc/os-release
hostname -I
free -h
df -h
ping -c 4 8.8.8.8

### Security

- SSH authentication using public/private key pair
- SSH inbound access restricted to authorized IP
- Private key stored securely outside GitHub


## Private Network Connectivity Testing

### Objective

Test private IP communication between Windows Server and Ubuntu Server.

### Test Results

| Test | Result |
|---|---|
| Ubuntu to Windows | Connected |
| Windows to Ubuntu | Connected |

### Network Configuration

- Windows VM: vm-windows01
- Linux VM: vm-ubuntu01
- Region: East US
- Network: Azure Virtual Network
- Communication: Private IP

### Skills Demonstrated

- Private IP communication
- ICMP troubleshooting
- Network Security Groups
- Windows Firewall
- Linux firewall administration
- Azure network troubleshooting

- 
# Azure Network Topology – Phase 2

## Architecture Overview

Region: East US

Virtual Network: vnet-portfolio

### Virtual Machines

| VM | Operating System | Private IP |
|---|---|---|
| vm-windows01 | Windows Server 2022 | 10.0.2.4 |
| vm-ubuntu01 | Ubuntu Server | 10.0.1.4 |

### Network Architecture

```mermaid
flowchart TB
    VNET["Azure VNet<br/>vnet-portfolio<br/>East US"]

    subgraph WIN["Management Subnet"]
        W["Windows Server 2022<br/>vm-windows01<br/>10.0.2.4"]
    end

    subgraph LIN["Server Subnet"]
        U["Ubuntu Server<br/>vm-ubuntu01<br/>10.0.1.4"]
    end

    VNET --- WIN
    VNET --- LIN
    W <-->|Private IP communication| U
```

### Connectivity Tests

| Test | Result |
|---|---|
| Ubuntu to Windows ICMP | Successful |
| Windows to Ubuntu ICMP | Successful |
| Windows to Ubuntu TCP 22 | Successful |
| Ubuntu to Windows TCP 3389 | Successful |

### Security

- RDP restricted to authorized source IP.
- SSH restricted to authorized source IP.
- Private communication tested between subnets.
- NSG rules inspected.

### Skills Demonstrated

- Azure VNet
- Azure Subnets
- Network Security Groups
- Windows Server Networking
- Linux Networking
- TCP Connectivity Testing
- ICMP Troubleshooting



## 8. Next Phase

Phase 3 – Azure Storage and Governance.
