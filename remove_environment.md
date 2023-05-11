# DESCRIPTION

remove_environment - Attempts to remove an environment by name.

## remove_environment 
```
remove_environment 
              --env_name 
```
## Arguments

```
--env_name         -> Name of the environment to be removed
```

## Examples

```
remove_environment --env_name "Test Env"
```


## Ouputs 
### If found
```
remove_environment --env_name "Test Env"
Working on Environment  Test Env !!!
Attempting to remove environment Test Env
```
### If not found
```
remove_environment --env_name "Test Env"
Environment  Test Env  not found, exiting...  
```
