# MongoDB Backup and Upload Process to Azure

## Overview
This document outlines the step-by-step process for creating MongoDB backups using the built-in `mongodump` tool, which supports both self-hosted and Atlas-hosted MongoDB instances and uploading the backups to Azure Blob Storage using the Azure CLI.

## Prerequisites
The following requirements must be met before starting this process.

* Download and install the [MongoDB Database Tools](https://www.mongodb.com/try/download/database-tools) for your platform.
* Download and install the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) on your local machine.
* Make sure to add the bin directory to your system's PATH for easy access to commands like `mongodump`.
* Set up an Azure storage account on your Azure portal and create a container within the created storage account.
* MongoDB Connection URI
* Create the Shared Access Signature (SAS) from the new container. Either the SAS token or the SAS URL can be generated. In this case, we preferred to obtain a SAS URL, which combines the token, with the storage account and container name simplifying the upload process

* Ensure you grant the necessary permission for the SAS URL generated which includes "Read, write, Edit" permissions.

## Process
### Step 1: Backup MongoDB Database
Create a dump of your database using the `mongodump` command.
`mongodump --uri="<your_mongodb_connection_uri>" --out=/path/to/backup/directory`

* Replace <your_mongodb_connection_uri> with your MongoDB connection string.
* The `--out` flag should point to the directory you want to store your backup files on your machine.
* Verify that the dump files are created in the specified directory

### Step 2: Upload Backup to Azure Blob Storage
To upload the backup files to azure blob storage using the azure cli run the following command on your terminal.

`az storage blob upload-batch \
    --destination "https://<storage_account_name>.blob.core.windows.net/<container_name>?<sas_token>" \
    --source /path/to/backup/directory \
    --overwrite`

* The `--destination` flag points to the location that would receive your files. You pass in the SAS URL so it can be saved in the created container.
* The `--source` flag points to the directory that contains the backup files. You can also `cd` to the directory that contains the files and pass this instead of `--source .`.
* The `overwrite` flag ensures that new backups replace the old backups whenever an upload is done.
* Ensure the upload is successful by checking your Azure portal.

### Step 3: Automate the Process

To automate both processes you can write a bash script and schedule it as a cron job.

Example Bash Script


 ![backup](https://res.cloudinary.com/dfqu9xh4w/image/upload/v1736663469/tnvw0euqyeguhwhuift0.png)


Schedule the script to run periodically using the Windows task schedular or the cron tab on Linux.


**Testing can be done using the `mongorestore` command to restore the backup files on mongoDB Instance**
`mongorestore --uri="<your_mongodb_connection_uri>" /path/to/backup/directory`.