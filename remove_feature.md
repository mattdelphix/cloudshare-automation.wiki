# DESCRIPTION

remove_feature - Attempts to remove an entire Feature set from an environemnt.

## remove_feature 
```
remove_feature 
              --env_name 
              --feature          
```
## Arguments

```
--env_name         -> Name of the environment where the complete Feature will be deleted
--feature          -> Name of the Feature to be delete from the environemnt, available features are in ( [Standard Demo - Feature-VM  mapping] )
```

## Examples

```
remove_feature --env_name "Test Env" --feature "Oracle Virtualization"
```

## Ouputs 
### If found
```
remove_feature --env_name "Test Env" --feature "Oracle Virtualization"
Working on Environment  Test Env !!!        
VM - Delphix Continuous Data Engine 1 - exists and does not have dependencies
Waiting for order to  DELETE  complete for VM  Delphix Continuous Data Engine 1
VM - Delphix Continuous Data Engine 1 - not found in the catalog
Waiting for order to  DELETE  complete for VM  Oracle Mysql Source
VM - Oracle Mysql Source - not found in the catalog
Waiting for order to  DELETE  complete for VM  Oracle Mysql Target
VM - Oracle Mysql Target - not found in the catalog

```
### If not found
```
remove_feature --env_name "Test Env" --feature "Oracle Virtualization"
Working on Environment  Ruben's environment !!!
VM - Delphix Continuous Data Engine 1 - present on Feature does not exist for this environment, skipping...
VM - Oracle Mysql Source - present on Feature does not exist for this environment, skipping...
VM - Oracle Mysql Target - present on Feature does not exist for this environment, skipping...
```


### Notes:
If you have 2 or more features present on your Environment and choose to remove 1 of them that has dependencies on both Features only the non common VMs will be removed. The ones needed for the other remaining feature will be skipped.
