# MongoDB Backup and Upload Process to Azure

## Overview
This document outlines the step-by-step process for MongoDB backup, using the MongoDB built-in tool `mongodump`; it supports self-hosted MongoDb instances as well as  Altas-hosted instances.Then upload them to Azure Blob storage using the Azure CLI.

## Prerequisites
The following requirements must be met before starting up this process.

* Download and install the [MongoDB Database Tools](https://www.mongodb.com/try/download/database-tools) for your platform.
* Make sure to add the bin directory to your system's PATH for easy access to commands like `mongodump`.
* MongoDB Connection URI
* Download and install the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) on your local machine.
* Set up an azure storage account on your Azure portal and create a container withi the created storage account.
* Generate the Shared Access Signature (SAS) from the newly created container. You can generate either the  SAS token it self or the SAS url, for this process i'd be usig the URL as it combines the token and the storage and container name .
* Ensure you grant the necessary permission for the SAS URL generated which includes "Read, write , Edit" permissions.

## Process
### Step 1: Backup MongoDB Database
Create a dump of your database using the `mongodump` command.
`mongodump --uri="<your_mongodb_connection_uri>" --out=/path/to/backup/directory`

* Replace <your_mongodb_connection_uri> with your MongoDB connection string.
* The `--out` flag shoud point to the directory you want to store you backup files in your machine.
* Verify that the dump files are created in the specified directory

### Step 2: Upload Backup to Azure Blob Storage
To upload the backup files to azure blob storage using the azure cli run the following command on your terminal.

`az storage blob upload-batch \
    --destination "https://<storage_account_name>.blob.core.windows.net/<container_name>?<sas_token>" \
    --source /path/to/backup/directory \
    --overwrite`

* The `--destination` flag points to the location that would receive your files . You pass in the SAS url so it can be saved in the created container.
* The `--source` flag points to the directory that contains the back up files. You can as well `cd` to the directory that contain the files and pass this instead `--source .` .
* The `overwrite` flag ensures that new backups replaces the old backups whenever an upload is done.
* Ensure the upload is successful by checking your Azure portal.

### Step 3: Automate the Process

To automate the both processes you can write a bash script and schedule as a cron job.

Example Bash Script


 ![backup](https://res.cloudinary.com/dfqu9xh4w/image/upload/v1736663469/tnvw0euqyeguhwhuift0.png)


