# Phase 2 – Virtual Machine Deployment
## Lessons Learned

### 1. Project Overview

During Phase 2, I deployed two virtual machines in Microsoft Azure:

- Windows Server VM
- Ubuntu Linux VM

The objective was to gain practical experience in virtual machine deployment, network configuration, remote access, and connectivity testing.

### 2. Key Technical Lessons

#### A. Virtual Machine Deployment
- Learned how to deploy Windows Server and Ubuntu virtual machines using the Azure Portal.
- Understood the importance of selecting appropriate VM sizes based on workload requirements and budget.
- Learned how to configure operating system disks and network interfaces.
- Understood the relationship between virtual machines, virtual networks, subnets, and network interfaces.

#### B. Remote Access and Connectivity
- Learned how to remotely access Windows Server using Remote Desktop Protocol (RDP).
- Learned how to connect to Ubuntu Linux using Secure Shell (SSH).
- Understood the purpose of SSH private keys (`.pem`) for secure authentication.
- Learned that NSG inbound security rules control which network traffic can reach a VM.
- Understood the importance of allowing only the necessary ports for remote administration.

#### C. Azure Networking
- Learned how virtual machines communicate through Azure Virtual Networks.
- Understood the role of subnets and Network Security Groups.
- Learned how Public IP addresses enable external connectivity.
- Understood the difference between public and private IP addressing.

#### D. Azure Cost Management
- Learned that stopping a VM inside its operating system does not necessarily stop compute billing.
- Learned that stopping and deallocating a VM releases its compute resources and stops VM compute charges.
- Understood that managed disks can continue generating charges even when a VM is deallocated.
- Learned that Public IP addresses may generate additional costs depending on their SKU and configuration.
- Practiced identifying unnecessary resources to reduce Azure laboratory expenses.

### 3. Important Azure Administration Concepts

| Concept | What I Learned |
|---|---|
| Virtual Machine | Provides compute resources in Azure. |
| VNet | Enables private network communication. |
| Subnet | Organizes resources within a virtual network. |
| NSG | Controls inbound and outbound network traffic. |
| NIC | Connects a VM to a virtual network. |
| Public IP | Enables external network connectivity. |
| Managed Disk | Provides persistent VM storage. |
| SSH | Provides secure remote access to Linux. |
| RDP | Provides remote desktop access to Windows. |
| Deallocate | Releases VM compute resources. |

### 4. Challenges and Solutions

| Challenge | Solution / Lesson |
|---|---|
| Managing Azure VM costs | Deallocate VMs when they are not needed. |
| Maintaining SSH access | Keep the private PEM key securely stored. |
| Public IP costs | Review Public IP SKU and allocation settings. |
| Preserving VM configurations | Retain the VM and its managed disks when planning to reuse it. |
| Securing remote access | Apply appropriate NSG rules and restrict administrative access. |

### 5. Cost Optimization Practices

To minimize laboratory expenses:

- Deallocate virtual machines when not in use.
- Remove unnecessary Public IP addresses.
- Retain managed disks only when needed.
- Review Azure Cost Management regularly.
- Avoid deploying oversized VM configurations.

### 6. Skills Practiced

- Azure Virtual Machine deployment
- Windows Server administration
- Ubuntu Linux administration
- Azure Virtual Network configuration
- Network Security Group configuration
- SSH and RDP connectivity
- Public and private IP addressing
- Azure resource management
- Azure cost optimization

### 7. Conclusion

Phase 2 provided practical experience in deploying and managing Windows Server and Ubuntu virtual machines in Microsoft Azure.

I gained a better understanding of Azure networking, remote administration, security controls, and cost optimization.

These skills provide a foundation for more advanced Azure administration tasks, including storage management, identity and access management, monitoring, and infrastructure automation.

**Phase 2 Status: Completed**
