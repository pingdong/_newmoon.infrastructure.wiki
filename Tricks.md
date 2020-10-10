HCL is a declarative language, therefore it's understandable lacking certain types of tasks, like for-loops and if statement. Here are some tricks. 

## 1. Loop  
   ### 1.1 For
   It is a common requirement to deploy a series of identical resource. The below code jumps out natually.
   ```
   for (i = 0; i < 3; i++) {
      resource "azurerm_resource_group" "backup" {
         name = "backup.${i}"
      }
   }
   ```

   To accomplish the same thing by HCL, you can use count property.
   ```
   resource "azurerm_resource_group" "backup" {
      count = 3
      name  = "backup.${count.index}"
   }
   ```
   The above code creates three resource group in Azure with name: backup.1, backup.2 and backup.3.

   Now, you may want to have a meanful name, for example, one resource group for each environment. You could define a input variable firstly.
   ```
   variable "environments" {
      description = "The name of environment"
      type        = list(string)
      default     = ["integration_test", "dev", "uat", "production"]
   }
   ```

   Then
   ```
   resource "azurerm_resource_group" "backup" {
      count = length(var.environments)
      name  = var.environments[count.index]
   }
   ```

   When you reference the resoruces, you have to do in this way: azurerm_resource_group.backup[0].
   
   If you want to output all resources, you need to use a splat expression, "*", instead of index:
   ```
   output "environments" {
      value       = azurerm_resource_group.backup[*].name
   }
   ```

   ### 1.2 For_Each
   The for_each expression allows you to loop over a few types. We could do the above multiple resources deployment by the below codes.  
   ```
   resource "azurerm_resource_group" "backup" {
      for_each = toset(var.environments)
      name     = "backup.${each.value}"
   }
   ```

   Since for_each is only support a few types, you could use toset() function to covert the origin variable.

## 2. If Conditional
   count parameter
   Terraform does not support if statement that it is crucial to build a resusable module. However, it can be accomplied by using the count parameter.
   For example, if a Resoruce Group is built in integration testing, you may want to write code like below.
   ```
   if (var.target == local.target.integration_test) {
      module "rg-integration_test" {
         source              = "./modules/resource_group"

         name                = local.rg-it
         tags                = local.tags
         location            = var.location
      }
   }
   ```

   Unfortunately, it does not work. As an alternative, you could use count property. If it is not integration testing, the resource group is not created at all.
   ```
   module "rg-integration_test" {
      source              = "./modules/resource_group"
      count               = var.target == local.target.integration_test ? 1 : 0

      name                = local.rg-it
      tags                = local.tags
      location            = var.location
   }
   ```

   But this is not a perfect replacement. You can't reference the Resource Group by: module.rg-integration_test.name, anymore. You have to use module.rg-integration_test[0].name

   If-else? It's easy.
   ```
   count               = var.target == local.target.integration_test ? 1 : 0
   ```
   vs
   ```
   count               = var.target == local.target.integration_test ? 0 : 1
   ```

## 3. Dynamic block
   The above tricks are applied only to a few blocks, such as Resource, Module, Data block. In Function App deployment, you may have a few Connection Strings need to set. We need to use Dynamic expression.
   
   Given the input variable
   ```
   variable "connection_strings" {
      type            = list(object({
                        name  = string
                        type  = string
                        value = string           
                      }))
      description     = "The connection strings"
      default         = []
   }
   ```
   
   You could build the multiple connection_string configuration blocks in the below ways.
   ```
   resource "azurerm_function_app" "current" {
      name                        = var.name
      ...
  
      dynamic "connection_string"   {
                                       iterator = connection
                                       for_each = var.connection_strings

                                       content {
                                          name  = connection.value["name"]
                                          type  = connection.value["type"]
                                          value = connection.value["value"]
                                       }
                                    } 
   }
   ```

The "connection_string" after dynamic keyword is the property name. iterator keyword is defined a variable in looping the input variable. For_each does the same thing as above. The oject of the "content" keyword is the actual configuration block.
