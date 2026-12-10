# Phase 3 – Step 2: Azure Blob Storage Deployment

## Project Overview

The objective of this activity was to configure Azure Blob Storage within the previously deployed Azure Storage Account.

This exercise demonstrates how to create a Blob container, upload files, and verify stored objects.

## Implementation Details

### Container Configuration

| Setting | Value |
|---|---|
| Storage Service | Azure Blob Storage |
| Container Name | az104-lab-container |
| Anonymous Access Level | Private |
| Deployment Status | Successful |

### Implementation Steps

1. Opened the Azure Storage Account.
2. Navigated to Data Storage → Containers.
3. Created a new Blob container.
4. Configured anonymous access as Private.
5. Uploaded a sample text file named `phase3-blob-test.txt`.
6. Verified that the uploaded file appeared in the container.
7. Reviewed the Blob properties.

## Technical Concepts Learned

### 1. Azure Blob Storage

Azure Blob Storage is Microsoft's object storage solution for storing large amounts of unstructured data, including documents, images, videos, backups, and log files.

### 2. Blob Containers

Containers organize blobs within an Azure Storage Account. They provide a logical grouping of stored objects.

### 3. Anonymous Access

Private container access prevents anonymous users from accessing the container and its contents.

Authenticated access can be managed through Azure RBAC, Microsoft Entra ID, or other supported authorization mechanisms.

### 4. Blob Verification

Verified that the uploaded test file was successfully stored in the Azure Blob container.

## Skills Practiced

- Azure Blob Storage configuration
- Container creation
- File uploads
- Blob verification
- Storage access configuration
- Azure Portal administration

## Evidence

Screenshots are stored in the `screenshots` directory:

screenshots\phase-3

## Conclusion

Successfully configured Azure Blob Storage, created a private container, and uploaded and verified a sample file.

This activity provided practical experience with Azure object storage and storage access configuration.
