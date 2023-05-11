# DESCRIPTION

add_feature - Attempts to create a predifined set of VMs that constitute a Feature on an existing Environment.

## add_feature 
```
add_feature 
              --env_name 
              --feature
```
## Arguments

```
--env_name         -> Name of the environment where the complete Feature will be created
--feature          -> Name of the Feature to be added to the environemnt, available features are in ( [Standard Demo - Feature-VM  mapping] )
```

## Examples

```
add_feature.py  --env_name "Test env" --feature "Oracle Virtualization"
```

## Output
### If okay
```
add_feature.py  --env_name "Test env" --feature "Oracle Virtualization"
Working on Environment  Ruben's environment !!!
Waiting for order to  CREATE  complete for VM  Delphix Continuous Data Engine 1
VM  Delphix Continuous Data Engine 1  is ready!
Waiting for order to  CREATE  complete for VM  Oracle Mysql Source
VM  Oracle Mysql Source  is ready!
Waiting for order to  CREATE  complete for VM  Oracle Mysql Target
VM  Oracle Mysql Target  is ready!
```

### If Feature is already created
```
add_feature.py  --env_name "Test env" --feature "Oracle Virtualization"
Working on Environment  Ruben's environment !!!
VM  Delphix Continuous Data Engine 1  exists for this Environment  Ruben's environment , skipping...
VM  Oracle Mysql Source  exists for this Environment  Ruben's environment , skipping...
VM  Oracle Mysql Target  exists for this Environment  Ruben's environment , skipping...
```

### If Feature does not exist
```
add_feature.py  --env_name "Test env" --feature "Oracle Virtualization111"
Feature  Oracle Virtualization111  not found, exiting....
```

### If Environment does not exist
```
add_feature.py  --env_name "Test env111" --feature "Oracle Virtualization"
Environment  Test env111  not found, exiting...
```