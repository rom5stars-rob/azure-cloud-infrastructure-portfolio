# Phase 3 – Step 3: Azure Files Deployment

## Project Overview

The objective of this activity was to create an Azure File Share and upload a sample file to demonstrate cloud-based shared file storage.

## Configuration

| Setting | Value |
|---|---|
| Storage Service | Azure Files |
| File Share Name | az104-lab-fileshare |
| Quota | 1 GiB |
| Deployment Status | Successful |
| Test File | phase3-azure-files-test.txt |

## Implementation Steps

1. Opened the Azure Storage Account.
2. Navigated to Data Storage → File shares.
3. Created a new File Share.
4. Configured the file share name and quota.
5. Uploaded a sample text file.
6. Verified that the uploaded file was visible inside the File Share.

## Technical Concepts Learned

### 1. Azure Files

Azure Files provides fully managed file shares in the cloud. It allows multiple clients and applications to access shared files.

### 2. SMB Protocol

Server Message Block (SMB) is commonly used to access Azure Files from Windows and supported Linux environments.

### 3. NFS Protocol

Azure Files also supports NFS in eligible configurations, with different account and networking requirements.

### 4. File Share Quota

A file share quota defines the maximum capacity available to the share.

## Azure Files vs Blob Storage

| Azure Files | Azure Blob Storage |
|---|---|
| Managed file shares | Object storage |
| Supports SMB | Supports REST APIs |
| Supports NFS in eligible configurations | Designed for unstructured data |
| Shared folders | Containers and blobs |

## Skills Practiced

- Azure Files deployment
- File Share creation
- Storage quota configuration
- File uploads
- File verification
- Azure Storage administration

## Evidence

Screenshots are stored in the screenshots directory:

- 09- azure-fileshare-created.png
- 10- azure-files-upload.png
- 11- azure-files-properties.png

## Conclusion

Successfully created an Azure File Share, uploaded a sample file, and verified the stored content.

This activity provided practical experience with managed cloud file storage and its differences from Azure Blob Storage.
