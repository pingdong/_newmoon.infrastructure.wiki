## Prerequest:

Azure Az module is installed. If not familiar with the Az module or not install, you can find the information [here](https://docs.microsoft.com/en-us/powershell/azure/new-azureps-module-az)


## Running Scripts
Authentication
```
az login
az account set --subscription="<subscription_id>"
```

Initial workspace
```
terraform init -backend=false
```

Building resources
```
terraform plan -out <terraform_plan_name>.tfplan -var-file .\environment\<var_file_name>.tfvars
terraform apply <terraform_plan_name>.tfplan
```

Destorying resources
```
terraform destroy -var-file .\environment\<var_file_name>.tfvars
```

## Avoid waiting purge period
Some resources support soft deletion, therefore the soft-deleted resource stops further depolyment, the minimal period is 7 days. A feature of Azure Terrform Provider could resolve this issue.
```
provider "azurerm" {
  features {
    key_vault {
      purge_soft_delete_on_destroy = var.local_development
    }
  }
}
```

## Security Concern
Network security features could bring extra challenge in the local development, you may want to disable them in developing.
```
resource "azurerm_key_vault" "current" {
  ...

  network_acls {    
    default_action            = var.default_acl_action    # Allow in development, Deny in cloud
  }
}
```