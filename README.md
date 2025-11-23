# storage_account module
Creates an Azure Storage Account with optional containers and file shares.
Inputs: resource_group_name, location, storage_account_name, account_tier, account_replication_type, ... (see variables.tf)
Outputs: storage_account_id, storage_account_name, primary_blob_endpoint, primary_web_endpoint, primary_connection_string.
