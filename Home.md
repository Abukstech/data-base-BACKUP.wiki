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

