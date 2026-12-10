# Phase 3 – Step 5: Azure Resource Locks and Tags

## 1. Project Overview

This hands-on lab demonstrates how to configure Azure Resource Locks and Resource Tags to improve resource protection, organization, and governance.

The objective is to prevent accidental resource deletion and establish a consistent tagging strategy for Azure resources.

## 2. Learning Objectives

- Understand Azure Resource Locks.
- Configure CanNotDelete locks.
- Understand ReadOnly locks.
- Protect Azure resources against accidental deletion.
- Configure resource tags.
- Understand how tags help with resource organization and cost management.

## 3. Azure Environment

| Configuration | Details |
|---|---|
| Cloud Platform | Microsoft Azure |
| Resource Type | Storage Account |
| Management Interface | Azure Portal |
| Deployment Method | Manual Configuration |
| Project | Azure Cloud Infrastructure Portfolio |

## 4. Part A – Configure Resource Locks

Azure Resource Locks help prevent accidental modification or deletion of important Azure resources.

### Types of Resource Locks

| Lock Type | Description |
|---|---|
| CanNotDelete | Prevents deletion but allows modification |
| ReadOnly | Prevents modification and deletion |

### Configuration

1. Open Azure Portal.
2. Navigate to Storage Accounts.
3. Select the storage account.
4. Open Locks under Settings.
5. Select Add.
6. Configure the lock name as `Protect-Storage-Account`.
7. Select `CanNotDelete`.
8. Save the configuration.

### Verification

Verify that the resource lock appears in the Locks section of the storage account.

If a deletion test was performed, document the result and capture the Azure error indicating that deletion was prevented.

## 5. Part B – Configure Resource Tags

Azure Resource Tags are metadata labels used to organize and manage Azure resources.

The following tags were configured:

| Tag Name | Tag Value |
|---|---|
| Environment | Lab |
| Project | AzurePortfolio |
| Owner | Administrator |
| CostCenter | Training |
| Purpose | AZ-104 |

### Configuration

1. Open the storage account.
2. Navigate to Tags.
3. Add the required tag names and values.
4. Select Apply.
5. Verify that the tags are saved.

## 6. Screenshots and Evidence

The following screenshots document the configuration:

16 | Resource Locks overview 

17 | Lock configuration

18 | Resource Tags configuration

19 | Verified resource tags

20 | Resource lock deletion protection test

Screenshot directory: \screenshots\phase-3\

## 7. Lessons Learned

Through this hands-on lab, I learned:

- How Azure Resource Locks protect critical resources.
- The difference between CanNotDelete and ReadOnly.
- How to prevent accidental deletion of Azure resources.
- How resource tags improve resource organization.
- How tags can support cost tracking and reporting.
- Why resource governance is important in cloud administration.

## 8. Conclusion

Azure Resource Locks and Tags are important governance features for managing cloud infrastructure.

Resource Locks help protect critical resources against accidental deletion or modification, while Resource Tags provide a consistent way to organize resources and support cost management.

This practical exercise strengthened my understanding of Azure governance and resource management as part of my AZ-104 certification preparation.

## 9. References

- Microsoft Learn – Lock Resources: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources
- Microsoft Learn – Use Tags to Organize Azure Resources: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources
