# DESCRIPTION

add_vm- Attempts to create a new VM on an existing environment.

## add_vm
```
add_vm
              --env_name 
              --vm_name
              --project_name
              --blueprint_name 
```
## Arguments

```
--env_name         -> Name of the environemnt to add a vm to
--vm_name          -> Name of the VM (has to exist on the catalog)
--project_name     -> Name of the Project where the vm exists
--blueprint_name   -> Name of the Blueprint where the vm exists
```

## Examples

```
add_vm --env_name "Test Env" --vm_name "Postgres Source" --project "Delphix Core Managed Demos" --blueprint "Standard Demo - Core Datasources"
```

## Output
### If okay
```
add_vm --env_name "Test Env" --vm_name "Postgres Source" --project "Delphix Core Managed Demos" --blueprint "Standard Demo - Core Datasources"
Working on Environment  Test Env !!!
Waiting for order to  CREATE  complete for VM  Postgres Source
VM  Postgres Source  is ready!
```

### If not okay
```
add_vm --env_name "Test Env" --vm_name "Postgres Source" --project "Delphix Core Managed Demos" --blueprint "Standard Demo - Core Datasources"
Working on Environment  Test Env !!!
Waiting for order to  CREATE  complete for VM  Postgres Source
VM Postgres Source not found in the catalog
```

