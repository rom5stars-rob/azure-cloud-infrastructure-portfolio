# Phase 3 – Step 4: Configure Azure Role-Based Access Control (RBAC)

## 1. Project Overview

This lab demonstrates how to configure Azure Role-Based Access Control (RBAC) to manage access to Azure resources.

The objective is to understand how Azure permissions work and how to assign roles to users at different resource scopes.

## 2. Learning Objectives

- Understand Azure RBAC.
- Identify built-in Azure roles.
- Understand the difference between control plane and data plane permissions.
- Configure role assignments.
- Understand Azure RBAC scopes.
- Verify assigned permissions.

## 3. Azure Environment

| Configuration | Details |
|---|---|
| Cloud Platform | Microsoft Azure |
| Resource Type | Storage Account |
| Authentication | Microsoft Entra ID |
| Access Management | Azure RBAC |
| Management Interface | Azure Portal |
| Deployment Method | Manual Configuration |

## 4. Azure RBAC Roles

The following built-in roles were reviewed:

| Role | Description |
|---|---|
| Owner | Full resource management and permission assignment |
| Contributor | Manage resources but cannot assign roles |
| Reader | View Azure resources |
| Storage Blob Data Contributor | Read, write, and delete blob data |
| Storage Blob Data Reader | Read blob data |

### Control Plane vs. Data Plane

Control plane permissions manage Azure resources.

Data plane permissions provide access to the actual data stored in Azure services.

For example, a user with the Reader role can view the storage account configuration but does not automatically have permission to read blob contents.

## 5. Configuration Steps

### Step 1 – Access the Storage Account

1. Open Azure Portal.
2. Navigate to Storage Accounts.
3. Select the previously created storage account.
4. Open Access Control (IAM).

### Step 2 – Review Existing Role Assignments

1. Select Role assignments.
2. Review the existing users and assigned roles.
3. Identify the scope of each assignment.

### Step 3 – Assign an RBAC Role

1. Select Add.
2. Select Add role assignment.
3. Choose the Reader role.
4. Select the appropriate member.
5. Review the assignment.
6. Complete the role assignment.

### Step 4 – Verify Role Assignment

1. Return to Access Control (IAM).
2. Open Role assignments.
3. Verify the assigned role and member.
4. Confirm that the assignment is applied at the intended scope.

**Actual configuration status:** Update this section after completing the assignment.

## 6. Understanding Azure RBAC Scopes

Azure RBAC supports four primary scope levels:

1. Management Group
2. Subscription
3. Resource Group
4. Individual Resource

A role assigned at a parent scope can be inherited by child resources.

The principle of least privilege should be followed when assigning permissions.

## 7. Screenshots and Evidence

The following screenshots document the configuration and verification process.

12- Access Control (IAM)

13- Reader Role Selection

14- Member Assignment

15- Role Assignment Verification


Screenshots will be stored in the `screenshots/phase-3-step-4-rbac/` directory.

## 8. Lessons Learned

Through this hands-on lab, I learned:

- How Azure RBAC manages access to Azure resources.
- The differences between Owner, Contributor, and Reader.
- How to assign permissions through Azure Portal.
- How resource scopes affect access permissions.
- Why least-privilege access is important.
- The difference between Azure resource management and data access permissions.

## 9. Conclusion

Azure RBAC is an important component of Azure security and governance.

Understanding role assignments, permissions, and scopes helps administrators manage access securely while following the principle of least privilege.

This exercise strengthened my practical understanding of Azure access management and is part of my preparation for the Microsoft Azure Administrator (AZ-104) certification.

## 10. References

- Microsoft Learn – Azure RBAC Overview: https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
- Microsoft Learn – Assign Azure Roles: https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal
- Microsoft Learn – Understand Azure RBAC Scope: https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview
