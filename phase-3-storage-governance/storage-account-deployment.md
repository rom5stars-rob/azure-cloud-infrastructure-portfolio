# Phase 3 – Azure Storage and Governance

## Step 1: Azure Storage Account Deployment

### Project Overview

The objective of this activity was to deploy an Azure Storage Account to provide centralized cloud storage for Blob Storage, Azure Files, and other Azure Storage services.

### Deployment Configuration

| Configuration | Selected Value |
|---|---|
| Resource Type | Storage Account |
| Performance | Standard |
| Redundancy | Locally Redundant Storage (LRS) |
| Deployment Status | Successful |
| Resource Group | rg-azure-portfolio |
| Storage Account Name | az104portfoliostg001 |
| Region | EastUS |

### Implementation Steps

1. Opened the Microsoft Azure Portal.
2. Navigated to Storage Accounts.
3. Selected Create.
4. Configured the subscription and existing Resource Group.
5. Entered a globally unique Storage Account name.
6. Selected the appropriate Azure region.
7. Selected Standard performance.
8. Selected Locally Redundant Storage (LRS).
9. Reviewed the storage account configuration.
10. Successfully deployed the Storage Account.

### Technical Concepts Learned

**1. Azure Storage Account**

A Storage Account is a top-level Azure resource that provides access to different storage services, including:

- Azure Blob Storage
- Azure Files
- Azure Queue Storage
- Azure Table Storage

**2. Storage Redundancy – LRS**

Locally Redundant Storage maintains multiple copies of data within a single physical datacenter in the primary region.

Key characteristics:

- Provides protection against certain hardware failures.
- Offers at least 99.999999999% (11 nines) object durability over a given year.
- Generally the lowest-cost Azure storage redundancy option.
- Does not protect against the loss of the entire datacenter.

**3. Standard Performance**

Standard performance is suitable for general-purpose storage workloads and is appropriate for this low-cost learning environment.

### Deployment Result

Status: SUCCESSFUL

The Azure Storage Account was successfully created using Standard performance and Locally Redundant Storage (LRS).

### Skills Practiced

- Azure Storage Account deployment
- Storage redundancy configuration
- Azure resource management
- Azure Portal administration
- Cost-conscious resource selection
- Azure storage architecture fundamentals

### Screenshots and Evidence

Screenshots are available in the `screenshots` folder.

1. Storage Account deployment confirmation.
2. Storage Account Overview.
3. Storage Account configuration.
4. Redundancy configuration showing LRS.

### Lessons Learned

Through this activity, I learned how to deploy an Azure Storage Account, configure storage redundancy, and understand the differences between storage performance and redundancy options.

I also learned that LRS is a cost-effective option for laboratory environments, although it provides less protection against large-scale datacenter failures compared with zone-redundant and geo-redundant configurations.

### Conclusion

The successful deployment of the Azure Storage Account establishes the foundation for the next activities in Phase 3, including Blob Storage, Azure Files, Role-Based Access Control (RBAC), resource locks, and resource tagging.
