
# Phase 1 – Azure Foundation and Networking

## 1. Project Overview

This phase focuses on deploying the foundational infrastructure for a secure Microsoft Azure environment.

The objective is to build a structured network environment that will host Windows Server and Ubuntu virtual machines in the next phase.

## 2. Project Objectives

- Create an Azure Resource Group
- Deploy an Azure Virtual Network
- Configure multiple subnets
- Create Network Security Groups
- Associate NSGs with subnets
- Apply Azure resource tags

## 3. Azure Infrastructure Design

| Resource | Name | Configuration |
|---|---|---|
| Resource Group | rg-azure-portfolio | Southeast Asia |
| Virtual Network | vnet-portfolio | 10.0.0.0/16 |
| Subnet 1 | snet-servers | 10.0.1.0/24 |
| Subnet 2 | snet-management | 10.0.2.0/24 |
| NSG 1 | nsg-servers | Network security |
| NSG 2 | nsg-management | Network security |

## 4. Implementation

### Step 1 – Resource Group

Created an Azure Resource Group to logically organize project resources.

### Step 2 – Virtual Network

Created a virtual network using the address space 10.0.0.0/16.

### Step 3 – Subnets

Configured two subnets:

- snet-servers
- snet-management

### Step 4 – Network Security Groups

Created two NSGs to control network traffic.

### Step 5 – NSG Associations

Associated each NSG with its respective subnet.

## 5. Technologies Used

- Microsoft Azure
- Azure Portal
- Azure CLI
- Virtual Networks
- Subnetting
- Network Security Groups

## 6. Validation Results

- [/] Resource Group verified
- [/] Virtual Network verified
- [/] Subnets verified
- [/] NSGs verified
- [/] NSG associations verified

## 7. Lessons Learned

- Learned how Azure Resource Groups organize resources.
- Understood VNet address spaces and subnet allocation.
- Learned how Network Security Groups control network traffic.
- Practiced associating NSGs with Azure subnets.
- Gained hands-on experience using Azure CLI.

## 8. Next Phase

Phase 2 – Deploy Windows Server and Ubuntu Virtual Machines.
