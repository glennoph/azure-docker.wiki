# How to use azure storage
1. Create Storage Account - name must be unique 
2. Create Container - all objects must be in container
3. Objects in Container 
   - container Access policy defines access to objects in container
1. Blob service endpoint allows access to blob via https/http
   - ex: `https://storageaccountid.blob.core.windows.net/containerid/blobfilename`

# Types
* Block blobs - text or binary data
* Append blobs - log files
* Page blobs - files for vm

# Storage account options
* General purpose v2
  * hot or cool tier (cost)
* Gen purpose v1 (older)
* Blob storage accounts 
  * only for block blobs

# options
## storage replication
data availability if region is down
## Standard/Premium
- premium - ssd, only for vms; high i/o

