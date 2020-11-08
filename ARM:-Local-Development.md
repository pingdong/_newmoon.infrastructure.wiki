
az login
az account set --subscription <subscriptin id>

az deployment sub create --location <location> --template-file azuredeploy.json --parameters azuredeploy.parameters.json --confirm-with-what-if
