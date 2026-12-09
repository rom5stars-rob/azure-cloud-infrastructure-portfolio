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

- [ ] Verify existing Azure networking resources.
- [ ] Deploy Windows Server VM.
- [ ] Deploy Ubuntu Linux VM.
- [ ] Configure network interfaces.
- [ ] Configure secure remote access.
- [ ] Test connectivity.
- [ ] Capture deployment screenshots.
- [ ] Document troubleshooting and lessons learned.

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
- [ ] Test RDP connectivity

### Windows VM Configuration

- VM Name: vm-windows01
- Region: East US
- Operating System: Windows Server 2022
- Virtual Network: vnet-portfolio
- Subnet: snet-management
- NSG: nsg-management


## 8. Next Phase

Phase 3 – Azure Storage and Governance.
