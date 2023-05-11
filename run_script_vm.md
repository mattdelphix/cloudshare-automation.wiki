# DESCRIPTION

run_script_vm - Attempts to remotely run a script on a VM. ( Script needs to exist on the VM )

## run_script_vm 
```
run_script_vm 
              --env_name 
              --vm_name 
              --script
```
## Arguments

```
--env_name         -> Name of the environment where the vm exists
--vm_name          -> Name of the VM where the script exists
--script           -> Full path of the script or command to be ran
```

## Examples

```
run_script_vm --env_name "Test Env" --vm_name "Postgres Source" --script "/home/delphix/start_db.sh"
```

## Ouputs 
### If okay
```
run_script_vm --env_name "Test Env" --vm_name "Postgres Source" --script "/home/delphix/start_db.sh"
Command /home/delphix/start_db.sh running on VM Postgres Source has completed!
```

### If not okay
```
run_script_vm --env_name "Test Env" --vm_name "Postgres Source" --script "/home/delphix/start_db.sh"
Script /home/delphix/start_db.sh execution failed, with message [std output] -- [std error]
```
