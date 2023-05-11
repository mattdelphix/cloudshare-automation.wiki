# DESCRIPTION

remove_vm - Attempts to remove an VM from an environemnt.

## remove_vm
```
remove_vm
              --env_name 
              --vm_name 
```
## Arguments

```
--env_name         -> Name of the environment where the vm exists
--vm_name          -> Name of the VM to be removed.
```

## Examples

```
remove_vm --env_name "Test Env" --vm_name "Postgres Source"
```

## Ouputs 
### If found
```
remove_vm --env_name "Test Env" --vm_name "Postgres Source"
Working on Environment  Test Env !!!        
Waiting for order to  DELETE  complete for VM  Postgres Source
VM - Postgres Source - not found in the catalog
```
### If not found
```
remove_vm --env_name "Test Env" --vm_name "Postgres Source"
Working on Environment  Ruben's environment !!!
VM with name Postgres Source does not seem to exist on this environment Test Env
```
