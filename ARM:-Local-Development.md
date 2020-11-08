###  Login  
`az login`  
`az account set --subscription <subscriptin id>`  
 
### Execute deployment  
`az deployment sub create --location <location> --template-file azuredeploy.json --parameters azuredeploy.parameters.json --confirm-with-what-if`   
`az deployment sub create -l <location> -f azuredeploy.json -p azuredeploy.parameters.json -c`  

### Testing
`Import-Module .\arm-template-toolkit\arm-ttk\arm-ttk.psd1`
`Test-AzTemplate -TemplatePath .`